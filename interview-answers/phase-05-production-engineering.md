# Phase 5 — Production engineering

## Testing

### 1. What is unit testing?

**Answer.** Exercise a small unit of behavior with deterministic inputs. Keep real logic inside the unit and isolate slow or unreliable collaborators. Assert observable results and edge cases.

**Example**

```text
Cart with two mugs at 250 cents → calculate subtotal → assert 500 cents
```

**Diagram**

```mermaid
flowchart TD
    N0["Cart with two mugs at 250 cents"]
    N1["calculate subtotal"]
    N0 --> N1
    N2["assert 500 cents"]
    N1 --> N2
```

### 2. What is integration testing?

**Answer.** Exercise real boundaries together, such as an order repository with PostgreSQL. This catches schema, query and transaction behavior that in-memory doubles can miss.

**Example**

```text
POST order through app → commit to isolated database → assert exactly one order row
```

**Diagram**

```mermaid
flowchart TD
    N0["POST order through app"]
    N1["commit to isolated database"]
    N0 --> N1
    N2["assert exactly one order row"]
    N1 --> N2
```

### 3. What is end-to-end testing?

**Answer.** Drive a complete user journey through the deployed test stack or a representative environment. Cover high-value paths and keep fixtures under control.

**Example**

```text
Sign in through browser → buy test item → confirmation and order history agree
```

**Diagram**

```mermaid
flowchart TD
    N0["Sign in through browser"]
    N1["buy test item"]
    N0 --> N1
    N2["confirmation and order history agree"]
    N1 --> N2
```

### 4. What is regression testing?

**Answer.** A regression test captures behavior that should continue working after changes. For a bug, reproduce its observable symptom with a failing assertion before applying the fix.

**Example**

```text
Lost reply led to duplicate order → replay same attempt in test → assert one reservation
```

**Diagram**

```mermaid
flowchart TD
    N0["Lost reply led to duplicate order"]
    N1["replay same attempt in test"]
    N0 --> N1
    N2["assert one reservation"]
    N1 --> N2
```

### 5. What is smoke testing?

**Answer.** Smoke testing checks a small set of critical operations after a build or deployment. Use safe test data and make failures actionable.

**Example**

```text
Deploy candidate → check readiness and read a known test product → stop rollout if unavailable
```

**Diagram**

```mermaid
flowchart TD
    N0["Deploy candidate"]
    N1["check readiness and read a known test product"]
    N0 --> N1
    N2["stop rollout if unavailable"]
    N1 --> N2
```

### 6. What is the testing pyramid?

**Answer.** The pyramid balances many fast focused tests, fewer boundary tests and a small set of expensive full journeys. Choose by risk and where a defect can actually be observed.

**Example**

```text
Discount calculation → unit; stock locking → real database integration; checkout navigation → browser journey
```

**Diagram**

```mermaid
flowchart TD
    N0["Discount calculation"]
    N1["unit; stock locking"]
    N0 --> N1
    N2["real database integration; checkout navigation"]
    N1 --> N2
    N3["browser journey"]
    N2 --> N3
```

### 7. What is Test-Driven Development?

**Answer.** TDD cycles through a failing behavioral example, the smallest implementation that passes, and refactoring while keeping the test green.

**Example**

```text
Assert zero stock rejects checkout → implement guard → simplify reservation code with test passing
```

**Diagram**

```mermaid
flowchart TD
    N0["Assert zero stock rejects checkout"]
    N1["implement guard"]
    N0 --> N1
    N2["simplify reservation code with test passing"]
    N1 --> N2
```

### 8. What is the difference between mocks, stubs, spies and fakes?

**Answer.** A stub returns controlled results, a spy records calls, a mock verifies an interaction expectation and a fake implements simplified working behavior. Libraries sometimes use these names differently.

**Example**

```text
Stub gateway returns declined → spy records notification attempts → assert no success receipt
```

**Diagram**

```mermaid
flowchart TD
    N0["Stub gateway returns declined"]
    N1["spy records notification attempts"]
    N0 --> N1
    N2["assert no success receipt"]
    N1 --> N2
```

### 9. How do you test asynchronous functions?

**Answer.** Await the returned promise and explicitly assert the rejection path. Control clocks and deferred dependencies instead of sleeping for arbitrary intervals.

**Example**

```text
Promise rejects on missing SKU → await rejection assertion → test fails if operation unexpectedly resolves
```

**Diagram**

```mermaid
flowchart TD
    N0["Promise rejects on missing SKU"]
    N1["await rejection assertion"]
    N0 --> N1
    N2["test fails if operation unexpectedly resolves"]
    N1 --> N2
```

### 10. How do you test Express APIs?

**Answer.** Call the real Express app with representative headers and bodies, then assert status, response and persisted effects. Keep server startup separate from app construction.

**Example**

```text
Invalid quantity → POST /orders → expect client error and zero new rows
```

**Diagram**

```mermaid
flowchart TD
    N0["Invalid quantity"]
    N1["POST /orders"]
    N0 --> N1
    N2["expect client error and zero new rows"]
    N1 --> N2
```

### 11. What is Jest?

**Answer.** Jest provides a JavaScript test runner, assertion APIs, mocks and lifecycle hooks. Ensure async work completes before a test ends and restore shared state between tests.

**Example**

```text
Arrange controlled gateway → run checkout → expect returned status to equal pending
```

**Diagram**

```mermaid
flowchart TD
    N0["Arrange controlled gateway"]
    N1["run checkout"]
    N0 --> N1
    N2["expect returned status to equal pending"]
    N1 --> N2
```

### 12. What is Vitest?

**Answer.** Vitest is a JavaScript and TypeScript testing framework integrated with Vite tooling. Use isolated fixtures and restore timers and mocks after each relevant test.

**Example**

```text
Freeze clock in test → advance past hold expiry → verify seat becomes available
```

**Diagram**

```mermaid
flowchart TD
    N0["Freeze clock in test"]
    N1["advance past hold expiry"]
    N0 --> N1
    N2["verify seat becomes available"]
    N1 --> N2
```

### 13. What is Supertest?

**Answer.** Supertest sends HTTP-style requests against a Node application or server and asserts responses. It exercises routing and middleware together without deploying the app.

**Example**

```text
request(app).get('/health').expect(200) → route runs → status assertion completes
```

**Diagram**

```mermaid
flowchart TD
    N0["request(app).get(&#x27;/health&#x27;).expect(200)"]
    N1["route runs"]
    N0 --> N1
    N2["status assertion completes"]
    N1 --> N2
```

### 14. What is React Testing Library?

**Answer.** React Testing Library queries rendered UI through user-facing semantics and encourages behavior-focused assertions. Wait for observable changes after asynchronous actions.

**Example**

```text
Find Save button by role → activate it → await visible Saved status
```

**Diagram**

```mermaid
flowchart TD
    N0["Find Save button by role"]
    N1["activate it"]
    N0 --> N1
    N2["await visible Saved status"]
    N1 --> N2
```

### 15. What is Playwright?

**Answer.** Playwright automates real browser contexts and supports locators, navigation and retrying assertions. Isolate user sessions so workflows cannot leak state into each other.

**Example**

```text
New browser context → fill checkout form → assert confirmation heading
```

**Diagram**

```mermaid
flowchart TD
    N0["New browser context"]
    N1["fill checkout form"]
    N0 --> N1
    N2["assert confirmation heading"]
    N1 --> N2
```

### 16. How do you test React components?

**Answer.** Render with realistic props and providers, act as a user and assert accessible outcomes. Test pending, success and error states separately.

**Example**

```text
Render checkout → click Pay → pending indicator → declined message with retry action
```

**Diagram**

```mermaid
flowchart TD
    N0["Render checkout"]
    N1["click Pay"]
    N0 --> N1
    N2["pending indicator"]
    N1 --> N2
    N3["declined message with retry action"]
    N2 --> N3
```

### 17. How do you test database transactions?

**Answer.** Use a real database and separate connections for concurrency tests. Coordinate competing operations explicitly and assert the final invariant after commit and rollback.

**Example**

```text
Two sessions claim last mug → one conditional update succeeds → final stock zero and one order
```

**Diagram**

```mermaid
flowchart TD
    N0["Two sessions claim last mug"]
    N1["one conditional update succeeds"]
    N0 --> N1
    N2["final stock zero and one order"]
    N1 --> N2
```

### 18. How do you test authentication middleware?

**Answer.** Test missing, invalid, expired and valid credentials and the resulting identity scope. Validate authorization separately with two real resource owners.

**Example**

```text
Token for tenant A → request tenant B invoice → deny and return no invoice data
```

**Diagram**

```mermaid
flowchart TD
    N0["Token for tenant A"]
    N1["request tenant B invoice"]
    N0 --> N1
    N2["deny and return no invoice data"]
    N1 --> N2
```

### 19. How do you test a failed third-party API?

**Answer.** Control dependency outcomes at the network or adapter boundary. Simulate a failure before acceptance and a lost response after acceptance, since they need different recovery.

**Example**

```text
Provider records charge then times out → checkout pending → reconciliation finds one existing charge
```

**Diagram**

```mermaid
flowchart TD
    N0["Provider records charge then times out"]
    N1["checkout pending"]
    N0 --> N1
    N2["reconciliation finds one existing charge"]
    N1 --> N2
```

### 20. What is test coverage?

**Answer.** Coverage measures which statements, branches or functions ran. Inspect uncovered critical paths and pair execution metrics with behavioral assertions.

**Example**

```text
Success branch covered → decline branch never ran → add test for rejected payment
```

**Diagram**

```mermaid
flowchart TD
    N0["Success branch covered"]
    N1["decline branch never ran"]
    N0 --> N1
    N2["add test for rejected payment"]
    N1 --> N2
```

### 21. Why does 100% coverage not guarantee reliable software?

**Answer.** Executing a statement proves it ran, while an incorrect assertion or missing invariant can let bad results pass. Test meaningful boundaries and error outcomes.

**Example**

```text
Test invokes priceCalculator on all branches → no total asserted → wrong rounding can pass
```

**Diagram**

```mermaid
flowchart TD
    N0["Test invokes priceCalculator on all branches"]
    N1["no total asserted"]
    N0 --> N1
    N2["wrong rounding can pass"]
    N1 --> N2
```

### 22. What is contract testing?

**Answer.** Contract tests verify agreed request, response or event behavior across independently changing components. Include semantic details such as units and optional field handling.

**Example**

```text
Orders expects amount in cents → provider fixture returns matching type and units → verify contract in CI
```

**Diagram**

```mermaid
flowchart TD
    N0["Orders expects amount in cents"]
    N1["provider fixture returns matching type and units"]
    N0 --> N1
    N2["verify contract in CI"]
    N1 --> N2
```

### 23. How do you reduce flaky tests?

**Answer.** Identify nondeterministic dependencies such as shared data, real time, race-prone waits or unmanaged retries. Make setup independent and wait on explicit conditions.

**Example**

```text
Replace fixed 200 ms sleep → wait for completion event with deadline → deterministic assertion
```

**Diagram**

```mermaid
flowchart TD
    N0["Replace fixed 200 ms sleep"]
    N1["wait for completion event with deadline"]
    N0 --> N1
    N2["deterministic assertion"]
    N1 --> N2
```

### 24. How do you test WebSocket or streaming APIs?

**Answer.** Test framing, ordering, cancellation and cleanup. Network chunks can split messages or combine several messages, so choose fixtures with awkward boundaries.

**Example**

```text
Split one UTF-8 character across chunks → streaming decoder reconstructs text → disconnect releases resources
```

**Diagram**

```mermaid
flowchart TD
    N0["Split one UTF-8 character across chunks"]
    N1["streaming decoder reconstructs text"]
    N0 --> N1
    N2["disconnect releases resources"]
    N1 --> N2
```

### 25. How do you integrate tests into CI/CD?

**Answer.** Run fast checks on each change, integration tests against isolated dependencies and critical journey checks on candidates. Promote the same artifact after passing checks and retain failure diagnostics.

**Example**

```text
Commit → unit and integration tests → build candidate → smoke test staged deployment
```

**Diagram**

```mermaid
flowchart TD
    N0["Commit"]
    N1["unit and integration tests"]
    N0 --> N1
    N2["build candidate"]
    N1 --> N2
    N3["smoke test staged deployment"]
    N2 --> N3
```

### 26. How do you test non-deterministic AI responses?

