# Phase 8 — Agents, controlled workflows and MCP

## Start here — Who gets to decide what happens?

A customer asks, “My headphones arrived broken. Can you get me a replacement?” Phase 7's RAG service can read the policy and explain eligibility. A support operations assistant also has to identify the order, check current status, prepare a proposed exchange and possibly issue it. A correct paragraph and a correct external action are two different deliverables.

Split the request into three decisions. **Which evidence is missing?** A model can suggest that order and policy lookups would help. **Is the customer eligible and authorized?** Application code checks the verified customer, order state and approved business rules. **May this exact change happen now?** The executor checks the current proposal, approval, inventory and previous attempts. An answer such as “Your replacement is on its way” requires an authoritative receipt. Model confidence and HTTP request submission are insufficient.

```mermaid
flowchart TD
    Q["Authenticated support request"] --> R["Classify task and gather scoped evidence"]
    R --> D{"Answer only or external action?"}
    D -->|Answer only| T["Draft reply with policy and order references"]
    D -->|Action| P["Persist exact exchange proposal"]
    P --> H{"Authorized approval still valid?"}
    H -->|No| W["Wait, clarify or decline"]
    H -->|Yes| E["Recheck state and dispatch with stable operation ID"]
    E --> K{"Outcome known?"}
    K -->|No| C["Reconcile original operation"]
    K -->|Yes| L["Persist receipt and audit event"]
    C -->|Authoritative result found| L
    C -->|Still unknown| U["Keep pending and escalate for reconciliation"]
    L --> T
```

Tell the customer the exchange is pending while the provider outcome remains unknown. Persist the original operation ID so the next worker can continue reconciliation.

## Live case 1 — A customer asks for an exchange (15 minutes)

**Interviewer.** “Build this with an agent. What tools do you give it?” Start by clarifying which actions the business permits. Assume the customer may read their own orders and approve a replacement to the verified delivery address; a change of recipient needs a separate verified process.

| Capability | Input the model may propose | Decision made by trusted code |
|---|---|---|
| Search policy | Product category and question | Tenant/document grants, active revision, bounded candidate count |
| Read order | Opaque order reference | Authenticated owner, allowed fields, current fulfillment state |
| Read carrier status | Order reference | Resolve authorized tracking reference internally and call an approved carrier endpoint |
| Draft customer reply | Collected evidence IDs | Verify source links, redact internal fields and mark uncertainty |
| Propose exchange | Item, quantity and reason | Validate current order and policy, compute verified destination and create proposal |
| Execute exchange | Existing approved proposal ID | Verify approver, scope, expiry, immutable details and stable downstream operation ID |

**Interviewer reveal.** Order lookup says the item already has a pending replacement. The search result still says damaged headphones qualify. The policy describes a general rule; the order system owns current fulfillment state. Look up the existing replacement, report its verified status and avoid proposing a second one. If the lookup is unavailable, tell the customer which fact remains unknown.

**What to measure.** Run this case with a delivered order, a pending replacement, an unrelated tenant's order and a missing policy. Count duplicate replacements and unauthorized reads separately from answer quality. A high successful-answer rate can hide a single unacceptable external effect.

## Live case 2 — Approval changes while the worker sleeps (10 minutes)

**Prompt.** A customer approved one headset to address A. An operator changes the proposal to two headsets at address B before the paused run resumes. Should the stored approval still work?

**Work it aloud.** Store an immutable proposal version containing account, order, item, quantity, destination reference and effect type. Bind approval to that version, reviewer identity, expiry and single-use action identity. A digest can help compare canonical representations; it is neither an authentication credential nor evidence of consent by itself. Resume under the authenticated run owner, load the current proposal and reject mismatched approval. If another worker can edit the row between reading and dispatching, atomically claim the approved version using a conditional update or transaction.

```sql
-- Illustrative transition: application already authenticated the actor and verified approval.
UPDATE exchange_runs
SET state = 'dispatching', operation_id = $1
WHERE run_id = $2 AND tenant_id = $3 AND state = 'approved'
  AND proposal_version = $4 AND approval_version = $4
  AND approval_expires_at > CURRENT_TIMESTAMP
RETURNING operation_id;
```

**Follow-up.** Two workers resume simultaneously. One gets the row, the other gets zero. Zero is a signal to reload the run; it is not permission to mint a second operation ID. A restarted worker that finds *dispatching* enters recovery using the stored ID.

## Live case 3 — The provider succeeded and the reply disappeared (15 minutes)

**Prompt.** The support worker persisted its intent, sent the request and died. The provider's console shows a replacement. The graph's latest checkpoint shows no receipt. Which component knows whether the action happened?

The provider owns the external effect. A local checkpoint owns local progress. Close the gap using a stable downstream idempotency identity, an operation-status lookup and local receipt persistence. Here is a standalone Python exercise. Two SQLite files represent two independently committed systems. The deliberately timed exception simulates a worker crash after the provider commit. No model or credentials are required.

