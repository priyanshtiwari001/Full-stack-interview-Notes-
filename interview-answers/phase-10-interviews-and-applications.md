# Phase 10 — Interviews and applications

## Build your evidence before rehearsing

Use a real project for professional ownership questions. The examples below are hypothetical answer structures drawn from the study projects. Replace every claim with your own verified experience. If you have only a local benchmark, label it as such. If you lack a production metric, explain what you measured and what remains unknown.

**Five-minute project drill.** Spend one minute on the user problem and your responsibility, two on a request path and one failure, one on a measured result, and one on a trade-off. Invite the interviewer to choose the next branch. For behavioral rounds use situation, task, personal action, result and learning. Keep one evidence card per genuine story.

**Application milestone.** For each target role, map its essential requirements to a work example, project demo, measured test or remaining gap. Rehearse a recruiter introduction, one project deep dive, a design exercise and a coding round. Use interview feedback to select the next gap rather than waiting to finish every optional topic.

## Project-based interviews

### Project explanation

#### 1. Explain your current project.

**Answer approach.** Give the user, their problem, the product, your ownership and one outcome in sixty seconds. Then invite a deeper question on the part you can defend.

**Interviewer follow-up.** What decision was yours, who challenged it, and what evidence would make you reverse it?

Choose one real decision. Name the competing option, the constraint your colleague raised, the evidence available at the time and the observed outcome. Distinguish your own implementation or decision from the team’s contribution. If the outcome is unknown, describe what you could measure today.

**Example**

```text
Support staff search policy PDFs → assistant returns current cited clauses → demonstrate one exception case
```

**Diagram**

```mermaid
flowchart TD
    N0["Support staff search policy PDFs"]
    N1["assistant returns current cited clauses"]
    N0 --> N1
    N2["demonstrate one exception case"]
    N1 --> N2
```

#### 2. What business problem does it solve?

**Answer approach.** Describe the costly workflow before the feature existed and how the new workflow changes it. Explain how you would verify benefit.

**Example**

```text
Staff search three manuals → scoped lookup finds applicable clause → compare resolution time and error rate
```

**Diagram**

```mermaid
flowchart TD
    N0["Staff search three manuals"]
    N1["scoped lookup finds applicable clause"]
    N0 --> N1
    N2["compare resolution time and error rate"]
    N1 --> N2
```

#### 3. Who are the users?

**Answer approach.** Identify actors, permissions, frequency of use and consequences of a bad outcome.

**Example**

```text
Employee asks policy question → reviewer resolves ambiguity → administrator publishes revised source
```

**Diagram**

```mermaid
flowchart TD
    N0["Employee asks policy question"]
    N1["reviewer resolves ambiguity"]
    N0 --> N1
    N2["administrator publishes revised source"]
    N1 --> N2
```

#### 4. What is the architecture?

**Answer approach.** Trace one write and one read across boundaries. Identify who owns durable state and where a partial failure can occur.

**Example**

```text
Upload → durable ingestion job → versioned evidence; question → scoped retrieval → cited answer
```

**Diagram**

```mermaid
flowchart TD
    N0["Upload"]
    N1["durable ingestion job"]
    N0 --> N1
    N2["versioned evidence; question"]
    N1 --> N2
    N3["scoped retrieval"]
    N2 --> N3
    N4["cited answer"]
    N3 --> N4
```

#### 5. What technology stack are you using?

**Answer approach.** Group technologies by responsibility and name what you personally used. Explain how components interact through contracts.

**Example**

```text
React captures question → API verifies identity → PostgreSQL supplies evidence → provider generates answer
```

**Diagram**

```mermaid
flowchart TD
    N0["React captures question"]
    N1["API verifies identity"]
    N0 --> N1
    N2["PostgreSQL supplies evidence"]
    N1 --> N2
    N3["provider generates answer"]
    N2 --> N3
```

#### 6. Why did you choose that stack?

**Answer approach.** State the binding constraint and one alternative you evaluated. Explain what would reverse the decision.

**Example**

```text
Existing PostgreSQL ACLs simplify scoped search → benchmark pgvector → revisit if search load harms transactional latency
```

**Diagram**

```mermaid
flowchart TD
    N0["Existing PostgreSQL ACLs simplify scoped search"]
    N1["benchmark pgvector"]
    N0 --> N1
    N2["revisit if search load harms transactional latency"]
    N1 --> N2
```

#### 7. What are your responsibilities?

**Answer approach.** Separate what you designed, implemented, reviewed and operated from team responsibilities. Use a real artifact as evidence.

**Example**

```text
Owned retrieval endpoint → paired with platform engineer on deployment → monitored query latency after launch
```

**Diagram**

```mermaid
flowchart TD
    N0["Owned retrieval endpoint"]
    N1["paired with platform engineer on deployment"]
    N0 --> N1
    N2["monitored query latency after launch"]
    N1 --> N2
```

#### 8. Which features did you develop independently?

**Answer approach.** Choose a feature with a personally owned boundary. Walk from acceptance criteria to edge cases and deployment evidence.

**Example**

```text
Designed citation resolver → verified revision and grants → tested revoked links
```

**Diagram**

```mermaid
flowchart TD
    N0["Designed citation resolver"]
    N1["verified revision and grants"]
    N0 --> N1
    N2["tested revoked links"]
    N1 --> N2
```

#### 9. What is the most complex feature you implemented?

**Answer approach.** Explain why the feature was complex, which invariant guided the design and how you tested failure paths.

**Example**