**Answer.** Test deterministic contracts directly and evaluate variable answer quality across a representative dataset. Use rubrics, repeated samples when warranted and human review for ambiguous results.

**Example**

```text
Require cited passage IDs → validate citation exists → score support and relevance across held-out questions
```

**Diagram**

```mermaid
flowchart TD
    N0["Require cited passage IDs"]
    N1["validate citation exists"]
    N0 --> N1
    N2["score support and relevance across held-out questions"]
    N1 --> N2
```

## Follow one release from commit to customer

The order API is a Linux process. Docker packages its user-space files and startup command. CI produces evidence about a particular revision and image. CD places that image into an environment and checks whether customers can actually use it. When a deployment fails, first identify which boundary failed. A passing build cannot prove the process is listening, and a listening process cannot prove it can commit an order.

Examples assume a Linux host with systemd where indicated, Docker Compose v2, and an illustrative Node application. Shell commands are for a disposable learning environment or an authorized service. Names such as orders.service, orders-api and orders.example.com stand for the unit, container and hostname in that environment.

## Git

### 1. What is the difference between Git and GitHub?

**Interview answer.** Git is a distributed version-control system storing commits and references locally. GitHub hosts repositories and adds collaboration, review and workflow facilities.

**Example**

```text
Local commit → push branch → open pull request
```

```mermaid
flowchart TD
    N0["Local commit"]
    N1["push branch"]
    N0 --> N1
    N2["open pull request"]
    N1 --> N2
```

### 2. What is the difference between `git fetch` and `git pull`?

**Interview answer.** Fetch updates remote-tracking references. Pull fetches and integrates the configured branch using the selected merge or rebase policy.

**Example**

```text
Fetch origin → inspect origin/main → decide how to integrate
```

```mermaid
flowchart TD
    N0["Fetch origin"]
    N1["inspect origin/main"]
    N0 --> N1
    N2["decide how to integrate"]
    N1 --> N2
```

### 3. What is the difference between merge and rebase?

**Interview answer.** Merge combines histories and may create a merge commit. Rebase replays changes onto a new base, producing new commit identities. Coordinate before rewriting shared history.

**Example**

```text
Feature based on old main → rebase onto new main → rerun tests
```

```mermaid
flowchart TD
    N0["Feature based on old main"]
    N1["rebase onto new main"]
    N0 --> N1
    N2["rerun tests"]
    N1 --> N2
```

### 4. What is a fast-forward merge?

**Interview answer.** A fast-forward advances a branch reference to a descendant without a merge commit because no histories need reconciliation.

**Example**

```text
main at A and feature at A-B-C → advance main to C
```

```mermaid
flowchart TD
    N0["main at A and feature at A-B-C"]
    N1["advance main to C"]
    N0 --> N1
```

### 5. What are divergent branches?

**Interview answer.** Branches diverge when both have commits after their common ancestor. Inspect both sides before merging or rebasing.

**Example**

```text
Ancestor A → local B and remote C → choose integration strategy
```

```mermaid
flowchart TD
    N0["Ancestor A"]
    N1["local B and remote C"]
    N0 --> N1
    N2["choose integration strategy"]
    N1 --> N2
```

### 6. What is cherry-picking?

**Interview answer.** Cherry-pick applies the change introduced by a selected commit onto the current branch. Check prerequisites and test the result independently.

**Example**

```text
Main contains tested fix → cherry-pick onto supported release → verify compatibility
```

```mermaid
flowchart TD
    N0["Main contains tested fix"]
    N1["cherry-pick onto supported release"]
    N0 --> N1
    N2["verify compatibility"]
    N1 --> N2
```

### 7. What is the difference between reset and revert?

**Interview answer.** Reset moves a reference or changes selected index state. Revert normally records a new commit that reverses an earlier change, preserving shared history.

**Example**

```text
Bad shared release commit → create revert commit → review and deploy correction
```

```mermaid
flowchart TD
    N0["Bad shared release commit"]
    N1["create revert commit"]
    N0 --> N1
    N2["review and deploy correction"]
    N1 --> N2
```

### 8. Explain soft, mixed and hard reset.

**Interview answer.** For commit-level reset, soft moves HEAD, mixed also resets the index, and hard also updates tracked working-tree files. Inspect current changes before considering hard reset.

**Example**

```text
Soft keeps changes staged → mixed leaves changes unstaged → hard can discard local changes
```

```mermaid
flowchart TD
    N0["Soft keeps changes staged"]
    N1["mixed leaves changes unstaged"]
    N0 --> N1
    N2["hard can discard local changes"]
    N1 --> N2
```

### 9. What is Git stash?

**Interview answer.** Stash saves tracked working changes for later application. Untracked files need explicit inclusion. Applying a stash onto changed code can conflict.

**Example**

```text
Save interrupted edit → switch task → apply stash and review result
```

```mermaid
flowchart TD
    N0["Save interrupted edit"]
    N1["switch task"]
    N0 --> N1
    N2["apply stash and review result"]
    N1 --> N2
```

### 10. What is reflog?

**Interview answer.** Reflog records local reference movements and can help find commits no longer named by a branch. Entries expire and generally stay local.

**Example**

```text
Inspect reflog → locate former HEAD → create rescue branch at that commit
```

```mermaid
flowchart TD
    N0["Inspect reflog"]
    N1["locate former HEAD"]
    N0 --> N1
    N2["create rescue branch at that commit"]
    N1 --> N2
```

### 11. How do you resolve merge conflicts?

**Interview answer.** Identify the competing intentions, edit the combined result and run relevant tests. Stage resolved paths and complete the active merge or rebase.

**Example**

```text
Both branches change checkout → preserve both required validations → test before completing merge
```

```mermaid
flowchart TD
    N0["Both branches change checkout"]
    N1["preserve both required validations"]
    N0 --> N1
    N2["test before completing merge"]
    N1 --> N2
```

### 12. What is a detached HEAD?

**Interview answer.** Detached HEAD points directly at a commit instead of a local branch. Create a branch before moving away if new commits should have a durable name.

**Example**

```text
Inspect release tag → make exploratory commit → attach rescue branch
```

```mermaid
flowchart TD
    N0["Inspect release tag"]
    N1["make exploratory commit"]
    N0 --> N1
    N2["attach rescue branch"]
    N1 --> N2
```

### 13. How do you recover a deleted commit?

**Interview answer.** Look for the commit in reflogs, other branches or another clone. Once found, create a new branch at its ID. Garbage-collected unreferenced content may be unrecoverable.

**Example**

```text
Find previous tip → inspect diff → create recovery branch without changing current work
```

```mermaid
flowchart TD
    N0["Find previous tip"]
    N1["inspect diff"]
    N0 --> N1
    N2["create recovery branch without changing current work"]
    N1 --> N2
```

### 14. What is a squash merge?

**Interview answer.** A squash merge combines a branch's net changes into one new commit on the target. The resulting target history does not preserve the original feature commits as ancestors.

**Example**

```text
Three feature commits → one reviewed main commit → simple release history
```

```mermaid
flowchart TD
    N0["Three feature commits"]
    N1["one reviewed main commit"]
    N0 --> N1
    N2["simple release history"]
    N1 --> N2
```

### 15. What is force-with-lease?

**Interview answer.** Force-with-lease rejects a non-fast-forward push if the remote ref differs from the expected value. Coordinate rewrites; explicit expected IDs make the intended guard clear.

**Example**

```text
Expect remote tip A → teammate pushes B → lease expecting A rejects overwrite
```

```mermaid
flowchart TD
    N0["Expect remote tip A"]
    N1["teammate pushes B"]
    N0 --> N1
    N2["lease expecting A rejects overwrite"]
    N1 --> N2
```

### 16. What is trunk-based development versus GitFlow?

**Interview answer.** Trunk-based development integrates small changes to main frequently, often behind flags. GitFlow uses longer-lived development and release branches with extra integration work.

**Example**

```text
Small feature behind flag → integrate into trunk; maintained release line → selectively backport fix
```

```mermaid
flowchart TD
    N0["Small feature behind flag"]
    N1["integrate into trunk; maintained release line"]
    N0 --> N1
    N2["selectively backport fix"]
    N1 --> N2
```

### 17. How do you manage releases and hotfixes?

**Interview answer.** Associate each release with an immutable artifact and source revision. Base a hotfix on the deployed version, verify it there, then reconcile it into other supported branches.

**Example**

```text
Production v2.4 fails → patch release branch → test and tag v2.4.1 → forward-port correction
```

```mermaid
flowchart TD
    N0["Production v2.4 fails"]
    N1["patch release branch"]
    N0 --> N1
    N2["test and tag v2.4.1"]
    N1 --> N2
    N3["forward-port correction"]
    N2 --> N3
```

## Linux

### 1. How do you check CPU and memory utilization?

**Interview answer.** Sample over time. CPU usage is time spent executing; load average also includes some tasks waiting in uninterruptible sleep. For memory, compare available memory, swap activity and process resident memory. Linux uses spare RAM for reclaimable cache.

**Example**

```sh
top
free -h
ps -eo pid,comm,%cpu,rss --sort=-rss | head
```

**How to interpret it.** RSS is usually in KiB in this ps output. A rising RSS across repeated identical workloads deserves investigation. Check cgroup limits too: the host can have free RAM while a container is at its limit.

```mermaid
flowchart TD
    N0["Slow request"]
    N1["sample host and process"]
    N0 --> N1
    N2["distinguish CPU pressure from memory pressure"]
    N1 --> N2
```

### 2. How do you find a process using a particular port?

**Interview answer.** Inspect listening sockets in the network namespace where the program runs. A port identifies a transport endpoint; the listening address determines which interfaces accept traffic.

**Example**

```sh
ss -ltnp 'sport = :3000'
```

**How to interpret it.** LISTEN on 127.0.0.1:3000 accepts local IPv4 traffic only. If process details are hidden, permissions may be limited. No listener inside the container suggests a startup or configuration issue.

```mermaid
flowchart TD
    N0["Check namespace"]
    N1["find listening address"]
    N0 --> N1
    N2["identify owner"]
    N1 --> N2
```

### 3. How do you inspect application logs?

**Interview answer.** Start with the incident time window, service and request ID. Under systemd, the journal captures unit output when configured accordingly. Containers commonly send output to their runtime instead.

**Example**

```sh
journalctl -u orders.service --since '15 minutes ago' --no-pager
journalctl -u orders.service -f
```

**How to interpret it.** Find the first error before restart noise. A downstream timeout and a process crash require different investigations. Avoid dumping tokens or request bodies into shared diagnostics.

```mermaid
flowchart TD
    N0["User timestamp"]
    N1["unit logs"]
    N0 --> N1
    N2["correlate request and dependency"]
    N1 --> N2
```

### 4. What are file permissions?

**Interview answer.** Linux checks owner, group and other permission bits, with additional mechanisms such as ACLs where configured. Read, write and execute mean different things on directories: execute allows traversal, and directory write plus traversal can allow entry changes.

**Example**

```sh
id
ls -ld /srv /srv/orders
ls -l /srv/orders/config.json
namei -l /srv/orders/config.json
```

**How to interpret it.** A readable file can still produce permission denied if the service user cannot traverse a parent directory. Correct the narrow ownership or permission mismatch and retest as the service identity.

```mermaid
flowchart TD
    N0["Process identity"]
    N1["directory traversal"]
    N0 --> N1
    N2["file access"]
    N1 --> N2
```

### 5. What are environment variables?

**Interview answer.** Environment variables are strings inherited by child processes at launch. An interactive shell, systemd service and container can each have different environments. Parse and validate required settings before accepting traffic.

**Example**

```sh
PORT=3100 node -e 'console.log(Number(process.env.PORT))'
```

**How to interpret it.** The example prints 3100 for that process. Editing a shell profile does not update a running service. Check the launch configuration and inspect only the named nonsecret settings you need.

```mermaid
flowchart TD
    N0["Launcher sets environment"]
    N1["child inherits strings"]
    N0 --> N1
    N2["application validates"]
    N1 --> N2
```

### 6. What are SIGTERM and SIGKILL?

**Interview answer.** SIGTERM asks a process to terminate and can be handled for graceful cleanup. SIGKILL forces termination without an application cleanup handler. A supervisor usually enforces a deadline between the two.

**Example**

```sh
systemctl show orders.service -p KillSignal -p TimeoutStopUSec
ps -o pid,ppid,stat,comm -C node
```

