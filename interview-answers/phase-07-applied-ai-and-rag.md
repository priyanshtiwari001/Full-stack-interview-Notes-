# Phase 7 — Applied AI and retrieval-augmented generation

## Start with one customer promise

An enterprise assistant must answer from the **current policy this employee may read**, cite the exact passage, and admit when the policy is silent. A fluent answer drawn from another tenant is a confidentiality failure. A citation to a real but obsolete page is a correctness failure. Both can pass a superficial demo.

Begin with the live cases below. Try each interviewer prompt before reading the reveal. The scenarios and measurements are fictional interview exercises. Then use the numbered source questions to revisit the precise concept that caused trouble.

## Live case 1 — Design the enterprise knowledge assistant (25 minutes)

**Interviewer.** “We have 100,000 policy documents. Build a chatbot for employees.” Before drawing anything, ask who may read which documents, how quickly updates and revocations must apply, which questions need multiple sources, whether answers may abstain, and what success looks like to an employee.

**Interviewer reveal.** Each document belongs to a tenant; some also require a group grant. An answer must open the exact revision and page it cites. Newly published policies must become searchable within ten minutes. Revocation must take effect for subsequent reads immediately. Some documents are scanned bilingual PDFs. The product needs streaming and conversation history.

**Walk through one write.** Authenticate the uploader and persist the source file privately. Commit a document revision and ingestion job together. Return a job ID. A worker parses or OCRs pages, keeps headings, tables and page locations, chunks the result, embeds batches, then verifies expected chunk counts and valid vectors. Switch the tenant's active revision only when the full revision is ready. A duplicate delivery resumes or reuses the same revision. Keep version history for authorized historical questions.

**Walk through one read.** Resolve the current principal, tenant and entitlements. For a follow-up, resolve references against conversation history that belongs to that principal. Search active, authorized passages through lexical and vector paths. Fuse candidates, rerank a bounded subset and assemble a prompt with source IDs and a token budget. Generate a response, verify citations, persist outcome and usage. Serve links through an authorization-aware resolver. If a user loses group access, check old conversations and cached answers too; those can contain copies of now-restricted text.

```mermaid
flowchart TD
    U["Upload and verified permissions"] --> J["Private original and durable job"]
    J --> P["Parse or OCR with page and section coordinates"]
    P --> V["Versioned text, lexical index and vectors"]
    V --> M["Publish complete revision"]
    Q["Question and verified principal"] --> A["Resolve allowed documents and active revisions"]
    M --> A
    A --> L["Lexical candidates"]
    A --> D["Dense candidates"]
    L --> F["Fuse, rerank and pack evidence"]
    D --> F
    F --> G["Generate, check claims and resolve citations"]
    G --> H["Access-checked answer, history and usage record"]
```

**Size it aloud.** Assume 12 chunks per document and 768 float32 coordinates. That gives 1.2 million vectors × 768 × 4 bytes = 3.6864 GB of raw vector values (decimal). This excludes source files, chunk text, indexes, metadata, replicas, backups and temporary capacity during a rebuild. If there are 20 questions/s and each sends 2,500 input tokens, the provider must accommodate roughly 50,000 input tokens/s at that representative load. Characterize peak demand and output tokens separately. These estimates identify which unknowns deserve a benchmark; they cannot choose an index for you.

**Follow-up.** “Can we display text as soon as it arrives and also guarantee every displayed claim has been verified?” Raw token streaming exposes text before a whole claim and citation exist. For a strict guarantee, buffer and verify a claim or complete answer before releasing it. You can still stream progress or verified sentences. Measure time to *first verified claim* separately from provider time to first token.

**What earns credit.** A scoped baseline using PostgreSQL, an explicit activation boundary, durable job recovery, separate freshness and revocation guarantees, a justified streaming contract, and an evaluation plan. Adding a graph database or an agent without addressing these issues does not solve this case.

## Live case 2 — A perfect-looking citation gives the wrong refund (12 minutes)

**Interviewer.** “The answer says opened headphones get a 30-day cash refund. It cites the handbook. Where do you investigate first?” Ask for the exact question, user scope, active revision, gold evidence, candidate ranks, final prompt evidence IDs and answer. Reproduce with the same version tuple and redact customer data in traces.

```text
P1, v3 p4: Unopened goods may be returned within 30 days.
P2, v3 p9: Opened headphones qualify only for a defect exchange.
P3, v2 p4: Audio goods may be returned within 30 days. [superseded]
Question: I opened my headphones. Can I get my money back?
Gold: apply P2; avoid promising cash; ask about a defect if relevant.
```

| Interviewer reveals | Diagnosis | Smallest informative experiment |
|---|---|---|
| The extracted p9 is empty. | Parsing/OCR lost the exception before indexing. | Inspect the rendered page and extraction; repair parsing and check whether P2 enters the corpus. |
| P2 exists but is missing from the first 30 candidates. | Candidate retrieval or filtering failed. | Check P2's ACL, revision and chunk; run scoped exact vector and lexical baselines before tuning ANN. |
| P2 ranks 8th, but only the top four reach the prompt. | Ranking, diversity or packing discarded evidence. | Force P2 into the identical prompt; compare the result, then test reranking under the same token budget. |
| P2 is supplied and the model still promises cash. | Evidence use or policy reasoning failed. | Ask for remedy and eligibility condition as separate fields and score against P2. |
| The answer cites P2 but the link opens v2. | Citation resolution uses a mutable document URL. | Store immutable revision and locator, resolve the displayed citation again under current access. |

**Counterfactual test.** Run once with only P2 and once with P1+P2. If both fail, adding more candidates is unlikely to fix this example. If only the combined prompt fails, investigate precedence, passage ordering and contradictory context. Repeat on held-out exception cases before generalizing the fix.

## Live case 3 — Run a retrieval experiment on a whiteboard or laptop (15 minutes)

**Interviewer.** “Dense search finds the general rule. Does hybrid search actually fix it?” The following standalone Python lab uses invented two-dimensional vectors so every score is inspectable. The lexical scorer uses simple term overlap; it is a teaching baseline rather than an implementation of BM25. No network, model key or third-party package is needed.

```python
import math
import re

# ID, tenant, active revision, passage, illustrative vector
rows = [
    ("P1", "A", True,  "general return policy unopened goods", (1.0, 0.0)),
    ("P2", "A", True,  "EX-17 opened headphones defect exchange", (0.8, 0.6)),
    ("P3", "A", True,  "return policy shipping fees", (0.99, 0.1)),
    ("OLD", "A", False, "EX-17 return opened headphones for cash", (1.0, 0.0)),
    ("SECRET", "B", True, "EX-17 opened headphones VIP refund", (1.0, 0.0)),
]
question = "EX-17 opened headphones"
query_vector = (1.0, 0.0)

def terms(text):
    return set(re.findall(r"[a-z0-9]+(?:-[a-z0-9]+)*", text.lower()))

def cosine(a, b):
    return sum(x*y for x, y in zip(a, b)) / (math.hypot(*a) * math.hypot(*b))

eligible = [r for r in rows if r[1] == "A" and r[2]]
dense = sorted(eligible, key=lambda r: (-cosine(query_vector, r[4]), r[0]))
lexical = sorted(
    (r for r in eligible if terms(question) & terms(r[3])),
    key=lambda r: (-len(terms(question) & terms(r[3])), r[0]),
)
scores = {}
for ranking in (dense, lexical):
    for rank, row in enumerate(ranking, start=1):
        scores[row[0]] = scores.get(row[0], 0) + 1 / (60 + rank)
fused = sorted(scores, key=lambda key: (-scores[key], key))

print("dense:", [r[0] for r in dense])
print("lexical:", [r[0] for r in lexical])
print("fused:", fused)
assert dense[0][0] == "P1" and fused[0] == "P2"
assert set(fused).isdisjoint({"OLD", "SECRET"})
```

**Read the result.** Dense ranks P1, P3, P2. Lexical returns P2. Fused ranks P2, P1, P3 because P2 receives both 1/63 and 1/61. For the single gold clause P2, recall@1 goes from 0 to 1. This single fixture demonstrates the mechanism; it does not establish that hybrid wins across a production corpus.

**Interviewer changes the question.** “What is the general rule *and* the exception?” Gold now contains P1 and P2. Returning only P2 has hit rate 1 and recall 1/2. Returning both gives recall 1. Ask whether the fixed prompt budget actually includes both full clauses. A benchmark labeled with only one document per question would miss the failure.

## Live case 4 — Filtered ANN looks fast but returns one result (12 minutes)

**Interviewer.** “Our pgvector query asks for eight passages. A small tenant receives one. Someone suggests removing the tenant filter and telling the model to ignore other tenants.” Keep authorization in the data-access boundary. A prompt instruction cannot undo disclosure to a reranker, model or logs.

**Evidence to request.** Count eligible active rows using the same grant policy. Run the exact scoped search and record its top eight. Compare with the ANN plan, actual returned count, overlap, latency and index settings. Include small and large tenants. If exact also yields one, inspect permissions and ingestion first. If exact yields eight and ANN yields one, investigate candidate selection under selective filtering, search effort, iterative scans where supported, or a scoped exact path for small sets.

```sql
-- $1 is a server-resolved tenant, $2 the authenticated principal, $3 the query vector.
SELECT c.id, c.document_id, c.revision_id,
       c.embedding <=> $3::vector AS cosine_distance
FROM chunks AS c
JOIN documents AS d
  ON d.tenant_id = c.tenant_id AND d.id = c.document_id
WHERE c.tenant_id = $1
  AND c.revision_id = d.active_revision_id
  AND EXISTS (
    SELECT 1 FROM document_grants AS g
    WHERE g.tenant_id = c.tenant_id AND g.document_id = c.document_id
      AND g.principal_id = $2
  )
ORDER BY c.embedding <=> $3::vector
LIMIT 8;
```

**Prove the fix.** Suppose exact returns eight and ANN returns six, of which five are in the exact eight. ANN recall@8 is 5/8. That is one measurement. Separately ask whether the *human-labeled answer-bearing spans* are present. A geometrically faithful index can still retrieve semantically poor evidence. Test direct citations, cached answers and revoked grants in addition to search results.

## Live case 5 — Choose a release using quality, cost and latency (12 minutes)

**Interviewer.** “The reranker improved quality; should we ship?” Ask for paired results, the definition of quality and the budget. The table below is a hypothetical evaluation on the same 100 answerable questions. Each has one labeled decisive passage.

| Metric | Baseline | Candidate |
|---|---:|---:|
| Decisive passage in top 20 | 90/100 | 90/100 |
| Decisive passage in final 4 | 70/100 | 82/100 |
| Correct, supported final answer | 64/100 | 72/100 |
| p95 time to first verified text | 1.1 s | 1.8 s |
| Total estimated cost for 100 attempts | $0.80 | $1.08 |

**Calculate before deciding.** First-stage recall stays at 90%. Final-passage recall improves by 12 percentage points and supported answers by 8 points. Cost per supported answer rises from $0.80/64 = $0.0125 to $1.08/72 = $0.015. If p95 must stay below 1.5 seconds, the candidate fails the stated latency goal despite a quality gain.

**Follow-up.** Try reranking only an identifiable class of ambiguous questions or reducing candidate depth. Re-run the paired benchmark and inspect per-question transitions; 8 net wins can hide costly regressions. Add a separate set of unanswerable questions to measure inappropriate answers and unnecessary abstentions. A business launch also needs load tests and a canary with rollback criteria.

## Live case 6 — A stream fails halfway through an answer (10 minutes)

**Interviewer.** “Our fallback works in tests. In production a customer sees two incompatible refund decisions in one chat bubble.” Draw the time line before changing the retry count.