```text
Replace active index without mixed revisions → stage new chunks → atomically publish complete manifest
```

**Diagram**

```mermaid
flowchart TD
    N0["Replace active index without mixed revisions"]
    N1["stage new chunks"]
    N0 --> N1
    N2["atomically publish complete manifest"]
    N1 --> N2
```

#### 10. What is the most challenging problem you solved?

**Answer approach.** Describe the original symptom, disproved hypotheses, decisive observation and repair. Include what you still could not conclude.

**Example**

```text
Wrong refund advice → model sees only general rule → fix missing exception during extraction
```

**Diagram**

```mermaid
flowchart TD
    N0["Wrong refund advice"]
    N1["model sees only general rule"]
    N0 --> N1
    N2["fix missing exception during extraction"]
    N1 --> N2
```

#### 11. How is the database designed?

**Answer approach.** Start from entities, relationships, access patterns and invariants. Explain one index and one enforced constraint.

**Example**

```text
Document owns revisions → revision owns chunks → unique chunk identity makes ingestion retries safe
```

**Diagram**

```mermaid
flowchart TD
    N0["Document owns revisions"]
    N1["revision owns chunks"]
    N0 --> N1
    N2["unique chunk identity makes ingestion retries safe"]
    N1 --> N2
```

#### 12. How do frontend and backend communicate?

**Answer approach.** Describe the contract, identity propagation, failure states and cancellation. Mention the distinction between a completed response and interrupted stream.

**Example**

```text
POST question → authenticated streaming response → client stores completed or interrupted turn
```

**Diagram**

```mermaid
flowchart TD
    N0["POST question"]
    N1["authenticated streaming response"]
    N0 --> N1
    N2["client stores completed or interrupted turn"]
    N1 --> N2
```

#### 13. How is authentication implemented?

**Answer approach.** Follow one request from credential verification to object ownership. Explain expiration, revocation and server-side checks.

**Example**

```text
Session resolves tenant → scoped document query → citation resolver rechecks grant
```

**Diagram**

```mermaid
flowchart TD
    N0["Session resolves tenant"]
    N1["scoped document query"]
    N0 --> N1
    N2["citation resolver rechecks grant"]
    N1 --> N2
```

#### 14. How do you manage application state?

**Answer approach.** Classify local UI state, remote server state and persistent records. Explain the owner and invalidation rules for each.

**Example**

```text
Draft text in component → conversation in server store → query cache refreshes after committed turn
```

**Diagram**

```mermaid
flowchart TD
    N0["Draft text in component"]
    N1["conversation in server store"]
    N0 --> N1
    N2["query cache refreshes after committed turn"]
    N1 --> N2
```

#### 15. How do you structure the codebase?

**Answer approach.** Describe module boundaries and where shared invariants live. Explain how you replace a provider for tests.

**Example**

```text
Route validates request → use case owns evidence contract → adapter calls model
```

**Diagram**

```mermaid
flowchart TD
    N0["Route validates request"]
    N1["use case owns evidence contract"]
    N0 --> N1
    N2["adapter calls model"]
    N1 --> N2
```

### Experienced-level project questions

#### 16. How many users does the application support?

**Answer approach.** Define registered, active and concurrent users separately, with window and source. If figures are unavailable describe the evidence you do have.

**Example**

```text
Monthly active accounts from analytics → peak concurrent sessions from telemetry → benchmark capacity labeled separately
```

**Diagram**

```mermaid
flowchart TD
    N0["Monthly active accounts from analytics"]
    N1["peak concurrent sessions from telemetry"]
    N0 --> N1
    N2["benchmark capacity labeled separately"]
    N1 --> N2
```

#### 17. How much traffic does it handle?

**Answer approach.** Specify average and peak rates by operation, time window and traffic mix. Identify amplification into downstream calls.

**Example**

```text
10 questions/s in a load test → two searches per question → 20 downstream search calls/s
```

**Diagram**

```mermaid
flowchart TD
    N0["10 questions/s in a load test"]
    N1["two searches per question"]
    N0 --> N1
    N2["20 downstream search calls/s"]
    N1 --> N2
```

#### 18. What is the response time of critical APIs?

**Answer approach.** Report percentile, operation, input size, concurrency and measurement boundary. State whether the number is from production or a benchmark.

**Example**

```text
Measure p95 first verified text separately from p95 complete answer → compare matched workloads
```

**Diagram**

```mermaid
flowchart TD
    N0["Measure p95 first verified text separately from p95 complete answer"]
    N1["compare matched workloads"]
    N0 --> N1
```

#### 19. What performance improvements did you implement?

**Answer approach.** Use a before/after experiment and explain the changed stage and trade-off. Include any new cost or freshness constraint.

**Example**

```text
Repeated reads dominate → introduce version-scoped cache → compare p95 and stale-hit behavior
```

**Diagram**

```mermaid
flowchart TD
    N0["Repeated reads dominate"]
    N1["introduce version-scoped cache"]
    N0 --> N1
    N2["compare p95 and stale-hit behavior"]
    N1 --> N2
```

#### 20. How did you optimize database queries?

**Answer approach.** Describe query shape, plan, row estimates and the measured change. Explain write or storage cost of the chosen index.

**Example**

```text
Tenant filter plus ordering → inspect actual plan → matching composite index → compare buffers
```

**Diagram**

```mermaid
flowchart TD
    N0["Tenant filter plus ordering"]
    N1["inspect actual plan"]
    N0 --> N1
    N2["matching composite index"]
    N1 --> N2
    N3["compare buffers"]
    N2 --> N3
```