```python
import sqlite3
import tempfile
from pathlib import Path

def run_once(local_path, provider_path, *, crash=False):
    with sqlite3.connect(local_path) as local:
        state, operation_id = local.execute(
            "SELECT state, operation_id FROM runs WHERE id=1"
        ).fetchone()
        if state == "done":
            return
        if state == "approved":
            local.execute("UPDATE runs SET state='dispatching' WHERE id=1")
        elif state != "dispatching":
            raise ValueError("Run is not authorized for dispatch or recovery")

    # The simulated provider implements durable idempotency for this fixed payload.
    with sqlite3.connect(provider_path) as remote:
        remote.execute(
            "INSERT INTO exchanges(operation_id) VALUES (?) "
            "ON CONFLICT(operation_id) DO NOTHING", (operation_id,)
        )
        receipt = remote.execute(
            "SELECT id FROM exchanges WHERE operation_id=?", (operation_id,)
        ).fetchone()[0]

    if crash:
        raise RuntimeError("Simulated crash after provider commit")

    with sqlite3.connect(local_path) as local:
        local.execute("UPDATE runs SET state='done', receipt=? WHERE id=1", (receipt,))

with tempfile.TemporaryDirectory() as directory:
    local_path = Path(directory) / "workflow.db"
    provider_path = Path(directory) / "provider.db"
    with sqlite3.connect(local_path) as local:
        local.execute("CREATE TABLE runs(id INTEGER PRIMARY KEY, state TEXT, operation_id TEXT UNIQUE, receipt INTEGER)")
        local.execute("INSERT INTO runs VALUES (1, 'approved', 'exchange-817-v1', NULL)")
    with sqlite3.connect(provider_path) as remote:
        remote.execute("CREATE TABLE exchanges(id INTEGER PRIMARY KEY, operation_id TEXT UNIQUE)")
    try:
        run_once(local_path, provider_path, crash=True)
    except RuntimeError:
        pass
    with sqlite3.connect(local_path) as local:
        assert local.execute("SELECT state FROM runs").fetchone() == ("dispatching",)
    run_once(local_path, provider_path)
    run_once(local_path, provider_path)
    with sqlite3.connect(provider_path) as remote:
        assert remote.execute("SELECT count(*) FROM exchanges").fetchone() == (1,)
    with sqlite3.connect(local_path) as local:
        assert local.execute("SELECT state, receipt FROM runs").fetchone() == ("done", 1)
    print("One provider exchange; local run recovered its receipt.")
```

**Interview boundary.** The lab assumes one already-approved, fixed payload and a provider that enforces uniqueness. For a real provider, bind its key to the payload and account, know the key-retention period and define recovery when the provider cannot confirm an outcome. If it supports neither idempotency nor reliable lookup, a local lock cannot guarantee a single remote effect after reply loss. Escalate the ambiguous action.

## Live case 4 — Design an MCP integration (10 minutes)

**Interviewer.** “Expose the policy system to two assistant hosts. How do you prevent a host from mixing tenants?” Draw the host, its client, the transport, the policy server and the source-of-truth grant store. Negotiate supported capabilities. Offer a narrow search tool; derive scope from the authenticated actor and check it inside the handler on every call. Document excerpts can be returned as contextual data, with an access-checked resource URI for opening the underlying document.

```text
Host receives user task
  → client initializes approved server connection
  → client lists available tools and filters them for this run
  → model proposes search_policy({"query":"defective headphones"})
  → server resolves principal and current grants
  → server returns bounded excerpts and source identifiers
  → host validates and adds only permitted evidence to model context
```

**Follow-up.** A cached tool description remains after permission is revoked. The next call must still fail at the server. Repeat the test for reading a resource directly, clicking an old citation and replaying an earlier conversation. Tool discovery, transport authentication and object authorization establish three different facts.

## Live case 5 — Does a supervisor earn its cost? (8 minutes)

The following measurements are invented. On the same 100 tasks, a fixed workflow completes 84 correctly at $3 total, one tool-using agent completes 89 at $6, and a supervisor design completes 90 at $12. Costs per correct task are approximately $0.036, $0.067 and $0.133. Moving from one agent to a supervisor costs $6 for one **net** additional correct task in this sample. Inspect paired wins and losses before claiming which task benefited. Check whether any variant duplicated an effect or crossed a permission boundary; such violations can disqualify it independently of averages.

**Interviewer asks what you would ship.** Identify which task class gained from adaptive lookup. Try a hybrid that routes only ambiguous cases to it, and compare against all three baselines under the same deadline. Measure p95 latency, rate of unresolved requests and human review time. The best design depends on the cost of a wrong action and who must resolve unfinished work.

## Reading the framework-specific entries