**How to interpret it.** During a planned stop the API should stop admission, finish bounded in-flight work and close its pool. Test this on a disposable instance. A killed worker can leave an acknowledged external payment with no locally recorded reply.

```mermaid
flowchart TD
    N0["Supervisor sends TERM"]
    N1["app drains"]
    N0 --> N1
    N2["deadline may force KILL"]
    N1 --> N2
```

### 7. How do you monitor disk space?

**Interview answer.** Inspect both filesystem capacity and inode availability. A mount can run out of directory entries even when bytes remain. Compare filesystem totals with visible directory usage.

**Example**

```sh
df -h /var
df -i /var
du -sh /var/log
```

**How to interpret it.** If df is full but du finds little, inspect deleted files still held open and check mount boundaries. Identify the writer before reclaiming space so the outage does not immediately return.

```mermaid
flowchart TD
    N0["Write fails"]
    N1["inspect bytes and inodes"]
    N0 --> N1
    N2["identify growing files or open deleted files"]
    N1 --> N2
```

### 8. What are pipes and redirection?

**Interview answer.** Standard input, output and error are separate streams. A pipe sends stdout into the next program's stdin. Redirection sends a stream to a file or another descriptor; order matters.

**Example**

```sh
journalctl -u orders.service --since today --no-pager | grep -F 'request timed out'
node -e 'console.error("example error")' 2>&1 | wc -l
```

**How to interpret it.** The second pipeline prints 1 because stderr was routed to stdout before the pipe. In Bash, enable pipefail in CI when failure of an earlier pipeline stage must fail the job.

```mermaid
flowchart TD
    N0["Producer stdout"]
    N1["pipe"]
    N0 --> N1
    N2["consumer stdin"]
    N1 --> N2
```

### 9. What is SSH?

**Interview answer.** SSH authenticates a remote host and then the user over an encrypted channel. Verify a new host key fingerprint through a trusted channel; protect private keys and use scoped accounts.

**Example**

```sh
ssh -o ConnectTimeout=5 deploy@orders.example.com 'hostname; uptime'
```

**How to interpret it.** This illustrative hostname must be replaced with an authorized host. A timeout points toward connectivity; permission denied after connection points toward identity or authorization. A changed host key requires verification.

```mermaid
flowchart TD
    N0["Resolve host"]
    N1["verify server identity"]
    N0 --> N1
    N2["authenticate user"]
    N1 --> N2
    N3["run command"]
    N2 --> N3
```

### 10. What are cron jobs?

**Interview answer.** Cron starts commands on a schedule with a limited environment. Set explicit paths, working directory and time zone expectations. A schedule alone provides no exactly-once guarantee.

**Example**

```cron
# Example user crontab: every 15 minutes on one host
*/15 * * * * /usr/bin/flock -n /srv/orders/reconcile.lock /srv/orders/bin/reconcile
```

**How to interpret it.** The service user needs access to the lock path. flock prevents overlap on this host. With multiple hosts, use shared claims and durable run IDs. Track missed runs as well as failures.

```mermaid
flowchart TD
    N0["Clock matches schedule"]
    N1["claim run"]
    N0 --> N1
    N2["execute and record result"]
    N1 --> N2
```

### 11. How do you debug network connectivity?

**Interview answer.** Test layers in order: name resolution, routing, TCP connection, TLS negotiation and HTTP response. Run the probe from the failing caller's environment, because policies and DNS can differ by network.

**Example**

```sh
getent ahosts orders.example.com
curl -sS -o /dev/null -w 'status=%{http_code} connect=%{time_connect} total=%{time_total}\n' --max-time 5 https://orders.example.com/health
```

**How to interpret it.** A 403 response proves an HTTP endpoint answered; investigate policy or credentials. A name lookup error occurs earlier. A quick TCP connection followed by a long first-byte wait calls for server and dependency traces.

```mermaid
flowchart TD
    N0["Resolve"]
    N1["connect"]
    N0 --> N1
    N2["negotiate TLS"]
    N1 --> N2
    N3["inspect HTTP result"]
    N2 --> N3
```

### 12. How do you troubleshoot a crashed process?

**Interview answer.** Preserve exit status, restart count, timestamps and logs before restarting. Separate application exceptions, configuration errors, external signals and kernel memory kills. Verify the cause against independent evidence.

**Example**

```sh
systemctl status orders.service --no-pager
journalctl -u orders.service -b -n 80 --no-pager
journalctl -k -b --no-pager | grep -i 'out of memory'
```

**How to interpret it.** A process can exit normally because its main task ended. Exit code alone is rarely enough. If the kernel log and cgroup events show an OOM kill, compare memory growth and configured limits before increasing capacity.

```mermaid
flowchart TD
    N0["Detect restart"]
    N1["correlate exit reason and logs"]
    N0 --> N1
    N2["correct cause"]
    N1 --> N2
    N3["exercise same workload"]
    N2 --> N3
```

## Docker

### 1. What is Docker?

**Interview answer.** Docker builds and runs packaged applications using images and containers. On a Linux host the workload runs as ordinary kernel-scheduled processes with isolation and resource controls. Desktop platforms usually provide a Linux VM for Linux containers.

**Example**

```sh
docker version
docker info --format '{{.OSType}}'
```

**How to interpret it.** The client sends requests to a daemon; a working CLI with an unreachable daemon cannot start containers. Check the selected context before investigating the application.

```mermaid
flowchart TD
    N0["CLI"]
    N1["daemon"]
    N0 --> N1
    N2["container process"]
    N1 --> N2
```

### 2. What is the difference between containers and virtual machines?

**Interview answer.** A VM has a guest kernel on virtual hardware. Containers isolate processes while sharing the host kernel. Namespaces isolate views of resources and cgroups account for or limit consumption. Isolation boundaries and compatible operating systems differ.

**Example**

```sh
docker run --rm alpine uname -s
```

**How to interpret it.** A Linux container reports Linux even on a Mac running Docker Desktop because the workload uses Desktop's Linux VM. Packaging user-space libraries alone cannot supply an incompatible kernel.

```mermaid
flowchart TD
    N0["Physical host"]
    N1["guest or host kernel"]
    N0 --> N1
    N2["isolated application processes"]
    N1 --> N2
```

### 3. What is a Docker image?

**Interview answer.** An image consists of filesystem layers plus configuration such as the default command and working directory. Tags can be reassigned; a digest identifies immutable content. Record the deployed digest for recovery.

**Example**

```sh
docker image inspect orders:local --format '{{.Id}} {{json .Config.Cmd}}'
```

**How to interpret it.** A local build may have no registry digest until it is pushed or pulled. Preserve the registry digest produced by publishing when promoting a candidate between environments.

```mermaid
flowchart TD
    N0["Dockerfile"]
    N1["built image"]
    N0 --> N1
    N2["registry digest"]
    N1 --> N2
```

### 4. What is a container?

**Interview answer.** A container is a created instance of an image with process configuration, networking and a writable layer. Stopping and starting the same container preserves its layer; removing and replacing it discards that layer.

**Example**

```sh
docker ps -a
docker inspect orders-api --format '{{.State.Status}} {{.State.ExitCode}}'
```

**How to interpret it.** The container's main process controls its lifetime. A server that backgrounds itself and lets the main process exit causes the container to stop. Put persistent state on suitable storage.

```mermaid
flowchart TD
    N0["Immutable image"]
    N1["new container layer"]
    N0 --> N1
    N2["foreground service"]
    N1 --> N2
```

### 5. What is a Dockerfile?

**Interview answer.** A Dockerfile describes the build inputs and the default runtime configuration. COPY paths come from the build context. Exclude local dependencies, credentials and build output using .dockerignore.

**Example**

```sh
docker build -t orders:local .
```

**How to interpret it.** The final dot supplies the current directory as build context. A COPY failure can mean wrong context or an ignored file. See the complete multi-stage example below for dependency ordering and runtime user.

```mermaid
flowchart TD
    N0["Build context"]
    N1["Dockerfile instructions"]
    N0 --> N1
    N2["tagged local image"]
    N1 --> N2
```

### 6. What is the difference between CMD and ENTRYPOINT?

**Interview answer.** ENTRYPOINT selects a default executable and CMD supplies default arguments when both use exec form. Arguments after the image name replace CMD. Exec form also avoids an unnecessary wrapping shell when forwarding signals.

**Example**

```dockerfile
ENTRYPOINT ["node"]
CMD ["dist/server.js"]
```

**How to interpret it.** With these settings, running the image with --version executes node --version. With CMD alone containing both node and the filename, supplying --version replaces the whole command instead.

```mermaid
flowchart TD
    N0["Image defaults plus runtime arguments"]
    N1["final argument vector"]
    N0 --> N1
    N2["main process"]
    N1 --> N2
```

### 7. What is the difference between COPY and ADD?

**Interview answer.** COPY transfers files from the build context or a named stage. ADD has additional behaviors including extracting local tar archives and fetching supported remote sources. Keep build inputs reproducible and verify remote content when intentionally used.

**Example**

```dockerfile
COPY package.json package-lock.json ./
COPY --from=build /app/dist ./dist
```

**How to interpret it.** The second instruction copies compiled artifacts from an earlier stage. It does not copy that stage's compiler or all of its dependencies.

```mermaid
flowchart TD
    N0["Select source files"]
    N1["copy into stage"]
    N0 --> N1
    N2["form build layer"]
    N1 --> N2
```

### 8. What are Docker volumes?

**Interview answer.** A volume gives data an independent lifecycle from a container. A named volume is managed by Docker; a bind mount exposes a specific host path with host-specific permissions. Either still needs backups.

**Example**

```sh
docker volume create orders-data
docker volume inspect orders-data
```

**How to interpret it.** Replacing a container while mounting the same volume restores access to those files. Mounting over an image directory can hide files originally packaged at that path.

```mermaid
flowchart TD
    N0["Create volume"]
    N1["mount into container"]
    N0 --> N1
    N2["replace container and reuse volume"]
    N1 --> N2
```

### 9. What is Docker networking?

**Interview answer.** Each container normally has its own network namespace. Containers on the same user-defined network can resolve each other by name; publishing a port exposes a service through the host. localhost means the current network namespace.

**Example**

```sh
docker network ls
docker compose exec api node -e 'require("node:dns").lookup("db", console.log)'
```

**How to interpret it.** If API and DB share the Compose network, db resolves there. The API should use db:5432 rather than localhost:5432. The API itself must listen on a reachable interface to receive published traffic.

```mermaid
flowchart TD
    N0["API namespace"]
    N1["service DNS"]
    N0 --> N1
    N2["database listener"]
    N1 --> N2
```

### 10. What is Docker Compose?

**Interview answer.** Compose describes related services, networks and volumes in YAML. It gives a repeatable way to start a stack on a Docker host. Startup order alone cannot guarantee dependencies remain healthy.

**Example**

```sh
docker compose config --quiet
docker compose up -d
docker compose ps
```

**How to interpret it.** Use a database health check and a bounded reconnect policy. A later database restart can occur long after the original startup check passed.

```mermaid
flowchart TD
    N0["Compose model"]
    N1["services and network created"]
    N0 --> N1
    N2["health and logs inspected"]
    N1 --> N2
```

### 11. What is a multi-stage Docker build?

**Interview answer.** Multiple FROM instructions define separate stages. Build with compilers and dev dependencies, then copy only the runtime files and production dependencies into the final stage. Native modules must match the runtime platform and libraries.

**Example**

```sh
docker build --target build -t orders:build .
docker build --target runtime -t orders:local .
```

**How to interpret it.** With the Dockerfile below the first command yields the compiler stage; the second yields the runnable service. Run smoke checks against the final image because a successful build stage cannot detect missing runtime assets.

```mermaid
flowchart TD
    N0["Build dependencies"]
    N1["compile"]
    N0 --> N1
    N2["copy runtime artifacts into clean stage"]
    N1 --> N2
```

### 12. How does Docker layer caching work?

**Interview answer.** A cached step is reusable when the instruction and its relevant inputs still match. Copy stable dependency manifests before frequently edited source so ordinary code changes do not repeatedly reinstall dependencies.

**Example**

```dockerfile
COPY package.json package-lock.json ./
RUN npm ci
COPY . .
```

**How to interpret it.** Editing only src should preserve the npm ci cache entry. Editing package-lock.json should invalidate it. A package-manager cache mount can reduce network work even when the install step reruns.