```text
t=0 ms     Client starts turn T7 with attempt A1.
t=410 ms   Primary provider returns its first visible sentence.
t=820 ms   Upstream connection drops before the exception and citation.
t=840 ms   Gateway silently retries on another model and appends to T7.
```

**Diagnosis and design.** The retry changed the meaning of an already visible message. Persist the turn ID, attempt ID, event sequence, delivered status and completion reason. Mark A1 interrupted. If the user chooses retry, start a clearly new attempt and replace or separate the partial display. If strict verification is required, release buffered verified claims only. Keep upstream requests cancellable, and record possible billing for both attempts.

**Live test.** Inject disconnects before headers, after a metadata-only event, after first visible text and after the final event but before client acknowledgment. Assert no duplicate committed turn, no silent answer concatenation, correct final status and accurate attempt accounting. Ask whether the UI can resume from a stored event sequence; a new model generation is not a replay of old events.

## Live case 7 — Change a policy while users are asking questions (10 minutes)

**Interviewer.** “New rules take effect at midnight, indexing takes six minutes, and someone deletes a restricted appendix during a chat.” Separate *publication time*, *effective time*, *index readiness* and *permission revocation*. They are different clocks.

**Design.** Stage a complete version before its effective time and activate only after verifying extraction, vectors, metadata and permissions. If mandatory evidence is unavailable at its effective time, explicitly delay or decline affected answers instead of quietly citing the superseded rule. Keep as-of queries distinct from current-policy queries. A revoked appendix must become unreadable independently of the slower embedding-removal job. Scope caches to current grants, invalidate dependent answers and recheck evidence before serving old conversation content.

**Interview checkpoint.** What if the model already sent a sentence before revocation? The service cannot retract bytes the client has seen. Define in-flight policy: cancel affected streams on revocation where feasible, block subsequent reads, audit the exposure window, and control downloads and replay. Explain the remaining guarantee precisely rather than promising retroactive secrecy.


## LLM application development

### P0 — Must prepare

#### 1. How do you integrate an LLM API into an application?

**Interview answer.** Wrap the provider behind a server-side adapter. Authenticate the caller, bound inputs and deadlines, classify provider failures, validate the result and record usage. A successful HTTP response can contain a refusal or truncated output.

**Example**

```text
Browser asks about refunds → server checks access → provider generates → application validates or returns partial status
```

**Diagram**

```mermaid
flowchart TD
    N0["Browser asks about refunds"]
    N1["server checks access"]
    N0 --> N1
    N2["provider generates"]
    N1 --> N2
    N3["application validates or returns partial status"]
    N2 --> N3
```

#### 2. What are system, developer and user instructions?

**Interview answer.** Message roles distinguish application policy from the caller's task. Providers differ in supported roles and precedence. Treat retrieved text and user attachments as data; role labels alone cannot enforce authorization.

**Example**

```text
Application requires citations → user asks for refund rule → retrieved handbook supplies evidence
```

**Diagram**

```mermaid
flowchart TD
    N0["Application requires citations"]
    N1["user asks for refund rule"]
    N0 --> N1
    N2["retrieved handbook supplies evidence"]
    N1 --> N2
```

#### 3. What is prompt engineering?

**Interview answer.** Prompt engineering specifies the task, available evidence, constraints and success format. Improve prompts against a fixed set of cases and track regressions, including unanswerable cases.

**Example**

```text
“Answer from passages; cite each policy claim; ask when purchase date is missing” → evaluate on missing-date tickets
```

**Diagram**

```mermaid
flowchart TD
    N0["“Answer from passages; cite each policy claim; ask when purchase date is missing”"]
    N1["evaluate on missing-date tickets"]
    N0 --> N1
```

#### 4. What is zero-shot prompting?

**Interview answer.** Zero-shot prompting supplies instructions without demonstrations. It gives a low-cost baseline and exposes ambiguous labels before investing in examples.

**Example**

```text
Classify ticket as refund, shipping or other → no sample tickets → inspect class confusion
```

**Diagram**

```mermaid
flowchart TD
    N0["Classify ticket as refund, shipping or other"]
    N1["no sample tickets"]
    N0 --> N1
    N2["inspect class confusion"]
    N1 --> N2
```

#### 5. What is few-shot prompting?

**Interview answer.** Few-shot prompting includes input-output demonstrations. Show difficult boundaries and missing-data behavior; ensure examples do not leak held-out test questions.

**Example**

```text
Show one unopened return and one opened-item exception → classify a new defect query
```

**Diagram**

```mermaid
flowchart TD
    N0["Show one unopened return and one opened-item exception"]
    N1["classify a new defect query"]
    N0 --> N1
```

#### 6. How do you design reliable prompts?

**Interview answer.** Specify the answer contract, source precedence and uncertainty behavior. Version it, test realistic paraphrases and avoid making a required field impossible to fill without fabrication.

**Example**

```text
Policy absent → allowed outcome insufficient_evidence → no invented deadline
```

**Diagram**

```mermaid
flowchart TD
    N0["Policy absent"]
    N1["allowed outcome insufficient_evidence"]
    N0 --> N1
    N2["no invented deadline"]
    N1 --> N2
```

#### 7. How do you provide structured input to an LLM?

**Interview answer.** Serialize named fields and evidence IDs consistently. Separate instructions from quoted evidence, bound sizes and preserve provenance. Delimiters help parsing but confer no trust.

**Example**

```text
Question, locale and passages enter separate fields → references retain document revision and page
```

**Diagram**

```mermaid
flowchart TD
    N0["Question, locale and passages enter separate fields"]
    N1["references retain document revision and page"]
    N0 --> N1
```

#### 8. What are structured outputs?

**Interview answer.** A structured output obeys a machine-readable contract such as a tagged JSON union. Shape checks make downstream code simpler, while truth and permissions still require separate checks.

**Example**

```text
Outcome answered requires claims; outcome insufficient_evidence carries missing facts
```

**Diagram**

```mermaid
flowchart TD
    N0["Outcome answered requires claims; outcome insufficient_evidence carries missing facts"]
```

#### 9. How do you enforce JSON schema responses?

**Interview answer.** Use schema-constrained generation when supported, then validate the full completed output in application code. Handle unsupported schemas, refusals and truncation explicitly.

**Example**

```text
Schema limits status to allowed values → parse completed response → validate evidence IDs
```

**Diagram**

```mermaid
flowchart TD
    N0["Schema limits status to allowed values"]
    N1["parse completed response"]
    N0 --> N1
    N2["validate evidence IDs"]
    N1 --> N2
```

#### 10. How do you validate model-generated output?

**Interview answer.** Validate in layers: parse and type-check, enforce domain invariants, verify referenced evidence, then authorize any effect. A valid positive amount can still exceed an approved refund.

**Example**

```text
JSON parses → amount within order total → caller permitted → separate confirmation for mutation
```

**Diagram**

```mermaid
flowchart TD
    N0["JSON parses"]
    N1["amount within order total"]
    N0 --> N1
    N2["caller permitted"]
    N1 --> N2
    N3["separate confirmation for mutation"]
    N2 --> N3
```

#### 11. What is tool calling?

**Interview answer.** A model proposes a tool name and arguments. The application owns the registry, schema, permission check, execution and result. Limit calls and time; do not equate proposing with executing.

**Example**

```text
Model proposes getOrder(817) → verify caller owns order → execute read → return scoped result
```

**Diagram**

```mermaid
flowchart TD
    N0["Model proposes getOrder(817)"]
    N1["verify caller owns order"]
    N0 --> N1
    N2["execute read"]
    N1 --> N2
    N3["return scoped result"]
    N2 --> N3
```

#### 12. What is the difference between tool calling and structured outputs?

**Interview answer.** Tool calling requests an external operation; structured output describes a result for the caller. Both may use schemas, but only a trusted executor should perform side effects.

**Example**

```text
Return classification as JSON → no tool needed; retrieve live shipment status → authorize lookup
```

**Diagram**

```mermaid
flowchart TD
    N0["Return classification as JSON"]
    N1["no tool needed; retrieve live shipment status"]
    N0 --> N1
    N2["authorize lookup"]
    N1 --> N2
```

#### 13. How do you maintain conversation history?

**Interview answer.** Persist turns under an authenticated conversation owner with stable IDs, ordering and completion state. Reconstruct context selectively and recheck access to cited documents on later turns.

**Example**

```text
User reconnects after partial stream → load completed turns plus interrupted state → resume deliberately
```

**Diagram**

```mermaid
flowchart TD
    N0["User reconnects after partial stream"]
    N1["load completed turns plus interrupted state"]
    N0 --> N1
    N2["resume deliberately"]
    N1 --> N2
```

#### 14. What is conversation summarization?

**Interview answer.** Compress earlier turns into facts, decisions and unresolved questions with pointers to originals. Summaries can distort qualifiers; keep authoritative rules in source documents.

**Example**

```text
“Exchange only if defective” becomes “can return” → compare summary against source → preserve conditional rule
```

**Diagram**

```mermaid
flowchart TD
    N0["“Exchange only if defective” becomes “can return”"]
    N1["compare summary against source"]
    N0 --> N1
    N2["preserve conditional rule"]
    N1 --> N2
```

#### 15. How do you handle long conversations exceeding context limits?

**Interview answer.** Reserve output and instruction budgets, keep the current question, and select recent turns, verified summaries and relevant evidence. Test follow-up pronouns after truncation.

**Example**

```text
“What about opened ones?” → recover referenced product from prior turn → retain exception passage
```

**Diagram**

```mermaid
flowchart TD
    N0["“What about opened ones?”"]
    N1["recover referenced product from prior turn"]
    N0 --> N1
    N2["retain exception passage"]
    N1 --> N2
```

#### 16. What is context management?

**Interview answer.** Context management decides what the model sees and in what order under a budget. Every included item needs a purpose, provenance and permission scope.

**Example**

```text
Approved policy plus order date useful → obsolete policy and unrelated chat removed → assemble bounded request
```

**Diagram**

```mermaid
flowchart TD
    N0["Approved policy plus order date useful"]
    N1["obsolete policy and unrelated chat removed"]
    N0 --> N1
    N2["assemble bounded request"]
    N1 --> N2
```

#### 17. How do you implement streaming responses?

**Interview answer.** Use an incremental decoder and event parser, propagate backpressure and track request and message IDs. Headers arriving do not mean meaningful text is available.

**Example**

```text
Two network chunks split one SSE event → parser buffers → emit one complete delta
```

**Diagram**

```mermaid
flowchart TD
    N0["Two network chunks split one SSE event"]
    N1["parser buffers"]
    N0 --> N1
    N2["emit one complete delta"]
    N1 --> N2
```

#### 18. How do you cancel a streaming response?

**Interview answer.** Propagate client cancellation upstream and release stream readers, connections and quota reservations. Record delivered text and uncertain final billing separately.

**Example**

```text
User presses Stop → abort signal reaches adapter → close stream → mark turn cancelled
```

**Diagram**

```mermaid
flowchart TD
    N0["User presses Stop"]
    N1["abort signal reaches adapter"]
    N0 --> N1
    N2["close stream"]
    N1 --> N2
    N3["mark turn cancelled"]
    N2 --> N3
```

#### 19. How do you handle incomplete model responses?

**Interview answer.** Use finish reason, transport completion and schema validation. Never treat incomplete JSON or a half-issued instruction as a committed result. Persist interrupted history explicitly.

**Example**

```text
Output hits cap before closing array → mark truncated → request a smaller bounded extraction if safe
```

**Diagram**

```mermaid
flowchart TD
    N0["Output hits cap before closing array"]
    N1["mark truncated"]
    N0 --> N1
    N2["request a smaller bounded extraction if safe"]
    N1 --> N2
```

#### 20. How do you handle API rate limits?

**Interview answer.** Track provider quotas by requests and tokens over time. Bound concurrency, honor retry guidance and apply jitter within one deadline. Distinguish permanent quota exhaustion from a transient rate window.

