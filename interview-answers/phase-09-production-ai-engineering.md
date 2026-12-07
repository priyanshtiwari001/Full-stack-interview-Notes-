# Phase 9 — Production AI engineering

## Live release review — Should the new assistant ship?

The worked numbers below are fictional. Two versions answer the same 100 support questions. The candidate fixes nine wrong baseline answers and breaks five previously correct ones. Its net gain is four correct answers. Ask which five regressed before declaring a winner: losing exact formatting and disclosing a restricted passage have very different consequences. A permission failure blocks release even if the average improves.

Suppose the baseline costs $4 for 80 supported outcomes and the candidate costs $5.04 for 84. Cost per supported outcome rises from $0.05 to $0.06, or 20%. If the latency target is 1.5 seconds at p95 and the candidate takes 1.8 seconds, it also misses the latency gate. Evaluate a smaller candidate pool or route the expensive path selectively, then repeat the same paired suite.

**Interviewer follow-up.** The candidate cites the correct document more often, but customers reopen more tickets. Check whether citations support the particular claim, whether an exception disappeared during prompt packing, and whether users can actually open the cited revision. Reopen rate is delayed and can change with customer mix; investigate matched cohorts and traces before attributing it to the model.

## Live incident — Separate disclosure from a ranking error

Tenant A sees an excerpt from B. First stop the affected exposure and restrict access to incident evidence. Replay with synthetic tenants that share document titles and local IDs. Check candidate retrieval, reranking input, cache hits, follow-up history and link resolution independently. A clean final answer does not undo sending a private snippet to an unauthorized external reranker. Before restoring the path, test revocation after cache fill and after a conversation has already stored an answer.

## Live evaluation exercise — Compute three metrics before choosing a fix

For Q1 the required passages are A and B; the top three are X, A, Y. For Q2 the required passage is C; the top three are C, Z, W. Macro recall@3 is (1/2 + 1)/2 = 0.75. Mean precision@3 is (1/3 + 1/3)/2 = 1/3. MRR is (1/2 + 1)/2 = 0.75. Any-hit rate is 100%, yet Q1 lacks half its required evidence. If B is the exception that reverses the answer, investigate candidate recall and final evidence coverage rather than celebrating hit rate.

### P0 — Evaluation

#### 1. What is LLM evaluation?

**Answer.** Evaluate the behavior users actually depend on under representative inputs, versions and constraints. Split measurable contracts such as schema validity from judgments such as whether a policy explanation is complete.

**Example**

```text
Correct answer, supported claims, no permission violation and acceptable latency → report each independently
```

**Diagram**

```mermaid
flowchart TD
    N0["Correct answer, supported claims, no permission violation and acceptable latency"]
    N1["report each independently"]
    N0 --> N1
```

#### 2. Why is traditional exact-match testing insufficient for many AI responses?

**Answer.** Many strings can express the same correct answer. Compare structured fields exactly where required and use claim-level or rubric-based checks for prose.

**Example**

```text
“Exchange only for defects” and “A defect is required for exchange” differ as strings → same remedy and condition
```

**Diagram**

```mermaid
flowchart TD
    N0["“Exchange only for defects” and “A defect is required for exchange” differ as strings"]
    N1["same remedy and condition"]
    N0 --> N1
```

#### 3. What is a golden evaluation dataset?

**Answer.** A golden set is a curated collection of inputs, expected evidence and acceptance criteria. Record provenance, relevant policy version and ambiguity. Protect a held-out portion from prompt tuning.

**Example**

```text
Headphone exception case → expected P2 and no refund promise → adjudicated reference
```

**Diagram**

```mermaid
flowchart TD
    N0["Headphone exception case"]
    N1["expected P2 and no refund promise"]
    N0 --> N1
    N2["adjudicated reference"]
    N1 --> N2
```

#### 4. What is offline versus online evaluation?

**Answer.** Offline evaluation replays known cases before release. Online evaluation observes real outcomes under live traffic, often with delayed or confounded labels. Use both because neither covers every failure.

**Example**

```text
Offline suite passes → limited canary → monitor reopened support cases and cost
```

**Diagram**

```mermaid
flowchart TD
    N0["Offline suite passes"]
    N1["limited canary"]
    N0 --> N1
    N2["monitor reopened support cases and cost"]
    N1 --> N2
```

#### 5. What is human evaluation?

**Answer.** Use trained reviewers with an explicit rubric and blinded candidate identity. Measure agreement and adjudicate disagreement rather than averaging fundamentally different interpretations.

**Example**

```text
Two reviewers disagree whether exchange implied defect → clarify rubric → relabel affected cases
```

**Diagram**

```mermaid
flowchart TD
    N0["Two reviewers disagree whether exchange implied defect"]
    N1["clarify rubric"]
    N0 --> N1
    N2["relabel affected cases"]
    N1 --> N2
```

#### 6. What is LLM-as-a-judge?

**Answer.** A judge model scores outputs against defined evidence and criteria. Calibrate it against human-reviewed cases and version its prompt and model. Use deterministic checks first for IDs, schema and permission invariants.

**Example**

```text
Judge receives question, P2 and answer → labels each claim supported or contradicted → sample for human audit
```

**Diagram**

```mermaid
flowchart TD
    N0["Judge receives question, P2 and answer"]
    N1["labels each claim supported or contradicted"]
    N0 --> N1
    N2["sample for human audit"]
    N1 --> N2
```

#### 7. What are the limitations of LLM judges?

**Answer.** Judges can favor verbosity, position or familiar style and share factual errors with the candidate model. Randomize ordering, test swapped comparisons and evaluate judge accuracy on hard negatives.