```mermaid
flowchart TD
    N0["Manifest unchanged"]
    N1["reuse dependency layer"]
    N0 --> N1
    N2["rebuild changed application layers"]
    N1 --> N2
```

### 13. How do you reduce Docker image size?

**Interview answer.** Measure image history and inspect included assets. Use a suitable smaller base, multi-stage builds and production dependencies. Removing a file in a later layer may leave its bytes in an earlier layer.

**Example**

```sh
docker image history orders:local
docker image inspect orders:local --format '{{.Size}}'
```

**How to interpret it.** Large compiler or package caches in the final image suggest a stage boundary issue. A smaller image still needs runtime libraries, CA certificates and a tested startup path.

```mermaid
flowchart TD
    N0["Inspect layers"]
    N1["remove unnecessary runtime inputs"]
    N0 --> N1
    N2["rebuild and smoke-test"]
    N1 --> N2
```

### 14. How do you pass environment variables securely?

**Interview answer.** Pass ordinary configuration at runtime and validate it. Obtain secrets through scoped workload identity or protected runtime secret files. Build secrets require build-time secret mounts; ARG, ENV and copied files can expose credentials in build artifacts.

**Example**

```sh
# Runtime example: the application reads this mounted file.
DB_PASSWORD_FILE=/run/secrets/db_password
```

**How to interpret it.** The FILE suffix is an application convention. The code or image must explicitly read that path. Avoid dumping full container environments in incident logs.

```mermaid
flowchart TD
    N0["Secret manager"]
    N1["restricted mount"]
    N0 --> N1
    N2["application reads only its credential"]
    N1 --> N2
```

### 15. How do you persist PostgreSQL data in Docker?

**Interview answer.** Mount a named volume at the data directory documented for the chosen PostgreSQL image version. Initialize a new volume with the required credentials, then use migrations for subsequent changes. Changing an init variable does not rotate an existing database password.

**Example**

```yaml
# Compose fragment for postgres:16
volumes:
  - pgdata:/var/lib/postgresql/data
```

**How to interpret it.** For this image major version that path contains the initialized cluster. Declare pgdata at the top level. Verify by inserting a fixture, replacing the database container with the same volume, then restoring a backup into a separate test volume.

```mermaid
flowchart TD
    N0["Initialize cluster on volume"]
    N1["replace container"]
    N0 --> N1
    N2["remount same data"]
    N1 --> N2
```

### 16. How do you configure container health checks?

**Interview answer.** A health check runs inside the container and reports healthy or unhealthy based on its exit status and thresholds. Distinguish process liveness from readiness to serve. Docker Engine health status alone does not restart an unhealthy running container.

**Example**

```dockerfile
HEALTHCHECK --interval=30s --timeout=3s --retries=3 CMD node -e "fetch('http://127.0.0.1:3000/health').then(r=>process.exit(r.ok?0:1)).catch(()=>process.exit(1))"
```

**How to interpret it.** Use a cheap endpoint and bound check duration. Configure the load balancer or scheduler separately to use readiness. Making every liveness probe require every downstream dependency can turn one outage into repeated restarts.

```mermaid
flowchart TD
    N0["Internal probe"]
    N1["exit status"]
    N0 --> N1
    N2["health state"]
    N1 --> N2
    N3["orchestrator policy"]
    N2 --> N3
```

### 17. How do you debug a crashing container?

**Interview answer.** Inspect the exited container before replacing it. Capture exit status, OOM flag, logs, command and mount assumptions. docker exec needs a running container; logs and inspect can work on an exited one.

**Example**

```sh
docker compose ps -a
docker compose logs --tail=100 api
docker inspect orders-api --format 'exit={{.State.ExitCode}} oom={{.State.OOMKilled}}'
```

**How to interpret it.** Use the actual container ID or name from ps. A missing dist/server.js suggests a build or mount error. Exit 137 can come from several SIGKILL paths; check the OOM flag and host evidence.

```mermaid
flowchart TD
    N0["Container exits"]
    N1["classify startup, signal or memory failure"]
    N0 --> N1
    N2["verify corrected image"]
    N1 --> N2
```

### 18. How do you handle container resource limits?

**Interview answer.** CPU quotas can throttle a busy service and memory ceilings can trigger termination. Bound application concurrency and leave headroom for native allocations beyond the JS heap. Load-test under the same limits you plan to deploy.

**Example**

```sh
docker stats --no-stream
docker run --rm --memory=512m --cpus=1 orders:local node --version
```

**How to interpret it.** Check the image's command contract; this example assumes the CMD-only runtime image below. A service can show increased p99 latency from throttling before showing application exceptions.

```mermaid
flowchart TD
    N0["Apply limits"]
    N1["observe throttling and memory under load"]
    N0 --> N1
    N2["tune workload and capacity"]
    N1 --> N2
```

### 19. Why should containers avoid running as root?

**Interview answer.** A non-root user reduces damage from application bugs and unnecessary privileges. Set ownership on the application files it must write, and avoid privileged mode and unnecessary capabilities.

**Example**

```dockerfile
USER node
CMD ["node", "dist/server.js"]
```

**How to interpret it.** If startup fails with EACCES, inspect mount ownership and target directories. Fix the narrow permission problem. A non-root process still needs secret access controls, kernel isolation and resource limits.

```mermaid
flowchart TD
    N0["Unprivileged runtime user"]
    N1["restricted filesystem access"]
    N0 --> N1
    N2["smaller impact"]
    N1 --> N2
```

### 20. How do you deploy a multi-container application?

**Interview answer.** Deploy compatible versions, keep durable state on managed services or backed-up storage, and isolate private services on internal networks. Plan startup, readiness, HTTPS termination, monitoring and rollback as a single release design.

**Example**

```sh
docker compose up -d
docker compose ps
docker compose logs --tail=50 api
```

**How to interpret it.** Compose on one host is useful for a learning environment; a host failure affects the entire stack. A highly available deployment needs multiple failure domains, traffic routing and a tested database recovery plan.

```mermaid
flowchart TD
    N0["Publish images"]
    N1["start private dependencies and application"]
    N0 --> N1
    N2["verify HTTPS user journey"]
    N1 --> N2
```

## AWS

### 1. IAM — Users, roles, policies, least privilege

**Interview answer.** IAM expresses who may perform which actions on which resources. Prefer workload roles and temporary credentials; scope resource and trust policies independently.

**Example**

```text
ECS task assumes role → may read one secret → cannot administer the account
```

```mermaid
flowchart TD
    N0["ECS task assumes role"]
    N1["may read one secret"]
    N0 --> N1
    N2["cannot administer the account"]
    N1 --> N2
```

### 2. EC2 — Instances, security groups, deployment

**Interview answer.** EC2 provides virtual machines. You operate guest updates, process supervision and deployment. Security groups control permitted network traffic associated with instances.

**Example**

```text
Load balancer accepts HTTPS → application security group accepts traffic from balancer → host serves API
```

```mermaid
flowchart TD
    N0["Load balancer accepts HTTPS"]
    N1["application security group accepts traffic from balancer"]
    N0 --> N1
    N2["host serves API"]
    N1 --> N2
```

### 3. S3 — Object storage, presigned URLs, permissions

**Interview answer.** S3 stores objects by bucket and key. A presigned URL grants time-limited access under the signing principal's permissions. Authorize the caller before issuing one.

**Example**

```text
Verify invoice ownership → sign private object read → URL expires
```

```mermaid
flowchart TD
    N0["Verify invoice ownership"]
    N1["sign private object read"]
    N0 --> N1
    N2["URL expires"]
    N1 --> N2
```

### 4. RDS — Managed databases, backups, replicas, Multi-AZ

**Interview answer.** RDS manages common relational database operations. Backups support restoration; replicas can serve selected read workloads; Multi-AZ options provide availability with topology-dependent read capabilities.

**Example**

```text
Primary fails → managed failover → app reconnects with bounded retries → verify writes
```

```mermaid
flowchart TD
    N0["Primary fails"]
    N1["managed failover"]
    N0 --> N1
    N2["app reconnects with bounded retries"]
    N1 --> N2
    N3["verify writes"]
    N2 --> N3
```

### 5. VPC — Public/private subnets, NAT and routing

**Interview answer.** A VPC provides network boundaries, subnets and routing. A public subnet routes toward an internet gateway. A private subnet can use outbound NAT or supported private endpoints.

**Example**

```text
Public balancer → private API subnet → database subnet with scoped access
```

```mermaid
flowchart TD
    N0["Public balancer"]
    N1["private API subnet"]
    N0 --> N1
    N2["database subnet with scoped access"]
    N1 --> N2
```

### 6. ELB — Load balancing and health checks

**Interview answer.** Elastic Load Balancing distributes traffic to registered healthy targets. Select a balancer suited to HTTP routing or transport-level requirements. Allow time for draining.

**Example**

```text
Target fails readiness → traffic goes to remaining healthy capacity → investigate target
```

```mermaid
flowchart TD
    N0["Target fails readiness"]
    N1["traffic goes to remaining healthy capacity"]
    N0 --> N1
    N2["investigate target"]
    N1 --> N2
```

### 7. Auto Scaling — Horizontal scaling and policies

**Interview answer.** Auto Scaling adjusts capacity using policies and health signals. Include startup delays and downstream limits, since additional API replicas can exhaust database connections.

**Example**

```text
Request load rises → add API instances → compare latency and database saturation
```

```mermaid
flowchart TD
    N0["Request load rises"]
    N1["add API instances"]
    N0 --> N1
    N2["compare latency and database saturation"]
    N1 --> N2
```

### 8. CloudWatch — Logging, metrics and alerts

**Interview answer.** CloudWatch collects metrics and logs and evaluates alarms. Define user-visible SLIs, dimensions and missing-data behavior. Avoid exposing personal data in logs.

**Example**

```text
Checkout errors rise → alarm with deployment context → inspect traces and logs
```

```mermaid
flowchart TD
    N0["Checkout errors rise"]
    N1["alarm with deployment context"]
    N0 --> N1
    N2["inspect traces and logs"]
    N1 --> N2
```

### 9. Lambda — Serverless execution and cold starts

**Interview answer.** Lambda executes handlers on demand. Initialization can add cold-start latency, and concurrent invocations can pressure shared dependencies. Externalize durable state.

**Example**

```text
Upload event → function validates metadata → durable update keyed by event ID
```

```mermaid
flowchart TD
    N0["Upload event"]
    N1["function validates metadata"]
    N0 --> N1
    N2["durable update keyed by event ID"]
    N1 --> N2
```

### 10. ECS / Fargate — Container deployment

**Interview answer.** ECS schedules containers and Fargate supplies managed task compute. Separate task execution permissions from application task-role permissions and expose readiness to the balancer.

**Example**

```text
Publish digest → register task definition → service rolls out healthy tasks
```

```mermaid
flowchart TD
    N0["Publish digest"]
    N1["register task definition"]
    N0 --> N1
    N2["service rolls out healthy tasks"]
    N1 --> N2
```

### 11. SQS — Queues, retries, visibility timeout

**Interview answer.** SQS buffers messages and uses a visibility timeout to temporarily hide received work. Delete after successful processing. Duplicates and redelivery require idempotent consumers.

**Example**

```text
Worker receives order event → crashes before delete → message becomes visible again
```

```mermaid
flowchart TD
    N0["Worker receives order event"]
    N1["crashes before delete"]
    N0 --> N1
    N2["message becomes visible again"]
    N1 --> N2
```

### 12. SNS — Publish-subscribe notifications

**Interview answer.** SNS distributes publications to subscriptions. Attach separate queues for consumers that need independent buffering, retries and capacity.

**Example**

```text
Order topic → email queue and analytics queue → consumers progress independently
```

```mermaid
flowchart TD
    N0["Order topic"]
    N1["email queue and analytics queue"]
    N0 --> N1
    N2["consumers progress independently"]
    N1 --> N2
```

### 13. CloudFront — CDN and caching

**Interview answer.** CloudFront caches eligible representations at the edge. Define cache keys, TTLs and origin access carefully to avoid cross-user leakage.

**Example**

```text
Versioned public asset → regional edge hit → less origin traffic
```

```mermaid
flowchart TD
    N0["Versioned public asset"]
    N1["regional edge hit"]
    N0 --> N1
    N2["less origin traffic"]
    N1 --> N2
```

### 14. Route 53 — DNS and routing