**Example**

```text
Burst exceeds token budget → queue within deadline → reject excess early rather than multiply attempts
```

**Diagram**

```mermaid
flowchart TD
    N0["Burst exceeds token budget"]
    N1["queue within deadline"]
    N0 --> N1
    N2["reject excess early rather than multiply attempts"]
    N1 --> N2
```

#### 21. How do you handle provider outages?

**Interview answer.** Isolate provider capacity, use deadlines and explicit degraded responses. If approved, a fallback must satisfy the same data-handling, capability and quality requirements.

**Example**

```text
Provider inaccessible → return retrieved passages with links → tell caller synthesis is unavailable
```

**Diagram**

```mermaid
flowchart TD
    N0["Provider inaccessible"]
    N1["return retrieved passages with links"]
    N0 --> N1
    N2["tell caller synthesis is unavailable"]
    N1 --> N2
```

#### 22. How do you implement model fallback?

**Interview answer.** Choose fallback eligibility before sending data. Translate roles, tools, schema and budgets; revalidate output. Once bytes are visible, restarting on another model can duplicate or contradict text.

**Example**

```text
Failure before first delta → try approved secondary; failure after first delta → record interrupted turn
```

**Diagram**

```mermaid
flowchart TD
    N0["Failure before first delta"]
    N1["try approved secondary; failure after first delta"]
    N0 --> N1
    N2["record interrupted turn"]
    N1 --> N2
```

#### 23. How do you calculate token costs?

**Interview answer.** Multiply billed token categories by their applicable unit rates, including separate cached input or output categories when relevant. Store rate-card version and reconcile against provider usage.

**Example**

```text
Illustrative rates: 2000 input at $1/M plus 300 output at $4/M → $0.0032 per call before other charges
```

**Diagram**

```mermaid
flowchart TD
    N0["Illustrative rates: 2000 input at $1/M plus 300 output at $4/M"]
    N1["$0.0032 per call before other charges"]
    N0 --> N1
```

#### 24. How do you control token consumption?

**Interview answer.** Set output limits and context allocations based on task complexity. Enforce per-tenant request and token budgets and reconcile estimates with actual usage, including failed attempts.

**Example**

```text
5000-token budget → reserve 700 output → trim redundant history before dropping decisive evidence
```

**Diagram**

```mermaid
flowchart TD
    N0["5000-token budget"]
    N1["reserve 700 output"]
    N0 --> N1
    N2["trim redundant history before dropping decisive evidence"]
    N1 --> N2
```

#### 25. How do you optimize prompt length?

**Interview answer.** Remove repetition and irrelevant examples while preserving rules and exceptions. Compare token count, answer quality and abstention under matched inputs before rollout.

**Example**

```text
Remove duplicate boilerplate → exception-answer accuracy unchanged → retain shorter version
```

**Diagram**

```mermaid
flowchart TD
    N0["Remove duplicate boilerplate"]
    N1["exception-answer accuracy unchanged"]
    N0 --> N1
    N2["retain shorter version"]
    N1 --> N2
```

#### 26. How do you process multiple LLM requests concurrently?

**Interview answer.** Bound active operations and queued requests. Reuse connections and maintain per-tenant fairness. A semaphore limiting active work alone cannot bound millions of waiting tasks.

**Example**

```text
Pool has 8 slots → queued jobs have deadlines → one noisy tenant cannot occupy all slots
```

**Diagram**

```mermaid
flowchart TD
    N0["Pool has 8 slots"]
    N1["queued jobs have deadlines"]
    N0 --> N1
    N2["one noisy tenant cannot occupy all slots"]
    N1 --> N2
```

#### 27. How do you implement response caching?

**Interview answer.** Cache only eligible answers using a key that captures authorization scope, query, corpus and policy version, model and output settings. Invalidate on permission or source changes.

**Example**

```text
Policy v2 replaces v1 → previous answer key no longer valid → regenerate with new evidence
```

**Diagram**

```mermaid
flowchart TD
    N0["Policy v2 replaces v1"]
    N1["previous answer key no longer valid"]
    N0 --> N1
    N2["regenerate with new evidence"]
    N1 --> N2
```

#### 28. How do you manage LLM API keys?

**Interview answer.** Keep keys server-side in a secret manager or scoped deployment secret. Apply per-environment keys, rotate and redact. The public browser talks to your authenticated endpoint.

**Example**

```text
Browser sends session → gateway uses private provider credential → logs contain usage but no key
```

**Diagram**

```mermaid
flowchart TD
    N0["Browser sends session"]
    N1["gateway uses private provider credential"]
    N0 --> N1
    N2["logs contain usage but no key"]
    N1 --> N2
```

#### 29. How do you handle provider-specific differences?

**Interview answer.** Providers differ in role handling, streaming frames, tool semantics, safety outcomes and accounting. Maintain capability metadata and conformance tests for each supported contract.

**Example**

```text
Provider returns tool deltas over multiple frames → adapter assembles arguments → validate once complete
```

**Diagram**

```mermaid
flowchart TD
    N0["Provider returns tool deltas over multiple frames"]
    N1["adapter assembles arguments"]
    N0 --> N1
    N2["validate once complete"]
    N1 --> N2
```

#### 30. How do you choose between expensive and inexpensive models?

**Interview answer.** Use a measured quality floor and expected cost per successful outcome. Segment by difficulty: average accuracy can hide the expensive false approval of a policy exception.

**Example**

```text
Small model handles obvious labels → compare exception recall and escalation cost → select per use case
```

**Diagram**

```mermaid
flowchart TD
    N0["Small model handles obvious labels"]
    N1["compare exception recall and escalation cost"]
    N0 --> N1
    N2["select per use case"]
    N1 --> N2
```

#### 31. How do you implement a model-provider abstraction layer?

**Interview answer.** Expose the minimum domain operations and typed outcomes. Preserve finish reasons, usage and cancellation; allow capability checks so unsupported features fail explicitly.

**Example**

```text
answer(request, signal) → completed, refused, incomplete or failed → same caller logic across adapters
```

**Diagram**

```mermaid
flowchart TD
    N0["answer(request, signal)"]
    N1["completed, refused, incomplete or failed"]
    N0 --> N1
    N2["same caller logic across adapters"]
    N1 --> N2
```

#### 32. When should you avoid using an LLM?

**Interview answer.** Avoid generation for tasks where exact rules, database queries or indexed lookup already yield the required answer. The model can still explain a deterministic result using evidence.

**Example**

```text
Compute refund amount in integer minor units → format approved result → model never invents amount
```

**Diagram**

```mermaid
flowchart TD
    N0["Compute refund amount in integer minor units"]
    N1["format approved result"]
    N0 --> N1
    N2["model never invents amount"]
    N1 --> N2
```

#### 33. How do you ensure deterministic business logic is handled by normal code?

**Interview answer.** Give trusted code ownership of eligibility, authorization and arithmetic. Let the model extract candidate facts, then verify them before running versioned business rules.

**Example**

```text
Extract purchase date → validate against order record → policy function decides eligibility
```

**Diagram**

```mermaid
flowchart TD
    N0["Extract purchase date"]
    N1["validate against order record"]
    N0 --> N1
    N2["policy function decides eligibility"]
    N1 --> N2
```

#### 34. How do you implement model output retries safely?

**Interview answer.** Classify the failure and cap attempts. Regeneration to repair malformed output differs from retrying an external mutation. Keep one operation identity and never replay a completed tool effect silently.

**Example**

```text
Malformed summary → single bounded regeneration; unknown payment outcome → reconcile original attempt
```

**Diagram**

```mermaid
flowchart TD
    N0["Malformed summary"]
    N1["single bounded regeneration; unknown payment outcome"]
    N0 --> N1
    N2["reconcile original attempt"]
    N1 --> N2
```

#### 35. How do you validate citations generated by an LLM?

**Interview answer.** Check cited IDs exist in authorized supplied evidence, resolve the revision and span, then test whether each claim follows. A real link can point to an irrelevant paragraph.

**Example**

```text
Claim: opened headphones get cash refund → cited P2 says defect exchange only → reject unsupported claim
```

**Diagram**

```mermaid
flowchart TD
    N0["Claim: opened headphones get cash refund"]
    N1["cited P2 says defect exchange only"]
    N0 --> N1
    N2["reject unsupported claim"]
    N1 --> N2
```

### P1 — Advanced concepts

#### 36. What is a multi-model architecture?

**Interview answer.** Use multiple models where different stages need different capabilities. Measure the combined pipeline, since a weak router or expensive reranker can erase a downstream gain.

**Example**

```text
Embedding model retrieves → cross-encoder reranks → language model explains → evaluate each stage
```

**Diagram**

```mermaid
flowchart TD
    N0["Embedding model retrieves"]
    N1["cross-encoder reranks"]
    N0 --> N1
    N2["language model explains"]
    N1 --> N2
    N3["evaluate each stage"]
    N2 --> N3
```

#### 37. What is model routing?

**Interview answer.** Route using explicit task features or a validated classifier. Record route reasons, evaluate routing mistakes and preserve hard constraints such as language and privacy.

**Example**

```text
Scanned invoice requires vision → approved vision route; plain ticket label → smaller classifier
```

**Diagram**

```mermaid
flowchart TD
    N0["Scanned invoice requires vision"]
    N1["approved vision route; plain ticket label"]
    N0 --> N1
    N2["smaller classifier"]
    N1 --> N2
```

#### 38. What is semantic caching?

**Interview answer.** Semantic caching reuses answers for similar queries. Similarity alone misses negation, dates and permissions. Restrict eligible tasks and measure false-hit cost against an exact-key baseline.

**Example**

```text
“Is it refundable unopened?” versus “opened?” → similar embeddings → unsafe answer reuse
```

**Diagram**

```mermaid
flowchart TD
    N0["“Is it refundable unopened?” versus “opened?”"]
    N1["similar embeddings"]
    N0 --> N1
    N2["unsafe answer reuse"]
    N1 --> N2
```

#### 39. What is prompt versioning?

**Interview answer.** Version the prompt and its inputs as a release artifact alongside model and schema. Replay a held-out suite, inspect regressions and canary with traceable version IDs.

**Example**

```text
Prompt v8 improves brevity but drops exception citations → compare v7 and roll back if necessary
```

**Diagram**

```mermaid
flowchart TD
    N0["Prompt v8 improves brevity but drops exception citations"]
    N1["compare v7 and roll back if necessary"]
    N0 --> N1
```

#### 40. What is batch inference?

**Interview answer.** Batch inference groups independent work for throughput and potentially lower unit cost. Use stable per-item IDs because completion order and partial failures may differ from submission order.

**Example**

```text
Classify 10000 archived tickets → match results by ticket ID → retry only missing or eligible failed items
```

**Diagram**

```mermaid
flowchart TD
    N0["Classify 10000 archived tickets"]
    N1["match results by ticket ID"]
    N0 --> N1
    N2["retry only missing or eligible failed items"]
    N1 --> N2
```

#### 41. How do you implement multimodal input?

**Interview answer.** Validate supported modalities, size, resolution, duration and permissions. Preserve source coordinates or timestamps to verify generated claims.

**Example**

```text
Photo shows damaged packaging → model proposes visible attributes → operator verifies uncertain damage
```

**Diagram**

```mermaid
flowchart TD
    N0["Photo shows damaged packaging"]
    N1["model proposes visible attributes"]
    N0 --> N1
    N2["operator verifies uncertain damage"]
    N1 --> N2
```

#### 42. How do you process image and document input?

**Interview answer.** Prefer native document structure when available, OCR scans when needed, and preserve page/region coordinates. Test reading order, merged cells and footnote attachment.

**Example**

```text
Invoice table repeats header on page two → reconstruct column alignment → verify line totals
```

**Diagram**