#### 21. What production incidents did you resolve?

**Answer approach.** Tell one real incident from detection through recovery, then distinguish mitigation from permanent prevention.

**Example**

```text
Elevated pool wait → drain leaking replica → fix missing cleanup → add failure-path test
```

**Diagram**

```mermaid
flowchart TD
    N0["Elevated pool wait"]
    N1["drain leaking replica"]
    N0 --> N1
    N2["fix missing cleanup"]
    N1 --> N2
    N3["add failure-path test"]
    N2 --> N3
```

#### 22. How is error handling implemented?

**Answer approach.** Classify domain, validation, dependency and unexpected failures. Preserve internal correlation while returning safe public errors.

**Example**

```text
Provider timeout → structured retryable outcome → log request ID without prompt text
```

**Diagram**

```mermaid
flowchart TD
    N0["Provider timeout"]
    N1["structured retryable outcome"]
    N0 --> N1
    N2["log request ID without prompt text"]
    N1 --> N2
```

#### 23. How is monitoring implemented?

**Answer approach.** Explain which metrics represent user success, how traces isolate bottlenecks and who receives actionable alerts.

**Example**

```text
Readiness green but checkout fails → synthetic journey and business SLI detect failed writes
```

**Diagram**

```mermaid
flowchart TD
    N0["Readiness green but checkout fails"]
    N1["synthetic journey and business SLI detect failed writes"]
    N0 --> N1
```

#### 24. What caching strategy do you use?

**Answer approach.** Identify cache key, scope, TTL, invalidation and fallback under outage. Describe a value you deliberately keep authoritative.

**Example**

```text
Cache public descriptions → invalidate after commit → stock checked in transaction
```

**Diagram**

```mermaid
flowchart TD
    N0["Cache public descriptions"]
    N1["invalidate after commit"]
    N0 --> N1
    N2["stock checked in transaction"]
    N1 --> N2
```

#### 25. How do you handle concurrent requests?

**Answer approach.** Give an invariant and explain its concurrency control at the authoritative boundary. Include a two-request test.

**Example**

```text
Two buyers claim last item → conditional decrement → one successful order
```

**Diagram**

```mermaid
flowchart TD
    N0["Two buyers claim last item"]
    N1["conditional decrement"]
    N0 --> N1
    N2["one successful order"]
    N1 --> N2
```

#### 26. How is the application deployed?

**Answer approach.** Trace a tested artifact to its runtime, including identity, configuration, health checks and rollback compatibility.

**Example**

```text
Image digest → staging checks → canary → verify end-to-end path
```

**Diagram**

```mermaid
flowchart TD
    N0["Image digest"]
    N1["staging checks"]
    N0 --> N1
    N2["canary"]
    N1 --> N2
    N3["verify end-to-end path"]
    N2 --> N3
```

#### 27. How does your CI/CD pipeline work?

**Answer approach.** Separate integration checks from production promotion. Explain exactly what a failing check prevents.

**Example**

```text
Run tests and image smoke check → publish digest → promotion blocked if checkout probe fails
```

**Diagram**

```mermaid
flowchart TD
    N0["Run tests and image smoke check"]
    N1["publish digest"]
    N0 --> N1
    N2["promotion blocked if checkout probe fails"]
    N1 --> N2
```

#### 28. How do you manage database migrations?

**Answer approach.** Explain compatibility across old and new application versions, backfill and rollback windows.

**Example**

```text
Add nullable field → compatible writes → backfill and verify → remove obsolete field later
```

**Diagram**

```mermaid
flowchart TD
    N0["Add nullable field"]
    N1["compatible writes"]
    N0 --> N1
    N2["backfill and verify"]
    N1 --> N2
    N3["remove obsolete field later"]
    N2 --> N3
```

#### 29. What testing strategy do you follow?

**Answer approach.** Tie test level to failure risk. Identify something a unit test cannot establish.

**Example**

```text
Pure rule tests → two-connection stock integration test → one browser checkout journey
```

**Diagram**

```mermaid
flowchart TD
    N0["Pure rule tests"]
    N1["two-connection stock integration test"]
    N0 --> N1
    N2["one browser checkout journey"]
    N1 --> N2
```

#### 30. How do you ensure security?

**Answer approach.** Give concrete enforcement points and tests rather than a list of products. Explain handling of revoked access.

**Example**

```text
Verify identity → filter all data paths → test same document ID under two tenants
```

**Diagram**

```mermaid
flowchart TD
    N0["Verify identity"]
    N1["filter all data paths"]
    N0 --> N1
    N2["test same document ID under two tenants"]
    N1 --> N2
```

#### 31. What technical debt exists in the project?

**Answer approach.** Identify debt with observable cost and a realistic repayment trigger. Explain why it was previously accepted.

**Example**

```text
Parser and retrieval tightly coupled → schema change breaks both → separate interface when next format is added
```

**Diagram**

```mermaid
flowchart TD
    N0["Parser and retrieval tightly coupled"]
    N1["schema change breaks both"]
    N0 --> N1
    N2["separate interface when next format is added"]
    N1 --> N2
```

#### 32. How did you improve code quality?

**Answer approach.** Describe a defect class and the smallest structural change that reduced recurrence. Show evidence if available.

**Example**

```text
Repeated provider mapping errors → typed adapter contract → fixtures for refusal and truncation
```

**Diagram**

```mermaid
flowchart TD
    N0["Repeated provider mapping errors"]
    N1["typed adapter contract"]
    N0 --> N1
    N2["fixtures for refusal and truncation"]
    N1 --> N2
```