**Interview answer.** Route 53 hosts DNS and supports routing policies and health-aware answers. DNS TTL and client caching influence how quickly traffic shifts.

**Example**

```text
Regional health degrades → eligible DNS answers change → clients renew cache over time
```

```mermaid
flowchart TD
    N0["Regional health degrades"]
    N1["eligible DNS answers change"]
    N0 --> N1
    N2["clients renew cache over time"]
    N1 --> N2
```

### 15. Secrets Manager — Secure application credentials

**Interview answer.** Secrets Manager stores protected credentials and supports rotation workflows. Give workloads scoped retrieval access and handle refresh without logging the credential.

**Example**

```text
Rotate database credential → app refreshes secret → replace stale pooled connections
```

```mermaid
flowchart TD
    N0["Rotate database credential"]
    N1["app refreshes secret"]
    N0 --> N1
    N2["replace stale pooled connections"]
    N1 --> N2
```

### 16. API Gateway — API routing, authorization and quotas

**Interview answer.** API Gateway fronts APIs with routing, authorization and traffic-management features that vary by API type. Enforce object permissions in application logic.

**Example**

```text
Credential accepted at gateway → route to handler → handler checks tenant ownership
```

```mermaid
flowchart TD
    N0["Credential accepted at gateway"]
    N1["route to handler"]
    N0 --> N1
    N2["handler checks tenant ownership"]
    N1 --> N2
```

### 17. Bedrock — Managed foundation models and AI services

**Interview answer.** Bedrock offers managed access to foundation models and related AI capabilities. Bound cost and latency, restrict data access and evaluate output quality for the intended task.

**Example**

```text
Authorized prompt → model invocation with token budget → validate result and record usage
```

```mermaid
flowchart TD
    N0["Authorized prompt"]
    N1["model invocation with token budget"]
    N0 --> N1
    N2["validate result and record usage"]
    N1 --> N2
```

### 18. EKS — Managed Kubernetes fundamentals

**Interview answer.** EKS manages a Kubernetes control plane. Teams still own workload configuration, access, resource limits and rollout behavior. Choose it when Kubernetes capabilities justify operating complexity.

**Example**

```text
Apply deployment → scheduler places pods → service routes ready pods
```

```mermaid
flowchart TD
    N0["Apply deployment"]
    N1["scheduler places pods"]
    N0 --> N1
    N2["service routes ready pods"]
    N1 --> N2
```

## CI/CD

### 1. What is continuous integration?

**Interview answer.** Continuous integration means frequently integrating small changes into a shared branch and obtaining rapid automated evidence that the combined code works. Test a clean checkout with locked dependencies, including compatibility with the target branch.

**Example**

```sh
git rev-parse HEAD
npm ci
npm test
```

**How to interpret it.** Record the commit tested. If the target branch moved, use a merge queue or rerun checks on the proposed merge result. A green feature branch can still conflict behaviorally with another green change.

```mermaid
flowchart TD
    N0["Proposed change"]
    N1["test integrated revision"]
    N0 --> N1
    N2["merge with evidence"]
    N1 --> N2
```

### 2. What is continuous delivery versus continuous deployment?

**Interview answer.** Continuous delivery keeps a verified artifact ready for a release decision. Continuous deployment automatically releases candidates that satisfy the defined gates. Both need observability, rollback and traceability.

**Example**

```text
Delivery: tested digest → staging checks → release decision → production. Deployment: tested digest → automated policy → production.
```

**How to interpret it.** An approval cannot compensate for an untested artifact. Promote the exact digest tested in staging and record who or what authorized promotion.

```mermaid
flowchart TD
    N0["Verified artifact"]
    N1["release policy"]
    N0 --> N1
    N2["production rollout"]
    N1 --> N2
```

### 3. What is a build pipeline?

**Interview answer.** A pipeline is a dependency graph of jobs. Separate source validation, artifact construction, artifact verification and deployment. A dependency cache speeds rebuilding; a release artifact identifies the actual output to promote.

**Example**

```text
Commit 71ac → test → build registry/orders@sha256:<digest> → smoke-test this digest → deploy it.
```

**How to interpret it.** If the release job builds again, base images or external inputs can differ. A commit tag helps navigation; a content digest identifies the published bytes.

```mermaid
flowchart TD
    N0["Source revision"]
    N1["build once"]
    N0 --> N1
    N2["verify digest"]
    N1 --> N2
    N3["promote digest"]
    N2 --> N3
```

### 4. How do GitHub Actions work?

**Interview answer.** An event starts a workflow. Jobs run on runners, steps within one job share its workspace, and jobs need explicit outputs or artifacts to exchange results. Trigger deployment only from trusted events with narrowly scoped permissions.

**Example**

```yaml
on: [push, pull_request]
permissions:
  contents: read
```

**How to interpret it.** This snippet defines triggers and default permissions, not a complete workflow. The complete CI example below keeps shell and registry credentials out of untrusted pull-request code.

```mermaid
flowchart TD
    N0["Event"]
    N1["workflow graph"]
    N0 --> N1
    N2["runner executes steps"]
    N1 --> N2
    N3["status reported"]
    N2 --> N3
```

### 5. How do you run automated tests before deployment?

**Interview answer.** Use cheap deterministic checks first, then exercise real boundaries such as PostgreSQL transactions and a minimal user journey against the candidate image. A failed required job must prevent promotion.

**Example**

```sh
npm ci
npm test
npm run build
```

**How to interpret it.** A successful unit suite can coexist with a broken Docker entry point. Start the built image and probe a representative endpoint before publishing or promoting. Capture logs when the probe fails.

```mermaid
flowchart TD
    N0["Fast checks"]
    N1["integration tests"]
    N0 --> N1
    N2["candidate smoke test"]
    N1 --> N2
    N3["release eligible"]
    N2 --> N3
```

### 6. What are deployment environments?

**Interview answer.** An environment combines an artifact, configuration, data, identity and infrastructure. Keep configuration differences explicit. Staging should approximate production failure modes while using isolated credentials and non-sensitive test data.

**Example**

```text
Same image digest → staging database and test provider → production database and live provider after promotion.
```

**How to interpret it.** A staging pass cannot prove a production role has permission to load its secret. Validate role bindings and reachability at deployment time without printing secrets.

```mermaid
flowchart TD
    N0["Identical image"]
    N1["environment-specific identity and endpoints"]
    N0 --> N1
    N2["environment checks"]
    N1 --> N2
```

### 7. What is blue-green deployment?

**Interview answer.** Blue-green deployment runs old and new application fleets side by side. Warm and verify the new fleet, then switch routing. Existing connections may need draining, and both versions must tolerate the database schema.

**Example**

```text
Blue handles checkout → green receives synthetic checkout → route to green → retain blue during observation.
```

**How to interpret it.** Switching traffic back does not undo orders, emails or migrations created by green. Check backward compatibility and plan reconciliation for external effects.

```mermaid
flowchart TD
    N0["Start green"]
    N1["verify"]
    N0 --> N1
    N2["switch traffic"]
    N1 --> N2
    N3["observe and drain blue"]
    N2 --> N3
```

### 8. What is canary deployment?

**Interview answer.** Canary deployment exposes a small real cohort to a candidate and compares it with a baseline. Define a minimum sample, measurement window and stop conditions. Use stable cohorts for multi-step user journeys.

**Example**

```text
At 1000 requests/min, 5% canary receives about 50/min. Ten minutes gives roughly 500 observations before segmentation.
```

**How to interpret it.** A rare payment bug may not appear in 500 requests. Check business invariants and specific journeys as well as global error rates. Halt expansion if p95, errors or duplicate attempts degrade materially.

```mermaid
flowchart TD
    N0["Small cohort"]
    N1["compare to baseline"]
    N0 --> N1
    N2["expand, hold or roll back"]
    N1 --> N2
```

### 9. What is rolling deployment?

**Interview answer.** Replace replicas in batches while keeping enough ready capacity. Allow startup time, remove draining instances from routing and handle both versions concurrently. Budget additional capacity during the rollout.

**Example**

```text
Desired 4 replicas → start one new ready replica → drain one old replica → repeat.
```

**How to interpret it.** If probes report ready before the service can fetch its configuration, traffic can fail during every replacement. Test a real ready condition and respect shutdown deadlines.

```mermaid
flowchart TD
    N0["Add new capacity"]
    N1["wait for readiness"]
    N0 --> N1
    N2["remove old capacity"]
    N1 --> N2
```

### 10. How do you implement rollback?

**Interview answer.** Rollback restores a known-good artifact and compatible configuration. First stop the rollout and preserve the failed revision's evidence. Treat schema and side effects as separate recovery decisions.

**Interviewer follow-up.** You roll back the API image, but the release already queued 8,000 emails. What do you do before resuming workers?

Pause the affected consumer. Inventory queued, in-flight and confirmed sends using job IDs and provider receipts. Cancel invalid queued jobs, reconcile uncertain sends and replay only eligible jobs with duplicate protection. Check queue age and sample receipts before restoring throughput.

**Example**

```text
Candidate v42 becomes unhealthy → stop promotion → route to verified v41 digest → verify checkout and queue lag.
```

**How to interpret it.** If v42 dropped a column required by v41, an application rollback fails. Restore compatibility or roll forward deliberately. Verify recovery through user-facing outcomes, not only process count.

```mermaid
flowchart TD
    N0["Detect regression"]
    N1["choose compatible recovery"]
    N0 --> N1
    N2["restore traffic"]
    N1 --> N2
    N3["verify business SLIs"]
    N2 --> N3
```

### 11. How do you manage deployment secrets?

**Interview answer.** Prefer short-lived cloud credentials acquired through workload identity. With GitHub OIDC, restrict the cloud trust policy to the expected repository and trusted ref or environment, set the intended audience, and grant only required deployment actions.

**Example**

```text
Trusted workflow → request OIDC identity token → cloud validates allowed subject and audience → temporary deployment credentials.
```

**How to interpret it.** id-token: write permits requesting an identity token. The cloud role's trust and permissions determine actual access. Keep deployment jobs isolated from untrusted code and revoke obsolete static keys.

```mermaid
flowchart TD
    N0["Trusted release identity"]
    N1["temporary credential"]
    N0 --> N1
    N2["limited deployment"]
    N1 --> N2
```

### 12. How do you perform database migrations safely during deployment?

**Interview answer.** Use expand-migrate-contract across releases. Add a compatible structure, introduce compatible writes, backfill in bounded batches, verify completeness and switch readers. Remove the old structure only after old binaries and jobs have drained.

**Example**

```text
Release A adds nullable field → B writes both → backfill and verify → C reads new field → later release removes old field.
```

**How to interpret it.** Even additive DDL can wait for a lock. Inspect the operation on realistic data, bound lock waits and run one coordinated migration job. Retrying a partially completed backfill must be safe.

```mermaid
flowchart TD
    N0["Expand"]
    N1["migrate and validate"]
    N0 --> N1
    N2["switch"]
    N1 --> N2
    N3["contract"]
    N2 --> N3
```

### 13. How do you deploy without downtime?

**Interview answer.** Maintain healthy serving capacity while replacing instances. Combine readiness, connection draining, SIGTERM handling, backward-compatible APIs and database changes. Plan for WebSocket reconnects and jobs that outlive web requests.

**Example**

```text
Start new revision → verify ready → mark old revision draining → finish bounded work → terminate.
```

**How to interpret it.** With one replica and no spare capacity, a stop-then-start deployment creates a gap. Probe continuously from the client path and count failed and timed-out requests through a staged rollout.

```mermaid
flowchart TD
    N0["Overlapping revisions"]
    N1["readiness-gated traffic"]
    N0 --> N1
    N2["graceful shutdown"]
    N1 --> N2
```

### 14. How do you scan dependencies and container images for vulnerabilities?

**Interview answer.** Inspect both the dependency lockfile and the final deployed image, including OS packages. Record findings against the immutable digest and triage by affected version, exposure and available fix. Re-scan deployed digests as advisory data changes.

**Example**

```sh
npm audit --omit=dev
# With Trivy installed and a local candidate image:
trivy image --severity HIGH,CRITICAL orders:local
```

**How to interpret it.** Define how findings block releases, who approves a time-limited exception, and how fixes are verified. Audit development/build dependencies separately because they can affect the build chain.

```mermaid
flowchart TD
    N0["Inventory candidate"]
    N1["compare advisories"]
    N0 --> N1
    N2["remediate and rebuild"]
    N1 --> N2
    N3["verify new digest"]
    N2 --> N3
```