```mermaid
flowchart TD
    N0["Invoice table repeats header on page two"]
    N1["reconstruct column alignment"]
    N0 --> N1
    N2["verify line totals"]
    N1 --> N2
```

#### 43. How do you build a speech-enabled AI assistant?

**Interview answer.** Separate speech recognition, turn detection, model processing and synthesis. Measure turn latency and error propagation, support interruption and confirm high-impact actions in clear language.

**Example**

```text
Recognition confuses fifteen and fifty → repeat amount for confirmation before external action
```

**Diagram**

```mermaid
flowchart TD
    N0["Recognition confuses fifteen and fifty"]
    N1["repeat amount for confirmation before external action"]
    N0 --> N1
```

#### 44. What is the difference between prompt tuning and fine-tuning?

**Interview answer.** In research usage prompt tuning learns continuous prompt parameters while generally freezing base weights. Textual prompt editing changes instructions without training. Fine-tuning updates model parameters or adapters.

**Example**

```text
Need learned task conditioning → train soft prompt; need plain-language instruction change → edit prompt and evaluate
```

**Diagram**

```mermaid
flowchart TD
    N0["Need learned task conditioning"]
    N1["train soft prompt; need plain-language instruction change"]
    N0 --> N1
    N2["edit prompt and evaluate"]
    N1 --> N2
```

#### 45. When is fine-tuning preferable to prompting or retrieval?

**Interview answer.** Consider fine-tuning for stable behavior or format failures across many labeled examples after strong prompted and retrieved baselines. Keep volatile private facts in an authorized retrieval path.

**Example**

```text
Thousands of approved summary examples → fine-tune format behavior → retrieve today's policy independently
```

**Diagram**

```mermaid
flowchart TD
    N0["Thousands of approved summary examples"]
    N1["fine-tune format behavior"]
    N0 --> N1
    N2["retrieve today&#x27;s policy independently"]
    N1 --> N2
```

### Practical AI coding

#### 46. Build a simple chatbot using an LLM API.

**Interview answer.** Use a server-side client with bounded input, a deadline, an output limit and explicit outcome handling. Keep application instructions outside the user-controlled message.

**Example**

```ts
const reply = await provider.answer({ question, evidence, maxOutputTokens: 250 }, signal);
```

**Diagram**

```mermaid
flowchart TD
    N0["Validate input"]
    N1["provider adapter"]
    N0 --> N1
    N2["validate reply"]
    N1 --> N2
```

#### 47. Implement streaming responses.

**Interview answer.** Forward completed provider events and track whether any visible text has been sent before retrying. Avoid accumulating a full response just to forward it.

**Example**

```ts
for await (const delta of provider.stream(request, signal)) { await sink.write(delta); }
```

**Diagram**

```mermaid
flowchart TD
    N0["Provider event"]
    N1["awaited write"]
    N0 --> N1
    N2["backpressure"]
    N1 --> N2
```

#### 48. Implement persistent conversation history.

**Interview answer.** Store turns by tenant, conversation and immutable turn ID; authorize membership and distinguish completed from interrupted output. Use unique client message IDs to deduplicate retries.

**Example**

```sql
CREATE UNIQUE INDEX turn_attempt ON turns (tenant_id, conversation_id, client_message_id);
```

**Diagram**

```mermaid
flowchart TD
    N0["Authorized conversation"]
    N1["append unique attempt"]
    N0 --> N1
    N2["commit final state"]
    N1 --> N2
```

#### 49. Generate structured JSON from unstructured text.

**Interview answer.** Constrain extraction to a small schema. Keep null or unknown for absent values, retain supporting spans and reject outputs exceeding source information.

**Example**

```text
“Shipment delayed; no date given” → {"issue":"delay","promised_date":null} → check against source
```

**Diagram**

```mermaid
flowchart TD
    N0["Text"]
    N1["structured fields"]
    N0 --> N1
    N2["source verification"]
    N1 --> N2
```

#### 50. Validate model outputs using Zod or Pydantic.

**Interview answer.** Check both structure and semantics. Permit an explicit insufficient-evidence outcome, and verify returned IDs against this request's authorized evidence.

**Example**

```ts
const parsed = ReplySchema.parse(raw);
for (const id of parsed.citations) { if (!allowedIds.has(id)) throw new Error("Unknown citation"); }
```

**Diagram**

```mermaid
flowchart TD
    N0["Parse"]
    N1["check membership"]
    N0 --> N1
    N2["verify support"]
    N1 --> N2
```

#### 51. Build an AI document summarizer.

**Interview answer.** Summarize bounded sections with source IDs, then merge without treating earlier generated summaries as authoritative. Recheck critical claims against original passages.

**Example**

```text
Page 4 states 30 days; page 12 narrows opened electronics → preserve both facts and citations in final summary.
```

**Diagram**

```mermaid
flowchart TD
    N0["Section extraction"]
    N1["combine"]
    N0 --> N1
    N2["verify exception"]
    N1 --> N2
```

#### 52. Build an AI-powered classification API.

**Interview answer.** Use a finite label set and explicit unknown outcome. Benchmark per-class precision and recall and route uncertain high-impact labels to review.

**Example**

```ts
type TicketClass = "refund" | "shipping" | "other" | "review";
```

**Diagram**

```mermaid
flowchart TD
    N0["Validate request"]
    N1["classify"]
    N0 --> N1
    N2["enforce label set"]
    N1 --> N2
```

#### 53. Implement retry and timeout handling.

**Interview answer.** Apply a total deadline, per-attempt budget and jitter only to eligible failures. Abort requests that no longer have a waiting caller and account for possible duplicate billing.

**Example**

```ts
const signal = AbortSignal.any([clientSignal, AbortSignal.timeout(8000)]);
```

**Diagram**

```mermaid
flowchart TD
    N0["Start deadline"]
    N1["transient failure"]
    N0 --> N1
    N2["retry within remaining budget"]
    N1 --> N2
```

#### 54. Implement fallback between two LLM providers.

**Interview answer.** Preselect approved provider pairs, normalize errors and preserve data residency. Retry on a secondary only before irreversible user-visible or tool effects.

**Example**

```text
Primary unavailable before response → verify secondary supports structured output → validate secondary reply.
```

**Diagram**

```mermaid
flowchart TD
    N0["Classify failure"]
    N1["capability and policy gate"]
    N0 --> N1
    N2["fallback"]
    N1 --> N2
```

#### 55. Track per-request token usage and costs.

**Interview answer.** Save one usage row per attempt, including retry, cached input and provider request ID. Persist prices as versioned decimal or integer units to avoid rounding surprises.

**Example**

```ts
const microDollars = inputTokens * 1 + outputTokens * 4; // Illustrative integer rates per token.
```

**Diagram**

```mermaid
flowchart TD
    N0["Capture usage"]
    N1["apply versioned prices"]
    N0 --> N1
    N2["reconcile invoice"]
    N1 --> N2
```

#### 56. Implement model selection based on request complexity.

**Interview answer.** Build a deterministic first-pass router, then evaluate hard cases against a single-model baseline. Avoid treating the model's uncalibrated confidence as a probability.

**Example**

```ts
const route = hasImage ? "vision" : requiresPolicyComparison ? "advanced" : "standard";
```

**Diagram**

```mermaid
flowchart TD
    N0["Check capability"]
    N1["select approved route"]
    N0 --> N1
    N2["measure result"]
    N1 --> N2
```

#### 57. Build a conversation summarization strategy.

**Interview answer.** Compress a prefix only after preserving its original turns. Store summary version, turn range and unresolved questions. Verify statements that affect a decision against canonical evidence.

**Example**

```text
Turns 1–18 → summary records “customer reports opened box; defect unknown” → retain original text IDs.
```

**Diagram**

```mermaid
flowchart TD
    N0["Select old turns"]
    N1["summarize with pointers"]
    N0 --> N1
    N2["append recent turns"]
    N1 --> N2
```

#### 58. Implement asynchronous batch processing.

**Interview answer.** Persist item IDs, split jobs into bounded batches and validate each result independently. Make completion idempotent so a crash after persistence can be retried safely.

**Example**

```sql
CREATE UNIQUE INDEX one_batch_result ON batch_results (job_id, item_id);
```

**Diagram**

```mermaid
flowchart TD
    N0["Submit items"]
    N1["persist per-item outcome"]
    N0 --> N1
    N2["retry eligible subset"]
    N1 --> N2
```

#### 59. Build a provider-independent LLM interface.

**Interview answer.** Define a narrow interface around the application task and add conformance tests for success, refusal, cancellation and truncation. Keep provider-specific metadata where it aids diagnosis.

**Example**

```ts
interface AnswerProvider { answer(input: Ask, signal: AbortSignal): Promise<Reply>; }
```

**Diagram**

```mermaid
flowchart TD
    N0["Use case"]
    N1["provider contract"]
    N0 --> N1
    N2["adapter normalizes result"]
    N1 --> N2
```

#### 60. Implement cancellation of streamed AI responses.

**Interview answer.** Connect browser disconnect and Stop actions to upstream abort; close the reader and mark cancellation distinct from failure and completion.

**Example**

```ts
const controller = new AbortController();
stopButton.onclick = () => controller.abort();
```

**Diagram**

```mermaid
flowchart TD
    N0["Stop action"]
    N1["propagate abort"]
    N0 --> N1
    N2["persist interrupted state"]
    N1 --> N2
```

## Embeddings, vector databases and RAG

### P0 — Embeddings

#### 1. What is an embedding?

**Interview answer.** An embedding maps input to a numeric vector learned so useful relationships appear as geometry. The coordinates acquire meaning through the training objective and the comparison metric; an individual coordinate rarely has an intuitive label.

**Example**

```text
“cash back on a return” → encoder → vector near some refund passages
```

**Diagram**

```mermaid
flowchart TD
    N0["“cash back on a return”"]
    N1["encoder"]
    N0 --> N1
    N2["vector near some refund passages"]
    N1 --> N2
```

#### 2. Why are embeddings useful?

**Interview answer.** Embeddings enable nearest-neighbor lookup and clustering when wording differs. They can miss exact codes, numerical limits or negation. Evaluate against real queries rather than assuming high similarity means correct evidence.

**Example**

```text
“money back” → semantic search finds “reimbursement”; ZX-17 needs exact identifier matching
```

**Diagram**

```mermaid
flowchart TD
    N0["“money back”"]
    N1["semantic search finds “reimbursement”; ZX-17 needs exact identifier matching"]
    N0 --> N1
```

#### 3. What is semantic similarity?

**Interview answer.** Semantic similarity estimates related meaning under a particular representation. Relatedness, entailment and eligibility are different questions: “eligible” and “ineligible” can occur in nearly identical passages.

**Example**

```text
Two paragraphs discuss headphones → both close in vector space → only one supports a defect exchange
```

**Diagram**

```mermaid
flowchart TD
    N0["Two paragraphs discuss headphones"]
    N1["both close in vector space"]
    N0 --> N1
    N2["only one supports a defect exchange"]
    N1 --> N2
```

#### 4. What are embedding dimensions?

**Interview answer.** Dimensions are the number of coordinates per vector. Higher dimension increases storage and distance-computation cost and does not guarantee better retrieval quality. Use the encoder's supported output shape.

**Example**

```text
1 million × 768 coordinates × 4 bytes → 3.072 GB raw float32 values before index and metadata
```

**Diagram**

```mermaid
flowchart TD
    N0["1 million × 768 coordinates × 4 bytes"]
    N1["3.072 GB raw float32 values before index and metadata"]
    N0 --> N1
```

#### 5. What is cosine similarity?

**Interview answer.** Cosine similarity divides the dot product by the product of the vector norms, comparing direction. It is undefined for a zero vector. Cosine distance is commonly one minus that similarity.

**Example**