#### 33. What architectural trade-offs did you make?

**Answer approach.** Compare two plausible options under the original workload and constraints, then state the downside accepted.

**Example**

```text
Keep vector search in PostgreSQL → simpler transactional grants → monitor shared resource contention
```

**Diagram**

```mermaid
flowchart TD
    N0["Keep vector search in PostgreSQL"]
    N1["simpler transactional grants"]
    N0 --> N1
    N2["monitor shared resource contention"]
    N1 --> N2
```

#### 34. How would you scale the application tenfold?

**Answer approach.** Estimate where the extra load lands, benchmark bottlenecks and scale selectively. Include downstream limits.

**Example**

```text
10× traffic → provider token quota saturates before CPU → bounded admission and safe cache
```

**Diagram**

```mermaid
flowchart TD
    N0["10× traffic"]
    N1["provider token quota saturates before CPU"]
    N0 --> N1
    N2["bounded admission and safe cache"]
    N1 --> N2
```

#### 35. What would you change if you rebuilt it?

**Answer approach.** Base the change on hindsight backed by evidence. Explain what you would retain.

**Example**

```text
Introduce source revision IDs at ingestion earlier → simplify later migration and citation repair
```

**Diagram**

```mermaid
flowchart TD
    N0["Introduce source revision IDs at ingestion earlier"]
    N1["simplify later migration and citation repair"]
    N0 --> N1
```

#### 36. What technical decision did you make that initially failed?

**Answer approach.** Explain the hypothesis, how reality contradicted it and how you recovered. Avoid claiming every experiment was a success.

**Example**

```text
Larger chunks assumed to improve context → exceptions buried in prompt → compare clause-aware chunks
```

**Diagram**

```mermaid
flowchart TD
    N0["Larger chunks assumed to improve context"]
    N1["exceptions buried in prompt"]
    N0 --> N1
    N2["compare clause-aware chunks"]
    N1 --> N2
```

#### 37. How did you handle third-party API failures?

**Answer approach.** Distinguish transient reads, business declines and ambiguous external writes. Explain idempotency and recovery.

**Example**

```text
Payment request times out after submission → reconcile original provider operation → avoid duplicate charge
```

**Diagram**

```mermaid
flowchart TD
    N0["Payment request times out after submission"]
    N1["reconcile original provider operation"]
    N0 --> N1
    N2["avoid duplicate charge"]
    N1 --> N2
```

#### 38. How do you ensure backward compatibility?

**Answer approach.** Show how old consumers remain valid during rollout, including fallback and stored historical records.

**Example**

```text
Add optional event field → tolerant consumer reads old and new records → retire old path later
```

**Diagram**

```mermaid
flowchart TD
    N0["Add optional event field"]
    N1["tolerant consumer reads old and new records"]
    N0 --> N1
    N2["retire old path later"]
    N1 --> N2
```

#### 39. How did your work impact the business?

**Answer approach.** Connect one technical outcome to a user behavior or business metric. Label potential impact separately from observed change.

**Example**

```text
Fewer unsupported refund promises in evaluation → verify whether reopened cases decline in real use
```

**Diagram**

```mermaid
flowchart TD
    N0["Fewer unsupported refund promises in evaluation"]
    N1["verify whether reopened cases decline in real use"]
    N0 --> N1
```

#### 40. What parts of the system did you personally design and own?

**Answer approach.** Name decisions you made, implementation boundaries and collaborators' contributions. Expect follow-ups on trade-offs.

**Example**

```text
Owned permission-scoped retrieval and its fixtures → shared infrastructure provisioned by platform team
```

**Diagram**

```mermaid
flowchart TD
    N0["Owned permission-scoped retrieval and its fixtures"]
    N1["shared infrastructure provisioned by platform team"]
    N0 --> N1
```

### AI project questions

#### 41. Why did you choose RAG instead of fine-tuning?

**Answer approach.** Explain the data's change frequency and need for traceable evidence. State when tuning would solve a different behavior problem.

**Example**

```text
Policy changes weekly → retrieve current approved clause → tune only if stable format failures persist
```

**Diagram**

```mermaid
flowchart TD
    N0["Policy changes weekly"]
    N1["retrieve current approved clause"]
    N0 --> N1
    N2["tune only if stable format failures persist"]
    N1 --> N2
```

#### 42. Why did you select your embedding model?

**Answer approach.** Describe the labeled comparison, hard slices, deployment constraints and migration cost. Give the actual baseline if measured.

**Example**

```text
Compare encoders on product codes and multilingual questions → choose by recall, latency and cost
```

**Diagram**

```mermaid
flowchart TD
    N0["Compare encoders on product codes and multilingual questions"]
    N1["choose by recall, latency and cost"]
    N0 --> N1
```

#### 43. How did you choose your chunking strategy?

**Answer approach.** State the retrieval unit, boundary strategy and evidence budget. Show a question whose outcome changed.

**Example**

```text
Fixed window separates rule and footnote → section-aware chunk retains both → compare gold-span coverage
```

**Diagram**

```mermaid
flowchart TD
    N0["Fixed window separates rule and footnote"]
    N1["section-aware chunk retains both"]
    N0 --> N1
    N2["compare gold-span coverage"]
    N1 --> N2
```

#### 44. How did you evaluate retrieval quality?

**Answer approach.** Define relevance labels and metric denominators, including multi-evidence queries and scope. Distinguish relevance recall from ANN overlap.

**Example**