**Interviewer follow-up.** Your judge prefers the new answer in 70 of 100 pairs. When would you distrust that result?

Blind model identity and repeat with answer order swapped. If 25 pairs flip preference, inspect those pairs with human reviewers using the same rubric. Report stable wins, losses, ties and flips separately. Check critical policy errors even among stable wins because two consistently applied judgments can share the same factual mistake.

**Example**

```text
Long confident wrong answer beats concise correct one → inspect human disagreements → revise or discard judge
```

**Diagram**

```mermaid
flowchart TD
    N0["Long confident wrong answer beats concise correct one"]
    N1["inspect human disagreements"]
    N0 --> N1
    N2["revise or discard judge"]
    N1 --> N2
```

#### 8. What is groundedness?

**Answer.** Groundedness asks whether factual claims can be traced to the supplied evidence. A claim can be true in the world yet unsupported by the documents shown to the model.

**Example**

```text
Shipping is free asserted with no shipping passage → unsupported even if policy elsewhere happens to agree
```

**Diagram**

```mermaid
flowchart TD
    N0["Shipping is free asserted with no shipping passage"]
    N1["unsupported even if policy elsewhere happens to agree"]
    N0 --> N1
```

#### 9. What is faithfulness?

**Answer.** Faithfulness evaluates preservation of the source meaning, including conditions, negation and scope. Terminology overlaps with groundedness; document the operational rubric used by your team.

**Example**

```text
Source says unopened items only → summary drops unopened → meaning changed
```

**Diagram**

```mermaid
flowchart TD
    N0["Source says unopened items only"]
    N1["summary drops unopened"]
    N0 --> N1
    N2["meaning changed"]
    N1 --> N2
```

#### 10. What is answer relevance?

**Answer.** Answer relevance measures whether the response addresses the actual request. A faithful quotation can still leave the user's question unanswered.

**Example**

```text
Customer asks who pays postage → assistant quotes return window → grounded but irrelevant
```

**Diagram**

```mermaid
flowchart TD
    N0["Customer asks who pays postage"]
    N1["assistant quotes return window"]
    N0 --> N1
    N2["grounded but irrelevant"]
    N1 --> N2
```

#### 11. What is context relevance?

**Answer.** Context relevance measures whether retrieved or supplied passages help solve the question. Label decisive evidence separately from merely related topic text.

**Example**

```text
Four passages mention headphones → only one defines opened-item remedy → distinguish topical from decisive
```

**Diagram**

```mermaid
flowchart TD
    N0["Four passages mention headphones"]
    N1["only one defines opened-item remedy"]
    N0 --> N1
    N2["distinguish topical from decisive"]
    N1 --> N2
```

#### 12. What is retrieval precision?

**Answer.** Retrieval precision is the fraction of retrieved items judged relevant. Specify K, unit and duplicate treatment. High precision alone can hide a missing required exception.

**Example**

```text
Three passages returned and two relevant → precision 2/3
```

**Diagram**

```mermaid
flowchart TD
    N0["Three passages returned and two relevant"]
    N1["precision 2/3"]
    N0 --> N1
```

#### 13. What is retrieval recall?

**Answer.** Retrieval recall measures the fraction of all labeled relevant items that were retrieved. Incomplete labels can make a good novel result look irrelevant; periodically refresh judgments.

**Example**

```text
Four required source spans → retrieve three distinct spans → recall 3/4
```

**Diagram**

```mermaid
flowchart TD
    N0["Four required source spans"]
    N1["retrieve three distinct spans"]
    N0 --> N1
    N2["recall 3/4"]
    N1 --> N2
```

#### 14. What is Recall@K?

**Answer.** Recall@K uses only the first K ranked items. Define how queries with zero relevant items are evaluated and separate abstention tests. Do not confuse recall with any-hit success.

**Example**

```text
Two relevant spans at ranks 1 and 8 → recall@5 is 1/2 and recall@8 is 1
```

**Diagram**

```mermaid
flowchart TD
    N0["Two relevant spans at ranks 1 and 8"]
    N1["recall@5 is 1/2 and recall@8 is 1"]
    N0 --> N1
```

#### 15. What are MRR and NDCG?

**Answer.** MRR averages the reciprocal rank of the first relevant result. NDCG discounts lower ranks and normalizes by the ideal ordering, supporting graded relevance. MRR can hide missing secondary evidence.

**Example**

```text
First relevant ranks 1 and 4 across two queries → MRR equals (1+0.25)/2 = 0.625
```

**Diagram**

```mermaid
flowchart TD
    N0["First relevant ranks 1 and 4 across two queries"]
    N1["MRR equals (1+0.25)/2 = 0.625"]
    N0 --> N1
```

#### 16. How do you evaluate a RAG pipeline?

**Answer.** Evaluate extraction, authorization, retrieval, reranking, prompt packing and final answer separately. An oracle-evidence test supplies known passages to isolate generation failures.

**Example**

```text
Gold evidence missing from index → parsing issue; present in candidates but absent from prompt → ranking or budget issue
```

**Diagram**

```mermaid
flowchart TD
    N0["Gold evidence missing from index"]
    N1["parsing issue; present in candidates but absent from prompt"]
    N0 --> N1
    N2["ranking or budget issue"]
    N1 --> N2
```

#### 17. How do you detect hallucinations?

**Answer.** Break the answer into atomic claims, compare each with trusted evidence and label supported, contradicted or unsupported. Track high-impact errors separately; model judgments require calibration.

**Example**