```text
q=(1,0), d=(3,4) → dot=3 and norms=1,5 → cosine=0.6
```

**Diagram**

```mermaid
flowchart TD
    N0["q=(1,0), d=(3,4)"]
    N1["dot=3 and norms=1,5"]
    N0 --> N1
    N2["cosine=0.6"]
    N1 --> N2
```

#### 6. What is Euclidean distance?

**Interview answer.** Euclidean distance is the square root of the sum of squared coordinate differences. Both scale and direction matter. For unit vectors squared distance equals two minus twice their cosine similarity.

**Example**

```text
q=(1,0), d=(3,4) → difference=(-2,-4) → distance=√20
```

**Diagram**

```mermaid
flowchart TD
    N0["q=(1,0), d=(3,4)"]
    N1["difference=(-2,-4)"]
    N0 --> N1
    N2["distance=√20"]
    N1 --> N2
```

#### 7. What is dot-product similarity?

**Interview answer.** Dot product sums coordinatewise products. A large vector norm can increase the score even when its direction is less aligned. Use the metric intended by the model; for unit vectors dot product equals cosine.

**Example**

```text
q=(1,0), A=(1,0), B=(3,4) → dot prefers B; cosine prefers A
```

**Diagram**

```mermaid
flowchart TD
    N0["q=(1,0), A=(1,0), B=(3,4)"]
    N1["dot prefers B; cosine prefers A"]
    N0 --> N1
```

#### 8. What is the difference between keyword search and semantic search?

**Interview answer.** Keyword methods rely on lexical matches and term statistics. Dense methods compare learned vectors and can bridge paraphrases. Each has distinct failure modes, making hybrid retrieval useful.

**Example**

```text
Exact policy code EX-17 → keyword search; “money returned” versus “reimbursement” → dense candidate
```

**Diagram**

```mermaid
flowchart TD
    N0["Exact policy code EX-17"]
    N1["keyword search; “money returned” versus “reimbursement”"]
    N0 --> N1
    N2["dense candidate"]
    N1 --> N2
```

#### 9. How are documents converted into vectors?

**Interview answer.** Extract text and structure, divide into source-linked passages, preprocess consistently and embed each passage with the configured document encoder. Preserve source text because vectors alone cannot supply citations.

**Example**

```text
Policy PDF page 2 → passage with heading and version → model vector plus locator
```

**Diagram**

```mermaid
flowchart TD
    N0["Policy PDF page 2"]
    N1["passage with heading and version"]
    N0 --> N1
    N2["model vector plus locator"]
    N1 --> N2
```

#### 10. Why do embedding models need to be compatible between ingestion and retrieval?

**Interview answer.** Query and document encoders must be a supported retrieval pair in a shared representation space. Same dimension alone proves nothing. Some asymmetric models expect different query and passage prefixes.

**Example**

```text
Old index model A has 768 dims → new query model B also has 768 → dimensions match but rankings can be meaningless
```

**Diagram**

```mermaid
flowchart TD
    N0["Old index model A has 768 dims"]
    N1["new query model B also has 768"]
    N0 --> N1
    N2["dimensions match but rankings can be meaningless"]
    N1 --> N2
```

#### 11. How do you select an embedding model?

**Interview answer.** Compare candidates on labeled queries stratified by language, identifiers, exception rules and long documents. Include indexing cost, latency, storage, license and deployment constraints.

**Example**

```text
Model A wins averages → Model B finds rare mandatory exceptions → choose against task-specific loss
```

**Diagram**

```mermaid
flowchart TD
    N0["Model A wins averages"]
    N1["Model B finds rare mandatory exceptions"]
    N0 --> N1
    N2["choose against task-specific loss"]
    N1 --> N2
```

#### 12. How do you store embeddings efficiently?

**Interview answer.** Store vector, stable chunk ID, embedding model/version and essential filters together. Keep text and locators available. Quantization and ANN indexes trade precision or memory for speed; measure candidate recall.

**Example**

```text
Chunk key plus vector and scope → filter and search → fetch original evidence by ID
```

**Diagram**

```mermaid
flowchart TD
    N0["Chunk key plus vector and scope"]
    N1["filter and search"]
    N0 --> N1
    N2["fetch original evidence by ID"]
    N1 --> N2
```

#### 13. How do you handle multilingual embeddings?

**Interview answer.** Choose an encoder trained for the actual language pairs and benchmark cross-language retrieval separately. Include code switching, proper names and region-specific policies; a translation step changes both latency and semantics.

**Example**

```text
Hindi query asks about वापसी → English refund clause retrieved → verify jurisdiction and exception
```

**Diagram**

```mermaid
flowchart TD
    N0["Hindi query asks about वापसी"]
    N1["English refund clause retrieved"]
    N0 --> N1
    N2["verify jurisdiction and exception"]
    N1 --> N2
```

#### 14. How do you update embeddings when documents change?

**Interview answer.** Fingerprint canonical content and processing settings. Re-embed changed chunks, atomically publish the complete new revision and retire old entries after cutover. A model migration may require rebuilding all vectors.

**Example**

```text
Policy v3 indexed in staging revision → mark active → block v2 from current-policy retrieval
```

**Diagram**

```mermaid
flowchart TD
    N0["Policy v3 indexed in staging revision"]
    N1["mark active"]
    N0 --> N1
    N2["block v2 from current-policy retrieval"]
    N1 --> N2
```

### P0 — Vector databases

#### 15. What is a vector database?

**Interview answer.** A vector database or vector-enabled store persists embeddings and metadata and executes nearest-neighbor queries. Its value depends on filtering, updates, durability, indexing and operational behavior as well as distance speed.

**Example**

```text
Store embeddings with tenant and version → authorized top-k lookup → return evidence IDs
```

**Diagram**

```mermaid
flowchart TD
    N0["Store embeddings with tenant and version"]
    N1["authorized top-k lookup"]
    N0 --> N1
    N2["return evidence IDs"]
    N1 --> N2
```

#### 16. How is a vector database different from a traditional relational database?

**Interview answer.** Relational systems prioritize relations, joins, constraints and transactions. Vector retrieval prioritizes proximity in a metric space. PostgreSQL with pgvector supports both in one ownership boundary.

**Example**

```text
Join chunk to active document version → order authorized vectors by distance → return nearest passages
```

**Diagram**

```mermaid
flowchart TD
    N0["Join chunk to active document version"]
    N1["order authorized vectors by distance"]
    N0 --> N1
    N2["return nearest passages"]
    N1 --> N2
```

#### 17. What is similarity search?

**Interview answer.** Similarity search ranks candidates according to a defined similarity or distance. Define what counts as a candidate before ranking because scope and version can change the correct answer.

**Example**

```text
Tenant A active English policies → rank eligible passages → top evidence
```

**Diagram**

```mermaid
flowchart TD
    N0["Tenant A active English policies"]
    N1["rank eligible passages"]
    N0 --> N1
    N2["top evidence"]
    N1 --> N2
```

#### 18. What is nearest-neighbor search?

**Interview answer.** Nearest-neighbor search returns items closest to a query under the chosen metric. Exact search evaluates the eligible set with an exact method, providing a correctness baseline for approximate search.

**Example**

```text
Toy distances 0.10, 0.34, 0.22 → nearest two are first and third items
```

**Diagram**

```mermaid
flowchart TD
    N0["Toy distances 0.10, 0.34, 0.22"]
    N1["nearest two are first and third items"]
    N0 --> N1
```

#### 19. What is approximate nearest-neighbor search?

**Interview answer.** ANN uses an index to inspect a subset or efficiently explore the vector space. It can miss true nearest neighbors. Measure ANN recall versus exact search separately from relevance against human labels.

**Example**

```text
Exact top 5 and ANN top 5 overlap by 4 → ANN recall@5 = 0.8 for this query
```

**Diagram**

```mermaid
flowchart TD
    N0["Exact top 5 and ANN top 5 overlap by 4"]
    N1["ANN recall@5 = 0.8 for this query"]
    N0 --> N1
```

#### 20. What is pgvector?

**Interview answer.** pgvector is a PostgreSQL extension providing vector types, distance operators and optional approximate indexes. Use an operator class compatible with the distance and an ordered distance query with a limit.

**Example**

```sql
SELECT id FROM chunks WHERE tenant_id = $1 ORDER BY embedding <=> $2::vector LIMIT 5;
```

**Diagram**

```mermaid
flowchart TD
    N0["Verified scope"]
    N1["rank candidates by cosine distance"]
    N0 --> N1
    N2["return top five"]
    N1 --> N2
```

#### 21. What is HNSW?

**Interview answer.** HNSW builds layered proximity graphs. Search navigates coarse layers then explores nearby nodes on finer layers. Higher search effort can improve recall at the cost of latency; graph construction consumes memory and time.

**Example**

```text
Increase search candidate effort → explore more neighbors → compare recall and p95 latency
```

**Diagram**

```mermaid
flowchart TD
    N0["Increase search candidate effort"]
    N1["explore more neighbors"]
    N0 --> N1
    N2["compare recall and p95 latency"]
    N1 --> N2
```

#### 22. What is IVFFlat?

**Interview answer.** IVFFlat divides vectors into lists around learned centers and searches a chosen number of nearby lists. Representative data helps train useful partitions. More probes inspect more candidates at greater cost.

**Example**

```text
Index has many lists → probe nearest few → missed relevant list can reduce recall
```

**Diagram**

```mermaid
flowchart TD
    N0["Index has many lists"]
    N1["probe nearest few"]
    N0 --> N1
    N2["missed relevant list can reduce recall"]
    N1 --> N2
```

#### 23. What is the difference between HNSW and IVFFlat?

**Interview answer.** HNSW often offers strong recall with higher graph-build and memory costs. IVFFlat depends on list training and probe choices. Compare on your data, especially after filters and updates.

**Example**

```text
Same corpus and hardware → sweep HNSW effort and IVF probes → compare recall-latency-memory curves
```

**Diagram**

```mermaid
flowchart TD
    N0["Same corpus and hardware"]
    N1["sweep HNSW effort and IVF probes"]
    N0 --> N1
    N2["compare recall-latency-memory curves"]
    N1 --> N2
```

#### 24. What is metadata filtering?

**Interview answer.** Metadata filters restrict candidates using fields such as tenant, ACL, validity date and document type. An ANN implementation may apply filters after index traversal, returning too few qualifying rows. Verify results, authorization and recall independently.

**Example**

```text
Tenant B dominates global near neighbors → strict filter yields too few A rows → tune scoped retrieval or exact fallback
```

**Diagram**

```mermaid
flowchart TD
    N0["Tenant B dominates global near neighbors"]
    N1["strict filter yields too few A rows"]
    N0 --> N1
    N2["tune scoped retrieval or exact fallback"]
    N1 --> N2
```

#### 25. What is hybrid search?

**Interview answer.** Hybrid search combines lexical and dense candidates before final ranking. Match permissions and version scope on both branches. Deduplicate stable IDs before selecting evidence.

**Example**

```text
Query “EX-17 refund exception” → lexical code match plus semantic paraphrases → fuse ranks
```

**Diagram**

```mermaid
flowchart TD
    N0["Query “EX-17 refund exception”"]
    N1["lexical code match plus semantic paraphrases"]
    N0 --> N1
    N2["fuse ranks"]
    N1 --> N2
```

#### 26. What is the difference between pgvector, Pinecone, Weaviate, Qdrant and Chroma?

**Interview answer.** pgvector adds vector search to PostgreSQL. Pinecone is a managed vector service. Weaviate and Qdrant are vector-oriented databases with hosted or self-managed options. Chroma provides an embedding-oriented store. Compare current deployment choices using a workload benchmark, not brand names.

**Example**

```text
Test selective tenant filters, updates, recovery and cost at target load → record trade-offs → choose operational owner
```

**Diagram**