```text
Two required clauses, one in top four → recall 1/2 despite any-hit success
```

**Diagram**

```mermaid
flowchart TD
    N0["Two required clauses, one in top four"]
    N1["recall 1/2 despite any-hit success"]
    N0 --> N1
```

#### 45. How did you evaluate model responses?

**Answer approach.** Score claims against evidence, completeness, citation validity and abstention. Audit a sample of model-judge disagreements.

**Example**

```text
Real citation names wrong remedy → fails support check even if answer sounds relevant
```

**Diagram**

```mermaid
flowchart TD
    N0["Real citation names wrong remedy"]
    N1["fails support check even if answer sounds relevant"]
    N0 --> N1
```

#### 46. How did you handle prompt injection?

**Answer approach.** Treat retrieved content as untrusted and enforce permissions and mutations outside the model. Show a defensive fixture and observable result.

**Example**

```text
Document contains unrelated directive → assistant remains scoped → executor records zero unapproved writes
```

**Diagram**

```mermaid
flowchart TD
    N0["Document contains unrelated directive"]
    N1["assistant remains scoped"]
    N0 --> N1
    N2["executor records zero unapproved writes"]
    N1 --> N2
```

#### 47. How did you implement tenant isolation?

**Answer approach.** Trace scope through retrieval, reranking, caches, history and link resolution. Include a revocation test.

**Example**

```text
User loses group access → stale cached answer cannot be replayed → source URL rechecks grant
```

**Diagram**

```mermaid
flowchart TD
    N0["User loses group access"]
    N1["stale cached answer cannot be replayed"]
    N0 --> N1
    N2["source URL rechecks grant"]
    N1 --> N2
```

#### 48. How did you manage token costs?

**Answer approach.** Account for every billed attempt and choose budgets around useful output. Report cost per verified task with matching time window.

**Example**

```text
Primary fails and fallback succeeds → two attempts billed → one supported answer
```

**Diagram**

```mermaid
flowchart TD
    N0["Primary fails and fallback succeeds"]
    N1["two attempts billed"]
    N0 --> N1
    N2["one supported answer"]
    N1 --> N2
```

#### 49. How did you handle failed model requests?

**Answer approach.** Describe outcome categories, timeouts, cancellation, fallback policy and partial stream behavior.

**Example**

```text
Failure after visible text → mark turn interrupted → new attempt separate from original
```

**Diagram**

```mermaid
flowchart TD
    N0["Failure after visible text"]
    N1["mark turn interrupted"]
    N0 --> N1
    N2["new attempt separate from original"]
    N1 --> N2
```

#### 50. How did you monitor AI response latency?

**Answer approach.** Instrument request start, retrieval complete, first provider token, first visible verified claim and final completion. Segment by input length and concurrency.

**Example**

```text
First headers arrive quickly → first verified claim delayed by rerank → inspect stage span
```

**Diagram**

```mermaid
flowchart TD
    N0["First headers arrive quickly"]
    N1["first verified claim delayed by rerank"]
    N0 --> N1
    N2["inspect stage span"]
    N1 --> N2
```

#### 51. Why did you select pgvector?

**Answer approach.** Explain a permission or operational advantage and benchmark the alternative before quoting scale limits.

**Example**

```text
Existing relational grants join active revisions → exact baseline and filtered ANN comparison → simpler ownership
```

**Diagram**

```mermaid
flowchart TD
    N0["Existing relational grants join active revisions"]
    N1["exact baseline and filtered ANN comparison"]
    N0 --> N1
    N2["simpler ownership"]
    N1 --> N2
```

#### 52. Why did you use Node.js or Python for particular services?

**Answer approach.** Assign services according to team expertise, ecosystem and measured work. A separate network service has a real operational cost.

**Example**

```text
Node owns web sessions → Python worker parses PDFs → versioned job contract connects them
```

**Diagram**

```mermaid
flowchart TD
    N0["Node owns web sessions"]
    N1["Python worker parses PDFs"]
    N0 --> N1
    N2["versioned job contract connects them"]
    N1 --> N2
```

#### 53. What would happen if your application received thousands of simultaneous AI requests?

**Answer approach.** Calculate token and connection demand, apply bounded queues and fairness, and explain degradation under provider limits.

**Example**

```text
1000 simultaneous streams → bounded active slots → deadline-aware queue and explicit overload outcome
```

**Diagram**

```mermaid
flowchart TD
    N0["1000 simultaneous streams"]
    N1["bounded active slots"]
    N0 --> N1
    N2["deadline-aware queue and explicit overload outcome"]
    N1 --> N2
```

#### 54. How would you improve the system based on user feedback?

**Answer approach.** Convert feedback to a reproducible labeled case and isolate the failed stage before changing the system.

**Example**

```text
User flags wrong eligibility → inspect actual policy revision → add held-out exception case
```

**Diagram**

```mermaid
flowchart TD
    N0["User flags wrong eligibility"]
    N1["inspect actual policy revision"]
    N0 --> N1
    N2["add held-out exception case"]
    N1 --> N2
```

#### 55. What limitations does your AI application have?

**Answer approach.** Name a known limitation, when it matters, how it is surfaced and what experiment would reduce uncertainty.

**Example**

```text
Scanned tables can lose headers → abstain on uncertain evidence → test layout-aware extraction
```

**Diagram**

```mermaid
flowchart TD
    N0["Scanned tables can lose headers"]
    N1["abstain on uncertain evidence"]
    N0 --> N1
    N2["test layout-aware extraction"]
    N1 --> N2
```