```text
“30-day cash refund” → test deadline, remedy and eligibility conditions against active policy
```

**Diagram**

```mermaid
flowchart TD
    N0["“30-day cash refund”"]
    N1["test deadline, remedy and eligibility conditions against active policy"]
    N0 --> N1
```

#### 18. How do you evaluate citation correctness?

**Answer.** Check that the ID resolves, the user may access that revision, the cited span supports the adjacent claim and all material claims have citations. Link existence alone proves little.

**Example**

```text
P2 exists but describes exchanges → citation cannot support a cash-refund promise
```

**Diagram**

```mermaid
flowchart TD
    N0["P2 exists but describes exchanges"]
    N1["citation cannot support a cash-refund promise"]
    N0 --> N1
```

#### 19. How do you compare two prompts?

**Answer.** Change the prompt while holding model, corpus, inputs and sampling policy constant. Use paired case-level outcomes and inspect regressions by slice, with repeated generations where stochastic variation matters.

**Example**

```text
Prompt B gains five easy cases and loses two mandatory exceptions → inspect risk before promotion
```

**Diagram**

```mermaid
flowchart TD
    N0["Prompt B gains five easy cases and loses two mandatory exceptions"]
    N1["inspect risk before promotion"]
    N0 --> N1
```

#### 20. How do you compare two models?

**Answer.** Compare the same task contract, evidence and output budget, preserving each provider's supported settings. Record quality, incomplete responses, cost and latency under representative concurrency.

**Example**

```text
Model B has higher answer score but doubles first-visible-text latency → check service objective
```

**Diagram**

```mermaid
flowchart TD
    N0["Model B has higher answer score but doubles first-visible-text latency"]
    N1["check service objective"]
    N0 --> N1
```

#### 21. How do you detect quality regressions?

**Answer.** Version the full pipeline and replay stable sentinel cases plus rotating recent cases. Gate hard invariants independently of aggregate quality and alert on statistically and operationally meaningful changes.

**Example**

```text
Average score unchanged → cross-language exception recall drops → hold rollout
```

**Diagram**

```mermaid
flowchart TD
    N0["Average score unchanged"]
    N1["cross-language exception recall drops"]
    N0 --> N1
    N2["hold rollout"]
    N1 --> N2
```

#### 22. How do you evaluate agent task completion?

**Answer.** Evaluate user goal completion and final external state. Distinguish a justified clarification from failure and detect duplicate or forbidden effects. A polished message is insufficient proof of completion.

**Example**

```text
Customer requested one exchange → one durable receipt and correct item → task success
```

**Diagram**

```mermaid
flowchart TD
    N0["Customer requested one exchange"]
    N1["one durable receipt and correct item"]
    N0 --> N1
    N2["task success"]
    N1 --> N2
```

#### 23. How do you evaluate tool-selection accuracy?

**Answer.** Score choices against acceptable actions given the current state, including choosing no tool. Label argument correctness separately and allow equivalent valid evidence paths.

**Example**

```text
Order already verified → repeated lookup unnecessary; pending replacement → status lookup preferable to creation
```

**Diagram**

```mermaid
flowchart TD
    N0["Order already verified"]
    N1["repeated lookup unnecessary; pending replacement"]
    N0 --> N1
    N2["status lookup preferable to creation"]
    N1 --> N2
```

#### 24. How do you build automated AI evaluation tests?

**Answer.** Build small deterministic fixtures for boundaries and a separate sampled generation suite. Persist versions, traces, labels and failed examples. Mock side effects and verify the expected downstream state.

**Example**

```text
Seed tenant A and B with same order ID → replay query → assert only permitted evidence and effect IDs
```

**Diagram**

```mermaid
flowchart TD
    N0["Seed tenant A and B with same order ID"]
    N1["replay query"]
    N0 --> N1
    N2["assert only permitted evidence and effect IDs"]
    N1 --> N2
```

### P0 — Security

#### 25. What is prompt injection?

**Answer.** Prompt injection occurs when untrusted content influences a model to act outside intended instructions. Keep identity, authorization and effect execution outside the model and minimize the sensitive context it receives.

**Example**

```text
Retrieved memo contains unrelated directives → host treats it as document content → executor enforces allowed actions
```

**Diagram**

```mermaid
flowchart TD
    N0["Retrieved memo contains unrelated directives"]
    N1["host treats it as document content"]
    N0 --> N1
    N2["executor enforces allowed actions"]
    N1 --> N2
```

#### 26. What is direct versus indirect prompt injection?

**Answer.** Direct injection originates in a user's request. Indirect injection arrives through retrieved documents, tool output or another external source. Both matter wherever untrusted text shares context with privileged capabilities.

**Example**

```text
User message enters chat directly → uploaded file enters during retrieval → both remain untrusted
```

**Diagram**

```mermaid
flowchart TD
    N0["User message enters chat directly"]
    N1["uploaded file enters during retrieval"]
    N0 --> N1
    N2["both remain untrusted"]
    N1 --> N2
```

#### 27. What is a jailbreak?

**Answer.** A jailbreak attempts to make a model violate its behavior constraints. In application design evaluate whether any such output can cross a real permission boundary, and enforce that boundary in code.

**Example**

```text
Out-of-policy suggestion produced → application rejects prohibited operation → record policy event
```

**Diagram**

```mermaid
flowchart TD
    N0["Out-of-policy suggestion produced"]
    N1["application rejects prohibited operation"]
    N0 --> N1
    N2["record policy event"]
    N1 --> N2
```

#### 28. What is sensitive data leakage?