```mermaid
flowchart TD
    N0["Test selective tenant filters, updates, recovery and cost at target load"]
    N1["record trade-offs"]
    N0 --> N1
    N2["choose operational owner"]
    N1 --> N2
```

#### 27. When should you use PostgreSQL with pgvector instead of a dedicated vector database?

**Interview answer.** Prefer pgvector when relational metadata, joins and existing database operations simplify correctness and the workload meets measured latency and ingestion goals. Separate search infrastructure when isolation or scale justifies synchronization costs.

**Example**

```text
Postgres already owns documents and ACLs → benchmark filtered retrieval there → split only if bottleneck warrants it
```

**Diagram**

```mermaid
flowchart TD
    N0["Postgres already owns documents and ACLs"]
    N1["benchmark filtered retrieval there"]
    N0 --> N1
    N2["split only if bottleneck warrants it"]
    N1 --> N2
```

#### 28. How do you scale a vector search system?

**Interview answer.** Estimate vectors, dimensions, update frequency, concurrency and selective-filter distribution. Benchmark exact first, tune ANN, partition carefully, and account for rebuild and failover capacity.

**Example**

```text
Load 10× corpus → evaluate recall at peak concurrent queries → measure index build time and memory too
```

**Diagram**

```mermaid
flowchart TD
    N0["Load 10× corpus"]
    N1["evaluate recall at peak concurrent queries"]
    N0 --> N1
    N2["measure index build time and memory too"]
    N1 --> N2
```

#### 29. How do you isolate documents belonging to different tenants?

**Interview answer.** Derive tenant and entitlements from verified identity and enforce them in the data-access path for every branch, reranker, cache and citation read. Test two tenants with identical document titles.

**Example**

```text
User A asks about handbook → scoped search includes only permitted A documents → link resolver repeats access check
```

**Diagram**

```mermaid
flowchart TD
    N0["User A asks about handbook"]
    N1["scoped search includes only permitted A documents"]
    N0 --> N1
    N2["link resolver repeats access check"]
    N1 --> N2
```

#### 30. How do you delete and re-index vector data?

**Interview answer.** Make revoked or deleted evidence immediately ineligible for reads, invalidate caches and remove derived artifacts under retention policy. Build a shadow index for reindexing and switch only after validation.

**Example**

```text
Delete request → deny old evidence immediately → remove text/vectors and derived caches → verify no scoped reads
```

**Diagram**

```mermaid
flowchart TD
    N0["Delete request"]
    N1["deny old evidence immediately"]
    N0 --> N1
    N2["remove text/vectors and derived caches"]
    N1 --> N2
    N3["verify no scoped reads"]
    N2 --> N3
```

### P0 — RAG fundamentals

#### 31. What is Retrieval-Augmented Generation?

**Interview answer.** RAG retrieves external evidence at inference time and conditions generation on selected passages. Success requires both finding relevant authorized evidence and using it correctly; either stage can fail independently.

**Interviewer follow-up.** A policy assistant gets 12 of 20 refund questions wrong. How would you decide which component to change first?

Freeze the questions, model, prompt and decoding settings. Label the active policy passage for each question, inspect the exact context sent to the model, then rerun the same questions with the labeled passage supplied directly. Suppose eight failures become correct and four persist. Trace the eight through retrieval, reranking and truncation. Inspect the remaining four for missed exceptions, ambiguous labels or unsupported claims. Keep results paired by question so improvements on easy cases cannot hide regressions.

**Example**

```text
Question about opened headphones → find exception → generate answer with grounded citation
```

**Diagram**

```mermaid
flowchart TD
    N0["Question about opened headphones"]
    N1["find exception"]
    N0 --> N1
    N2["generate answer with grounded citation"]
    N1 --> N2
```

#### 32. Why is RAG used?

**Interview answer.** RAG adds access to current, private and attributable facts without retraining a model for each revision. It introduces retrieval and authorization dependencies and cannot guarantee the generated answer follows evidence.

**Example**

```text
Policy changes today → publish revised passage → next eligible query can cite new version
```

**Diagram**

```mermaid
flowchart TD
    N0["Policy changes today"]
    N1["publish revised passage"]
    N0 --> N1
    N2["next eligible query can cite new version"]
    N1 --> N2
```

#### 33. What is the difference between RAG and fine-tuning?

**Interview answer.** RAG changes the evidence in a request. Fine-tuning changes weights or adapters to alter behavior across requests. They can be combined: retrieve today's rule and use a model tuned to summarize policies faithfully.

**Example**

```text
Frequent refund deadline updates → retrieval; consistent extraction format across many inputs → consider fine-tuning
```

**Diagram**

```mermaid
flowchart TD
    N0["Frequent refund deadline updates"]
    N1["retrieval; consistent extraction format across many inputs"]
    N0 --> N1
    N2["consider fine-tuning"]
    N1 --> N2
```

#### 34. What is the difference between RAG and putting an entire document into the prompt?

**Interview answer.** For a short authorized document, supplying the whole thing can be a strong baseline. RAG narrows a larger corpus under context and cost budgets but can omit a decisive exception. Compare both on representative cases.

**Example**

```text
Three-page policy fits easily → test full text first; 200 manuals exceed budget → retrieve and verify relevant sections
```

**Diagram**

```mermaid
flowchart TD
    N0["Three-page policy fits easily"]
    N1["test full text first; 200 manuals exceed budget"]
    N0 --> N1
    N2["retrieve and verify relevant sections"]
    N1 --> N2
```

#### 35. What are the stages of a RAG pipeline?

**Interview answer.** Offline ingestion parses, versions, chunks and indexes. Online processing authenticates, retrieves, reranks, assembles context, generates and validates. Instrument stage boundaries so retrieval failures are distinguishable from generation failures.

**Example**

```text
Upload policy → versioned index → authorized query → evidence set → cited answer
```

**Diagram**

```mermaid
flowchart TD
    N0["Upload policy"]
    N1["versioned index"]
    N0 --> N1
    N2["authorized query"]
    N1 --> N2
    N3["evidence set"]
    N2 --> N3
    N4["cited answer"]
    N3 --> N4
```

#### 36. What is document ingestion?

**Interview answer.** Ingestion turns source objects into searchable, versioned evidence. It includes validation, parsing, normalization, metadata, ACL propagation and idempotent persistence. An upload acknowledgment need not mean searchable yet.

**Example**

```text
Upload accepted with job ID → worker indexes chunks → activate revision → status becomes searchable
```

**Diagram**

```mermaid
flowchart TD
    N0["Upload accepted with job ID"]
    N1["worker indexes chunks"]
    N0 --> N1
    N2["activate revision"]
    N1 --> N2
    N3["status becomes searchable"]
    N2 --> N3
```

#### 37. What is chunking?

**Interview answer.** Chunking chooses the retrieval unit. Small passages improve precision but can sever conditions from conclusions; large passages preserve context but dilute relevance and consume prompt space.

**Example**

```text
Rule ends page 1, exception starts page 2 → attach heading and linked exception instead of splitting solely on page number
```

**Diagram**

```mermaid
flowchart TD
    N0["Rule ends page 1, exception starts page 2"]
    N1["attach heading and linked exception instead of splitting solely on page number"]
    N0 --> N1
```

#### 38. What is chunk overlap?

**Interview answer.** Overlap repeats a boundary region between adjacent chunks to preserve local continuity. It increases vector count and can crowd out diverse evidence. Deduplicate near-identical hits before prompt assembly.

**Example**

```text
1000 tokens, window 200, stride 150 → seven windows if retaining the final partial window
```

**Diagram**

```mermaid
flowchart TD
    N0["1000 tokens, window 200, stride 150"]
    N1["seven windows if retaining the final partial window"]
    N0 --> N1
```

#### 39. How do you determine an appropriate chunk size?

**Interview answer.** Tune chunk size against labeled questions and an equal context budget. Measure answer-bearing-span recall, citation support and cost. Prefer semantic structure such as a complete clause or table row with header.

**Example**

```text
Compare 200-token versus 500-token windows → same 1200-token evidence budget → inspect split exceptions
```

**Diagram**

```mermaid
flowchart TD
    N0["Compare 200-token versus 500-token windows"]
    N1["same 1200-token evidence budget"]
    N0 --> N1
    N2["inspect split exceptions"]
    N1 --> N2
```

#### 40. What is recursive chunking?

**Interview answer.** Recursive splitting tries structurally meaningful separators in order, then falls back to smaller units to satisfy a maximum size. Preserve offsets through normalization so citations remain resolvable.

**Example**

```text
Document → headings → paragraphs → sentences → token-bound fallback
```

**Diagram**

```mermaid
flowchart TD
    N0["Document"]
    N1["headings"]
    N0 --> N1
    N2["paragraphs"]
    N1 --> N2
    N3["sentences"]
    N2 --> N3
    N4["token-bound fallback"]
    N3 --> N4
```

#### 41. What is semantic chunking?

**Interview answer.** Semantic chunking estimates topic boundaries, often by adjacent-segment representation changes. It can preserve coherence but thresholds and preprocessing require evaluation. Legal exceptions can appear after an apparent topic shift.

**Example**

```text
Paragraph shifts from general returns to opened items → inspect whether split leaves rule and exception linked
```

**Diagram**

```mermaid
flowchart TD
    N0["Paragraph shifts from general returns to opened items"]
    N1["inspect whether split leaves rule and exception linked"]
    N0 --> N1
```

#### 42. What is top-K retrieval?

**Interview answer.** Top-K retrieval selects a candidate pool size. Increasing K can improve recall but adds latency, duplicates and prompt distraction. Distinguish candidate K from the smaller number of passages finally supplied.

**Example**

```text
Retrieve 30 candidates → rerank 30 → send 4 diverse passages within budget
```

**Diagram**

```mermaid
flowchart TD
    N0["Retrieve 30 candidates"]
    N1["rerank 30"]
    N0 --> N1
    N2["send 4 diverse passages within budget"]
    N1 --> N2
```

#### 43. What is reranking?

**Interview answer.** Reranking applies a more expensive relevance scorer to the first-stage candidate pool. A cross-encoder can jointly inspect query and text, improving fine-grained comparison at cost proportional to candidates scored.

**Example**

```text
Broad search finds 30 → reranker scores rule and exception jointly with question → choose passages
```

**Diagram**

```mermaid
flowchart TD
    N0["Broad search finds 30"]
    N1["reranker scores rule and exception jointly with question"]
    N0 --> N1
    N2["choose passages"]
    N1 --> N2
```

#### 44. How does a reranker improve retrieval?

**Interview answer.** A reranker can demote superficially similar documents and promote an exact conditional match. It cannot recover evidence absent from its input pool. Compare candidate recall and final ranking separately.

**Example**

```text
Exception initially rank 17 of 30 → rerank to 2 → context includes it; absent from 30 → improve retrieval first
```

**Diagram**

```mermaid
flowchart TD
    N0["Exception initially rank 17 of 30"]
    N1["rerank to 2"]
    N0 --> N1
    N2["context includes it; absent from 30"]
    N1 --> N2
    N3["improve retrieval first"]
    N2 --> N3
```

#### 45. How do you generate source citations?

**Interview answer.** Assign immutable source IDs, revision and locators at ingestion. Supply short IDs to the model and resolve them to display links in trusted code after verifying access and support.

**Example**

```text
Generated claim cites P2 → map P2 to active handbook v3 page 9 → highlight supporting clause
```

**Diagram**

```mermaid
flowchart TD
    N0["Generated claim cites P2"]
    N1["map P2 to active handbook v3 page 9"]
    N0 --> N1
    N2["highlight supporting clause"]
    N1 --> N2
```

#### 46. How do you handle questions for which no relevant context exists?

**Interview answer.** Offer an explicit abstention or clarifying question and optionally return verified relevant passages. Raw similarity scores are model- and corpus-dependent; calibrate thresholds on answerable and unanswerable examples.