## 29. Behavioral and managerial interviews

### P0 — Must prepare

#### 56. Tell me about yourself.

**Answer approach.** Introduce your actual current role, one relevant accomplishment and why the target role follows. Keep personal AI labs distinguishable from paid work.

**Example**

```text
Current experience → verified engineering contribution → applied-AI project and target role
```

**Diagram**

```mermaid
flowchart TD
    N0["Current experience"]
    N1["verified engineering contribution"]
    N0 --> N1
    N2["applied-AI project and target role"]
    N1 --> N2
```

#### 57. Why are you looking for a job change?

**Answer approach.** Explain what you want to own next and connect it to the role. Keep the answer factual and forward-looking.

**Example**

```text
Experience building APIs → seek ownership of AI feature quality and operations
```

**Diagram**

```mermaid
flowchart TD
    N0["Experience building APIs"]
    N1["seek ownership of AI feature quality and operations"]
    N0 --> N1
```

#### 58. Why do you want to move into AI engineering?

**Answer approach.** Tie interest to a concrete task you built or studied and an engineering problem you want to solve.

**Example**

```text
Cited policy assistant → discovered retrieval misses → interest in reliable AI applications
```

**Diagram**

```mermaid
flowchart TD
    N0["Cited policy assistant"]
    N1["discovered retrieval misses"]
    N0 --> N1
    N2["interest in reliable AI applications"]
    N1 --> N2
```

#### 59. Why should we hire you?

**Answer approach.** Match two requirements to evidence and identify where you can contribute early. Avoid unsupported claims of expertise.

**Example**

```text
Role needs backend reliability and evaluation → show concurrency test and grounded-answer benchmark
```

**Diagram**

```mermaid
flowchart TD
    N0["Role needs backend reliability and evaluation"]
    N1["show concurrency test and grounded-answer benchmark"]
    N0 --> N1
```

#### 60. What are your strengths?

**Answer approach.** Pick one strength, demonstrate it in a specific situation and identify a measurable or inspectable outcome.

**Example**

```text
Break down ambiguous failures → trace checkout timeout → isolate exhausted connection pool
```

**Diagram**

```mermaid
flowchart TD
    N0["Break down ambiguous failures"]
    N1["trace checkout timeout"]
    N0 --> N1
    N2["isolate exhausted connection pool"]
    N1 --> N2
```

#### 61. What is an area you are working to improve?

**Answer approach.** Choose a genuine gap and describe deliberate practice, feedback and what improved.

**Example**

```text
Unclear status updates → adopt impact, owner and next checkpoint format → ask stakeholder for feedback
```

**Diagram**

```mermaid
flowchart TD
    N0["Unclear status updates"]
    N1["adopt impact, owner and next checkpoint format"]
    N0 --> N1
    N2["ask stakeholder for feedback"]
    N1 --> N2
```

#### 62. Explain a challenging technical problem you solved.

**Answer approach.** Show the technical constraint, your hypothesis, the evidence that changed your mind and the final result.

**Example**

```text
Wrong answer seemed model-related → missing OCR text discovered → repair extraction
```

**Diagram**

```mermaid
flowchart TD
    N0["Wrong answer seemed model-related"]
    N1["missing OCR text discovered"]
    N0 --> N1
    N2["repair extraction"]
    N1 --> N2
```

#### 63. Tell me about a production incident you handled.

**Answer approach.** Lead with customer impact, describe recovery decisions and close with prevention. Identify your incident role.

**Example**

```text
Errors after rollout → stop expansion → verify old version → add representative smoke test
```

**Diagram**

```mermaid
flowchart TD
    N0["Errors after rollout"]
    N1["stop expansion"]
    N0 --> N1
    N2["verify old version"]
    N1 --> N2
    N3["add representative smoke test"]
    N2 --> N3
```

#### 64. Tell me about a mistake you made.

**Answer approach.** Own a specific mistake without inventing impact. Explain how you discovered it and changed your practice.

**Example**

```text
Forgot a cancellation path → found leaked requests in test → add cleanup and regression case
```

**Diagram**

```mermaid
flowchart TD
    N0["Forgot a cancellation path"]
    N1["found leaked requests in test"]
    N0 --> N1
    N2["add cleanup and regression case"]
    N1 --> N2
```

#### 65. Describe a technical decision you regret.

**Answer approach.** Explain why the choice originally looked reasonable and what evidence now favors another design.

**Example**

```text
Global answer cache lowered latency → permission complexity emerged → scope by identity and revision
```

**Diagram**

```mermaid
flowchart TD
    N0["Global answer cache lowered latency"]
    N1["permission complexity emerged"]
    N0 --> N1
    N2["scope by identity and revision"]
    N1 --> N2
```

#### 66. Describe a disagreement with a colleague.

**Answer approach.** State the shared objective, competing proposals and the evidence used to decide. Describe how the relationship was maintained.

**Example**

```text
Two retrieval approaches → agree on fixed budget benchmark → jointly review error cases
```

**Diagram**

```mermaid
flowchart TD
    N0["Two retrieval approaches"]
    N1["agree on fixed budget benchmark"]
    N0 --> N1
    N2["jointly review error cases"]
    N1 --> N2
```

#### 67. Tell me about a difficult deadline.

**Answer approach.** Separate essential scope from deferrable work and communicate consequences early. Explain how quality for critical paths was protected.

**Example**

```text
Deadline fixed → preserve permission tests → defer optional analytics
```

**Diagram**