### 15. What happens when a deployment succeeds but the application is unhealthy?

**Interview answer.** A controller can successfully create the desired resources while customers receive errors. Monitor readiness, synthetic calls and business SLIs. Stop traffic expansion, preserve evidence and recover with a known compatible version.

**Example**

```text
Deployment reports four replicas ready → test checkout cannot reserve inventory → trace shows missing database privilege.
```

**How to interpret it.** A shallow health endpoint proves only its own checks. Verify a safe representative read/write path with a dedicated test identity and alert on user-visible failure rates.

```mermaid
flowchart TD
    N0["Infrastructure reports success"]
    N1["user journey fails"]
    N0 --> N1
    N2["halt and diagnose"]
    N1 --> N2
    N3["verify recovery"]
    N2 --> N3
```

## Production incident practice

Each root cause below is a hypothesis for the exercise. Confirm it using the investigation evidence before making the change. Verify mitigation through a user-visible outcome.

### 1. API suddenly becomes slow

**Worked incident**

```text
Detection — p95 checkout rises
Investigation — Compare spans, load and deployment timeline
Possible root cause — One database query scans most rows
Immediate mitigation — Reduce expensive optional reads
Permanent fix — Add measured index and paginate
Prevention — Load-test realistic cardinality
```

```mermaid
flowchart TD
    N0["p95 checkout rises"]
    N1["Compare spans, load and deployment timeline"]
    N0 --> N1
    N2["Reduce expensive optional reads"]
    N1 --> N2
    N3["Load-test realistic cardinality"]
    N2 --> N3
```

### 2. CPU utilization reaches 100%

**Worked incident**

```text
Detection — CPU saturated and event-loop delay rises
Investigation — Profile hot stacks under representative load
Possible root cause — Synchronous parsing dominates a request
Immediate mitigation — Bound input and reduce concurrent heavy work
Permanent fix — Stream or offload sustained CPU jobs
Prevention — Track delay and profile regressions
```

```mermaid
flowchart TD
    N0["CPU saturated and event-loop delay rises"]
    N1["Profile hot stacks under representative load"]
    N0 --> N1
    N2["Bound input and reduce concurrent heavy work"]
    N1 --> N2
    N3["Track delay and profile regressions"]
    N2 --> N3
```

### 3. Memory usage keeps increasing

**Worked incident**

```text
Detection — RSS trends upward after cleanup
Investigation — Compare heap retention, buffers and cgroup pressure
Possible root cause — An unbounded cache retains customer objects
Immediate mitigation — Bound admissions and rotate affected replica safely
Permanent fix — Evict entries and cap cache size
Prevention — Soak-test stable workload
```

```mermaid
flowchart TD
    N0["RSS trends upward after cleanup"]
    N1["Compare heap retention, buffers and cgroup pressure"]
    N0 --> N1
    N2["Bound admissions and rotate affected replica safely"]
    N1 --> N2
    N3["Soak-test stable workload"]
    N2 --> N3
```

### 4. PostgreSQL queries take five seconds

**Worked incident**

```text
Detection — SQL span takes five seconds
Investigation — Inspect waits, representative parameters and actual plan
Possible root cause — Bad cardinality estimate yields costly nested loop
Immediate mitigation — Limit expensive endpoint concurrency
Permanent fix — Refresh statistics or adjust query/index and compare plans
Prevention — Track normalized query latency
```

```mermaid
flowchart TD
    N0["SQL span takes five seconds"]
    N1["Inspect waits, representative parameters and actual plan"]
    N0 --> N1
    N2["Limit expensive endpoint concurrency"]
    N1 --> N2
    N3["Track normalized query latency"]
    N2 --> N3
```

### 5. Database connections are exhausted

**Worked incident**

```text
Detection — Pool wait time and connection errors rise
Investigation — Compare checked-out clients with database sessions
Possible root cause — Error path leaks clients
Immediate mitigation — Limit admission and drain affected replicas
Permanent fix — Release in finally and bound all pools
Prevention — Alert on wait time and test exceptions
```

```mermaid
flowchart TD
    N0["Pool wait time and connection errors rise"]
    N1["Compare checked-out clients with database sessions"]
    N0 --> N1
    N2["Limit admission and drain affected replicas"]
    N1 --> N2
    N3["Alert on wait time and test exceptions"]
    N2 --> N3
```

### 6. Two requests update the same record

**Worked incident**

```text
Detection — Two updates overwrite each other
Investigation — Trace read and write versions across sessions
Possible root cause — Both writers use stale state
Immediate mitigation — Reconcile affected records
Permanent fix — Use conditional version update or transaction locking
Prevention — Run two-session concurrency tests
```

```mermaid
flowchart TD
    N0["Two updates overwrite each other"]
    N1["Trace read and write versions across sessions"]
    N0 --> N1
    N2["Reconcile affected records"]
    N1 --> N2
    N3["Run two-session concurrency tests"]
    N2 --> N3
```

### 7. Customers are charged twice

**Worked incident**

```text
Detection — Two charges for one purchase
Investigation — Compare attempt IDs, provider references and callbacks
Possible root cause — Retry creates a fresh charge after reply loss
Immediate mitigation — Stop unsafe retries and reconcile affected payments
Permanent fix — Use durable idempotency keys and provider lookup
Prevention — Simulate timeout after provider acceptance
```

```mermaid
flowchart TD
    N0["Two charges for one purchase"]
    N1["Compare attempt IDs, provider references and callbacks"]
    N0 --> N1
    N2["Stop unsafe retries and reconcile affected payments"]
    N1 --> N2
    N3["Simulate timeout after provider acceptance"]
    N2 --> N3
```

### 8. Inventory becomes negative

**Worked incident**

```text
Detection — Stock falls below zero
Investigation — Trace reservations and concurrent writes
Possible root cause — Separate stock read and unconditional decrement
Immediate mitigation — Pause affected SKU and reconcile inventory
Permanent fix — Atomic guarded decrement and database constraint
Prevention — Test simultaneous last-item purchases
```

```mermaid
flowchart TD
    N0["Stock falls below zero"]
    N1["Trace reservations and concurrent writes"]
    N0 --> N1
    N2["Pause affected SKU and reconcile inventory"]
    N1 --> N2
    N3["Test simultaneous last-item purchases"]
    N2 --> N3
```

### 9. Redis becomes unavailable

**Worked incident**

```text
Detection — Redis timeouts surge
Investigation — Check network, resource pressure and failover
Possible root cause — Cache primary unavailable
Immediate mitigation — Bound fallback reads and shed optional work
Permanent fix — Restore capacity and tune failover policies
Prevention — Exercise cache loss under peak load
```

```mermaid
flowchart TD
    N0["Redis timeouts surge"]
    N1["Check network, resource pressure and failover"]
    N0 --> N1
    N2["Bound fallback reads and shed optional work"]
    N1 --> N2
    N3["Exercise cache loss under peak load"]
    N2 --> N3
```

### 10. Cache data is outdated

**Worked incident**

```text
Detection — Catalog shows old price
Investigation — Compare versions in cache and authoritative store
Possible root cause — A stale fill overwrote a newer value
Immediate mitigation — Invalidate affected keys and verify checkout price
Permanent fix — Use version-aware fills and durable invalidation
Prevention — Measure age and test update/read races
```

```mermaid
flowchart TD
    N0["Catalog shows old price"]
    N1["Compare versions in cache and authoritative store"]
    N0 --> N1
    N2["Invalidate affected keys and verify checkout price"]
    N1 --> N2
    N3["Measure age and test update/read races"]
    N2 --> N3
```

### 11. Thousands of requests encounter an empty cache

**Worked incident**

```text
Detection — Database load spikes after cache expiry
Investigation — Correlate misses by key and expiry times
Possible root cause — Popular entries expire together
Immediate mitigation — Coalesce loads and limit fallback concurrency
Permanent fix — Stagger TTLs and refresh hot keys
Prevention — Load-test cold-cache behavior
```

```mermaid
flowchart TD
    N0["Database load spikes after cache expiry"]
    N1["Correlate misses by key and expiry times"]
    N0 --> N1
    N2["Coalesce loads and limit fallback concurrency"]
    N1 --> N2
    N3["Load-test cold-cache behavior"]
    N2 --> N3
```

### 12. A queue processes the same message twice

**Worked incident**

```text
Detection — Same event produces duplicate effects
Investigation — Compare broker delivery IDs and business keys
Possible root cause — Ack lost after business commit
Immediate mitigation — Pause affected side effects and reconcile
Permanent fix — Commit deduplication record with local effect
Prevention — Replay committed event in tests
```

```mermaid
flowchart TD
    N0["Same event produces duplicate effects"]
    N1["Compare broker delivery IDs and business keys"]
    N0 --> N1
    N2["Pause affected side effects and reconcile"]
    N1 --> N2
    N3["Replay committed event in tests"]
    N2 --> N3
```

### 13. Worker crashes during processing

**Worked incident**

```text
Detection — In-flight job reappears
Investigation — Inspect worker exit and acknowledgment timing
Possible root cause — Worker died after partial progress
Immediate mitigation — Recover lease and inspect external side effects
Permanent fix — Checkpoint or idempotently retry with stable operation ID
Prevention — Inject crash before and after commit
```

```mermaid
flowchart TD
    N0["In-flight job reappears"]
    N1["Inspect worker exit and acknowledgment timing"]
    N0 --> N1
    N2["Recover lease and inspect external side effects"]
    N1 --> N2
    N3["Inject crash before and after commit"]
    N2 --> N3
```

### 14. Background jobs keep failing

**Worked incident**

```text
Detection — DLQ count and oldest job age grow
Investigation — Group failures by schema, version and dependency
Possible root cause — New message schema breaks older consumer
Immediate mitigation — Stop unbounded retries and isolate failures
Permanent fix — Deploy compatible consumer then carefully redrive
Prevention — Contract-test retained schema versions
```

```mermaid
flowchart TD
    N0["DLQ count and oldest job age grow"]
    N1["Group failures by schema, version and dependency"]
    N0 --> N1
    N2["Stop unbounded retries and isolate failures"]
    N1 --> N2
    N3["Contract-test retained schema versions"]
    N2 --> N3
```

### 15. Third-party API becomes unavailable

**Worked incident**

```text
Detection — Provider error rate surges
Investigation — Compare dependency probes and internal traces
Possible root cause — Provider outage
Immediate mitigation — Open circuit and return pending or degraded result
Permanent fix — Isolate dependency and implement reconciliation
Prevention — Exercise outage with controlled dependency failures
```

```mermaid
flowchart TD
    N0["Provider error rate surges"]
    N1["Compare dependency probes and internal traces"]
    N0 --> N1
    N2["Open circuit and return pending or degraded result"]
    N1 --> N2
    N3["Exercise outage with controlled dependency failures"]
    N2 --> N3
```

### 16. Third-party API responds slowly

**Worked incident**

```text
Detection — Dependency spans exceed budget
Investigation — Separate connect, queue and response time
Possible root cause — Provider accepts work but responds late
Immediate mitigation — Apply deadline and bound concurrent calls
Permanent fix — Propagate deadlines and retry only safe operations
Prevention — Monitor p95 per dependency
```

```mermaid
flowchart TD
    N0["Dependency spans exceed budget"]
    N1["Separate connect, queue and response time"]
    N0 --> N1
    N2["Apply deadline and bound concurrent calls"]
    N1 --> N2
    N3["Monitor p95 per dependency"]
    N2 --> N3
```

### 17. Traffic increases tenfold

**Worked incident**

```text
Detection — Incoming requests jump tenfold
Investigation — Break down by endpoint, tenant and cache status
Possible root cause — Sale traffic exceeds warm write capacity
Immediate mitigation — Protect checkout and shed optional reads
Permanent fix — Prewarm replicas and bound database admission
Prevention — Capacity-test bursts and cold starts
```

```mermaid
flowchart TD
    N0["Incoming requests jump tenfold"]
    N1["Break down by endpoint, tenant and cache status"]
    N0 --> N1
    N2["Protect checkout and shed optional reads"]
    N1 --> N2
    N3["Capacity-test bursts and cold starts"]
    N2 --> N3
```

### 18. Application crashes after deployment

**Worked incident**