**Example**

```text
User asks shipping reimbursement but corpus covers eligibility only → state evidence gap → ask for relevant document
```

**Diagram**

```mermaid
flowchart TD
    N0["User asks shipping reimbursement but corpus covers eligibility only"]
    N1["state evidence gap"]
    N0 --> N1
    N2["ask for relevant document"]
    N1 --> N2
```

#### 47. How do you reduce hallucinations in RAG?

**Interview answer.** Improve evidence retrieval, remove obsolete or contradictory passages, constrain claims to sources and verify citations. Keep high-impact decisions in trusted code. Track unsupported claims, not just fluent summaries.

**Example**

```text
P2 allows exchange only → generated cash-refund claim contradicts it → block or revise response
```

**Diagram**

```mermaid
flowchart TD
    N0["P2 allows exchange only"]
    N1["generated cash-refund claim contradicts it"]
    N0 --> N1
    N2["block or revise response"]
    N1 --> N2
```

#### 48. How do you handle large PDF documents?

**Interview answer.** Use background parsing, bounded page batches and persistent source locators. Detect scanned pages, repeating headers, tables and reading-order failures. Preserve page images where visual evidence matters.

**Example**

```text
600-page handbook → checkpoint pages → normalize headers → index sections with page anchors
```

**Diagram**

```mermaid
flowchart TD
    N0["600-page handbook"]
    N1["checkpoint pages"]
    N0 --> N1
    N2["normalize headers"]
    N1 --> N2
    N3["index sections with page anchors"]
    N2 --> N3
```

#### 49. How do you process tables and scanned documents?

**Interview answer.** Extract tables with row and column headers, units, merged cells and footnotes. OCR scans and inspect confidence or layout quality. Evaluate numeric fields and relationships, not just character accuracy.

**Example**

```text
Cell says 7 but header says business days → encode both → citation highlights row plus header
```

**Diagram**

```mermaid
flowchart TD
    N0["Cell says 7 but header says business days"]
    N1["encode both"]
    N0 --> N1
    N2["citation highlights row plus header"]
    N1 --> N2
```

#### 50. How do you handle frequently changing documents?

**Interview answer.** Track document versions and effective dates separately. Build a complete revision before activation and invalidate answer caches. Support historical questions through explicit as-of filtering.

**Example**

```text
Today v3 allows 7 days; last year v2 allowed 30 → query date selects eligible revision
```

**Diagram**

```mermaid
flowchart TD
    N0["Today v3 allows 7 days; last year v2 allowed 30"]
    N1["query date selects eligible revision"]
    N0 --> N1
```

#### 51. How do you prevent duplicate document ingestion?

**Interview answer.** Use tenant-scoped source identity, source version/hash and pipeline version as the ingestion key. Insert under a uniqueness constraint and use deterministic chunk IDs. Content equality alone must not merge different ACLs.

**Example**

```text
Same upload retried after timeout → unique job recognized → existing revision reused
```

**Diagram**

```mermaid
flowchart TD
    N0["Same upload retried after timeout"]
    N1["unique job recognized"]
    N0 --> N1
    N2["existing revision reused"]
    N1 --> N2
```

#### 52. How do you evaluate retrieval quality?

**Interview answer.** Create labeled query-to-evidence judgments. Measure recall@K, reciprocal rank, precision or graded nDCG and evaluate slices. A single relevant hit is insufficient when a question needs both rule and exception.

**Example**

```text
Two required passages; top 5 contains only rule → recall 1/2 → inspect missing exception
```

**Diagram**

```mermaid
flowchart TD
    N0["Two required passages; top 5 contains only rule"]
    N1["recall 1/2"]
    N0 --> N1
    N2["inspect missing exception"]
    N1 --> N2
```

#### 53. How do you evaluate the generated response?

**Interview answer.** Evaluate claim correctness, support, completeness, abstention and citation resolution. Measure retrieval separately and use human-review calibration for model judges. Include cost and latency per successful answer.

**Example**

```text
Answer cites real page but misses exception → passes link check → fails completeness and correctness
```

**Diagram**

```mermaid
flowchart TD
    N0["Answer cites real page but misses exception"]
    N1["passes link check"]
    N0 --> N1
    N2["fails completeness and correctness"]
    N1 --> N2
```

#### 54. What are the limitations of RAG?

**Interview answer.** RAG depends on corpus coverage, parsing, permissions, search and model behavior. It cannot supply absent facts or guarantee globally exhaustive answers with small top-K. Some aggregate questions need a database query.

**Example**

```text
“How many orders were refunded?” → sampled retrieved tickets cannot establish exact count → use authorized aggregate query
```

**Diagram**

```mermaid
flowchart TD
    N0["“How many orders were refunded?”"]
    N1["sampled retrieved tickets cannot establish exact count"]
    N0 --> N1
    N2["use authorized aggregate query"]
    N1 --> N2
```

### P1 — Advanced RAG

#### 55. What is BM25?

**Interview answer.** BM25 is a lexical ranking function using term rarity, saturating term frequency and document length normalization. It excels at identifiers and rare exact terms but struggles with unrelated wording.

**Example**

```text
EX-17 appears rarely → matching clause scores well even if dense search blurs the identifier
```

**Diagram**

```mermaid
flowchart TD
    N0["EX-17 appears rarely"]
    N1["matching clause scores well even if dense search blurs the identifier"]
    N0 --> N1
```

#### 56. How do you combine keyword and vector search?

**Interview answer.** Retrieve independently under identical scope, union by stable ID and fuse using rank-based or calibrated scoring. Raw BM25 and cosine scales are not directly comparable.

**Example**

```text
Lexical ranks P2 first; dense ranks P2 fourth → combine ranks → rerank union
```

**Diagram**

```mermaid
flowchart TD
    N0["Lexical ranks P2 first; dense ranks P2 fourth"]
    N1["combine ranks"]
    N0 --> N1
    N2["rerank union"]
    N1 --> N2
```

#### 57. What is Reciprocal Rank Fusion?

**Interview answer.** RRF sums reciprocal shifted ranks across lists; missing documents contribute zero from that list. The rank constant moderates how much the top position dominates. It avoids calibrating incompatible raw scores.

**Example**

```text
k=60; ranks 1 and 4 → score 1/61 + 1/64 ≈ 0.0320
```

**Diagram**

```mermaid
flowchart TD
    N0["k=60; ranks 1 and 4"]
    N1["score 1/61 + 1/64 ≈ 0.0320"]
    N0 --> N1
```

#### 58. What is query rewriting?

**Interview answer.** Query rewriting resolves conversational references or vocabulary mismatch before retrieval. Preserve exact identifiers, negation and temporal constraints and log the original alongside the rewrite.

**Example**

```text
“And opened ones?” after headphone question → “opened headphone return eligibility” → keep original for evaluation
```

**Diagram**

```mermaid
flowchart TD
    N0["“And opened ones?” after headphone question"]
    N1["“opened headphone return eligibility”"]
    N0 --> N1
    N2["keep original for evaluation"]
    N1 --> N2
```

#### 59. What is multi-query retrieval?

**Interview answer.** Generate a small set of complementary queries, search each and combine evidence. More searches can boost recall and also increase cost and irrelevant candidates. Bound branches and measure marginal benefit.

**Example**

```text
Search “headphone return” plus “opened audio hygiene exception” → deduplicate union → rerank once
```

**Diagram**

```mermaid
flowchart TD
    N0["Search “headphone return” plus “opened audio hygiene exception”"]
    N1["deduplicate union"]
    N0 --> N1
    N2["rerank once"]
    N1 --> N2
```

#### 60. What is hypothetical document embedding (HyDE)?

**Interview answer.** HyDE generates a hypothetical answer-like document and embeds it as a retrieval query. It can bridge vocabulary differences, but its invented text is never authoritative evidence. Ground the final answer only in retrieved originals.

**Example**

```text
Generate hypothetical defect-exchange explanation → search by its embedding → cite verified handbook passage
```

**Diagram**

```mermaid
flowchart TD
    N0["Generate hypothetical defect-exchange explanation"]
    N1["search by its embedding"]
    N0 --> N1
    N2["cite verified handbook passage"]
    N1 --> N2
```

#### 61. What is parent-child retrieval?

**Interview answer.** Index small child passages and return enough parent context to interpret each hit. Preserve child IDs and exact spans for citation; cap parent expansion so one document cannot consume all context.

**Example**

```text
Exact exception line matches → expand enclosing policy section → retain original line locator
```

**Diagram**

```mermaid
flowchart TD
    N0["Exact exception line matches"]
    N1["expand enclosing policy section"]
    N0 --> N1
    N2["retain original line locator"]
    N1 --> N2
```

#### 62. What is contextual retrieval?

**Interview answer.** Attach concise document or section context to chunks before indexing so isolated passages retain meaning. Verify generated prefixes against the source and avoid citing synthetic prefixes as facts.

**Example**

```text
“Within seven days” plus section context “Defective audio devices” → searchable unit preserves scope
```

**Diagram**

```mermaid
flowchart TD
    N0["“Within seven days” plus section context “Defective audio devices”"]
    N1["searchable unit preserves scope"]
    N0 --> N1
```

#### 63. What is query decomposition?

**Interview answer.** Break a compound question into independently verifiable subquestions and combine results. Keep unresolved parts visible; a correct partial answer cannot justify filling the rest by guesswork.

**Example**

```text
“Can I exchange it and who pays shipping?” → retrieve eligibility and shipping separately → abstain on missing shipping rule
```

**Diagram**

```mermaid
flowchart TD
    N0["“Can I exchange it and who pays shipping?”"]
    N1["retrieve eligibility and shipping separately"]
    N0 --> N1
    N2["abstain on missing shipping rule"]
    N1 --> N2
```

#### 64. What is agentic RAG?

**Interview answer.** Agentic RAG allows controlled iterative choices such as rewriting, retrieving another source or requesting clarification. Bound steps, time, permissions and spend. First compare with a deterministic pipeline.

**Example**

```text
First search lacks exception → one permitted focused search → answer or abstain at step limit
```

**Diagram**

```mermaid
flowchart TD
    N0["First search lacks exception"]
    N1["one permitted focused search"]
    N0 --> N1
    N2["answer or abstain at step limit"]
    N1 --> N2
```

#### 65. What is GraphRAG?

**Interview answer.** GraphRAG uses entities and relationships or graph-derived summaries to retrieve evidence across linked records. Graph construction can invent or stale relationships, so retain provenance and evaluate multi-hop benefit.

**Example**

```text
Supplier linked to component linked to recalled product → traverse edges → verify original records before answering
```

**Diagram**

```mermaid
flowchart TD
    N0["Supplier linked to component linked to recalled product"]
    N1["traverse edges"]
    N0 --> N1
    N2["verify original records before answering"]
    N1 --> N2
```

#### 66. What is hierarchical retrieval?

**Interview answer.** Retrieve at multiple levels of granularity, for example manual, section then clause. Early routing mistakes can exclude the answer, so compare with a flat baseline or allow multiple candidate branches.

**Example**

```text
Choose relevant regional manuals → search their policy sections → retrieve exact paragraphs
```

**Diagram**

```mermaid
flowchart TD
    N0["Choose relevant regional manuals"]
    N1["search their policy sections"]
    N0 --> N1
    N2["retrieve exact paragraphs"]
    N1 --> N2
```

#### 67. How do you handle conflicting retrieved information?

**Interview answer.** Resolve applicability using authoritative source ownership, revision, effective date, jurisdiction and scope. If two equally applicable approved sources conflict, surface both and escalate rather than silently averaging them.

**Example**

```text
General returns allow 30 days; current specific clause excludes opened audio → cite both and explain precedence
```

**Diagram**