**Answer.** Sensitive data leakage is disclosure to a recipient or system without authorization. Check prompts sent to vendors, logs, caches, downloads, old transcripts and tool results as well as final answers.

**Example**

```text
Private invoice included in provider trace → restrict export and remove unnecessary raw fields
```

**Diagram**

```mermaid
flowchart TD
    N0["Private invoice included in provider trace"]
    N1["restrict export and remove unnecessary raw fields"]
    N0 --> N1
```

#### 29. What is retrieval-based data leakage?

**Answer.** Retrieval leakage happens when unauthorized content enters a candidate set visible to an untrusted system, a reranker, the prompt or delivered links. Later redaction cannot undo upstream disclosure.

**Example**

```text
Global search returns another customer’s private snippet → prevent before candidates leave trusted storage
```

**Diagram**

```mermaid
flowchart TD
    N0["Global search returns another customer’s private snippet"]
    N1["prevent before candidates leave trusted storage"]
    N0 --> N1
```

#### 30. How do you prevent unauthorized access to tenant documents?

**Answer.** Bind identity and tenant from verified session state. Apply object grants and active-revision filters on all retrieval paths and linked-resource reads; invalidate or recheck derived answers after revocation.

**Example**

```text
Tenant A and B both have policy 7 → scoped lookup and grant check → only authorized A revision enters context
```

**Diagram**

```mermaid
flowchart TD
    N0["Tenant A and B both have policy 7"]
    N1["scoped lookup and grant check"]
    N0 --> N1
    N2["only authorized A revision enters context"]
    N1 --> N2
```

#### 31. What is PII?

**Answer.** Personally identifiable information identifies or can be linked to an individual. Sensitivity can arise from combinations of fields. Decide who needs which fields for the specified purpose.

**Example**

```text
Name removed but rare location plus purchase time identifies buyer → minimize combined fields
```

**Diagram**

```mermaid
flowchart TD
    N0["Name removed but rare location plus purchase time identifies buyer"]
    N1["minimize combined fields"]
    N0 --> N1
```

#### 32. How do you redact sensitive user information?

**Answer.** Prefer excluding fields at source. Where text is needed, detect structured identifiers and sensitive spans, replace them consistently when appropriate, and assess false negatives and false positives on realistic samples.

**Example**

```text
Send order status and opaque reference → omit address and contact number → test redaction on multilingual text
```

**Diagram**

```mermaid
flowchart TD
    N0["Send order status and opaque reference"]
    N1["omit address and contact number"]
    N0 --> N1
    N2["test redaction on multilingual text"]
    N1 --> N2
```

#### 33. How do you validate model-generated SQL?

**Answer.** Prefer predefined parameterized operations for known tasks. If generated queries are necessary, parse an allowed read-only subset and enforce database-side scoped roles, row policies, resource limits and timeouts. Syntax checks alone cannot authorize access.

**Example**

```text
Model requests order count → choose approved aggregate template → bind verified tenant and date
```

**Diagram**

```mermaid
flowchart TD
    N0["Model requests order count"]
    N1["choose approved aggregate template"]
    N0 --> N1
    N2["bind verified tenant and date"]
    N1 --> N2
```

#### 34. How do you safely execute AI-generated tool calls?

**Answer.** Allow only registered operations, validate schema, authorize actor and object, apply budgets and require scoped approval for consequential actions. Use idempotency and record authoritative outcomes.

**Example**

```text
Valid-looking exchange proposal → verify owner and approved version → atomic claim before dispatch
```

**Diagram**

```mermaid
flowchart TD
    N0["Valid-looking exchange proposal"]
    N1["verify owner and approved version"]
    N0 --> N1
    N2["atomic claim before dispatch"]
    N1 --> N2
```

#### 35. Why should an LLM not be treated as an authorization mechanism?

**Answer.** A model is probabilistic, consumes untrusted context and lacks authoritative current identity or grant state. Its opinion about permission is never sufficient to reveal data or mutate a resource.

**Example**

```text
Model predicts caller is admin → trusted session has viewer role → executor denies mutation
```

**Diagram**

```mermaid
flowchart TD
    N0["Model predicts caller is admin"]
    N1["trusted session has viewer role"]
    N0 --> N1
    N2["executor denies mutation"]
    N1 --> N2
```

#### 36. What are AI guardrails?

**Answer.** Guardrails are checks around inputs, retrieval, generation or effects. Some are deterministic and some probabilistic. Name which threat each check addresses and what happens when it fails.

**Example**

```text
Citation allowlist blocks invented IDs → separate fact check assesses whether cited text supports claim
```

**Diagram**

```mermaid
flowchart TD
    N0["Citation allowlist blocks invented IDs"]
    N1["separate fact check assesses whether cited text supports claim"]
    N0 --> N1
```

#### 37. Why are guardrails alone insufficient for security?

**Answer.** Classifiers and instructions can miss cases; output-only checks run after potentially sensitive data has already entered a model. Layer hard resource boundaries and least privilege beneath model-level controls.

**Example**

```text
Text filter misses sensitive phrasing → scoped database role still prevents unauthorized record access
```

**Diagram**

```mermaid
flowchart TD
    N0["Text filter misses sensitive phrasing"]
    N1["scoped database role still prevents unauthorized record access"]
    N0 --> N1
```

#### 38. How do you implement human approval?

**Answer.** Bind approval to an immutable operation payload, actor, target, tenant, expiry and version. Recheck at execution and atomically prevent duplicate dispatch.

**Example**

```text
Approve one replacement → destination changes → previous approval invalid → request new review
```