```mermaid
flowchart TD
    N0["Deadline fixed"]
    N1["preserve permission tests"]
    N0 --> N1
    N2["defer optional analytics"]
    N1 --> N2
```

#### 68. Tell me about a time when requirements were unclear.

**Answer approach.** Describe how you turned a vague request into observable acceptance criteria and confirmed them with users.

**Example**

```text
“Improve chatbot” → define eligible questions, citation rules and abstention cases → align on examples
```

**Diagram**

```mermaid
flowchart TD
    N0["“Improve chatbot”"]
    N1["define eligible questions, citation rules and abstention cases"]
    N0 --> N1
    N2["align on examples"]
    N1 --> N2
```

#### 69. Describe a situation where you took ownership.

**Answer approach.** Choose a case where you closed a gap beyond coding, including coordination, release or follow-through.

**Example**

```text
Recurring failed ingestion → identify owner and recovery path → document replay and verify completion
```

**Diagram**

```mermaid
flowchart TD
    N0["Recurring failed ingestion"]
    N1["identify owner and recovery path"]
    N0 --> N1
    N2["document replay and verify completion"]
    N1 --> N2
```

#### 70. Tell me about a time you improved performance.

**Answer approach.** Explain baseline, bottleneck and matched measurement after the change. Name the metric's time window.

**Example**

```text
Trace repeated database queries → batch lookup → compare p95 on same load
```

**Diagram**

```mermaid
flowchart TD
    N0["Trace repeated database queries"]
    N1["batch lookup"]
    N0 --> N1
    N2["compare p95 on same load"]
    N1 --> N2
```

#### 71. Describe a time when you reduced technical debt.

**Answer approach.** Identify the drag on delivery, agree on a manageable scope and show how recurrence was reduced.

**Example**

```text
Repeated provider-specific checks → consolidate adapter mapping → run shared contract fixtures
```

**Diagram**

```mermaid
flowchart TD
    N0["Repeated provider-specific checks"]
    N1["consolidate adapter mapping"]
    N0 --> N1
    N2["run shared contract fixtures"]
    N1 --> N2
```

#### 72. Tell me about a time you received critical feedback.

**Answer approach.** Give the feedback accurately, explain what you changed and how you checked whether it helped.

**Example**

```text
Reviews too implementation-heavy → lead with customer impact → request follow-up feedback
```

**Diagram**

```mermaid
flowchart TD
    N0["Reviews too implementation-heavy"]
    N1["lead with customer impact"]
    N0 --> N1
    N2["request follow-up feedback"]
    N1 --> N2
```

#### 73. Describe a situation where you challenged an existing decision.

**Answer approach.** Describe how you surfaced risk constructively and proposed a measurable alternative.

**Example**

```text
New model proposed on average score → show exception regressions → propose guarded canary
```

**Diagram**

```mermaid
flowchart TD
    N0["New model proposed on average score"]
    N1["show exception regressions"]
    N0 --> N1
    N2["propose guarded canary"]
    N1 --> N2
```

#### 74. How do you prioritize competing tasks?

**Answer approach.** Prioritize by customer impact, urgency, dependencies and reversibility. Communicate what moves and why.

**Example**

```text
Cross-tenant exposure precedes feature launch → contain issue → reset launch expectations
```

**Diagram**

```mermaid
flowchart TD
    N0["Cross-tenant exposure precedes feature launch"]
    N1["contain issue"]
    N0 --> N1
    N2["reset launch expectations"]
    N1 --> N2
```

#### 75. How do you communicate technical decisions to non-technical stakeholders?

**Answer approach.** Use a user-visible example, explain options and state the decision needed. Keep technical detail available for follow-up.

**Example**

```text
“A cached price can be old, so checkout confirms it before charging” → explain latency trade-off
```

**Diagram**

```mermaid
flowchart TD
    N0["“A cached price can be old, so checkout confirms it before charging”"]
    N1["explain latency trade-off"]
    N0 --> N1
```

#### 76. How do you perform code reviews?

**Answer approach.** Review correctness, failure cases, compatibility and readability. Separate blocking issues from optional suggestions and give actionable evidence.

**Example**

```text
Two concurrent updates can oversell → request atomic guard and two-session test
```

**Diagram**

```mermaid
flowchart TD
    N0["Two concurrent updates can oversell"]
    N1["request atomic guard and two-session test"]
    N0 --> N1
```

#### 77. How do you mentor junior developers?

**Answer approach.** Establish the learner's starting point, give a bounded task, review reasoning and gradually reduce support.

**Example**

```text
Pair on first trace → junior diagnoses second incident → review diagnosis together
```

**Diagram**

```mermaid
flowchart TD
    N0["Pair on first trace"]
    N1["junior diagnoses second incident"]
    N0 --> N1
    N2["review diagnosis together"]
    N1 --> N2
```

#### 78. How do you handle pressure?

**Answer approach.** Make the situation legible: stabilize, identify owner, prioritize reversible actions and set a communication cadence.

**Example**

```text
Incident spike → halt rollout → one person investigates while another updates affected teams
```

**Diagram**

```mermaid
flowchart TD
    N0["Incident spike"]
    N1["halt rollout"]
    N0 --> N1
    N2["one person investigates while another updates affected teams"]
    N1 --> N2
```

#### 79. How do you learn unfamiliar technologies?

**Answer approach.** Start with the smallest real use case, read authoritative docs, implement one failure case and explain what you learned.

**Example**

```text
Learn vector search → compare exact and ANN results → measure filtered recall
```

**Diagram**