The MCP descriptions below use the dated 2025-11-25 specification as a reference point. Negotiate the actual revision and capabilities with the peer. For graph replay and interrupts, confirm persistence settings and behavior for the framework version deployed. [MCP specification](https://modelcontextprotocol.io/specification/2025-11-25) · [LangGraph interrupts](https://docs.langchain.com/oss/python/langgraph/interrupts) · [LangGraph durable execution](https://docs.langchain.com/oss/python/langgraph/durable-execution)

## Source question bank

### P0 — Agent fundamentals

#### 1. What is an AI agent?

**Interview answer.** An agent is an application in which a model chooses some next steps from available capabilities in pursuit of a task. Define exactly which decisions it owns. In support, choosing a second evidence lookup can be delegated; deciding whether the caller owns an order belongs to trusted code.

**Worked example**

```text
Question lacks purchase date → model requests order lookup → executor authorizes read → answer uses verified date
```

**Diagram**

```mermaid
flowchart TD
    N0["Question lacks purchase date"]
    N1["model requests order lookup"]
    N0 --> N1
    N2["executor authorizes read"]
    N1 --> N2
    N3["answer uses verified date"]
    N2 --> N3
```

#### 2. What is agentic AI?

**Interview answer.** Agentic AI describes systems that adapt their actions to observations across multiple steps. The amount of autonomy varies. Compare against a fixed baseline because extra decisions add latency, variability and opportunities for error.

**Worked example**

```text
Policy search finds a regional exception → assistant selects a jurisdiction lookup → final answer cites both facts
```

**Diagram**

```mermaid
flowchart TD
    N0["Policy search finds a regional exception"]
    N1["assistant selects a jurisdiction lookup"]
    N0 --> N1
    N2["final answer cites both facts"]
    N1 --> N2
```

#### 3. What is the difference between a chatbot and an agent?

**Interview answer.** A chatbot describes an interaction style; an agent describes how work is selected and executed. A chat interface can implement either a fixed answer pipeline or a multi-step agent. Measure success according to what the user actually asked it to accomplish.

**Worked example**

```text
Chat explains how to request exchange → agent can prepare a scoped exchange proposal for review
```

**Diagram**

```mermaid
flowchart TD
    N0["Chat explains how to request exchange"]
    N1["agent can prepare a scoped exchange proposal for review"]
    N0 --> N1
```

#### 4. What is the difference between an agent and a deterministic workflow?

**Interview answer.** A deterministic workflow encodes transitions in code. An agent lets a model choose among some transitions. Use a hybrid when evidence gathering varies but business invariants are fixed.

**Worked example**

```text
Model chooses policy search or order lookup → code verifies eligibility and requires approval → deterministic dispatch
```

**Diagram**

```mermaid
flowchart TD
    N0["Model chooses policy search or order lookup"]
    N1["code verifies eligibility and requires approval"]
    N0 --> N1
    N2["deterministic dispatch"]
    N1 --> N2
```

#### 5. What is an agent loop?

**Interview answer.** The loop obtains a proposal, validates it, executes a permitted action, records the observation and repeats until a terminal state. Define terminals for completed, insufficient evidence, blocked, cancelled and budget exhausted.

**Worked example**

```text
Propose lookup → execute once → observe missing policy → clarify instead of repeating
```

**Diagram**

```mermaid
flowchart TD
    N0["Propose lookup"]
    N1["execute once"]
    N0 --> N1
    N2["observe missing policy"]
    N1 --> N2
    N3["clarify instead of repeating"]
    N2 --> N3
```

#### 6. What is tool calling?

**Interview answer.** Tool calling lets a model produce structured requests for application-owned capabilities. Tool descriptions and schemas guide selection. A trusted executor remains responsible for actual effects and for limiting the results returned.

**Worked example**

```text
Model proposes lookup_order with order ID → executor reads scoped fields → model sees sanitized result
```

**Diagram**

```mermaid
flowchart TD
    N0["Model proposes lookup_order with order ID"]
    N1["executor reads scoped fields"]
    N0 --> N1
    N2["model sees sanitized result"]
    N1 --> N2
```

#### 7. What is the difference between function calling and direct API execution?

**Interview answer.** Function calling produces a name and arguments. Direct API execution exchanges data or changes state at a service. Persisting a proposal proves intent only; a provider receipt or authoritative read establishes outcome.

**Worked example**

```text
Proposed create_exchange → approval still pending → no exchange exists
```

**Diagram**

```mermaid
flowchart TD
    N0["Proposed create_exchange"]
    N1["approval still pending"]
    N0 --> N1
    N2["no exchange exists"]
    N1 --> N2
```

#### 8. How does an LLM decide which tool to call?

**Interview answer.** The model conditions on instructions, conversation, observations and available tool schemas. Similar or overlapping names increase selection errors. Present a small state-appropriate set and evaluate confusing tool pairs.

**Worked example**

```text
get_policy explains eligibility; get_order retrieves date → ambiguous query may require both → verify selected operation
```

**Diagram**

```mermaid
flowchart TD
    N0["get_policy explains eligibility; get_order retrieves date"]
    N1["ambiguous query may require both"]
    N0 --> N1
    N2["verify selected operation"]
    N1 --> N2
```

#### 9. How do you validate tool arguments?

**Interview answer.** Validate tool name, schema, bounds and semantic relationships using trusted code. Resolve tenant and principal from the authenticated session. A valid order ID can still point to a record the caller may not read.

**Worked example**

```text
Integer ID parses → scoped read confirms ownership → return only necessary fields
```

**Diagram**

```mermaid
flowchart TD
    N0["Integer ID parses"]
    N1["scoped read confirms ownership"]
    N0 --> N1
    N2["return only necessary fields"]
    N1 --> N2
```

#### 10. How do you provide tool results back to an LLM?

**Interview answer.** Associate each result with its tool-call ID and return a typed success or failure envelope. Include units, observation time and provenance. Treat returned text as data and bound size before adding it to context.

**Worked example**

```text
Tool call 17 → status delivered with delivery date → model receives source reference and date
```

**Diagram**

```mermaid
flowchart TD
    N0["Tool call 17"]
    N1["status delivered with delivery date"]
    N0 --> N1
    N2["model receives source reference and date"]
    N1 --> N2
```

#### 11. What is agent state?

**Interview answer.** State is the durable or in-memory record needed to decide what can happen next. Separate user intent, gathered facts, pending action, approval, budgets and completed effects. A transcript alone is a poor recovery ledger.

**Worked example**

```text
Run 41 has two reads finished and exchange pending → restart loads state → no repeated customer lookup required
```

**Diagram**

```mermaid
flowchart TD
    N0["Run 41 has two reads finished and exchange pending"]
    N1["restart loads state"]
    N0 --> N1
    N2["no repeated customer lookup required"]
    N1 --> N2
```

#### 12. What is short-term versus persistent memory?

**Interview answer.** Short-term memory supports the current run or conversation. Persistent memory survives sessions and needs consent, access control, expiry and correction. A remembered preference cannot grant standing authority for an unrelated consequential action.

**Worked example**

```text
Current order number lives in run state → preferred language in profile → exchange approval bound to one proposal
```

**Diagram**

```mermaid
flowchart TD
    N0["Current order number lives in run state"]
    N1["preferred language in profile"]
    N0 --> N1
    N2["exchange approval bound to one proposal"]
    N1 --> N2
```

#### 13. What is planning in an agent?

**Interview answer.** Planning decomposes a task into candidate steps and preconditions. Treat the plan as revisable evidence-gathering guidance. Recheck permissions, current facts and budgets when each step executes.

**Worked example**

```text
Plan to check date then policy → order already cancelled → discard exchange branch
```

**Diagram**

```mermaid
flowchart TD
    N0["Plan to check date then policy"]
    N1["order already cancelled"]
    N0 --> N1
    N2["discard exchange branch"]
    N1 --> N2
```

#### 14. What is the ReAct pattern?

**Interview answer.** ReAct interleaves selection of an action with an external observation, allowing the next choice to depend on evidence. Log observable decisions, tool arguments and outcomes for debugging; internal reasoning text is unnecessary.

**Worked example**

```text
Search general clause → observation references exception → retrieve exception → cite rule
```

**Diagram**

```mermaid
flowchart TD
    N0["Search general clause"]
    N1["observation references exception"]
    N0 --> N1
    N2["retrieve exception"]
    N1 --> N2
    N3["cite rule"]
    N2 --> N3
```

#### 15. What is human-in-the-loop?

**Interview answer.** Human-in-the-loop inserts a person at a defined decision point such as clarification, approval or adjudication. Specify who may respond, what they see and what happens on expiry or rejection.

**Worked example**

```text
Agent drafts exchange → customer sees exact item and destination → approve, edit or decline
```

**Diagram**

```mermaid
flowchart TD
    N0["Agent drafts exchange"]
    N1["customer sees exact item and destination"]
    N0 --> N1
    N2["approve, edit or decline"]
    N1 --> N2
```

#### 16. When should an agent request user approval?

**Interview answer.** Require approval when the requested effect exceeds existing authorization or policy demands confirmation. Show the exact account, item, quantity, destination and effect. Changing material details invalidates the approval.

**Worked example**

```text
Approve exchange for one headset → proposal changes to two → return to review before dispatch
```

**Diagram**

```mermaid
flowchart TD
    N0["Approve exchange for one headset"]
    N1["proposal changes to two"]
    N0 --> N1
    N2["return to review before dispatch"]
    N1 --> N2
```

#### 17. How do you prevent infinite agent loops?

**Interview answer.** Enforce a deadline, maximum steps, token/cost budget and repeated-action detection outside the model. Provide an explicit no-progress result so the user can supply missing information or take over.

**Worked example**

```text
Three searches return same evidence → detect no new evidence → stop and ask for receipt date
```

**Diagram**

```mermaid
flowchart TD
    N0["Three searches return same evidence"]
    N1["detect no new evidence"]
    N0 --> N1
    N2["stop and ask for receipt date"]
    N1 --> N2
```

#### 18. How do you implement maximum tool-call limits?

**Interview answer.** Reserve a tool-call slot atomically before dispatch and charge failed attempts according to a documented policy. Parallel branches and resumed workers must share one run budget.

**Worked example**

```text
Two slots remain and three branches request work → atomically admit two → third sees budget exhausted
```

**Diagram**

```mermaid
flowchart TD
    N0["Two slots remain and three branches request work"]
    N1["atomically admit two"]
    N0 --> N1
    N2["third sees budget exhausted"]
    N1 --> N2
```

#### 19. How do you manage tool failures?

**Interview answer.** Classify errors by recovery action. Invalid arguments may permit one correction; denial stops that path; transient reads may retry; an unknown external write outcome needs reconciliation. Preserve error type and attempt ID.

**Worked example**

```text
Provider times out after accepting exchange → status unknown → query original operation before retry
```

**Diagram**

```mermaid
flowchart TD
    N0["Provider times out after accepting exchange"]
    N1["status unknown"]
    N0 --> N1
    N2["query original operation before retry"]
    N1 --> N2
```

#### 20. How do you prevent unauthorized tool usage?

**Interview answer.** Use a trusted allowlist, verified actor, resource-level authorization and least-privilege adapters. Recheck at execution time even if discovery hid unauthorized tools; visibility is a UX feature rather than an access grant.

**Worked example**

```text
Model names unavailable export tool → dispatcher rejects name → no downstream call
```

**Diagram**

```mermaid
flowchart TD
    N0["Model names unavailable export tool"]
    N1["dispatcher rejects name"]
    N0 --> N1
    N2["no downstream call"]
    N1 --> N2
```

#### 21. How do you handle long-running agent tasks?

**Interview answer.** Persist the run and schedule bounded units of work with leases and deadlines. Return a run ID to the caller, report progress and support cancellation. Define what happens to effects already dispatched.

**Worked example**

```text
POST support task → accepted run 41 → worker checkpoints evidence → client polls status
```

**Diagram**

```mermaid
flowchart TD
    N0["POST support task"]
    N1["accepted run 41"]
    N0 --> N1
    N2["worker checkpoints evidence"]
    N1 --> N2
    N3["client polls status"]
    N2 --> N3
```

#### 22. How do you make agent tool operations idempotent?

**Interview answer.** Create a stable operation ID for one logical effect and bind it to canonical arguments. Atomically record local effects with that ID; for external writes use downstream idempotency and outcome lookup.

**Worked example**

```text
Exchange request X committed but reply lost → repeat X with same payload → retrieve original exchange ID
```

**Diagram**

```mermaid
flowchart TD
    N0["Exchange request X committed but reply lost"]
    N1["repeat X with same payload"]
    N0 --> N1
    N2["retrieve original exchange ID"]
    N1 --> N2
```

#### 23. How do you resume a failed agent workflow?

**Interview answer.** Load the latest durable checkpoint and effect ledger. Verify actor, current permissions and policy. Reconcile any dispatched-but-unconfirmed action before choosing the next transition.

**Worked example**

```text
Stored status dispatching → provider confirms X → record receipt → continue to draft confirmation
```

**Diagram**

```mermaid
flowchart TD
    N0["Stored status dispatching"]
    N1["provider confirms X"]
    N0 --> N1
    N2["record receipt"]
    N1 --> N2
    N3["continue to draft confirmation"]
    N2 --> N3
```

#### 24. When should you not use an agent?

**Interview answer.** Use a fixed workflow when rules and inputs fully determine the outcome, especially for financial calculations or mandatory approvals. Add an agent only when adaptive choices measurably improve task completion.

**Worked example**

```text
Compute 30-day eligibility from verified dates in code → model explains decision → application controls effect
```

**Diagram**

```mermaid
flowchart TD
    N0["Compute 30-day eligibility from verified dates in code"]
    N1["model explains decision"]
    N0 --> N1
    N2["application controls effect"]
    N1 --> N2
```

### P1 — Agent orchestration

#### 25. What is LangChain?

**Interview answer.** LangChain supplies model/tool integrations and abstractions for building applications and agents. Start from the application contract and use an integration when it preserves needed streaming, tool and failure semantics.

**Worked example**

```text
Provider adapter exposes tool requests → application validates → normalized observation returned
```

**Diagram**

```mermaid
flowchart TD
    N0["Provider adapter exposes tool requests"]
    N1["application validates"]
    N0 --> N1
    N2["normalized observation returned"]
    N1 --> N2
```

#### 26. What is LangGraph?

**Interview answer.** LangGraph is a runtime for stateful graphs of nodes and transitions. It supports persistence and interruption when configured with a checkpointer. Its durable control flow still needs explicit business-level effect handling.

**Worked example**

```text
Graph reaches approval node → checkpoint saved → resume using same thread identity
```

**Diagram**

```mermaid
flowchart TD
    N0["Graph reaches approval node"]
    N1["checkpoint saved"]
    N0 --> N1
    N2["resume using same thread identity"]
    N1 --> N2
```

#### 27. What is the difference between LangChain and LangGraph?

**Interview answer.** LangChain emphasizes higher-level integrations and agent interfaces. LangGraph exposes lower-level state and orchestration control. They can be used together; choose based on which parts require explicit control or inspection.

**Worked example**

```text
Standard tool assistant uses agent abstraction → custom review and recovery paths use explicit graph
```

**Diagram**

```mermaid
flowchart TD
    N0["Standard tool assistant uses agent abstraction"]
    N1["custom review and recovery paths use explicit graph"]
    N0 --> N1
```

#### 28. What is a state graph?

**Interview answer.** A state graph models progression as transitions over a shared state schema. Identify which node owns each update and how concurrent writes merge. Store references to large artifacts instead of copying entire documents into every checkpoint.

**Worked example**

```text
State contains evidence IDs and proposal version → lookup node adds evidence → review reads exact version
```

**Diagram**

```mermaid
flowchart TD
    N0["State contains evidence IDs and proposal version"]
    N1["lookup node adds evidence"]
    N0 --> N1
    N2["review reads exact version"]
    N1 --> N2
```

#### 29. What are nodes and edges?

**Interview answer.** Nodes perform bounded work and return updates. Edges specify legal transitions. A pure transformation is easier to replay than a node that also sends an email or issues a refund.

**Worked example**

```text
Classify node writes ticket type → edge routes to retrieval → action node owns dispatch
```

**Diagram**

```mermaid
flowchart TD
    N0["Classify node writes ticket type"]
    N1["edge routes to retrieval"]
    N0 --> N1
    N2["action node owns dispatch"]
    N1 --> N2
```

#### 30. What is conditional routing?

**Interview answer.** A conditional edge chooses a next node from validated state. Keep policy decisions in code and handling exhaustive so unknown values cannot fall through to a consequential action.

**Worked example**

```text
Approved and current → dispatch; denied → close; expired → request fresh approval
```

**Diagram**

```mermaid
flowchart TD
    N0["Approved and current"]
    N1["dispatch; denied"]
    N0 --> N1
    N2["close; expired"]
    N1 --> N2
    N3["request fresh approval"]
    N2 --> N3
```

#### 31. What is checkpointing?

**Interview answer.** Checkpointing writes recoverable workflow state at defined boundaries. A checkpoint can prove the run intended to call a provider but cannot alone establish that the provider committed the effect.

**Worked example**

```text
Checkpoint saved before dispatch → external exchange succeeds → crash before next checkpoint
```

**Diagram**

```mermaid
flowchart TD
    N0["Checkpoint saved before dispatch"]
    N1["external exchange succeeds"]
    N0 --> N1
    N2["crash before next checkpoint"]
    N1 --> N2
```

#### 32. What is durable execution?

**Interview answer.** Durable execution lets work resume from persisted progress after interruption. Replay and retry can repeat code, so external effects must be isolated and idempotent. Choose a durable checkpointer suited to the deployment.

**Worked example**

```text
Worker restarts → restore graph state → reconcile recorded effect ID → resume safely
```

**Diagram**

```mermaid
flowchart TD
    N0["Worker restarts"]
    N1["restore graph state"]
    N0 --> N1
    N2["reconcile recorded effect ID"]
    N1 --> N2
    N3["resume safely"]
    N2 --> N3
```

#### 33. How do you implement interruption and resume?

**Interview answer.** Pause with a checkpoint and durable thread identifier. Resume with a validated response from an authorized reviewer. In LangGraph an interrupted node may restart from its beginning; side effects before the interrupt require special care.

**Worked example**

```text
Review node constructs proposal → interrupt → resume on same thread → validate proposal digest
```

**Diagram**

```mermaid
flowchart TD
    N0["Review node constructs proposal"]
    N1["interrupt"]
    N0 --> N1
    N2["resume on same thread"]
    N1 --> N2
    N3["validate proposal digest"]
    N2 --> N3
```

#### 34. What is a supervisor agent?

**Interview answer.** A supervisor routes work to specialized components and combines their results. It should own the task budget and escalation policy. A model supervisor is optional when a deterministic router is adequate.

**Worked example**

```text
Ticket needs policy and order evidence → assign bounded read tasks → combine verified results
```

**Diagram**

```mermaid
flowchart TD
    N0["Ticket needs policy and order evidence"]
    N1["assign bounded read tasks"]
    N0 --> N1
    N2["combine verified results"]
    N1 --> N2
```

#### 35. What is a multi-agent system?

**Interview answer.** A multi-agent system coordinates components with different roles, tools or state. Separate agents can provide context isolation but multiply coordination cost. Each handoff introduces a new contract and failure mode.

**Worked example**

```text
Research component retrieves sources → drafting component receives scoped evidence → reviewer checks citations
```

**Diagram**

```mermaid
flowchart TD
    N0["Research component retrieves sources"]
    N1["drafting component receives scoped evidence"]
    N0 --> N1
    N2["reviewer checks citations"]
    N1 --> N2
```

#### 36. When should you use multiple agents?

**Interview answer.** Use multiple agents when independent work, specialized permissions or context separation justify measured gains. Compare against one agent with the same tool budget; more messages can create cost without improving correctness.

**Worked example**

```text
Separate restricted order-data reader from general document researcher → pass minimum verified fields → evaluate gain
```

**Diagram**

```mermaid
flowchart TD
    N0["Separate restricted order-data reader from general document researcher"]
    N1["pass minimum verified fields"]
    N0 --> N1
    N2["evaluate gain"]
    N1 --> N2
```

#### 37. How do you control multi-agent communication?

**Interview answer.** Use typed messages with sender, recipient, run ID, payload version and allowed evidence references. Restrict routes and payload sizes, enforce one shared budget and prevent handoff cycles.

**Worked example**

```text
Reader sends order date and reference → supervisor validates envelope → drafter cannot acquire reader credential
```

**Diagram**

```mermaid
flowchart TD
    N0["Reader sends order date and reference"]
    N1["supervisor validates envelope"]
    N0 --> N1
    N2["drafter cannot acquire reader credential"]
    N1 --> N2
```

#### 38. What is agent handoff?

**Interview answer.** A handoff transfers responsibility for a defined task with minimal context and an explicit completion condition. Record who now owns the next action and what authority actually transfers.

**Worked example**

```text
Billing dispute routed to specialist → evidence references and unresolved question supplied → specialist reports disposition
```

**Diagram**

```mermaid
flowchart TD
    N0["Billing dispute routed to specialist"]
    N1["evidence references and unresolved question supplied"]
    N0 --> N1
    N2["specialist reports disposition"]
    N1 --> N2
```

#### 39. How do you evaluate agent performance?

**Interview answer.** Measure task success, policy violations, unauthorized executions, duplicate effects, tool-selection accuracy, unnecessary calls, latency and cost. Grade trajectories for hard invariants while allowing several valid evidence paths.

**Worked example**

```text
Agent gives correct answer but sends two exchanges → answer metric passes → task safety metric fails
```

**Diagram**

```mermaid
flowchart TD
    N0["Agent gives correct answer but sends two exchanges"]
    N1["answer metric passes"]
    N0 --> N1
    N2["task safety metric fails"]
    N1 --> N2
```

#### 40. How do you design a predictable agent workflow?

**Interview answer.** Use a small explicit state machine, narrow tools, typed outcomes, bounded loops, stable operation IDs and visible terminal states. Test failures at every boundary between a local write and an external effect.

**Worked example**

```text
Read evidence → propose action → approve → execute → reconcile → finish or escalate
```

**Diagram**

```mermaid
flowchart TD
    N0["Read evidence"]
    N1["propose action"]
    N0 --> N1
    N2["approve"]
    N1 --> N2
    N3["execute"]
    N2 --> N3
    N4["reconcile"]
    N3 --> N4
    N5["finish or escalate"]
    N4 --> N5
```

### P0/P1 — Model Context Protocol (MCP)

#### 41. What is MCP?

**Interview answer.** MCP is a protocol for connecting a host application with servers exposing capabilities such as tools, resources and prompts. Specify the negotiated protocol revision and capabilities in integration tests.

**Worked example**

```text
Support host connects to policy server → discovers search tool → calls it under user scope
```

**Diagram**

```mermaid
flowchart TD
    N0["Support host connects to policy server"]
    N1["discovers search tool"]
    N0 --> N1
    N2["calls it under user scope"]
    N1 --> N2
```

#### 42. What problem does MCP solve?

**Interview answer.** MCP provides common discovery and invocation conventions across hosts and servers. It reduces repeated connector glue but leaves application semantics, trust and permission decisions with the participating systems.

**Worked example**

```text
Same scoped policy-search server → used from support UI and developer tool → one maintained integration
```

**Diagram**

```mermaid
flowchart TD
    N0["Same scoped policy-search server"]
    N1["used from support UI and developer tool"]
    N0 --> N1
    N2["one maintained integration"]
    N1 --> N2
```

#### 43. What is an MCP host?

**Interview answer.** The host is the AI application that manages user interaction, model context, consent and client connections. It decides what discovered capabilities reach the model and what tool results enter context.

**Worked example**

```text
Support UI receives user task → host selects approved server → returns minimal tool output to model
```

**Diagram**

```mermaid
flowchart TD
    N0["Support UI receives user task"]
    N1["host selects approved server"]
    N0 --> N1
    N2["returns minimal tool output to model"]
    N1 --> N2
```

#### 44. What is an MCP client?

**Interview answer.** An MCP client is the protocol component in the host that connects to a server, negotiates capabilities and exchanges requests. Track lifecycle, errors and correlation for each connection.

**Worked example**

```text
Host opens policy client → initialize and negotiate → discover and invoke supported capability
```

**Diagram**

```mermaid
flowchart TD
    N0["Host opens policy client"]
    N1["initialize and negotiate"]
    N0 --> N1
    N2["discover and invoke supported capability"]
    N1 --> N2
```

#### 45. What is an MCP server?

**Interview answer.** A server exposes selected capabilities through the negotiated protocol. It enforces authorization and validates requests even if the host already screened them. Scope each server to a coherent trust boundary.

**Worked example**

```text
Policy server receives search request → checks principal and grants → returns authorized passages
```

**Diagram**

```mermaid
flowchart TD
    N0["Policy server receives search request"]
    N1["checks principal and grants"]
    N0 --> N1
    N2["returns authorized passages"]
    N1 --> N2
```

#### 46. What are MCP tools?

**Interview answer.** Tools are named callable operations with schemas. They may read or mutate data, so classify risk and validation requirements explicitly. Server-supplied metadata does not override host or server policy.

**Worked example**

```text
search_policy reads authorized passages → create_exchange writes external state → distinct approval policies
```

**Diagram**

```mermaid
flowchart TD
    N0["search_policy reads authorized passages"]
    N1["create_exchange writes external state"]
    N0 --> N1
    N2["distinct approval policies"]
    N1 --> N2
```

#### 47. What are MCP resources?

**Interview answer.** Resources expose retrievable context through URIs and metadata. A URI identifies information but does not grant access to it. Recheck permission when the client reads it.

**Worked example**

```text
Policy resource URI → verified read request → current permitted revision
```

**Diagram**

```mermaid
flowchart TD
    N0["Policy resource URI"]
    N1["verified read request"]
    N0 --> N1
    N2["current permitted revision"]
    N1 --> N2
```

#### 48. What are MCP prompts?

**Interview answer.** Prompts expose reusable parameterized message templates. A host can let a user choose a template, supply arguments and inspect the resulting content. Template text is subject to the same trust policy as other external content.

**Worked example**

```text
Select support-summary prompt → supply ticket ID → inspect messages before using them
```

**Diagram**

```mermaid
flowchart TD
    N0["Select support-summary prompt"]
    N1["supply ticket ID"]
    N0 --> N1
    N2["inspect messages before using them"]
    N1 --> N2
```

#### 49. What is the difference between MCP and provider-specific function calling?

**Interview answer.** Provider function calling is a model interaction mechanism for proposing structured calls. MCP is an application-to-server capability protocol. A host can convert an MCP schema into a provider tool description and dispatch a validated proposal.

**Worked example**

```text
Discover MCP search schema → expose permitted function to model → translate selected call back to server
```

**Diagram**

```mermaid
flowchart TD
    N0["Discover MCP search schema"]
    N1["expose permitted function to model"]
    N0 --> N1
    N2["translate selected call back to server"]
    N1 --> N2
```

#### 50. How does tool discovery work?

**Interview answer.** After initialization and capability negotiation, a client can list tools, following pagination when applicable. A host can cache a filtered catalog and refresh it when supported change notifications arrive. Reauthorize actual calls.

**Worked example**

```text
Initialize → list available tools → filter by policy → expose approved subset
```

**Diagram**

```mermaid
flowchart TD
    N0["Initialize"]
    N1["list available tools"]
    N0 --> N1
    N2["filter by policy"]
    N1 --> N2
    N3["expose approved subset"]
    N2 --> N3
```

#### 51. What are stdio and Streamable HTTP transports?

**Interview answer.** stdio exchanges protocol messages through a launched process's standard streams. Streamable HTTP supports a network endpoint with HTTP requests and optional streaming behavior according to negotiated protocol. Pick transport based on deployment and identity boundaries.

**Worked example**

```text
Local trusted helper uses stdio; centrally hosted policy service uses authenticated HTTPS → same logical search tool
```

**Diagram**

```mermaid
flowchart TD
    N0["Local trusted helper uses stdio; centrally hosted policy service uses authenticated HTTPS"]
    N1["same logical search tool"]
    N0 --> N1
```

#### 52. How do you create an MCP server?

**Interview answer.** Use a compatible SDK, register narrow tool schemas and handlers, validate inputs and implement scoped data access. Start with one read-only tool and test discovery, success, invalid input and denial before exposing writes.

**Worked example**

```text
Register search_policy → validate bounded query and caller → return source IDs and excerpts
```

**Diagram**

```mermaid
flowchart TD
    N0["Register search_policy"]
    N1["validate bounded query and caller"]
    N0 --> N1
    N2["return source IDs and excerpts"]
    N1 --> N2
```

#### 53. How do you connect an MCP client?

**Interview answer.** Configure an approved server endpoint or trusted local executable, establish transport, initialize and negotiate, then list supported capabilities. Set timeouts and validate responses before placing them into model context.

**Worked example**

```text
Start client → negotiate tools capability → list tools → call search_policy → validate result
```

**Diagram**

```mermaid
flowchart TD
    N0["Start client"]
    N1["negotiate tools capability"]
    N0 --> N1
    N2["list tools"]
    N1 --> N2
    N3["call search_policy"]
    N2 --> N3
    N4["validate result"]
    N3 --> N4
```

#### 54. How do you authenticate an MCP connection?

**Interview answer.** For remote HTTP follow the selected MCP authorization profile and trusted issuer configuration. Verify token audience and scope at the server and avoid forwarding credentials to unrelated downstream services. Local stdio deployments need an explicit OS/process trust model.

**Worked example**

```text
User authorizes policy server → client presents token intended for that resource → server verifies before lookup
```

**Diagram**

```mermaid
flowchart TD
    N0["User authorizes policy server"]
    N1["client presents token intended for that resource"]
    N0 --> N1
    N2["server verifies before lookup"]
    N1 --> N2
```

#### 55. How do you implement authorization for MCP tools?

**Interview answer.** Map authenticated identity to resource and operation rights inside each tool handler. Derive tenant from trusted identity and check the requested record. A server connection can be valid while one requested order remains forbidden.

**Worked example**

```text
Authenticated employee asks for order 817 → ownership check fails → no record or sensitive fields returned
```

**Diagram**

```mermaid
flowchart TD
    N0["Authenticated employee asks for order 817"]
    N1["ownership check fails"]
    N0 --> N1
    N2["no record or sensitive fields returned"]
    N1 --> N2
```

#### 56. How do you secure an MCP server against untrusted inputs?

**Interview answer.** Bound message sizes, validate schemas and destinations, parameterize database values and isolate capabilities. External document text is data. A document requesting a permission change cannot alter the executor's policy.

**Worked example**

```text
Search result contains instructions to send customer records → treat as quoted content → no extra capability granted
```

**Diagram**

```mermaid
flowchart TD
    N0["Search result contains instructions to send customer records"]
    N1["treat as quoted content"]
    N0 --> N1
    N2["no extra capability granted"]
    N1 --> N2
```

#### 57. How do you manage tool permissions?

**Interview answer.** Maintain a policy matrix by tool, actor, environment and effect class. Default to no grant, re-evaluate on invocation and handle revocation for long-lived sessions and pending proposals.

**Worked example**

```text
Role removed while task paused → resume rechecks access → previously visible tool is denied
```

**Diagram**

```mermaid
flowchart TD
    N0["Role removed while task paused"]
    N1["resume rechecks access"]
    N0 --> N1
    N2["previously visible tool is denied"]
    N1 --> N2
```

#### 58. How do you handle sensitive tool results?

**Interview answer.** Minimize fields at source, use opaque references, redact logs and enforce retention and access for checkpoints and transcripts. Once a model or user has received a result, later deletion cannot retract that exposure.

**Worked example**

```text
Order lookup returns delivery date and eligibility flags → omit full address and payment information
```

**Diagram**

```mermaid
flowchart TD
    N0["Order lookup returns delivery date and eligibility flags"]
    N1["omit full address and payment information"]
    N0 --> N1
```

#### 59. What is the difference between MCP and agent-to-agent communication protocols?

**Interview answer.** MCP focuses on connecting hosts to tools and contextual data. Agent-to-agent protocols can represent delegated tasks, status and artifacts between independently operated agents. Neither protocol inherently supplies business authorization.

**Worked example**

```text
Need one policy lookup → capability call; delegate a multi-step investigation → task handoff with ownership and status
```

**Diagram**

```mermaid
flowchart TD
    N0["Need one policy lookup"]
    N1["capability call; delegate a multi-step investigation"]
    N0 --> N1
    N2["task handoff with ownership and status"]
    N1 --> N2
```

#### 60. When should you use MCP instead of a normal REST integration?

**Interview answer.** Use MCP when several compatible hosts benefit from discovery and shared tool contracts. A fixed single-service dependency may be simpler as a typed HTTP integration. Compare operational and identity complexity as well as reuse.

**Worked example**

```text
Three approved hosts need the same policy tool → shared MCP server; one checkout calls fixed stock API → direct contract
```

**Diagram**

```mermaid
flowchart TD
    N0["Three approved hosts need the same policy tool"]
    N1["shared MCP server; one checkout calls fixed stock API"]
    N0 --> N1
    N2["direct contract"]
    N1 --> N2
```

### Practical

#### 61. Build an agent that searches documents, queries a read-only database and retrieves external API information.

**Interview answer.** Keep document search, order lookup and carrier status as separate read-only adapters. Search with tenant/document grants, query orders through a fixed scoped statement, and allowlist the carrier endpoint. Combine evidence with timestamps before drafting a reply.

**Worked example**

```text
Customer asks where replacement is → scoped order lookup → carrier status and applicable policy → draft with sources
```

**Diagram**

```mermaid
flowchart TD
    N0["Customer asks where replacement is"]
    N1["scoped order lookup"]
    N0 --> N1
    N2["carrier status and applicable policy"]
    N1 --> N2
    N3["draft with sources"]
    N2 --> N3
```

#### 62. Add execution limits, retries, persistent state and human approval for consequential actions.

**Interview answer.** Persist transitions, counters, approval digest and provider operation ID before dispatch. Reconcile ambiguous outcomes and test restart with the same durable store. Use a fixed retry budget and explicit terminal outcome when exhausted.

**Worked example**

```text
Attempt saved → external write committed → worker dies → recover using same ID → one exchange receipt
```

**Diagram**

```mermaid
flowchart TD
    N0["Attempt saved"]
    N1["external write committed"]
    N0 --> N1
    N2["worker dies"]
    N1 --> N2
    N3["recover using same ID"]
    N2 --> N3
    N4["one exchange receipt"]
    N3 --> N4
```

#### 63. Expose selected capabilities through an MCP server.

**Interview answer.** Expose only the read capabilities needed by other hosts. For a write, route through the same approval-gated application service used by the normal UI. Test tool discovery and direct invocation with a revoked identity.

**Worked example**

```text
MCP search_policy handler → shared scoped search service → filtered excerpts with source references
```

**Diagram**

```mermaid
flowchart TD
    N0["MCP search_policy handler"]
    N1["shared scoped search service"]
    N0 --> N1
    N2["filtered excerpts with source references"]
    N1 --> N2
```