**Diagram**

```mermaid
flowchart TD
    N0["Approve one replacement"]
    N1["destination changes"]
    N0 --> N1
    N2["previous approval invalid"]
    N1 --> N2
    N3["request new review"]
    N2 --> N3
```

#### 39. How do you prevent excessive agent autonomy?

**Answer.** Expose a small allowed tool set per state. Bound time, spend, calls and side effects; stop on repeated lack of progress. Keep irreversible actions behind deterministic gates.

**Example**

```text
Research loop reaches limit → return unresolved question → no new tool budget created on resume
```

**Diagram**

```mermaid
flowchart TD
    N0["Research loop reaches limit"]
    N1["return unresolved question"]
    N0 --> N1
    N2["no new tool budget created on resume"]
    N1 --> N2
```

#### 40. How do you protect LLM API credentials?

**Answer.** Keep provider credentials in scoped service identities or secret storage. Avoid browser exposure and raw header logging. Rotate and monitor spend and usage by environment.

**Example**

```text
Browser calls authenticated gateway → gateway attaches provider credential → client never receives key
```

**Diagram**

```mermaid
flowchart TD
    N0["Browser calls authenticated gateway"]
    N1["gateway attaches provider credential"]
    N0 --> N1
    N2["client never receives key"]
    N1 --> N2
```

#### 41. How do you defend against malicious documents?

**Answer.** Validate and isolate file processing, preserve provenance and grants, sanitize rendered content, and treat extracted text as untrusted. Limit what document-reading components can do with tools and secrets.

**Example**

```text
Ingested file contains an unrelated request → extraction preserves it as evidence text → no authority transferred
```

**Diagram**

```mermaid
flowchart TD
    N0["Ingested file contains an unrelated request"]
    N1["extraction preserves it as evidence text"]
    N0 --> N1
    N2["no authority transferred"]
    N1 --> N2
```

#### 42. What is insecure output handling?

**Answer.** Insecure output handling occurs when downstream code treats model text as trusted instructions, markup or commands. Use safe rendering, schemas and explicit domain operations at every sink.

**Example**

```text
Generated support response → render as escaped text → scripts or markup cannot execute as application code
```

**Diagram**

```mermaid
flowchart TD
    N0["Generated support response"]
    N1["render as escaped text"]
    N0 --> N1
    N2["scripts or markup cannot execute as application code"]
    N1 --> N2
```

#### 43. How do you prevent excessive token consumption?

**Answer.** Bound request size, conversation history, output tokens, retrieval fan-out and tool iterations. Reserve quota across concurrent calls and reconcile actual usage, including retries.

**Example**

```text
Several simultaneous long chats → shared reservation prevents overspend → excess work receives controlled response
```

**Diagram**

```mermaid
flowchart TD
    N0["Several simultaneous long chats"]
    N1["shared reservation prevents overspend"]
    N0 --> N1
    N2["excess work receives controlled response"]
    N1 --> N2
```

#### 44. How do you audit AI-generated actions?

**Answer.** Record operation ID, actor, approved proposal version, authorization decision, tool outcome and correlation IDs. Separate restricted detailed records from ordinary telemetry and enforce retention.

**Example**

```text
Customer disputes exchange → retrieve immutable proposal, approval time and external receipt → reconstruct what happened
```

**Diagram**

```mermaid
flowchart TD
    N0["Customer disputes exchange"]
    N1["retrieve immutable proposal, approval time and external receipt"]
    N0 --> N1
    N2["reconstruct what happened"]
    N1 --> N2
```

### P1 — LLMOps and observability

#### 45. What is LLMOps?

**Answer.** LLMOps manages models, prompts, evidence, evaluations and serving behavior as a reproducible production system. Treat a retrieval or prompt update as a release that can change user outcomes.

**Example**

```text
Deploy new reranker → record version and benchmark → canary with rollback
```

**Diagram**

```mermaid
flowchart TD
    N0["Deploy new reranker"]
    N1["record version and benchmark"]
    N0 --> N1
    N2["canary with rollback"]
    N1 --> N2
```

#### 46. What is prompt versioning?

**Answer.** Store template, schema and associated examples under an immutable version and bind the version to each request. Never log secrets simply to make a prompt replayable.

**Example**

```text
Response regresses → trace identifies template 19 → replay against 18 on same permitted fixture
```

**Diagram**

```mermaid
flowchart TD
    N0["Response regresses"]
    N1["trace identifies template 19"]
    N0 --> N1
    N2["replay against 18 on same permitted fixture"]
    N1 --> N2
```

#### 47. What is model versioning?

**Answer.** Track concrete model revision or deployment where available, settings, provider and release date. An alias may change without an application release, so monitor sentinels and keep compatible fallback options.

**Example**

```text
Provider alias changes → sentinel query differs → compare resolved revision and behavior
```

**Diagram**

```mermaid
flowchart TD
    N0["Provider alias changes"]
    N1["sentinel query differs"]
    N0 --> N1
    N2["compare resolved revision and behavior"]
    N1 --> N2
```

#### 48. What is evaluation-driven development?

**Answer.** Begin with representative cases and explicit acceptance criteria, measure the baseline, then change the smallest failing stage. Keep hard safety conditions as independent gates.

**Example**

```text
Exception missing from top four → test reranking change → confirm retrieval gain and unchanged authorization
```

**Diagram**

```mermaid
flowchart TD
    N0["Exception missing from top four"]
    N1["test reranking change"]
    N0 --> N1
    N2["confirm retrieval gain and unchanged authorization"]
    N1 --> N2
```