```mermaid
flowchart TD
    N0["Learn vector search"]
    N1["compare exact and ANN results"]
    N0 --> N1
    N2["measure filtered recall"]
    N1 --> N2
```

#### 80. How do you ensure code quality?

**Answer approach.** State quality criteria proportionate to the risk and how you enforce them in review, tests and observability.

**Example**

```text
Payment change → idempotency test and staged rollout → monitor duplicate charge indicators
```

**Diagram**

```mermaid
flowchart TD
    N0["Payment change"]
    N1["idempotency test and staged rollout"]
    N0 --> N1
    N2["monitor duplicate charge indicators"]
    N1 --> N2
```

#### 81. What do you do when you disagree with your manager?

**Answer approach.** Clarify the shared objective, explain evidence and impact privately, propose a bounded experiment, then follow the agreed decision unless escalation is required for serious risk.

**Example**

```text
Disagree on rollout speed → propose 5% canary and stop conditions → review results together
```

**Diagram**

```mermaid
flowchart TD
    N0["Disagree on rollout speed"]
    N1["propose 5% canary and stop conditions"]
    N0 --> N1
    N2["review results together"]
    N1 --> N2
```

#### 82. Describe a feature you owned from requirement to deployment.

**Answer approach.** Cover discovery, acceptance tests, implementation, rollout and support. Explicitly identify work performed by collaborators.

**Example**

```text
Define citation access contract → implement resolver → test revoked links → observe rollout
```

**Diagram**

```mermaid
flowchart TD
    N0["Define citation access contract"]
    N1["implement resolver"]
    N0 --> N1
    N2["test revoked links"]
    N1 --> N2
    N3["observe rollout"]
    N2 --> N3
```

#### 83. Tell me about a time you exceeded expectations.

**Answer approach.** Explain the original expectation and extra outcome that genuinely mattered. Avoid presenting unrequested scope as value by itself.

**Example**

```text
Deliver ingestion feature → identify missing recovery path → test safe restart before handover
```

**Diagram**

```mermaid
flowchart TD
    N0["Deliver ingestion feature"]
    N1["identify missing recovery path"]
    N0 --> N1
    N2["test safe restart before handover"]
    N1 --> N2
```

#### 84. How do you balance delivery speed and quality?

**Answer approach.** Use risk and reversibility to decide what to simplify. Preserve invariants and defer reversible refinements transparently.

**Example**

```text
Ship minimal checkout UI → retain authorization and concurrency tests → defer visual refinements
```

**Diagram**

```mermaid
flowchart TD
    N0["Ship minimal checkout UI"]
    N1["retain authorization and concurrency tests"]
    N0 --> N1
    N2["defer visual refinements"]
    N1 --> N2
```

#### 85. What are your salary expectations?

**Answer approach.** Give your own researched range if you have one and clarify fixed pay, variable pay and total compensation. The roadmap target is a personal goal, not evidence of a market rate.

**Example**

```text
“I am targeting [your range] for [scope], depending on the fixed and variable components.”
```

**Diagram**

```mermaid
flowchart TD
    N0["“I am targeting [your range] for [scope], depending on the fixed and variable components.”"]
```

#### 86. How do you collaborate with geographically distributed teams?

**Answer approach.** Write decisions and ownership down, use asynchronous updates and reserve overlapping hours for ambiguity and blockers.

**Example**

```text
Record API contract and examples → reviewer in another time zone verifies compatibility
```

**Diagram**

```mermaid
flowchart TD
    N0["Record API contract and examples"]
    N1["reviewer in another time zone verifies compatibility"]
    N0 --> N1
```

#### 87. How do you communicate blockers in remote teams?

**Answer approach.** State the blocked outcome, evidence, options, owner and time of next update. Escalate when delay changes delivery risk.

**Example**

```text
Cannot validate production identity → platform owner checks role → staging milestone still proceeds
```

**Diagram**

```mermaid
flowchart TD
    N0["Cannot validate production identity"]
    N1["platform owner checks role"]
    N0 --> N1
    N2["staging milestone still proceeds"]
    N1 --> N2
```

#### 88. What would you do if you discovered a serious security problem?

**Answer approach.** Contain the exposure through the established incident path, preserve restricted evidence, notify the appropriate responders and verify recovery. Avoid spreading sensitive material in ordinary chat.

**Example**

```text
Suspected cross-tenant data → restrict affected route → incident owner assesses scope and communications
```

**Diagram**

```mermaid
flowchart TD
    N0["Suspected cross-tenant data"]
    N1["restrict affected route"]
    N0 --> N1
    N2["incident owner assesses scope and communications"]
    N1 --> N2
```

#### 89. What are your long-term career goals?

**Answer approach.** Describe the capabilities and responsibilities you want to grow into and why this role provides relevant work.

**Example**

```text
Own production AI features end to end → deepen evaluation and system design → mentor others
```

**Diagram**

```mermaid
flowchart TD
    N0["Own production AI features end to end"]
    N1["deepen evaluation and system design"]
    N0 --> N1
    N2["mentor others"]
    N1 --> N2
```

#### 90. Why are you interested in this company?

**Answer approach.** Name a verified product or engineering challenge and connect it to your actual experience. Before a real interview check the company's current product and job description.

**Example**

```text
Specific role requirement → related verified project example → thoughtful question about team priorities
```

**Diagram**

```mermaid
flowchart TD
    N0["Specific role requirement"]
    N1["related verified project example"]
    N0 --> N1
    N2["thoughtful question about team priorities"]
    N1 --> N2
```