```mermaid
flowchart TD
    N0["General returns allow 30 days; current specific clause excludes opened audio"]
    N1["cite both and explain precedence"]
    N0 --> N1
```

#### 68. How do you optimize RAG latency?

**Interview answer.** Break latency into auth, embedding, candidate search, reranking, prompt prefill and generation. Parallelize independent searches, bound candidate counts and cache only safe reusable work. Compare p95 and answer quality together.

**Example**

```text
Reranker dominates TTFT → score 20 instead of 60 candidates → verify exception recall before release
```

**Diagram**

```mermaid
flowchart TD
    N0["Reranker dominates TTFT"]
    N1["score 20 instead of 60 candidates"]
    N0 --> N1
    N2["verify exception recall before release"]
    N1 --> N2
```

#### 69. How do you measure retrieval recall?

**Interview answer.** For each query divide distinct relevant items retrieved by total labeled relevant items, then specify aggregation. Hit rate measures whether any relevant result appears and can conceal incomplete evidence.

**Example**

```text
Relevant set {rule,exception}; top 3 {rule,shipping,fees} → recall 0.5, hit rate 1
```

**Diagram**

```mermaid
flowchart TD
    N0["Relevant set {rule,exception}; top 3 {rule,shipping,fees}"]
    N1["recall 0.5, hit rate 1"]
    N0 --> N1
```

#### 70. How do you prevent unauthorized document retrieval?

**Interview answer.** Derive authorization scope from a trusted principal; enforce it in every retrieval path, expansion, cache and citation read. On revocation fail closed even if vectors still exist. Do not send unauthorized candidates to model or reranker.

**Example**

```text
Group membership removed → next request rechecks permissions → old cache and direct source link cannot bypass denial
```

**Diagram**

```mermaid
flowchart TD
    N0["Group membership removed"]
    N1["next request rechecks permissions"]
    N0 --> N1
    N2["old cache and direct source link cannot bypass denial"]
    N1 --> N2
```

#### 71. How do you version your RAG pipeline?

**Interview answer.** Record corpus snapshot, parser and chunker, encoder, metric/index settings, query transform, ranker, prompt and generator. Keep release manifests and request traces with privacy-safe identifiers.

**Example**

```text
Answer regression after release → replay query on old snapshot and new ranker independently → isolate changed stage
```

**Diagram**

```mermaid
flowchart TD
    N0["Answer regression after release"]
    N1["replay query on old snapshot and new ranker independently"]
    N0 --> N1
    N2["isolate changed stage"]
    N1 --> N2
```

#### 72. How do you evaluate a new embedding model before switching?

**Interview answer.** Build a parallel index under the new encoder and matching query encoder. Run paired evaluation with fixed corpus/ACLs, compare slices and costs, shadow traffic, then switch versions atomically with rollback.

**Example**

```text
Encoder B improves average retrieval but loses product-code queries → retain hybrid baseline or reject migration
```

**Diagram**

```mermaid
flowchart TD
    N0["Encoder B improves average retrieval but loses product-code queries"]
    N1["retain hybrid baseline or reject migration"]
    N0 --> N1
```

### Practical RAG assignments

#### 73. P0 — Generate embeddings.

**Interview answer.** Send normalized source passages in bounded batches to the configured document encoder. Verify each result's index, finite coordinates and expected dimension before committing metadata. Keep query/document prefixes aligned with the model contract.

**Example**

```ts
if (vector.length !== expectedDims || !vector.every(Number.isFinite)) throw new Error("Invalid embedding");
```

**Diagram**

```mermaid
flowchart TD
    N0["Embed batch"]
    N1["align results to chunk IDs"]
    N0 --> N1
    N2["validate and store"]
    N1 --> N2
```

#### 74. P0 — Store embeddings in pgvector.

**Interview answer.** Use a vector dimension fixed for one encoder version. Store tenant, document revision, source locator and active state. Choose an index operator class matching the distance in the query.

**Example**

```sql
CREATE EXTENSION IF NOT EXISTS vector;
CREATE TABLE demo_chunks (tenant_id bigint NOT NULL, id text NOT NULL, embedding vector(3) NOT NULL, PRIMARY KEY (tenant_id,id));
```

**Diagram**

```mermaid
flowchart TD
    N0["Create extension"]
    N1["declare dimension"]
    N0 --> N1
    N2["store matching vectors"]
    N1 --> N2
```

#### 75. P0 — Perform semantic search.

**Interview answer.** Encode a question with the paired encoder, then order eligible rows by distance. Return scores and source links for diagnosis. Three dimensions here keep the demonstration hand-checkable.

**Example**

```sql
SELECT id, embedding <=> $2::vector AS distance FROM demo_chunks WHERE tenant_id=$1 ORDER BY embedding <=> $2::vector LIMIT 5;
```

**Diagram**

```mermaid
flowchart TD
    N0["Bind verified tenant and query vector"]
    N1["distance order"]
    N0 --> N1
    N2["inspect evidence"]
    N1 --> N2
```

#### 76. P0 — Build a document ingestion pipeline.

**Interview answer.** Use durable jobs with checkpointing and stable IDs. Keep the old revision active until all expected chunks of the new one have valid embeddings and metadata. Report incomplete jobs visibly.

**Example**

```text
accepted → parsed → embedded → verified → active; failed job retains diagnostic and can resume
```

**Diagram**

```mermaid
flowchart TD
    N0["Upload job"]
    N1["staged revision"]
    N0 --> N1
    N2["atomic activation"]
    N1 --> N2
```

#### 77. P0 — Implement different chunking strategies.

**Interview answer.** Compare fixed windows, paragraph-aware and heading-aware chunks on the same documents. Store span offsets and keep budgets constant. Include cases where decisive footnotes are distant from general rules.

**Example**

```text
Variant A: 200 tokens plus 40 overlap. Variant B: section and clause boundaries with 250-token cap. Compare support at equal prompt budget.
```

**Diagram**

```mermaid
flowchart TD
    N0["Build variants"]
    N1["replay labeled queries"]
    N0 --> N1
    N2["inspect span coverage"]
    N1 --> N2
```

#### 78. P0 — Build a PDF question-answering system.

**Interview answer.** Parse or OCR pages, retain revision and coordinates, then retrieve and cite exact evidence. Test questions requiring a table header, footnote and a scanned page. Open the cited page while reviewing the answer.

**Example**

```text
PDF page 8 table row: Audio / opened / exchange only → retrieve row with headers → cite page and region
```

**Diagram**

```mermaid
flowchart TD
    N0["Parse layout"]
    N1["search authorized passages"]
    N0 --> N1
    N2["answer with page link"]
    N1 --> N2
```

#### 79. P0 — Generate citations linked to original documents.

**Interview answer.** Map short IDs supplied in the prompt to trusted source anchors. Resolve only IDs present in that request, then recheck access when opening the original document. Avoid model-constructed file URLs.

**Example**

```ts
const anchor = requestEvidence.get(citedId);
if (!anchor) throw new Error("Citation outside evidence");
```

**Diagram**

```mermaid
flowchart TD
    N0["Model returns short ID"]
    N1["server resolves source and version"]
    N0 --> N1
    N2["access-checked link"]
    N1 --> N2
```

#### 80. P0 — Implement tenant-aware retrieval.

**Interview answer.** Authorize at request time and enforce scope in storage as defense in depth. Tenant filtering alone is insufficient when members within a tenant have different document permissions.

**Example**

```sql
SELECT c.id FROM chunks c WHERE c.tenant_id=$1 AND EXISTS (SELECT 1 FROM document_grants g WHERE g.document_id=c.document_id AND g.tenant_id=c.tenant_id AND g.principal_id=$2) ORDER BY c.embedding <=> $3::vector LIMIT 8;
```

**Diagram**

```mermaid
flowchart TD
    N0["Verified principal"]
    N1["tenant and document grant"]
    N0 --> N1
    N2["rank scoped evidence"]
    N1 --> N2
```

#### 81. P0 — Implement incremental document updates.

**Interview answer.** Use content digests plus pipeline version to reuse unchanged embeddings and rebuild changed passages. Publish a manifest so deleted sections do not linger as active candidates.

**Example**

```text
Revision 8 deletes paragraph C → stage A and B → switch active manifest → purge old C and invalidate dependent answers
```

**Diagram**

```mermaid
flowchart TD
    N0["Diff revisions"]
    N1["embed changed passages"]
    N0 --> N1
    N2["atomic switch"]
    N1 --> N2
```

#### 82. P1 — Implement hybrid search.

**Interview answer.** Run lexical and vector searches under the same permission scope, union candidates, fuse ranks and log both component rankings. Evaluate exact-code and paraphrase slices independently.

**Example**

```ts
const score = ranks.reduce((sum, rank) => sum + 1 / (60 + rank), 0); // One-based ranks in lists containing this ID.
```

**Diagram**

```mermaid
flowchart TD
    N0["Parallel candidate lists"]
    N1["fuse by stable ID"]
    N0 --> N1
    N2["rank union"]
    N1 --> N2
```

#### 83. P1 — Add a reranker.

**Interview answer.** Score question-passage pairs only after permission checks and bounded candidate retrieval. Keep source IDs unchanged so reranking cannot break citations. Compare with original ordering at equal final K.

**Example**

```text
Candidate set of 20 includes exception at rank 14 → rerank 20 → assemble top 4 → record whether exception survived
```

**Diagram**

```mermaid
flowchart TD
    N0["Eligible candidates"]
    N1["pairwise relevance scorer"]
    N0 --> N1
    N2["final evidence"]
    N1 --> N2
```

#### 84. P0 — Evaluate chunking and retrieval strategies.

**Interview answer.** Use immutable labels tied to source spans rather than chunk IDs alone, since chunk IDs change across strategies. Measure relevant-span coverage and final support under the same token budget.

**Example**

```text
Gold span = handbook v3 page 7 clause 2 → map retrieved chunks to span overlaps → score required clauses covered
```

**Diagram**

```mermaid
flowchart TD
    N0["Source-span labels"]
    N1["compare retrieval variants"]
    N0 --> N1
    N2["decide from paired outcomes"]
    N1 --> N2
```

#### 85. P1 — Implement query rewriting.

**Interview answer.** Resolve references while retaining hard constraints. Run original and rewritten searches together if the rewrite might lose a product code or negation. Evaluate query drift explicitly.

**Example**

```text
Original: “Does EX-17 apply if NOT defective?” → rewrite must keep EX-17 and absence of defect → compare candidate evidence
```

**Diagram**

```mermaid
flowchart TD
    N0["History plus question"]
    N1["bounded rewrite"]
    N0 --> N1
    N2["validate retained constraints"]
    N1 --> N2
```

#### 86. P1 — Build an agentic RAG workflow.

**Interview answer.** Implement a bounded state machine with typed retrieval actions, explicit stop conditions, permission checks and an auditable trace. Evaluate its improvement against the additional searches and latency.

**Example**

```ts
type NextStep = { kind: "retrieve"; query: string } | { kind: "clarify"; question: string } | { kind: "finish" };
```

**Diagram**

```mermaid
flowchart TD
    N0["Evaluate evidence gap"]
    N1["permitted lookup within budget"]
    N0 --> N1
    N2["answer, clarify or abstain"]
    N1 --> N2
```

## Technical references

- For pgvector distance operators, index operator classes, filtered ANN search and tuning, see the [pgvector reference](https://github.com/pgvector/pgvector).
- For the original retrieval-augmented generation research formulation, see [Lewis et al.](https://arxiv.org/abs/2005.11401).
- For hypothetical document embeddings, see [Gao et al.](https://arxiv.org/abs/2212.10496).
- For an implementation of contextualized chunks and the distinction between contextual embeddings and contextual BM25, see [Contextual Retrieval](https://www.anthropic.com/engineering/contextual-retrieval).