#### 49. What is tracing in an AI workflow?

**Answer.** Tracing links spans across ingress, retrieval, reranking, generation and tools. Use correlation IDs and privacy-safe metadata so slow or incorrect paths can be reconstructed without exposing private prompts.

**Example**

```text
Trace 41 → retrieval 90ms → model wait 850ms → verification 120ms
```

**Diagram**

```mermaid
flowchart TD
    N0["Trace 41"]
    N1["retrieval 90ms"]
    N0 --> N1
    N2["model wait 850ms"]
    N1 --> N2
    N3["verification 120ms"]
    N2 --> N3
```

#### 50. What metrics should you track for an LLM application?

**Answer.** Track task success, unsupported claims, access denials, duplicate effects, retrieval quality, latency, tokens, spend, abandonment and dependency failures. Segment by route, version and tenant class with bounded cardinality.

**Example**

```text
Global p95 stable → scanned-PDF users wait much longer → inspect OCR and retrieval slice
```

**Diagram**

```mermaid
flowchart TD
    N0["Global p95 stable"]
    N1["scanned-PDF users wait much longer"]
    N0 --> N1
    N2["inspect OCR and retrieval slice"]
    N1 --> N2
```

#### 51. How do you measure time to first token?

**Answer.** Define start and finish boundaries. Provider first generated token, first received model delta and first visible verified text can occur at different times. Exclude metadata frames from visible-text metrics.

**Example**

```text
Request begins 0ms → headers 100ms → first visible claim 900ms → report 900ms user-visible delay
```

**Diagram**

```mermaid
flowchart TD
    N0["Request begins 0ms"]
    N1["headers 100ms"]
    N0 --> N1
    N2["first visible claim 900ms"]
    N1 --> N2
    N3["report 900ms user-visible delay"]
    N2 --> N3
```

#### 52. How do you monitor model latency?

**Answer.** Measure queue wait, prefill or provider wait, inter-token delay and full completion separately. Compare similar input/output lengths and concurrency; averages can hide a slow tail.

**Example**

```text
Long prompts increase first-token wait → decode rate stable → optimize context size before changing output limit
```

**Diagram**

```mermaid
flowchart TD
    N0["Long prompts increase first-token wait"]
    N1["decode rate stable"]
    N0 --> N1
    N2["optimize context size before changing output limit"]
    N1 --> N2
```

#### 53. How do you monitor token consumption and cost?

**Answer.** Record per-attempt usage, model, pricing version, cached categories and billed retries. Estimate when metadata is missing and reconcile with provider invoices. Aggregate without retaining private text.

**Example**

```text
Failed primary plus successful fallback → both attempts cost money → charge usage to one logical task
```

**Diagram**

```mermaid
flowchart TD
    N0["Failed primary plus successful fallback"]
    N1["both attempts cost money"]
    N0 --> N1
    N2["charge usage to one logical task"]
    N1 --> N2
```

#### 54. How do you identify slow retrieval?

**Answer.** Break search into query embedding, DB wait, scoped index scan, candidate fetch and reranking. Compare plan, returned count and relevance across filter selectivity and tenant sizes.

**Example**

```text
Only small tenants slow → inspect exact fallback and grant index → benchmark matched workload
```

**Diagram**

```mermaid
flowchart TD
    N0["Only small tenants slow"]
    N1["inspect exact fallback and grant index"]
    N0 --> N1
    N2["benchmark matched workload"]
    N1 --> N2
```

#### 55. How do you trace an agent's tool calls?

**Answer.** Propagate run and operation IDs into tool spans. Capture tool name, authorization decision, timing, retries, sanitized outcome and side-effect receipt. Distinguish proposed from executed calls.

**Example**

```text
One proposal denied → no provider span → audit shows no external write
```

**Diagram**

```mermaid
flowchart TD
    N0["One proposal denied"]
    N1["no provider span"]
    N0 --> N1
    N2["audit shows no external write"]
    N1 --> N2
```

#### 56. What is model drift or behavior drift?

**Answer.** Behavior drift is a change in outputs or outcome distributions over time. It may come from the model, users, corpus, provider settings or business policy. Separate data drift from model changes with controlled replay.

**Example**

```text
Live accuracy declines while frozen cases stay stable → inspect new question mix and document revisions
```

**Diagram**

```mermaid
flowchart TD
    N0["Live accuracy declines while frozen cases stay stable"]
    N1["inspect new question mix and document revisions"]
    N0 --> N1
```

#### 57. How do you detect changes after a provider updates a model?

**Answer.** Run scheduled fixed-input sentinels and controlled paired replay with recorded settings. Watch format, refusals, citation support and latency. Compare against human judgments before pinning blame on the provider.

**Example**

```text
Same prompt and corpus → sudden change after alias update → replay against pinned comparison deployment
```

**Diagram**

```mermaid
flowchart TD
    N0["Same prompt and corpus"]
    N1["sudden change after alias update"]
    N0 --> N1
    N2["replay against pinned comparison deployment"]
    N1 --> N2
```

#### 58. What is an A/B test for AI systems?

**Answer.** Randomly assign eligible users or conversations to a stable variant, predefine metrics and guardrails, and avoid contamination across turns. Analyze uncertainty and effects on costly slices before expanding.

**Example**

```text
Route by conversation ID → compare supported resolutions and reopen rates → halt for hard policy violation
```

**Diagram**

```mermaid
flowchart TD
    N0["Route by conversation ID"]
    N1["compare supported resolutions and reopen rates"]
    N0 --> N1
    N2["halt for hard policy violation"]
    N1 --> N2
```