```text
Detection — New revision repeatedly exits
Investigation — Compare old and new logs, command and environment
Possible root cause — Runtime image missing compiled file
Immediate mitigation — Halt rollout and serve compatible previous digest
Permanent fix — Fix final stage and test its entry point
Prevention — Smoke-test exact release image
```

```mermaid
flowchart TD
    N0["New revision repeatedly exits"]
    N1["Compare old and new logs, command and environment"]
    N0 --> N1
    N2["Halt rollout and serve compatible previous digest"]
    N1 --> N2
    N3["Smoke-test exact release image"]
    N2 --> N3
```

### 19. Database migration locks a large table

**Worked incident**

```text
Detection — Writes wait behind migration
Investigation — Inspect lock graph and migration statement
Possible root cause — DDL waits or holds strong lock on busy table
Immediate mitigation — Coordinate cancellation or safe pause with DB owner
Permanent fix — Use staged migration and bounded lock waits
Prevention — Rehearse on representative data
```

```mermaid
flowchart TD
    N0["Writes wait behind migration"]
    N1["Inspect lock graph and migration statement"]
    N0 --> N1
    N2["Coordinate cancellation or safe pause with DB owner"]
    N1 --> N2
    N3["Rehearse on representative data"]
    N2 --> N3
```

### 20. One microservice failure affects others

**Worked incident**

```text
Detection — Unrelated routes time out
Investigation — Trace shared pools and synchronous call chains
Possible root cause — One slow service consumes all caller slots
Immediate mitigation — Isolate failing dependency and shed low-priority calls
Permanent fix — Separate pools and cap waits and retries
Prevention — Test partial dependency failure
```

```mermaid
flowchart TD
    N0["Unrelated routes time out"]
    N1["Trace shared pools and synchronous call chains"]
    N0 --> N1
    N2["Isolate failing dependency and shed low-priority calls"]
    N1 --> N2
    N3["Test partial dependency failure"]
    N2 --> N3
```

### 21. Large file upload exhausts memory

**Worked incident**

```text
Detection — Worker OOM during uploads
Investigation — Correlate memory with simultaneous upload size
Possible root cause — Buffers complete files in memory
Immediate mitigation — Limit size and concurrent uploads
Permanent fix — Stream with backpressure or direct object upload
Prevention — Test large files and slow consumers
```

```mermaid
flowchart TD
    N0["Worker OOM during uploads"]
    N1["Correlate memory with simultaneous upload size"]
    N0 --> N1
    N2["Limit size and concurrent uploads"]
    N1 --> N2
    N3["Test large files and slow consumers"]
    N2 --> N3
```

### 22. Users report stale frontend data

**Worked incident**

```text
Detection — Users see older values after mutation
Investigation — Inspect browser, CDN and query-cache keys
Possible root cause — Mutation invalidates a different query key
Immediate mitigation — Refetch affected scoped data
Permanent fix — Align invalidation with successful commit
Prevention — Test read-after-write and tenant boundaries
```

```mermaid
flowchart TD
    N0["Users see older values after mutation"]
    N1["Inspect browser, CDN and query-cache keys"]
    N0 --> N1
    N2["Refetch affected scoped data"]
    N1 --> N2
    N3["Test read-after-write and tenant boundaries"]
    N2 --> N3
```

### 23. React page re-renders continuously

**Worked incident**

```text
Detection — Profiler shows repeated commits
Investigation — Inspect state updates and effect dependencies
Possible root cause — Effect recreates a dependency then sets state
Immediate mitigation — Disable affected view or rollback
Permanent fix — Derive pure values in render and fix synchronization
Prevention — Test interaction and profile commit count
```

```mermaid
flowchart TD
    N0["Profiler shows repeated commits"]
    N1["Inspect state updates and effect dependencies"]
    N0 --> N1
    N2["Disable affected view or rollback"]
    N1 --> N2
    N3["Test interaction and profile commit count"]
    N2 --> N3
```

### 24. Frontend page loads very slowly

**Worked incident**

```text
Detection — Page LCP or interaction delay increases
Investigation — Inspect network waterfall and main-thread trace
Possible root cause — Hero asset discovered late or bundle grew
Immediate mitigation — Serve lighter asset or revert bundle regression
Permanent fix — Prioritize critical content and split heavy modules
Prevention — Track field vitals and asset budgets
```

```mermaid
flowchart TD
    N0["Page LCP or interaction delay increases"]
    N1["Inspect network waterfall and main-thread trace"]
    N0 --> N1
    N2["Serve lighter asset or revert bundle regression"]
    N1 --> N2
    N3["Track field vitals and asset budgets"]
    N2 --> N3
```

### 25. Unauthorized user accesses another user's records

**Worked incident**

```text
Detection — Cross-user record exposure reported
Investigation — Restrict exposure and inspect scoped access logs
Possible root cause — Query checks login but omits resource ownership
Immediate mitigation — Block affected endpoint and preserve evidence
Permanent fix — Add authorization predicate and audit impacted records
Prevention — Cross-tenant integration tests
```

```mermaid
flowchart TD
    N0["Cross-user record exposure reported"]
    N1["Restrict exposure and inspect scoped access logs"]
    N0 --> N1
    N2["Block affected endpoint and preserve evidence"]
    N1 --> N2
    N3["Cross-tenant integration tests"]
    N2 --> N3
```

### 26. Authentication token is stolen

**Worked incident**

```text
Detection — Unexpected session activity
Investigation — Inspect session and issuance history with restricted access
Possible root cause — Compromised bearer credential remains valid
Immediate mitigation — Revoke affected session and protect account
Permanent fix — Address leak path and bound token lifetime
Prevention — Monitor anomalous token use and test revocation
```

```mermaid
flowchart TD
    N0["Unexpected session activity"]
    N1["Inspect session and issuance history with restricted access"]
    N0 --> N1
    N2["Revoke affected session and protect account"]
    N1 --> N2
    N3["Monitor anomalous token use and test revocation"]
    N2 --> N3
```

### 27. API credentials appear in Git

**Worked incident**

```text
Detection — Secret detected in commit
Investigation — Identify credential scope and deployment exposure
Possible root cause — Credential committed as configuration
Immediate mitigation — Revoke or rotate immediately and inspect usage
Permanent fix — Remove secret from active config and coordinate history cleanup where needed
Prevention — Pre-commit checks and scoped short-lived identity
```

```mermaid
flowchart TD
    N0["Secret detected in commit"]
    N1["Identify credential scope and deployment exposure"]
    N0 --> N1
    N2["Revoke or rotate immediately and inspect usage"]
    N1 --> N2
    N3["Pre-commit checks and scoped short-lived identity"]
    N2 --> N3
```

### 28. Logs contain sensitive customer data

**Worked incident**

```text
Detection — Sensitive fields discovered in logs
Investigation — Identify destinations, retention and access
Possible root cause — Request body logged without filtering
Immediate mitigation — Restrict access and stop ingestion of fields
Permanent fix — Redact before export and follow applicable data handling process
Prevention — Test logging allowlist with sensitive fixtures
```

```mermaid
flowchart TD
    N0["Sensitive fields discovered in logs"]
    N1["Identify destinations, retention and access"]
    N0 --> N1
    N2["Restrict access and stop ingestion of fields"]
    N1 --> N2
    N3["Test logging allowlist with sensitive fixtures"]
    N2 --> N3
```

### 29. WebSocket connections disconnect frequently

**Worked incident**

```text
Detection — Socket disconnect rate rises
Investigation — Compare idle durations and proxy/server timeouts
Possible root cause — Proxy idle timeout shorter than heartbeat interval
Immediate mitigation — Restore compatible heartbeat and reconnect behavior
Permanent fix — Implement resumable cursor and bounded backoff
Prevention — Test idle and rolling-restart connections
```

```mermaid
flowchart TD
    N0["Socket disconnect rate rises"]
    N1["Compare idle durations and proxy/server timeouts"]
    N0 --> N1
    N2["Restore compatible heartbeat and reconnect behavior"]
    N1 --> N2
    N3["Test idle and rolling-restart connections"]
    N2 --> N3
```

### 30. Deployment must occur without downtime

**Worked incident**

```text
Detection — Availability dips during rollout
Investigation — Check readiness transitions and spare capacity
Possible root cause — Old tasks drain before replacements can serve
Immediate mitigation — Pause rollout and restore healthy capacity
Permanent fix — Readiness-gated rolling or blue-green release
Prevention — Probe through full rollout and drain
```

```mermaid
flowchart TD
    N0["Availability dips during rollout"]
    N1["Check readiness transitions and spare capacity"]
    N0 --> N1
    N2["Pause rollout and restore healthy capacity"]
    N1 --> N2
    N3["Probe through full rollout and drain"]
    N2 --> N3
```

### 31. Database primary crashes

**Worked incident**

```text
Detection — Database writes fail after primary loss
Investigation — Inspect cluster status and replication positions
Possible root cause — Primary instance unavailable
Immediate mitigation — Use documented failover and fence old writer
Permanent fix — Reconnect clients and reconcile uncertain commits
Prevention — Run restore and failover drills against RPO/RTO
```

```mermaid
flowchart TD
    N0["Database writes fail after primary loss"]
    N1["Inspect cluster status and replication positions"]
    N0 --> N1
    N2["Use documented failover and fence old writer"]
    N1 --> N2
    N3["Run restore and failover drills against RPO/RTO"]
    N2 --> N3
```

### 32. System generates duplicate notifications

**Worked incident**

```text
Detection — Recipients receive repeat messages
Investigation — Compare event, notification and provider attempt IDs
Possible root cause — Consumer repeats send after acknowledgment loss
Immediate mitigation — Pause affected channel and reconcile receipts
Permanent fix — Deduplicate by business notification and channel
Prevention — Test crash immediately after provider acceptance
```

```mermaid
flowchart TD
    N0["Recipients receive repeat messages"]
    N1["Compare event, notification and provider attempt IDs"]
    N0 --> N1
    N2["Pause affected channel and reconcile receipts"]
    N1 --> N2
    N3["Test crash immediately after provider acceptance"]
    N2 --> N3
```

### 33. Application works locally but fails in production

**Worked incident**

```text
Detection — Production startup fails despite local success
Investigation — Compare artifact digest, platform, config and role
Possible root cause — Local file or environment value absent in release
Immediate mitigation — Serve previous compatible version
Permanent fix — Validate config and package required assets
Prevention — Run production artifact in isolated staged environment
```

```mermaid
flowchart TD
    N0["Production startup fails despite local success"]
    N1["Compare artifact digest, platform, config and role"]
    N0 --> N1
    N2["Serve previous compatible version"]
    N1 --> N2
    N3["Run production artifact in isolated staged environment"]
    N2 --> N3
```

### 34. Users experience failures but monitoring reports success

**Worked incident**

```text
Detection — Customers fail checkout while health is green
Investigation — Trace a real user journey and segment by tenant
Possible root cause — Probe tests liveness while dependency authorization fails
Immediate mitigation — Restore permission or rollback offending change
Permanent fix — Measure business-success SLI and add safe synthetic journey
Prevention — Alert on meaningful outcomes
```

```mermaid
flowchart TD
    N0["Customers fail checkout while health is green"]
    N1["Trace a real user journey and segment by tenant"]
    N0 --> N1
    N2["Restore permission or rollback offending change"]
    N1 --> N2
    N3["Alert on meaningful outcomes"]
    N2 --> N3
```

### 35. Scheduled job runs twice across instances

**Worked incident**

```text
Detection — Same scheduled run starts twice
Investigation — Inspect run timestamps and replica identities
Possible root cause — Each replica runs its own cron
Immediate mitigation — Stop duplicate effects and reconcile run IDs
Permanent fix — Use durable unique occurrence key and coordinated claim
Prevention — Test overlapping scheduler instances
```

```mermaid
flowchart TD
    N0["Same scheduled run starts twice"]
    N1["Inspect run timestamps and replica identities"]
    N0 --> N1
    N2["Stop duplicate effects and reconcile run IDs"]
    N1 --> N2
    N3["Test overlapping scheduler instances"]
    N2 --> N3
```

### 36. Customers complain about intermittent errors

**Worked incident**

```text
Detection — Small fraction of requests fail
Investigation — Correlate request IDs by zone, instance and revision
Possible root cause — One replica uses stale credentials
Immediate mitigation — Drain affected replica and restore configuration
Permanent fix — Validate credential refresh across all replicas
Prevention — Monitor errors by version and zone
```