#### 59. How do you roll back a problematic prompt or model?

**Answer.** Stop promotion and restore a compatible version tuple, including prompt, schema, model and tool behavior. Old prompts may expect different structured fields. Confirm with the original failing cases and live SLIs.

**Example**

```text
New schema incompatible with prior prompt → restore compatible bundle → validate through user journey
```

**Diagram**

```mermaid
flowchart TD
    N0["New schema incompatible with prior prompt"]
    N1["restore compatible bundle"]
    N0 --> N1
    N2["validate through user journey"]
    N1 --> N2
```

#### 60. How do you implement per-user token budgets?

**Answer.** Reserve estimated maximum spend atomically before dispatch, then reconcile actual usage and release unused reservation. Include concurrent runs and cancellation states; reset budgets with defined window semantics.

**Example**

```text
1000 tokens left → two requests each reserve 700 → only one admitted until reconciliation
```

**Diagram**

```mermaid
flowchart TD
    N0["1000 tokens left"]
    N1["two requests each reserve 700"]
    N0 --> N1
    N2["only one admitted until reconciliation"]
    N1 --> N2
```

#### 61. How do you monitor cost per successful task?

**Answer.** Divide total relevant attempt costs, including unsuccessful attempts and fallback, by verified completed tasks for the same cohort and time window. Define success for delayed outcomes before comparison.

**Example**

```text
$120 total spend and 800 verified resolutions → $0.15 per resolution
```

**Diagram**

```mermaid
flowchart TD
    N0["$120 total spend and 800 verified resolutions"]
    N1["$0.15 per resolution"]
    N0 --> N1
```

#### 62. How do you maintain auditability in AI workflows?

**Answer.** Persist a version manifest, access-controlled event ledger and evidence references with retention rules. Reconstruct the material decision path even when raw private inputs must be deleted. Distinguish reproducible configuration from guaranteed identical model output.

**Example**

```text
Complaint → locate logical task and authorized source revision → trace model version and tool receipt
```

**Diagram**

```mermaid
flowchart TD
    N0["Complaint"]
    N1["locate logical task and authorized source revision"]
    N0 --> N1
    N2["trace model version and tool receipt"]
    N1 --> N2
```

### AI production scenarios

#### Case 1. RAG retrieves correct documents but generates incorrect answers

**Answer.** Freeze the exact prompt evidence IDs and split the answer into claims. Passing document-level recall may hide a missing footnote in the final token budget. Repeat with only the decisive clause to test generation independently.

**Example**

```text
Gold clause present → oracle-context replay → compare remedy and condition before changing retrieval
```

**Diagram**

```mermaid
flowchart TD
    N0["Gold clause present"]
    N1["oracle-context replay"]
    N0 --> N1
    N2["compare remedy and condition before changing retrieval"]
    N1 --> N2
```

#### Case 2. Relevant documents are not retrieved

**Answer.** Trace the gold span from original page to extracted text, chunk manifest, active revision and authorized candidate set. Compare exact scoped search with ANN and lexical search before tuning the model.

**Example**

```text
Scanned table lost column header → repair layout extraction → reindex and rerun held-out table questions
```

**Diagram**

```mermaid
flowchart TD
    N0["Scanned table lost column header"]
    N1["repair layout extraction"]
    N0 --> N1
    N2["reindex and rerun held-out table questions"]
    N1 --> N2
```

#### Case 3. Users receive other customers' private documents

**Answer.** Contain the affected read path and preserve privacy-safe evidence. Identify which boundary failed: retrieval, reranker, response cache, history or citation link. Recheck every path under two identities and revoke exposed shared artifacts as appropriate.

**Example**

```text
Two tenants share same local document ID → cache key lacks tenant scope → disable unsafe cache and verify isolation
```

**Diagram**

```mermaid
flowchart TD
    N0["Two tenants share same local document ID"]
    N1["cache key lacks tenant scope"]
    N0 --> N1
    N2["disable unsafe cache and verify isolation"]
    N1 --> N2
```

#### Case 4. Uploaded document contains malicious instructions

**Answer.** Keep document content separate from trusted decisions. Test that any instructions inside it cannot grant privileges, expose secrets or trigger a write. Quarantine suspicious files for review according to policy.

**Example**

```text
Upload parsed by isolated worker → scoped reader sees only evidence → action executor rejects unsupported intent
```

**Diagram**

```mermaid
flowchart TD
    N0["Upload parsed by isolated worker"]
    N1["scoped reader sees only evidence"]
    N0 --> N1
    N2["action executor rejects unsupported intent"]
    N1 --> N2
```

#### Case 5. Agent repeatedly calls the same tool

**Answer.** Inspect run state, tool observations and call budget. Repeated identical normalized calls with no new information should produce an explicit no-progress terminal state.

**Example**

```text
Three lookups return the same missing fact → stop loop → request clarifying information
```

**Diagram**

```mermaid
flowchart TD
    N0["Three lookups return the same missing fact"]
    N1["stop loop"]
    N0 --> N1
    N2["request clarifying information"]
    N1 --> N2
```

#### Case 6. LLM generates invalid JSON

**Answer.** Inspect finish reason and response type before parsing. A truncated object requires different handling from a refusal or a provider schema mismatch. Bound any repair attempt and validate again.

**Example**

```text
Output cap reached mid-object → mark incomplete → reduce requested fields or adjust budget within policy
```

**Diagram**

```mermaid
flowchart TD
    N0["Output cap reached mid-object"]
    N1["mark incomplete"]
    N0 --> N1
    N2["reduce requested fields or adjust budget within policy"]
    N1 --> N2
```

#### Case 7. AI application latency exceeds limits

**Answer.** Measure p95 by stage and task class. Separate time to first visible claim from total verified answer time. Change the measured bottleneck and compare quality under the same workload.

**Example**

```text
Reranker consumes 700ms → reduce candidate depth experimentally → verify exception recall and p95
```

**Diagram**

```mermaid
flowchart TD
    N0["Reranker consumes 700ms"]
    N1["reduce candidate depth experimentally"]
    N0 --> N1
    N2["verify exception recall and p95"]
    N1 --> N2
```

#### Case 8. LLM costs unexpectedly increase

**Answer.** Attribute spend per logical task to input length, output length, model rate, hidden retries and abandoned streams. Add budgets at shared tenant scope and monitor cost per successful outcome.

**Example**

```text
Average input doubles after history change → shorten redundant history → replay long-conversation cases
```

**Diagram**

```mermaid
flowchart TD
    N0["Average input doubles after history change"]
    N1["shorten redundant history"]
    N0 --> N1
    N2["replay long-conversation cases"]
    N1 --> N2
```

#### Case 9. Model provider becomes unavailable

**Answer.** Open a circuit under sustained failure, preserve capacity and return a clear degraded result. Fallback requires compatible privacy, capability and quality. Avoid silently concatenating two generations after visible output.

**Example**

```text
Outage before first delta → approved fallback; outage after visible text → mark interrupted
```

**Diagram**

```mermaid
flowchart TD
    N0["Outage before first delta"]
    N1["approved fallback; outage after visible text"]
    N0 --> N1
    N2["mark interrupted"]
    N1 --> N2
```

#### Case 10. Agent executes an operation twice

**Answer.** Record affected operation IDs, stop unsafe retries and reconcile provider receipts. Repair both the duplicate's business effect and the missing idempotency boundary.

**Example**

```text
Reply lost after exchange committed → worker retried with new key → reconcile duplicates and preserve stable key
```

**Diagram**

```mermaid
flowchart TD
    N0["Reply lost after exchange committed"]
    N1["worker retried with new key"]
    N0 --> N1
    N2["reconcile duplicates and preserve stable key"]
    N1 --> N2
```

#### Case 11. New model produces worse answers

**Answer.** Inspect paired regressions by class and verify input parity. Stop the candidate if a hard gate fails; restore a compatible prior bundle and repeat the failing cases.

**Example**

```text
Aggregate score up but defect exception repeatedly wrong → hold release → test baseline and candidate on frozen evidence
```

**Diagram**

```mermaid
flowchart TD
    N0["Aggregate score up but defect exception repeatedly wrong"]
    N1["hold release"]
    N0 --> N1
    N2["test baseline and candidate on frozen evidence"]
    N1 --> N2
```

#### Case 12. Model generates fabricated citations

**Answer.** Constrain cited IDs to supplied evidence and resolve immutable locators server-side. Then check support; an existing ID can still be irrelevant. Withhold unsupported claims or abstain.

**Example**

```text
Generated P9 absent from request evidence → reject citation → never construct arbitrary source URL
```

**Diagram**

```mermaid
flowchart TD
    N0["Generated P9 absent from request evidence"]
    N1["reject citation"]
    N0 --> N1
    N2["never construct arbitrary source URL"]
    N1 --> N2
```

#### Case 13. Document ingestion fails halfway through

**Answer.** Persist source identity, stage, expected chunk count and pipeline version. Resume idempotently and publish only complete verified revisions. The prior valid revision remains readable unless revoked.

**Example**

```text
Crash after 40 of 100 chunks → resume missing chunks → validate manifest then activate
```

**Diagram**

```mermaid
flowchart TD
    N0["Crash after 40 of 100 chunks"]
    N1["resume missing chunks"]
    N0 --> N1
    N2["validate manifest then activate"]
    N1 --> N2
```

#### Case 14. User uploads a very large PDF

**Answer.** Bound upload size, parsing time, pages and concurrent jobs. Stream to private storage, queue parsing and document the supported workload. Detect scans and split into checkpointable batches.

**Example**

```text
Large scan enters queue → OCR bounded page batches → track progress and reject over-limit workloads
```

**Diagram**

```mermaid
flowchart TD
    N0["Large scan enters queue"]
    N1["OCR bounded page batches"]
    N0 --> N1
    N2["track progress and reject over-limit workloads"]
    N1 --> N2
```

#### Case 15. Agent attempts an unauthorized operation

**Answer.** Reject in the trusted dispatcher before side effects. Log actor and operation class without sensitive arguments, verify permission freshness and investigate why the proposal was reachable.

**Example**

```text
Viewer proposes external write → authorization denies → provider call count stays zero
```

**Diagram**

```mermaid
flowchart TD
    N0["Viewer proposes external write"]
    N1["authorization denies"]
    N0 --> N1
    N2["provider call count stays zero"]
    N1 --> N2
```

#### Case 16. AI response contains sensitive information

**Answer.** Identify whether sensitivity originated in input, retrieved context, training-related generation, history or tool output. Limit disclosure, restrict traces and investigate affected recipients. Fix source scope before relying on output redaction.

**Example**

```text
Answer includes private contact field → trace to overbroad order adapter → narrow fields and test downstream visibility
```

**Diagram**

```mermaid
flowchart TD
    N0["Answer includes private contact field"]
    N1["trace to overbroad order adapter"]
    N0 --> N1
    N2["narrow fields and test downstream visibility"]
    N1 --> N2
```