```mermaid
flowchart TD
    N0["Small fraction of requests fail"]
    N1["Correlate request IDs by zone, instance and revision"]
    N0 --> N1
    N2["Drain affected replica and restore configuration"]
    N1 --> N2
    N3["Monitor errors by version and zone"]
    N2 --> N3
```

### 37. New feature significantly increases infrastructure costs

**Worked incident**

```text
Detection — Cost rises after new feature
Investigation — Attribute usage by tenant, model, endpoint and resource
Possible root cause — Unbounded retries or unexpectedly large payloads
Immediate mitigation — Apply budget and cap expensive work
Permanent fix — Optimize measured unit cost and add limits
Prevention — Track cost per successful operation
```

```mermaid
flowchart TD
    N0["Cost rises after new feature"]
    N1["Attribute usage by tenant, model, endpoint and resource"]
    N0 --> N1
    N2["Apply budget and cap expensive work"]
    N1 --> N2
    N3["Track cost per successful operation"]
    N2 --> N3
```

### 38. Production bug cannot be reproduced locally

**Worked incident**

```text
Detection — Bug occurs only under production load
Investigation — Compare sanitized traces, data shape, timing and versions
Possible root cause — Race between concurrent updates
Immediate mitigation — Limit affected operation and capture evidence
Permanent fix — Write deterministic concurrency regression case
Prevention — Replay representative workloads without private data
```

```mermaid
flowchart TD
    N0["Bug occurs only under production load"]
    N1["Compare sanitized traces, data shape, timing and versions"]
    N0 --> N1
    N2["Limit affected operation and capture evidence"]
    N1 --> N2
    N3["Replay representative workloads without private data"]
    N2 --> N3
```

### 39. External provider changes its API contract

**Worked incident**

```text
Detection — External response validation fails
Investigation — Compare redacted payload shape and documented contract
Possible root cause — Provider changed field type or semantics
Immediate mitigation — Disable affected path or use supported provider version
Permanent fix — Validate at adapter boundary and migrate mapping
Prevention — Contract fixtures and change monitoring
```

```mermaid
flowchart TD
    N0["External response validation fails"]
    N1["Compare redacted payload shape and documented contract"]
    N0 --> N1
    N2["Disable affected path or use supported provider version"]
    N1 --> N2
    N3["Contract fixtures and change monitoring"]
    N2 --> N3
```

### 40. Incorrect configuration is deployed

**Worked incident**

```text
Detection — Error rate rises after config rollout
Investigation — Diff effective config versions and affected cohorts
Possible root cause — Invalid timeout or endpoint activated
Immediate mitigation — Revert to known-good configuration and verify recovery
Permanent fix — Validate schema, bounds and connectivity before activation
Prevention — Canary configuration independently of binaries
```

```mermaid
flowchart TD
    N0["Error rate rises after config rollout"]
    N1["Diff effective config versions and affected cohorts"]
    N0 --> N1
    N2["Revert to known-good configuration and verify recovery"]
    N1 --> N2
    N3["Canary configuration independently of binaries"]
    N2 --> N3
```

## Worked deployment — Ship an order service and prove it works

### 1. Define what success looks like

Use a small TypeScript order API with a locked npm dependency tree. Assume its build writes `dist/server.js`, its tests run noninteractively through `npm test`, and the server binds to `0.0.0.0:3000`. It must implement the routes and configuration contract below. The snippets are reference configuration for that application. Linux signal behavior is documented in the [Linux signal manual](https://man7.org/linux/man-pages/man7/signal.7.html).

| Route or setting | Contract |
|---|---|
| GET /health | Cheap liveness response from the process. |
| GET /ready | Bounded check of required startup state and the ability to serve critical requests. Return 503 while draining. |
| POST /orders | Authenticate the caller, reserve inventory and create an order using a durable purchase-attempt key. |
| PGHOST, PGUSER, PGDATABASE, DB_PASSWORD_FILE | Read DB connection settings and read the password from the mounted file. |
| REDIS_URL | Private cache endpoint. Catalog reads can degrade when the cache is unavailable. |
| SIGTERM | Mark unready, stop admission, drain bounded requests, close clients and exit before the platform deadline. |

### 2. Package the server

The following Dockerfile targets a conventional TypeScript project with `src/` and `tsconfig.json`. Include additional runtime assets explicitly if the application needs templates, generated clients or migrations. The build requires npm scripts named test and build. In a release pipeline, pin reviewed base-image digests and update them deliberately.

```dockerfile
FROM node:24-bookworm-slim AS build
WORKDIR /app
COPY package.json package-lock.json ./
RUN npm ci
COPY tsconfig.json ./
COPY src ./src
RUN npm run build

FROM node:24-bookworm-slim AS production-deps
WORKDIR /app
COPY package.json package-lock.json ./
RUN npm ci --omit=dev

FROM node:24-bookworm-slim AS runtime
ENV NODE_ENV=production
WORKDIR /app
COPY --from=production-deps /app/node_modules ./node_modules
COPY --from=build /app/package.json ./package.json
COPY --from=build /app/dist ./dist
USER node
EXPOSE 3000
CMD ["node", "dist/server.js"]
```

The final command uses the exec form so the Node process receives shutdown signals directly. EXPOSE documents a port. The Compose network and proxy below determine reachability. Native packages that need a compiler may require a separate dependency-build stage with a compatible toolchain. [Docker multi-stage build documentation](https://docs.docker.com/build/building/multi-stage/)

**Example .dockerignore**

```text
.git
node_modules
dist
coverage
.env
.env.*
secrets/
```

### 3. Follow an HTTPS request through the stack

Assume a built static frontend in `frontend-dist/`, a private, untracked `secrets/db_password` file readable by the intended services, and a Caddyfile beside compose.yaml. Replace the example hostname with a domain you control. Public automatic HTTPS requires appropriate DNS and incoming network access; a private staging environment can terminate TLS at its own trusted ingress instead.

```yaml
services:
  edge:
    image: caddy:2
    ports:
      - "80:80"
      - "443:443"
    volumes:
      - ./Caddyfile:/etc/caddy/Caddyfile:ro
      - ./frontend-dist:/srv/frontend:ro
      - caddy_data:/data
      - caddy_config:/config
  api:
    build: .
    environment:
      PORT: "3000"
      PGHOST: db
      PGUSER: orders_app
      PGDATABASE: orders
      DB_PASSWORD_FILE: /run/secrets/db_password
      REDIS_URL: redis://cache:6379
    secrets: [db_password]
    depends_on:
      db:
        condition: service_healthy
    healthcheck:
      test: ["CMD", "node", "-e", "fetch('http://127.0.0.1:3000/ready').then(r=>process.exit(r.ok?0:1)).catch(()=>process.exit(1))"]
      interval: 10s
      timeout: 3s
      retries: 3
    stop_grace_period: 30s
  db:
    image: postgres:16
    environment:
      POSTGRES_USER: orders_app
      POSTGRES_DB: orders
      POSTGRES_PASSWORD_FILE: /run/secrets/db_password
    secrets: [db_password]
    volumes:
      - pgdata:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U orders_app -d orders"]
      interval: 5s
      timeout: 3s
      retries: 10
  cache:
    image: redis:7-alpine
secrets:
  db_password:
    file: ./secrets/db_password
volumes:
  pgdata:
  caddy_data:
  caddy_config:
```

In this single-host lab, the PostgreSQL image creates its initialization user with administrative privileges. For a shared environment, provision a separate least-privilege application role, separate migration credentials and managed credentials for Redis. Only the edge publishes host ports. Containers sharing the Compose network can still reach each other. A host failure takes down all four services, so this topology demonstrates wiring and diagnosis; higher availability requires independent failure domains. For production promotion, replace the local API build and frontend bind mount with verified release artifacts.

**Example Caddyfile**

```caddyfile
orders.example.com {
    handle_path /api/* {
        reverse_proxy api:3000
    }
    handle {
        root * /srv/frontend
        try_files {path} /index.html
        file_server
    }
}
```

`handle_path` strips the `/api` prefix. An external request to `/api/ready` reaches the application's `/ready` route. A 404 caused by a prefix mismatch can look like a dead service even while the internal health check passes.

```mermaid
flowchart LR
    U["Browser"] -->|HTTPS| E["Caddy"]
    E -->|UI route| F["Static frontend"]
    E -->|API route| A["Order API"]
    A -->|Authoritative writes| P["PostgreSQL volume"]
    A -->|Optional reads| R["Redis cache"]
```

### 4. Diagnose a failed request one boundary at a time

```sh
docker compose config --quiet
docker compose up -d --build
docker compose ps
docker compose logs --tail=60 api db
docker compose exec api node -e "fetch('http://127.0.0.1:3000/ready').then(async r => console.log(r.status, await r.text()))"
curl --fail --silent --show-error https://orders.example.com/api/ready
```

| Observation | Interpretation | Next check |
|---|---|---|
| API exits before the internal probe runs | Startup failed. | Inspect API logs, image command, secret file readability and build output. |
| PostgreSQL passes pg_isready and API readiness fails | The listener accepts connections. The app may lack credentials, schema or privileges. | Exercise a lightweight application query using the app's identity. |
| Internal readiness returns 200 but public endpoint returns 502 | The proxy cannot successfully exchange HTTP with the configured upstream. | Inspect proxy logs, service DNS, listening interface and upstream port. |
| Public readiness returns 200 but checkout fails | Health checks do not cover the affected business operation. | Use an authorized test tenant in staging and verify the committed order, stock change and repeat-attempt behavior. |

**Monitoring exercise.** Track checkout attempts, successful unique orders, p95 latency, pool wait time, restarts and oldest background-job age. Compare the candidate cohort against the previous revision. Annotate deployment time and image digest. An alert on CPU alone cannot identify a successful HTTP response that charged the customer twice.

### 5. Put a reproducible CI check in GitHub Actions

This example expects a Linux runner with Docker, a committed lockfile, and a self-contained test suite. Add isolated PostgreSQL and Redis service containers or the Compose stack for integration tests that require them. A readiness or checkout test needs those dependencies; the syntax smoke check below verifies only that Node can open and parse the packaged entry file.

```yaml
name: Verify order service
on: [push, pull_request]
permissions:
  contents: read

jobs:
  verify:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: "24"
          cache: npm
      - run: npm ci
      - run: npm test
      - run: npm run build
      - name: Build candidate
        run: docker build -t "orders:$GITHUB_SHA" .
      - name: Check packaged entry file
        run: docker run --rm --entrypoint node "orders:$GITHUB_SHA" --check dist/server.js
```

The final check parses the entry file. It does not execute imported modules or prove the service can boot. The release gate must subsequently **start the image with its dependencies** and probe the application. Pin third-party actions to reviewed commit SHAs for a hardened workflow. Give deployment permissions only to the trusted promotion job. GitHub OIDC can supply short-lived cloud credentials when the cloud role trusts the specific workflow context. [GitHub Actions OIDC documentation](https://docs.github.com/en/actions/concepts/security/openid-connect)

### 6. Promote and recover the exact artifact

| Release gate | Evidence required before moving on |
|---|---|
| Integration | In an isolated test tenant with one mug, submit two competing purchases and verify at most one reservation. Repeat the successful attempt ID and verify it returns the same order. |
| Publish | Push the tested image to the private registry and record its registry digest, source commit and scan result. Repeat final-image tests against the pulled digest on the target architecture. |
| Migrate | Record schema version. Apply a backward-compatible expansion with a bounded lock wait. Confirm the old and candidate APIs both work. |
| Stage | Deploy the digest with staging identity and configuration. Exercise the frontend through HTTPS, create a test order and verify database and worker outcomes. |
| Canary | Route a small eligible cohort to the candidate. Check the sample size, baseline, latency, errors and business outcomes before increasing traffic. |
| Roll back | Halt promotion, restore routing to the previous compatible digest/configuration, drain failed instances, and verify the same end-to-end journey. Reconcile ambiguous writes separately. |
| Close | Record actual recovery time, affected requests and outstanding reconciliation. Retire old schema only after the rollback window and all older workers have passed. |

**Failure drill.** In staging, give the candidate a database role with read access but no order-insert permission. Predict which checks pass. Image build, syntax check and a read-only readiness check can all pass. The checkout integration gate should fail. Use the trace to locate the denied write, roll back the candidate or correct its narrowly scoped role, then repeat the *same* checkout test. This drill tests the delivery process as well as the application.
