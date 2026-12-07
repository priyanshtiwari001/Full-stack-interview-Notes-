# Phase 2 — Backend engineering

Source: [Node.js, Express and REST, and PostgreSQL](../ai_full_stack_interview_question_bank.md#7-nodejs).

**Coverage.** 61 Node.js, 45 Express and REST, and 108 PostgreSQL prompts.

## Node.js

### 1. What is Node.js?

**P0**

**Answer.** Node.js is a runtime that executes JavaScript outside the browser. It pairs V8 with host APIs for networking, files, processes, timers and streams. Its event-driven I/O model lets one process manage many outstanding I/O operations.

**Example.**

```js
import { createServer } from "node:http";

const server = createServer((request, response) => {
  response.writeHead(200, { "content-type": "text/plain" });
  response.end("Hello from Node.js");
});
server.listen(3000, "127.0.0.1");
```

Save as `server.mjs`, run it with Node.js, and open `http://127.0.0.1:3000` locally.

**Diagram.**

```mermaid
flowchart LR
    Client["Local HTTP client"] --> Host["Node.js HTTP server"]
    Host --> Handler["JavaScript request handler"]
    Handler --> Reply["HTTP response"]
```

### 2. How does Node.js work internally?

**P0**

**Answer.** V8 evaluates JavaScript. Node's host APIs bridge JavaScript to native implementations. libuv coordinates event-loop work, asynchronous I/O, and its worker pool. When native work completes, the runtime can settle a promise or invoke a callback on the JavaScript thread for that environment.

**Example.**

```js
import { readFile } from "node:fs/promises";

const pending = readFile(new URL(import.meta.url), "utf8");
console.log("Read requested");
const source = await pending;
console.log("Source characters:", source.length);
```

Save as an `.mjs` file. The first log happens before the read result is handled.

**Diagram.**

```mermaid
flowchart LR
    JS["V8 runs JavaScript"] --> API["Node fs API"]
    API --> IO["Native file work"]
    IO --> Loop["Completion reaches event loop"]
    Loop --> Resume["Await continuation runs"]
```

### 3. What is the V8 engine?

**P0**

**Answer.** V8 implements JavaScript execution for Node.js and other hosts. It parses code, executes it, can optimize frequently executed code, and manages garbage collection. Node.js supplies host APIs such as `node:fs`.

**Example.**

```js
console.log(process.versions.v8);
const ids = new Set([1, 1, 2]);
console.log(ids.size); // 2
```

`process.versions.v8` identifies the engine version through a Node API. `Set` is a JavaScript built-in implemented by the engine.

**Diagram.**

```mermaid
flowchart LR
    Source["JavaScript source"] --> Engine["V8 execution and garbage collection"]
    Host["Node.js host APIs"] <--> Engine
```

### 4. What is libuv?

**P0**

**Answer.** libuv is a native library that provides Node.js with a cross-platform event loop and asynchronous I/O facilities. It uses OS readiness or completion mechanisms for network I/O and a worker pool for work such as many file-system operations.

**Example.**

```text
A Node service waits for incoming socket data while a file read is pending.
Socket readiness arrives through the operating system.
The asynchronous file read uses the libuv worker pool.
The event loop can deliver each completion to JavaScript.
```

**Diagram.**

```mermaid
flowchart LR
    Host["Node.js APIs"] --> UV["libuv event loop"]
    UV <--> Network["OS network notifications"]
    UV <--> Pool["Worker pool for file I/O"]
    UV --> JS["JavaScript completion handler"]
```

### 5. Is Node.js single-threaded or multithreaded?

**P0**

**Answer.** A Node.js JavaScript environment normally executes one JavaScript callback at a time. The process can also have native threads for runtime work and I/O, and developers can start worker threads with their own JavaScript environments. Distinguish the main JavaScript thread from the process as a whole.

**Example.**

```js
import { Worker } from "node:worker_threads";

const worker = new Worker(
  'const { parentPort } = require("node:worker_threads"); parentPort.postMessage(6 * 7);',
  { eval: true }
);
worker.once("message", number => console.log("Worker result:", number));
console.log("Main thread can keep running");
```

Use literal worker source you control. In application code, a separate worker module is easier to maintain.

**Diagram.**

```mermaid
flowchart LR
    Main["Main JavaScript environment"] <-->|"Messages"| Worker["Worker JavaScript environment"]
    Native["Native I/O and runtime threads"] --> Main
```

### 6. How does Node.js handle concurrent requests?

**P0**

**Answer.** Node can keep multiple requests in flight while their handlers wait on asynchronous operations. The event loop runs ready JavaScript callbacks on the environment's thread. Slow synchronous sections delay other requests, and downstream resources such as database pools still require limits.

**Example.**

```text
Request A starts a database query and suspends at await.
Request B arrives while A is waiting and returns a cached response.
The query completes and A resumes to send its response.
A long synchronous loop in either handler would delay other ready callbacks.
```

**Diagram.**

```mermaid
flowchart LR
    A["Request A starts database I/O"] --> Suspend["A awaits result"]
    Suspend --> B["Serve ready request B"]
    B --> Resume["Resume A when its result is ready"]
```

### 7. Explain the Node.js event loop and its phases.

**P0**

**Answer.** The loop organizes callback delivery into phases. Timers run callbacks whose thresholds have elapsed. Pending callbacks handle deferred system callbacks. Idle and prepare are used internally. Poll processes I/O, check runs `setImmediate`, and close callbacks handle events such as abrupt socket closure. `process.nextTick` and promise microtasks are separate queues, outside those phases. Avoid relying on relative order between a top-level zero-delay timer and an immediate.

**Example.**

```js
import { readFile } from "node:fs";

readFile(new URL(import.meta.url), error => {
  if (error) throw error;
  setTimeout(() => console.log("timer"), 0);
  setImmediate(() => console.log("immediate"));
});
```

When both callbacks are scheduled inside this I/O callback, the immediate runs before the timer.

**Diagram.**

```mermaid
flowchart LR
    Poll["Poll: file completion callback"] --> Check["Check: run immediate"]
    Check --> Timer["Timers: run eligible timer"]
```

### 8. What is non-blocking I/O?

**P0**

**Answer.** Non-blocking I/O lets a caller initiate an operation and continue before the result is available. Node reports completion through a callback, event or promise. Await pauses the calling async function and leaves the JavaScript thread available for other ready work.

**Example.**

```js
import { readFile } from "node:fs/promises";

let readFinished = false;
const result = readFile(new URL(import.meta.url)).then(buffer => {
  readFinished = true;
  return buffer.length;
});
console.log(readFinished); // false
console.log(await result); // byte count
```

**Diagram.**

```mermaid
flowchart LR
    Start["Initiate file read"] --> Continue["Run synchronous code meanwhile"]
    Start --> IO["File read completes"]
    IO --> Notify["Promise handler receives bytes"]
```

### 9. What is the difference between blocking and non-blocking operations?

**P0 — Must prepare**

**Answer.** Blocking work occupies the calling thread until it returns. An asynchronous interface lets that thread run other ready callbacks while waiting.

**Example.**

```text
readFileSync on main thread → unrelated request waits → file returns
```

**Diagram.**

```mermaid
flowchart TD
    N0["readFileSync on main thread"]
    N1["unrelated request waits"]
    N0 --> N1
    N2["file returns"]
    N1 --> N2
```

### 10. How does the libuv thread pool work?

**P0 — Must prepare**

**Answer.** libuv queues native jobs for a bounded pool shared across event loops in the process. A queued job waits when all workers are busy.

**Example.**

```text
File read → queued native job → worker finishes → JS callback
```

**Diagram.**

```mermaid
flowchart TD
    N0["File read"]
    N1["queued native job"]
    N0 --> N1
    N2["worker finishes"]
    N1 --> N2
    N3["JS callback"]
    N2 --> N3
```

### 11. Which operations use the thread pool?

**P0 — Must prepare**

**Answer.** Many asynchronous filesystem calls, dns.lookup, selected crypto operations and zlib use the pool. Socket I/O generally uses OS notifications.

**Example.**

```text
Several expensive password hashes → pool occupancy rises → file-read latency can rise
```

**Diagram.**

```mermaid
flowchart TD
    N0["Several expensive password hashes"]
    N1["pool occupancy rises"]
    N0 --> N1
    N2["file-read latency can rise"]
    N1 --> N2
```

### 12. What is the difference between `setTimeout`, `setImmediate` and `process.nextTick`?

**P0 — Must prepare**

**Answer.** A timeout becomes eligible after a threshold. An immediate runs in check. nextTick runs after the current JS operation before returning to loop work. Top-level timer/immediate ordering is context dependent.

**Example.**

```text
Inside a file callback → nextTick → immediate → zero-delay timer
```

**Diagram.**

```mermaid
flowchart TD
    N0["Inside a file callback"]
    N1["nextTick"]
    N0 --> N1
    N2["immediate"]
    N1 --> N2
    N3["zero-delay timer"]
    N2 --> N3
```

### 13. How are promises scheduled in Node.js?

**P0 — Must prepare**

**Answer.** The promise executor runs immediately. Reactions run as microtasks after the current synchronous execution finishes, including for an already fulfilled promise.

**Example.**

```text
Promise.resolve(3).then(console.log); console.log(1); → prints 1 → prints 3
```

**Diagram.**

```mermaid
flowchart TD
    N0["Promise.resolve(3).then(console.log); console.log(1);"]
    N1["prints 1"]
    N0 --> N1
    N2["prints 3"]
    N1 --> N2
```

### 14. What is an EventEmitter?

**P0 — Must prepare**

**Answer.** An EventEmitter delivers named events synchronously to registered listeners in registration order. Handle error events explicitly.

**Example.**

```text
emitter.on("ready", console.log) → emitter.emit("ready", 42) → prints 42
```

**Diagram.**

```mermaid
flowchart TD
    N0["emitter.on(&quot;ready&quot;, console.log)"]
    N1["emitter.emit(&quot;ready&quot;, 42)"]
    N0 --> N1
    N2["prints 42"]
    N1 --> N2
```

### 15. What are buffers?

**P0 — Must prepare**

**Answer.** A Buffer represents bytes. Text decoding needs a matching encoding and chunk boundaries can split a multibyte character.

**Example.**

```text
Buffer.from("é", "utf8") → two bytes → toString("utf8") yields é
```

**Diagram.**

```mermaid
flowchart TD
    N0["Buffer.from(&quot;é&quot;, &quot;utf8&quot;)"]
    N1["two bytes"]
    N0 --> N1
    N2["toString(&quot;utf8&quot;) yields é"]
    N1 --> N2
```

### 16. What are streams?

**P0 — Must prepare**

**Answer.** Streams process data incrementally and can propagate pressure from a slower consumer.

**Example.**

```text
File source → gzip transform → HTTP response
```

**Diagram.**

```mermaid
flowchart TD
    N0["File source"]
    N1["gzip transform"]
    N0 --> N1
    N2["HTTP response"]
    N1 --> N2
```

### 17. Explain readable, writable, duplex and transform streams.

**P0 — Must prepare**

**Answer.** Readable produces chunks, writable consumes them, duplex supports both directions, and transform is a duplex whose output derives from its input.

**Example.**

```text
File reader → compression transform → file writer; TCP socket supplies independent read/write sides
```

**Diagram.**

```mermaid
flowchart TD
    N0["File reader"]
    N1["compression transform"]
    N0 --> N1
    N2["file writer; TCP socket supplies independent read/write sides"]
    N1 --> N2
```

### 18. What is stream backpressure?

**P0 — Must prepare**

**Answer.** When write returns false, pause additional writes until drain. The high-water mark is a buffering threshold.

**Example.**

```text
Fast producer → write returns false → wait for drain → resume
```

**Diagram.**

```mermaid
flowchart TD
    N0["Fast producer"]
    N1["write returns false"]
    N0 --> N1
    N2["wait for drain"]
    N1 --> N2
    N3["resume"]
    N2 --> N3
```

### 19. What is the difference between `pipe()` and `pipeline()`?

**P0 — Must prepare**

**Answer.** pipe connects streams. pipeline coordinates completion, error handling and teardown across the chain and has a promise API.

**Example.**

```text
await pipeline(source, gzip, destination) → destination fails → pipeline rejects
```

**Diagram.**

```mermaid
flowchart TD
    N0["await pipeline(source, gzip, destination)"]
    N1["destination fails"]
    N0 --> N1
    N2["pipeline rejects"]
    N1 --> N2
```

### 20. What is the difference between `fs.readFile()` and `fs.createReadStream()`?

**P0 — Must prepare**

**Answer.** readFile collects the entire file before delivering it. createReadStream yields chunks and supports bounded incremental processing.

**Example.**

```text
2 GB CSV → stream into parser → persist bounded batches
```

**Diagram.**

```mermaid
flowchart TD
    N0["2 GB CSV"]
    N1["stream into parser"]
    N0 --> N1
    N2["persist bounded batches"]
    N1 --> N2
```

### 21. Explain CommonJS and ES modules.

**P0 — Must prepare**

**Answer.** CommonJS uses require and module.exports. ES modules use import/export, live imported bindings and support top-level await.

**Example.**

```text
math.mjs exports add → consumer imports add → call add(2, 3)
```

**Diagram.**

```mermaid
flowchart TD
    N0["math.mjs exports add"]
    N1["consumer imports add"]
    N0 --> N1
    N2["call add(2, 3)"]
    N1 --> N2
```

### 22. How does module caching work?

**P0 — Must prepare**

**Answer.** CommonJS caches by resolved filename. ES modules have their own module cache keyed by resolved URL. Separate processes have separate instances.

**Example.**

```text
Two consumers require same resolved logger → module initializes once → shared logger
```

**Diagram.**

```mermaid
flowchart TD
    N0["Two consumers require same resolved logger"]
    N1["module initializes once"]
    N0 --> N1
    N2["shared logger"]
    N1 --> N2
```

### 23. What is the difference between dependencies and devDependencies?

**P0 — Must prepare**

**Answer.** Dependencies support the running package. devDependencies support development, tests and builds. Build before omitting tools needed for compilation.

**Example.**

```text
TypeScript compiler in build stage → compiled server → runtime install includes database driver
```

**Diagram.**

```mermaid
flowchart TD
    N0["TypeScript compiler in build stage"]
    N1["compiled server"]
    N0 --> N1
    N2["runtime install includes database driver"]
    N1 --> N2
```

### 24. What is the purpose of package-lock.json?

**P0 — Must prepare**

**Answer.** The lockfile records the resolved dependency tree and integrity details so installations can reproduce the selected versions.

**Example.**

```text
Manifest permits compatible updates → lockfile pins resolution → CI installs locked tree
```

**Diagram.**

```mermaid
flowchart TD
    N0["Manifest permits compatible updates"]
    N1["lockfile pins resolution"]
    N0 --> N1
    N2["CI installs locked tree"]
    N1 --> N2
```

### 25. How does semantic versioning work?

**P0 — Must prepare**

**Answer.** Semantic versioning communicates compatibility of a declared public API through major, minor and patch increments. Pre-1.0 versions have weaker stability expectations.

**Example.**

```text
2.3.4 → compatible feature 2.4.0 → incompatible change 3.0.0
```

**Diagram.**

```mermaid
flowchart TD
    N0["2.3.4"]
    N1["compatible feature 2.4.0"]
    N0 --> N1
    N2["incompatible change 3.0.0"]
    N1 --> N2
```

### 26. What is the difference between `npm install` and `npm ci`?

**P0 — Must prepare**

**Answer.** npm install resolves dependencies and can update the lockfile. npm ci requires a consistent lockfile, removes the existing node_modules tree and installs the locked project.

**Example.**

```text
Clean CI checkout → npm ci → mismatch with package.json fails the build
```

**Diagram.**

```mermaid
flowchart TD
    N0["Clean CI checkout"]
    N1["npm ci"]
    N0 --> N1
    N2["mismatch with package.json fails the build"]
    N1 --> N2
```

### 27. How do you manage environment variables?

**P0 — Must prepare**

**Answer.** Read configuration at startup, parse environment strings, validate required values and avoid logging secrets.

**Example.**

```text
PORT="3000" → parse and validate range → bind server
```

**Diagram.**

```mermaid
flowchart TD
    N0["PORT=&quot;3000&quot;"]
    N1["parse and validate range"]
    N0 --> N1
    N2["bind server"]
    N1 --> N2
```

### 28. How do you handle asynchronous errors?

**P0 — Must prepare**

**Answer.** Await promises inside a try block or return the rejection to an owner. Callback-style APIs need explicit error handling.

**Example.**

```text
Repository rejects → awaited service call throws → request boundary sends mapped error
```

**Diagram.**

```mermaid
flowchart TD
    N0["Repository rejects"]
    N1["awaited service call throws"]
    N0 --> N1
    N2["request boundary sends mapped error"]
    N1 --> N2
```

### 29. What are uncaught exceptions and unhandled rejections?

**P0 — Must prepare**

**Answer.** An uncaught exception escaped its execution boundary. An unhandled rejection lacked a rejection handler within the relevant turn. Runtime policy matters. Log fatal failures and let a supervisor restore a clean process.

**Example.**

```text
Unexpected fatal exception → capture diagnostic → terminate and restart
```

**Diagram.**

```mermaid
flowchart TD
    N0["Unexpected fatal exception"]
    N1["capture diagnostic"]
    N0 --> N1
    N2["terminate and restart"]
    N1 --> N2
```

### 30. What are worker threads?

**P0 — Must prepare**

**Answer.** Worker threads run JavaScript in separate isolates in one process. Use a bounded pool for CPU-heavy jobs and account for message transfer cost.

**Example.**

```text
Main thread receives image → worker computes transform → result returns
```

**Diagram.**

```mermaid
flowchart TD
    N0["Main thread receives image"]
    N1["worker computes transform"]
    N0 --> N1
    N2["result returns"]
    N1 --> N2
```

### 31. What are child processes?

**P0 — Must prepare**

**Answer.** Child processes have separate address spaces and communicate by IPC or streams. Use spawn for streaming output and control exit status and cancellation.

**Example.**

```text
Parent starts encoder → streams data through pipes → checks exit code
```

**Diagram.**

```mermaid
flowchart TD
    N0["Parent starts encoder"]
    N1["streams data through pipes"]
    N0 --> N1
    N2["checks exit code"]
    N1 --> N2
```

### 32. What is clustering?

**P0 — Must prepare**

**Answer.** Cluster runs multiple Node processes that can share a listening port. Each worker owns its heap and connections.

**Example.**

```text
Incoming requests → listening socket → separate process workers
```

**Diagram.**

```mermaid
flowchart TD
    N0["Incoming requests"]
    N1["listening socket"]
    N0 --> N1
    N2["separate process workers"]
    N1 --> N2
```

### 33. What is the difference between clustering and worker threads?

**P0 — Must prepare**

**Answer.** Cluster distributes server load across processes. Worker threads execute parallel computation within a process with optional shared buffers.

**Example.**

```text
HTTP traffic → several server processes → each optionally uses CPU worker pool
```

**Diagram.**

```mermaid
flowchart TD
    N0["HTTP traffic"]
    N1["several server processes"]
    N0 --> N1
    N2["each optionally uses CPU worker pool"]
    N1 --> N2
```

### 34. How do you scale a Node.js application?

**P0 — Must prepare**

**Answer.** Measure the limiting resource, bound per-instance concurrency, move shared state to durable services and distribute requests across replicas.

**Example.**

```text
Load balancer → stateless API replicas → shared database with bounded connections
```

**Diagram.**

```mermaid
flowchart TD
    N0["Load balancer"]
    N1["stateless API replicas"]
    N0 --> N1
    N2["shared database with bounded connections"]
    N1 --> N2
```

### 35. How do you manage database connection pools?

**P0 — Must prepare**

**Answer.** Reuse a bounded pool, release checked-out clients in finally, and keep every statement in a transaction on one client. Size across all replicas.

**Example.**

```text
10 replicas × 8 clients → up to 80 application connections → leave database headroom
```

**Diagram.**

```mermaid
flowchart TD
    N0["10 replicas × 8 clients"]
    N1["up to 80 application connections"]
    N0 --> N1
    N2["leave database headroom"]
    N1 --> N2
```

### 36. Why is Node.js not ideal for certain CPU-intensive tasks?

**P1 — Experienced level**

**Answer.** A long synchronous calculation prevents the same JS thread from servicing other ready callbacks. Async function syntax alone does not change this.

**Example.**

```text
Large sort in request A → request B is ready → B waits
```

**Diagram.**

```mermaid
flowchart TD
    N0["Large sort in request A"]
    N1["request B is ready"]
    N0 --> N1
    N2["B waits"]
    N1 --> N2
```

### 37. How do you prevent blocking the event loop?

**P1 — Experienced level**

**Answer.** Bound input sizes and measure synchronous work. Break divisible work into task-sized slices or offload sustained CPU work to a worker pool.

**Example.**

```text
Large computation → bounded work queue → worker leaves main loop available
```

**Diagram.**

```mermaid
flowchart TD
    N0["Large computation"]
    N1["bounded work queue"]
    N0 --> N1
    N2["worker leaves main loop available"]
    N1 --> N2
```

### 38. How do you detect event loop lag?

**P1 — Experienced level**

**Answer.** Measure scheduling delay with monitorEventLoopDelay and report percentiles over intervals. Correlate with CPU, GC and latency. Histogram values are nanoseconds.

**Example.**

```text
p99 delay 50 million ns → 50 ms → inspect CPU profile at same time
```

**Diagram.**

```mermaid
flowchart TD
    N0["p99 delay 50 million ns"]
    N1["50 ms"]
    N0 --> N1
    N2["inspect CPU profile at same time"]
    N1 --> N2
```

### 39. What is graceful shutdown?

**P1 — Experienced level**

**Answer.** Stop admitting work, drain active operations under a deadline, release resources and exit. Account for upgraded connections and long-running jobs separately.

**Example.**

```text
Readiness false → stop accepting → drain requests → close pool
```

**Diagram.**

```mermaid
flowchart TD
    N0["Readiness false"]
    N1["stop accepting"]
    N0 --> N1
    N2["drain requests"]
    N1 --> N2
    N3["close pool"]
    N2 --> N3
```

### 40. How do you handle SIGTERM and SIGINT?

**P1 — Experienced level**

**Answer.** Register signal handlers that invoke one idempotent shutdown routine. Installing a listener changes default signal handling, so arrange for eventual exit.

**Example.**

```text
SIGTERM then SIGINT → same shutdown promise → deadline bounds drain
```

**Diagram.**

```mermaid
flowchart TD
    N0["SIGTERM then SIGINT"]
    N1["same shutdown promise"]
    N0 --> N1
    N2["deadline bounds drain"]
    N1 --> N2
```

### 41. How do you identify memory leaks?

**P1 — Experienced level**

**Answer.** Compare retained heap after repeated identical workloads and cleanup. Inspect retaining paths and distinguish heap growth from buffers or native memory.

**Example.**

```text
Repeated view subscriptions → listener count grows → snapshot reveals retained models
```

**Diagram.**

```mermaid
flowchart TD
    N0["Repeated view subscriptions"]
    N1["listener count grows"]
    N0 --> N1
    N2["snapshot reveals retained models"]
    N1 --> N2
```

### 42. What is the difference between heap memory and stack memory?

**P1 — Experienced level**

**Answer.** The call stack tracks active execution frames. The managed heap stores objects whose lifetimes can outlive a call. Physical placement is engine-dependent.

**Example.**

```text
Function returns closure → call frame ends → captured state remains reachable
```

**Diagram.**

```mermaid
flowchart TD
    N0["Function returns closure"]
    N1["call frame ends"]
    N0 --> N1
    N2["captured state remains reachable"]
    N1 --> N2
```

### 43. What are heap snapshots?

**P1 — Experienced level**

**Answer.** A heap snapshot records reachable objects and references at a point in time. Compare dominators and retaining paths. Capture on a replica with memory headroom because snapshotting is disruptive.

**Example.**

```text
Warm snapshot → repeat workload and cleanup → compare retained objects
```

**Diagram.**

```mermaid
flowchart TD
    N0["Warm snapshot"]
    N1["repeat workload and cleanup"]
    N0 --> N1
    N2["compare retained objects"]
    N1 --> N2
```

### 44. What is CPU profiling?

**P1 — Experienced level**

**Answer.** A sampling CPU profile periodically records stacks. Heavy stacks show where CPU time was spent during the sampled workload.

**Example.**

```text
Run representative request mix → collect CPU samples → inspect hottest stack
```

**Diagram.**

```mermaid
flowchart TD
    N0["Run representative request mix"]
    N1["collect CPU samples"]
    N0 --> N1
    N2["inspect hottest stack"]
    N1 --> N2
```

### 45. How does garbage collection affect performance?

**P1 — Experienced level**

**Answer.** GC recovers unreachable memory. Allocation churn and large retained heaps can increase CPU use and pause times. Measure before tuning heap settings.

**Example.**

```text
Many temporary arrays → frequent collection → correlate pause and latency metrics
```

**Diagram.**

```mermaid
flowchart TD
    N0["Many temporary arrays"]
    N1["frequent collection"]
    N0 --> N1
    N2["correlate pause and latency metrics"]
    N1 --> N2
```

### 46. What is AsyncLocalStorage?

**P1 — Experienced level**

**Answer.** AsyncLocalStorage propagates request-scoped values through supported asynchronous execution chains.

**Example.**

```text
storage.run({id}, handler) → await database call → storage.getStore().id
```

**Diagram.**

```mermaid
flowchart TD
    N0["storage.run({id}, handler)"]
    N1["await database call"]
    N0 --> N1
    N2["storage.getStore().id"]
    N1 --> N2
```

### 47. How do you track a request across asynchronous operations?

**P1 — Experienced level**

**Answer.** Assign a request identifier at ingress, store it in async context, attach it to structured logs and propagate trace context over service boundaries.

**Example.**

```text
Gateway trace → service span → database span with same trace ID
```

**Diagram.**

```mermaid
flowchart TD
    N0["Gateway trace"]
    N1["service span"]
    N0 --> N1
    N2["database span with same trace ID"]
    N1 --> N2
```

### 48. How do you handle millions of records without exhausting memory?

**P1 — Experienced level**

**Answer.** Use streaming or keyset batches, bound concurrent transforms and advance a durable checkpoint only after output commits.

**Example.**

```text
Read 1000 ordered rows → persist output → checkpoint last ID
```

**Diagram.**

```mermaid
flowchart TD
    N0["Read 1000 ordered rows"]
    N1["persist output"]
    N0 --> N1
    N2["checkpoint last ID"]
    N1 --> N2
```

### 49. How would you optimize a Node.js API experiencing high latency?

**P1 — Experienced level**

**Answer.** Split latency into queueing, event-loop delay, database and outbound spans. Optimize the measured bottleneck and rerun the same load test.

**Example.**

```text
p95 800 ms → database span 700 ms → inspect query plan
```

**Diagram.**

```mermaid
flowchart TD
    N0["p95 800 ms"]
    N1["database span 700 ms"]
    N0 --> N1
    N2["inspect query plan"]
    N1 --> N2
```

### 50. How do you implement background processing?

**P1 — Experienced level**

**Answer.** Persist a job, acknowledge only after durable acceptance, and let workers process with bounded concurrency, retry limits and idempotent effects.

**Example.**

```text
Submit export → return job ID → worker writes report → record completion
```

**Diagram.**

```mermaid
flowchart TD
    N0["Submit export"]
    N1["return job ID"]
    N0 --> N1
    N2["worker writes report"]
    N1 --> N2
    N3["record completion"]
    N2 --> N3
```

### 51. How do you handle backpressure in an API?

**P1 — Experienced level**

**Answer.** Use bounded queues, stream backpressure and admission limits. Give callers a retryable response when capacity is exhausted.

**Example.**

```text
Queue reaches capacity → reject new work with 503 → retry after delay
```

**Diagram.**

```mermaid
flowchart TD
    N0["Queue reaches capacity"]
    N1["reject new work with 503"]
    N0 --> N1
    N2["retry after delay"]
    N1 --> N2
```

### 52. How do you prevent resource exhaustion?

**P1 — Experienced level**

**Answer.** Set explicit limits on bodies, sockets, concurrency, deadlines and per-tenant usage. Release resources when clients disconnect.

**Example.**

```text
Oversized upload → streaming byte limit reached → abort and clean temporary data
```

**Diagram.**

```mermaid
flowchart TD
    N0["Oversized upload"]
    N1["streaming byte limit reached"]
    N0 --> N1
    N2["abort and clean temporary data"]
    N1 --> N2
```

### 53. How do you handle large file uploads?

**P1 — Experienced level**

**Answer.** Stream to bounded storage or use scoped object-store uploads. Enforce byte limits during transfer, validate actual content and clean incomplete objects.

**Example.**

```text
Upload starts → count bytes and validate → promote completed object
```

**Diagram.**

```mermaid
flowchart TD
    N0["Upload starts"]
    N1["count bytes and validate"]
    N0 --> N1
    N2["promote completed object"]
    N1 --> N2
```

### 54. How do you manage WebSocket connections across multiple instances?

**P1 — Experienced level**

**Answer.** Keep each socket on its owning instance. Route cross-instance notifications via a broker and handle reconnect, authorization and missed-message recovery.

**Example.**

```text
Publisher → broker topic → owning server → authorized socket
```

**Diagram.**

```mermaid
flowchart TD
    N0["Publisher"]
    N1["broker topic"]
    N0 --> N1
    N2["owning server"]
    N1 --> N2
    N3["authorized socket"]
    N2 --> N3
```

### 55. How do you prevent a third-party API failure from crashing your service?

**P1 — Experienced level**

**Answer.** Set deadlines, classify errors, bound retries with jitter, and isolate the dependency with concurrency limits. Return an explicit degraded result where valid.

**Example.**

```text
Provider times out → limited retry budget → cached value or service error
```

**Diagram.**

```mermaid
flowchart TD
    N0["Provider times out"]
    N1["limited retry budget"]
    N0 --> N1
    N2["cached value or service error"]
    N1 --> N2
```

### 56. Process a large CSV using streams.

**Practical assignments**

**Answer.** Use a streaming CSV parser that supports quoted newlines. Await each bounded database batch and handle a final partial batch. Checkpoint at committed record boundaries.

**Example.**

```text
File → CSV parser → batch of 500 rows → transaction → checkpoint
```

**Diagram.**

```mermaid
flowchart TD
    N0["File"]
    N1["CSV parser"]
    N0 --> N1
    N2["batch of 500 rows"]
    N1 --> N2
    N3["transaction"]
    N2 --> N3
    N4["checkpoint"]
    N3 --> N4
```

### 57. Create an EventEmitter-based notification service.

**Practical assignments**

**Answer.** Register notification listeners by topic. Choose a delivery contract. For durable cross-process notifications, persist an event before fan-out.

**Example.**

```text
Order event → local emitter invokes listener → listener queues durable email job
```

**Diagram.**

```mermaid
flowchart TD
    N0["Order event"]
    N1["local emitter invokes listener"]
    N0 --> N1
    N2["listener queues durable email job"]
    N1 --> N2
```

### 58. Offload a CPU-intensive operation to a worker thread.

**Practical assignments**

**Answer.** Use a bounded worker pool and send a compact job description. Return the result or error to the waiting caller and replace failed workers.

**Example.**

```text
CPU profile identifies calculation → submit to worker → receive result or reject
```

**Diagram.**

```mermaid
flowchart TD
    N0["CPU profile identifies calculation"]
    N1["submit to worker"]
    N0 --> N1
    N2["receive result or reject"]
    N1 --> N2
```

### 59. Implement graceful shutdown and database cleanup.

**Practical assignments**

**Answer.** Stop taking traffic first, wait for active requests then close the database pool. Use a deadline and log unfinished operations.

**Example.**

```text
Signal → server.close → await drain → pool.end
```

**Diagram.**

```mermaid
flowchart TD
    N0["Signal"]
    N1["server.close"]
    N0 --> N1
    N2["await drain"]
    N1 --> N2
    N3["pool.end"]
    N2 --> N3
```

### 60. Build a concurrent background task processor.

**Practical assignments**

**Answer.** Claim jobs atomically with leases, limit workers, and acknowledge after successful persistence. Retry safely after worker death.

**Example.**

```text
Two workers contend → one obtains lease → idempotent write → acknowledge
```

**Diagram.**

```mermaid
flowchart TD
    N0["Two workers contend"]
    N1["one obtains lease"]
    N0 --> N1
    N2["idempotent write"]
    N1 --> N2
    N3["acknowledge"]
    N2 --> N3
```

### 61. Profile an intentionally slow application.

**Practical assignments**

**Answer.** Warm the application, profile a repeatable load and compare latency and CPU after one targeted change.

**Example.**

```text
node --cpu-prof app.mjs → exercise slow route → inspect .cpuprofile
```

**Diagram.**

```mermaid
flowchart TD
    N0["node --cpu-prof app.mjs"]
    N1["exercise slow route"]
    N0 --> N1
    N2["inspect .cpuprofile"]
    N1 --> N2
```

## Express.js and REST APIs

### 1. What is Express.js?

**P0 — Must prepare**

**Answer.** Express is a routing and middleware framework on Node's HTTP server. It matches method and path and passes request and response objects through handlers.

**Example.**

```text
GET /orders/7 → matching route → JSON response
```

**Diagram.**

```mermaid
flowchart TD
    N0["GET /orders/7"]
    N1["matching route"]
    N0 --> N1
    N2["JSON response"]
    N1 --> N2
```

### 2. How does Express middleware work?

**P0 — Must prepare**

**Answer.** Middleware runs in registration order. It must finish the response, delegate with next, or propagate an error.

**Example.**

```text
Request → authentication → validation → handler
```

**Diagram.**

```mermaid
flowchart TD
    N0["Request"]
    N1["authentication"]
    N0 --> N1
    N2["validation"]
    N1 --> N2
    N3["handler"]
    N2 --> N3
```

### 3. Explain the Express request-response lifecycle.

**P0 — Must prepare**

**Answer.** An HTTP request enters the registered stack, traverses matching middleware and routes, and ends when a handler sends a response. Unmatched requests need a final 404 handler.

**Example.**

```text
Incoming request → middleware → route or fallback → response
```

**Diagram.**

```mermaid
flowchart TD
    N0["Incoming request"]
    N1["middleware"]
    N0 --> N1
    N2["route or fallback"]
    N1 --> N2
    N3["response"]
    N2 --> N3
```

### 4. What is the difference between `app.use()` and `app.get()`?

**P0 — Must prepare**

**Answer.** use mounts middleware for matching path prefixes and methods. get registers a GET route and can serve HEAD when no explicit HEAD handler applies.

**Example.**

```text
use('/api', auth) → GET /api/orders matches auth → get handler
```

**Diagram.**

```mermaid
flowchart TD
    N0["use(&#x27;/api&#x27;, auth)"]
    N1["GET /api/orders matches auth"]
    N0 --> N1
    N2["get handler"]
    N1 --> N2
```

### 5. What is the purpose of `next()`?

**P0 — Must prepare**

**Answer.** next delegates to the next matching handler. Passing an error selects error handlers. Return after sending a terminal response to avoid a second send.

**Example.**

```text
Missing credentials → next(authError) → error handler
```

**Diagram.**

```mermaid
flowchart TD
    N0["Missing credentials"]
    N1["next(authError)"]
    N0 --> N1
    N2["error handler"]
    N1 --> N2
```

### 6. What are application-level and router-level middleware?

**P0 — Must prepare**

**Answer.** Application middleware is mounted on the app. Router middleware scopes a stack to a group of endpoints.

**Example.**

```text
App logs all requests → mounted orders router → router validates tenant
```

**Diagram.**

```mermaid
flowchart TD
    N0["App logs all requests"]
    N1["mounted orders router"]
    N0 --> N1
    N2["router validates tenant"]
    N1 --> N2
```

### 7. What is error-handling middleware?

**P0 — Must prepare**

**Answer.** Error middleware uses the four-argument signature (err, req, res, next). Register it after routes and delegate if headers already went out.

**Example.**

```text
Validation error → central mapper → 400 response
```

**Diagram.**

```mermaid
flowchart TD
    N0["Validation error"]
    N1["central mapper"]
    N0 --> N1
    N2["400 response"]
    N1 --> N2
```

### 8. How do you handle asynchronous errors in Express?

**P0 — Must prepare**

**Answer.** Express 5 forwards rejected promises returned by handlers. For callback APIs and detached work, explicitly route errors to the responsible boundary.

**Example.**

```text
Return async handler → awaited operation rejects → error middleware
```

**Diagram.**

```mermaid
flowchart TD
    N0["Return async handler"]
    N1["awaited operation rejects"]
    N0 --> N1
    N2["error middleware"]
    N1 --> N2
```

### 9. What is the difference between Express 4 and Express 5 error handling?

**P0 — Must prepare**

**Answer.** Express 4 generally needs an explicit catch(next) wrapper for promise-returning handlers. Express 5 automatically forwards returned rejections. Neither observes promises the handler discards.

**Example.**

```text
Express 4 wrapper returns Promise.resolve(handler(...)).catch(next) → central handler
```

**Diagram.**

```mermaid
flowchart TD
    N0["Express 4 wrapper returns Promise.resolve(handler(...)).catch(next)"]
    N1["central handler"]
    N0 --> N1
```

### 10. What is the difference between route parameters and query parameters?

**P0 — Must prepare**

**Answer.** Path parameters identify route segments. Query parameters express modifiers such as filters, sorting or pagination. Validate both.

**Example.**

```text
GET /orders/7?include=items → params.id is 7 as text → query requests items
```

**Diagram.**

```mermaid
flowchart TD
    N0["GET /orders/7?include=items"]
    N1["params.id is 7 as text"]
    N0 --> N1
    N2["query requests items"]
    N1 --> N2
```

### 11. What is REST?

**P0 — Must prepare**

**Answer.** REST is an architectural style organized around resources, representations and a uniform interface. HTTP APIs commonly use resource URIs and method semantics.

**Example.**

```text
Order resource → GET /orders/7 → representation with status and links
```

**Diagram.**

```mermaid
flowchart TD
    N0["Order resource"]
    N1["GET /orders/7"]
    N0 --> N1
    N2["representation with status and links"]
    N1 --> N2
```

### 12. What are the principles of REST APIs?

**P0 — Must prepare**

**Answer.** REST constraints include client-server separation, stateless requests, cacheability, a uniform interface and layered components. Code on demand is optional.

**Example.**

```text
Authenticated GET → cache metadata and resource links → client chooses next action
```

**Diagram.**

```mermaid
flowchart TD
    N0["Authenticated GET"]
    N1["cache metadata and resource links"]
    N0 --> N1
    N2["client chooses next action"]
    N1 --> N2
```

### 13. What is the difference between PUT, PATCH and POST?

**P0 — Must prepare**

**Answer.** PUT replaces or creates the representation at a known target and is idempotent. PATCH applies a described change. POST asks a resource to process the representation, often creating a child.

**Example.**

```text
POST /orders creates → PUT /profiles/7 replaces → PATCH /profiles/7 changes display name
```

**Diagram.**

```mermaid
flowchart TD
    N0["POST /orders creates"]
    N1["PUT /profiles/7 replaces"]
    N0 --> N1
    N2["PATCH /profiles/7 changes display name"]
    N1 --> N2
```

### 14. What are safe and idempotent HTTP methods?

**P0 — Must prepare**

**Answer.** Safe methods request read-only semantics. Idempotent methods have the same intended server effect when repeated. Responses may differ.

**Example.**

```text
First DELETE removes record → second DELETE finds it absent → intended final state matches
```

**Diagram.**

```mermaid
flowchart TD
    N0["First DELETE removes record"]
    N1["second DELETE finds it absent"]
    N0 --> N1
    N2["intended final state matches"]
    N1 --> N2
```

### 15. Explain HTTP status codes.

**P0 — Must prepare**

**Answer.** Status families describe informational, success, redirection, client error and server error outcomes. Choose codes callers can act on.

**Example.**

```text
Order accepted for later work → 202 and status URL; completed creation → 201 and Location
```

**Diagram.**

```mermaid
flowchart TD
    N0["Order accepted for later work"]
    N1["202 and status URL; completed creation"]
    N0 --> N1
    N2["201 and Location"]
    N1 --> N2
```

### 16. How do you validate request data?

**P0 — Must prepare**

**Answer.** Parse untrusted path, query and body fields against explicit schemas. Bound sizes and types, then enforce business invariants in the service and database.

**Example.**

```text
quantity string or negative integer → schema rejects → 400 with field detail
```

**Diagram.**

```mermaid
flowchart TD
    N0["quantity string or negative integer"]
    N1["schema rejects"]
    N0 --> N1
    N2["400 with field detail"]
    N1 --> N2
```

### 17. How do you implement centralized error handling?

**P0 — Must prepare**

**Answer.** Map known domain failures to stable client errors and log unexpected failures with correlation IDs. Keep stack traces server-side.

**Example.**

```text
OrderConflict → handler maps to 409 → caller can resolve conflict
```

**Diagram.**

```mermaid
flowchart TD
    N0["OrderConflict"]
    N1["handler maps to 409"]
    N0 --> N1
    N2["caller can resolve conflict"]
    N1 --> N2
```

### 18. How do you implement authentication middleware?

**P0 — Must prepare**

**Answer.** Validate the session or token including its expiry and intended audience as applicable. Attach the verified identity and fail closed.

**Example.**

```text
Bearer token → verify issuer, key, audience and expiry → req.user
```

**Diagram.**

```mermaid
flowchart TD
    N0["Bearer token"]
    N1["verify issuer, key, audience and expiry"]
    N0 --> N1
    N2["req.user"]
    N1 --> N2
```

### 19. How do you implement role-based authorization?

**P0 — Must prepare**

**Answer.** Resolve permissions from trusted identity data and check both action and resource scope. Deny unrecognized roles by default.

**Example.**

```text
Editor may update own tenant's document → different tenant ID → deny
```

**Diagram.**

```mermaid
flowchart TD
    N0["Editor may update own tenant&#x27;s document"]
    N1["different tenant ID"]
    N0 --> N1
    N2["deny"]
    N1 --> N2
```

### 20. What is CORS?

**P0 — Must prepare**

**Answer.** CORS is a browser mechanism that controls cross-origin script access to responses. Preflight checks requested methods and headers for qualifying requests.

**Example.**

```text
Browser OPTIONS request → server returns allowed origin and methods → browser sends actual request
```

**Diagram.**

```mermaid
flowchart TD
    N0["Browser OPTIONS request"]
    N1["server returns allowed origin and methods"]
    N0 --> N1
    N2["browser sends actual request"]
    N1 --> N2
```

### 21. How do you prevent SQL injection?

**P0 — Must prepare**

**Answer.** Use parameterized queries for values and allowlist identifiers that cannot be bound as parameters. Restrict the database account to required privileges.

**Example.**

```text
SELECT id FROM users WHERE email = $1 → driver binds email separately → value is treated as data
```

**Diagram.**

```mermaid
flowchart TD
    N0["SELECT id FROM users WHERE email = $1"]
    N1["driver binds email separately"]
    N0 --> N1
    N2["value is treated as data"]
    N1 --> N2
```

### 22. How do you implement pagination?

**P0 — Must prepare**

**Answer.** Specify stable ordering, bounded page size and a continuation token. Include a unique tie-breaker for equal sort values.

**Example.**

```text
ORDER BY created_at, id → fetch limit plus one → encode last returned tuple
```

**Diagram.**

```mermaid
flowchart TD
    N0["ORDER BY created_at, id"]
    N1["fetch limit plus one"]
    N0 --> N1
    N2["encode last returned tuple"]
    N1 --> N2
```

### 23. What is offset-based versus cursor-based pagination?

**P0 — Must prepare**

**Answer.** Offset skips a number of rows and supports page numbers. Keyset pagination resumes after sort keys and avoids growing skip cost; mutable sort keys can still move rows.

**Example.**

```text
Page ends at (time, 42) → query greater tuples → return next rows
```

**Diagram.**

```mermaid
flowchart TD
    N0["Page ends at (time, 42)"]
    N1["query greater tuples"]
    N0 --> N1
    N2["return next rows"]
    N1 --> N2
```

### 24. How do you implement filtering and sorting?

**P0 — Must prepare**

**Answer.** Allowlist public filter and sort fields, validate direction, parameterize values and add a unique tie-breaker. Index frequent combinations.

**Example.**

```text
sort=-createdAt → map to approved SQL expression → append id DESC
```

**Diagram.**

```mermaid
flowchart TD
    N0["sort=-createdAt"]
    N1["map to approved SQL expression"]
    N0 --> N1
    N2["append id DESC"]
    N1 --> N2
```

### 25. How do you implement rate limiting?

**P0 — Must prepare**

**Answer.** Select a policy such as token bucket, choose a tenant or user key, and update its state atomically across replicas. Return 429 with retry guidance.

**Example.**

```text
Bucket empty for tenant → return 429 → refill allows later request
```

**Diagram.**

```mermaid
flowchart TD
    N0["Bucket empty for tenant"]
    N1["return 429"]
    N0 --> N1
    N2["refill allows later request"]
    N1 --> N2
```

### 26. How do you structure a large Express application?

**P0 — Must prepare**

**Answer.** Organize by business capability with explicit HTTP, domain and persistence boundaries. Keep framework details outside business rules.

**Example.**

```text
orders router → order service → order repository
```

**Diagram.**

```mermaid
flowchart TD
    N0["orders router"]
    N1["order service"]
    N0 --> N1
    N2["order repository"]
    N1 --> N2
```

### 27. What is the controller-service-repository pattern?

**P0 — Must prepare**

**Answer.** Controllers translate HTTP inputs and outputs. Services own use cases and transaction boundaries. Repositories encapsulate persistence operations.

**Example.**

```text
POST order → service reserves inventory → repository records order in same transaction
```

**Diagram.**

```mermaid
flowchart TD
    N0["POST order"]
    N1["service reserves inventory"]
    N0 --> N1
    N2["repository records order in same transaction"]
    N1 --> N2
```

### 28. What is dependency injection?

**P0 — Must prepare**

**Answer.** Supply required dependencies from outside the consumer, typically through constructors or factory arguments. Tests can supply an in-memory substitute.

**Example.**

```text
createOrderService(repository, clock) → test injects fixed clock → reproducible timestamps
```

**Diagram.**

```mermaid
flowchart TD
    N0["createOrderService(repository, clock)"]
    N1["test injects fixed clock"]
    N0 --> N1
    N2["reproducible timestamps"]
    N1 --> N2
```

### 29. How do you implement API versioning?

**P0 — Must prepare**

**Answer.** Introduce explicit major versions for breaking changes through paths or negotiated representations. Publish migration and retirement guidance.

**Example.**

```text
Existing /v1/orders remains supported → /v2/orders adopts new amount representation
```

**Diagram.**

```mermaid
flowchart TD
    N0["Existing /v1/orders remains supported"]
    N1["/v2/orders adopts new amount representation"]
    N0 --> N1
```

### 30. How do you document APIs using OpenAPI?

**P0 — Must prepare**

**Answer.** Describe operations, schemas, parameters, authentication and response codes in an OpenAPI contract. Check handlers against representative contract tests.

**Example.**

```text
POST /orders schema requires quantity → invalid body test → documented 400
```

**Diagram.**

```mermaid
flowchart TD
    N0["POST /orders schema requires quantity"]
    N1["invalid body test"]
    N0 --> N1
    N2["documented 400"]
    N1 --> N2
```

### 31. How do you prevent duplicate API requests from creating duplicate records?

**P1 — Experienced level**

**Answer.** Use a unique business constraint or request key and commit deduplication with the write. An in-memory check has a race across workers.

**Example.**

```text
Two submissions for same external reference → unique constraint arbitrates → return existing result
```

**Diagram.**

```mermaid
flowchart TD
    N0["Two submissions for same external reference"]
    N1["unique constraint arbitrates"]
    N0 --> N1
    N2["return existing result"]
    N1 --> N2
```

### 32. How do you implement idempotency keys?

**P1 — Experienced level**

**Answer.** Scope keys by caller and operation, store a payload fingerprint and persist outcome atomically with the effect. Reject reuse with changed inputs.

**Example.**

```text
Initial request commits but response lost → retry same key → replay saved response
```

**Diagram.**

```mermaid
flowchart TD
    N0["Initial request commits but response lost"]
    N1["retry same key"]
    N0 --> N1
    N2["replay saved response"]
    N1 --> N2
```

### 33. How do you secure public-facing APIs?

**P1 — Experienced level**

**Answer.** Enforce TLS, authentication, object-level authorization, validation, quotas and bounded work. Log decisions without secrets.

**Example.**

```text
Authenticated invoice request → check tenant ownership → return permitted fields
```

**Diagram.**

```mermaid
flowchart TD
    N0["Authenticated invoice request"]
    N1["check tenant ownership"]
    N0 --> N1
    N2["return permitted fields"]
    N1 --> N2
```

### 34. How do you implement webhooks?

**P1 — Experienced level**

**Answer.** Persist outbound events, deliver with deadlines and retries, and assign stable event IDs. Receivers should verify authenticity and deduplicate before side effects.

**Example.**

```text
Order commits with outbox row → dispatcher posts event → consumer records event ID
```

**Diagram.**

```mermaid
flowchart TD
    N0["Order commits with outbox row"]
    N1["dispatcher posts event"]
    N0 --> N1
    N2["consumer records event ID"]
    N1 --> N2
```

### 35. How do you verify webhook signatures?

**P1 — Experienced level**

**Answer.** Verify the provider's signature against the exact raw bytes and its documented signing scheme. Check timestamp freshness and event deduplication. Use constant-time comparison where appropriate.

**Example.**

```text
Raw body and timestamp → compute expected HMAC → verify before parsing and processing
```

**Diagram.**

```mermaid
flowchart TD
    N0["Raw body and timestamp"]
    N1["compute expected HMAC"]
    N0 --> N1
    N2["verify before parsing and processing"]
    N1 --> N2
```

### 36. How do you implement file uploading and downloading?

**P1 — Experienced level**

**Answer.** Stream uploads under size limits, store under server-generated keys and authorize both upload and retrieval. Set safe download headers.

**Example.**

```text
User uploads invoice → private object key stored → authorized short-lived download
```

**Diagram.**

```mermaid
flowchart TD
    N0["User uploads invoice"]
    N1["private object key stored"]
    N0 --> N1
    N2["authorized short-lived download"]
    N1 --> N2
```

### 37. What is content negotiation?

**P1 — Experienced level**

**Answer.** The client advertises acceptable representation types, languages or encodings. The server selects a supported representation and sets relevant Vary headers for caches.

**Example.**

```text
Accept: application/json → select JSON → Content-Type: application/json
```

**Diagram.**

```mermaid
flowchart TD
    N0["Accept: application/json"]
    N1["select JSON"]
    N0 --> N1
    N2["Content-Type: application/json"]
    N1 --> N2
```

### 38. How do you compress API responses?

**P1 — Experienced level**

**Answer.** Negotiate supported encoding, set Content-Encoding and Vary, and avoid spending CPU on already compressed or tiny bodies.

**Example.**

```text
Accept-Encoding includes gzip → compress large JSON → return Content-Encoding: gzip
```

**Diagram.**

```mermaid
flowchart TD
    N0["Accept-Encoding includes gzip"]
    N1["compress large JSON"]
    N0 --> N1
    N2["return Content-Encoding: gzip"]
    N1 --> N2
```

### 39. How do you implement request tracing?

**P1 — Experienced level**

**Answer.** Propagate trace context, create spans for distinct operations and correlate structured logs with trace and request IDs.

**Example.**

```text
HTTP span → service span → SQL span reveals 180 ms wait
```

**Diagram.**

```mermaid
flowchart TD
    N0["HTTP span"]
    N1["service span"]
    N0 --> N1
    N2["SQL span reveals 180 ms wait"]
    N1 --> N2
```

### 40. How do you implement integration tests?

**P1 — Experienced level**

**Answer.** Exercise the real middleware stack against isolated dependencies and assert status, body and persisted state. Reset fixtures between cases.

**Example.**

```text
POST valid order → expect 201 → query database and assert one matching row
```

**Diagram.**

```mermaid
flowchart TD
    N0["POST valid order"]
    N1["expect 201"]
    N0 --> N1
    N2["query database and assert one matching row"]
    N1 --> N2
```

### 41. How do you handle slow clients and request timeouts?

**P1 — Experienced level**

**Answer.** Apply separate header, body, idle and downstream deadlines. Enforce streaming backpressure and cancel work on disconnect where supported.

**Example.**

```text
Slow body exceeds deadline → terminate request → release temporary file and database slot
```

**Diagram.**

```mermaid
flowchart TD
    N0["Slow body exceeds deadline"]
    N1["terminate request"]
    N0 --> N1
    N2["release temporary file and database slot"]
    N1 --> N2
```

### 42. When should you use REST, GraphQL or gRPC?

**P1 — Experienced level**

**Answer.** REST fits resource-oriented public APIs. GraphQL supports client-selected fields but needs query cost controls. gRPC fits typed service-to-service calls and streaming.

**Example.**

```text
Public order resource → REST; variable dashboard fields → GraphQL; internal typed stream → gRPC
```

**Diagram.**

```mermaid
flowchart TD
    N0["Public order resource"]
    N1["REST; variable dashboard fields"]
    N0 --> N1
    N2["GraphQL; internal typed stream"]
    N1 --> N2
    N3["gRPC"]
    N2 --> N3
```

### 43. How do you implement bulk operations?

**P1 — Experienced level**

**Answer.** Bound batch size and define transaction semantics, per-item errors and idempotency. Make partial success explicit.

**Example.**

```text
Three updates → two commit and one fails validation → return indexed per-item outcomes
```

**Diagram.**

```mermaid
flowchart TD
    N0["Three updates"]
    N1["two commit and one fails validation"]
    N0 --> N1
    N2["return indexed per-item outcomes"]
    N1 --> N2
```

### 44. How do you support backward compatibility?

**P1 — Experienced level**

**Answer.** Preserve established semantics and defaults. Add optional fields carefully and exercise contracts against older clients.

**Example.**

```text
Introduce optional deliveryEstimate → legacy client still parses existing fields → monitor adoption
```

**Diagram.**

```mermaid
flowchart TD
    N0["Introduce optional deliveryEstimate"]
    N1["legacy client still parses existing fields"]
    N0 --> N1
    N2["monitor adoption"]
    N1 --> N2
```

### 45. How do you design APIs for multi-tenant applications?

**P1 — Experienced level**

**Answer.** Derive tenant identity from verified authorization context and enforce tenant scope throughout databases, caches and queues. Test cross-tenant access denials.

**Example.**

```text
Tenant A session → query constrained to A → cache key includes A
```

**Diagram.**

```mermaid
flowchart TD
    N0["Tenant A session"]
    N1["query constrained to A"]
    N0 --> N1
    N2["cache key includes A"]
    N1 --> N2
```

## PostgreSQL and SQL

### 1. What is the difference between SQL and NoSQL?

**P0 — SQL fundamentals**

**Answer.** SQL is a query language commonly used with relational systems. NoSQL includes document, key-value, wide-column and graph models. Choose around relationships, transactions and access patterns.

**Example.**

```text
Order with line items and foreign keys → relational schema; cache by opaque ID → key-value store
```

**Diagram.**

```mermaid
flowchart TD
    N0["Order with line items and foreign keys"]
    N1["relational schema; cache by opaque ID"]
    N0 --> N1
    N2["key-value store"]
    N1 --> N2
```

### 2. What is a relational database?

**P0 — SQL fundamentals**

**Answer.** A relational database represents facts as relations, typically tables, and combines them through operations such as joins and projection.

**Example.**

```text
customers.id → orders.customer_id → join returns buyer for each order
```

**Diagram.**

```mermaid
flowchart TD
    N0["customers.id"]
    N1["orders.customer_id"]
    N0 --> N1
    N2["join returns buyer for each order"]
    N1 --> N2
```

### 3. What are primary and foreign keys?

**P0 — SQL fundamentals**

**Answer.** A primary key uniquely identifies each row and excludes nulls. A foreign key requires a matching referenced key for applicable non-null values.

**Example.**

```text
orders.customer_id references customers.id → missing parent → insert rejected
```

**Diagram.**

```mermaid
flowchart TD
    N0["orders.customer_id references customers.id"]
    N1["missing parent"]
    N0 --> N1
    N2["insert rejected"]
    N1 --> N2
```

### 4. What are candidate, composite and unique keys?

**P0 — SQL fundamentals**

**Answer.** A candidate key is a minimal unique identifier. A composite key spans columns. A unique constraint enforces uniqueness under the database's null semantics.

**Example.**

```text
Membership uniquely identified by (tenant_id,user_id) → composite candidate key → choose as primary key
```

**Diagram.**

```mermaid
flowchart TD
    N0["Membership uniquely identified by (tenant_id,user_id)"]
    N1["composite candidate key"]
    N0 --> N1
    N2["choose as primary key"]
    N1 --> N2
```

### 5. What are database constraints?

**P0 — SQL fundamentals**

**Answer.** Constraints enforce invariants across all writers. Use NOT NULL, CHECK, UNIQUE, primary keys, foreign keys or exclusion constraints as appropriate.

**Example.**

```text
quantity integer NOT NULL CHECK (quantity > 0) → attempted zero → rejected
```

**Diagram.**

```mermaid
flowchart TD
    N0["quantity integer NOT NULL CHECK (quantity &gt; 0)"]
    N1["attempted zero"]
    N0 --> N1
    N2["rejected"]
    N1 --> N2
```

### 6. What is normalization?

**P0 — SQL fundamentals**

**Answer.** Normalization decomposes relations according to dependencies to reduce redundant facts and update anomalies. Preserve lossless joins when decomposing.

**Example.**

```text
Department name repeated on employees → separate departments table → rename once
```

**Diagram.**

```mermaid
flowchart TD
    N0["Department name repeated on employees"]
    N1["separate departments table"]
    N0 --> N1
    N2["rename once"]
    N1 --> N2
```

### 7. Explain 1NF, 2NF and 3NF.

**P0 — SQL fundamentals**

**Answer.** 1NF requires values from the attribute domain with no repeating column groups. 2NF removes partial dependencies of non-prime attributes on candidate keys. In 3NF, each nontrivial dependency has a superkey determinant or a prime dependent attribute.

**Example.**

```text
Enrollment(student,course,student_name) → move name to Student for 2NF → move department facts to Department for 3NF where appropriate
```

**Diagram.**

```mermaid
flowchart TD
    N0["Enrollment(student,course,student_name)"]
    N1["move name to Student for 2NF"]
    N0 --> N1
    N2["move department facts to Department for 3NF where appropriate"]
    N1 --> N2
```

### 8. What is denormalization?

**P0 — SQL fundamentals**

**Answer.** Denormalization intentionally stores redundant or precomputed facts for an access pattern. Define how updates maintain consistency.

**Example.**

```text
Order totals slow to sum on every dashboard → store summary → refresh on committed changes
```

**Diagram.**

```mermaid
flowchart TD
    N0["Order totals slow to sum on every dashboard"]
    N1["store summary"]
    N0 --> N1
    N2["refresh on committed changes"]
    N1 --> N2
```

### 9. What is the difference between INNER, LEFT, RIGHT and FULL JOIN?

**P0 — SQL fundamentals**

**Answer.** INNER returns matched pairs. LEFT and RIGHT preserve unmatched rows from their respective sides with null extension. FULL preserves unmatched rows from both.

**Example.**

```text
Customer without orders → INNER omits → LEFT from customers includes null order
```

**Diagram.**

```mermaid
flowchart TD
    N0["Customer without orders"]
    N1["INNER omits"]
    N0 --> N1
    N2["LEFT from customers includes null order"]
    N1 --> N2
```

### 10. What is a CROSS JOIN?

**P0 — SQL fundamentals**

**Answer.** A cross join forms every possible pair. Output cardinality is the product of input counts.

**Example.**

```text
3 sizes CROSS JOIN 4 colors → 12 variants
```

**Diagram.**

```mermaid
flowchart TD
    N0["3 sizes CROSS JOIN 4 colors"]
    N1["12 variants"]
    N0 --> N1
```

### 11. What is a SELF JOIN?

**P0 — SQL fundamentals**

**Answer.** Join the same relation under different aliases to relate roles within it.

**Example.**

```text
employees e JOIN employees m ON m.id=e.manager_id → employee and manager names
```

**Diagram.**

```mermaid
flowchart TD
    N0["employees e JOIN employees m ON m.id=e.manager_id"]
    N1["employee and manager names"]
    N0 --> N1
```

### 12. What is the difference between WHERE and HAVING?

**P0 — SQL fundamentals**

**Answer.** WHERE filters individual rows before grouping. HAVING filters groups after aggregation.

**Example.**

```text
WHERE paid → GROUP BY customer_id → HAVING count(*) > 5
```

**Diagram.**

```mermaid
flowchart TD
    N0["WHERE paid"]
    N1["GROUP BY customer_id"]
    N0 --> N1
    N2["HAVING count(*) &gt; 5"]
    N1 --> N2
```

### 13. What is the difference between GROUP BY and ORDER BY?

**P0 — SQL fundamentals**

**Answer.** GROUP BY forms groups for aggregation. ORDER BY sorts the final rows and is required for deterministic output ordering with appropriate tie-breakers.

**Example.**

```text
Group sales by month → sum revenue → order by month
```

**Diagram.**

```mermaid
flowchart TD
    N0["Group sales by month"]
    N1["sum revenue"]
    N0 --> N1
    N2["order by month"]
    N1 --> N2
```

### 14. What is the difference between UNION and UNION ALL?

**P0 — SQL fundamentals**

**Answer.** UNION eliminates duplicate result rows. UNION ALL concatenates compatible result sets and preserves duplicates.

**Example.**

```text
[1,1] combined with [1] → UNION returns one row → UNION ALL returns three
```

**Diagram.**

```mermaid
flowchart TD
    N0["[1,1] combined with [1]"]
    N1["UNION returns one row"]
    N0 --> N1
    N2["UNION ALL returns three"]
    N1 --> N2
```

### 15. What is a subquery?

**P0 — SQL fundamentals**

**Answer.** A subquery is a query embedded in another query as a scalar, derived table or predicate input. A scalar subquery must return at most one row.

**Example.**

```text
SELECT * FROM employees WHERE salary > (SELECT avg(salary) FROM employees)
```

**Diagram.**

```mermaid
flowchart TD
    N0["Input records"]
    N1["SELECT * FROM employees WHERE salary &gt; (SELECT avg(salary) FROM employees)"]
    N0 --> N1
    N2["Matching rows"]
    N1 --> N2
```

### 16. What is a correlated subquery?

**P0 — SQL fundamentals**

**Answer.** A correlated subquery refers to a column from its outer query. The planner can transform some correlated forms into joins.

**Example.**

```text
SELECT c.id FROM customers c WHERE EXISTS (SELECT 1 FROM orders o WHERE o.customer_id=c.id)
```

**Diagram.**

```mermaid
flowchart TD
    N0["Input records"]
    N1["SELECT c.id FROM customers c WHERE EXISTS (SELECT 1 FROM orders o WHERE o.customer_id=c.id)"]
    N0 --> N1
    N2["Matching rows"]
    N1 --> N2
```

### 17. What is the difference between IN and EXISTS?

**P0 — SQL fundamentals**

**Answer.** IN tests membership and EXISTS tests whether a subquery yields any row. NULLs particularly affect NOT IN, which can produce unknown.

**Example.**

```text
No matching ID but subquery includes NULL → NOT IN yields unknown → NOT EXISTS can still be true
```

**Diagram.**

```mermaid
flowchart TD
    N0["No matching ID but subquery includes NULL"]
    N1["NOT IN yields unknown"]
    N0 --> N1
    N2["NOT EXISTS can still be true"]
    N1 --> N2
```

### 18. What is the difference between DELETE, TRUNCATE and DROP?

**P0 — SQL fundamentals**

**Answer.** DELETE removes selected rows. TRUNCATE removes all rows with stronger locking and distinct trigger semantics. DROP removes the relation definition itself.

**Example.**

```text
Remove old orders → DELETE with predicate; empty staging table → TRUNCATE; retire table → DROP
```

**Diagram.**

```mermaid
flowchart TD
    N0["Remove old orders"]
    N1["DELETE with predicate; empty staging table"]
    N0 --> N1
    N2["TRUNCATE; retire table"]
    N1 --> N2
    N3["DROP"]
    N2 --> N3
```

### 19. What are aggregate functions?

**P0 — SQL fundamentals**

**Answer.** Aggregates compute one result over a group. Most ignore null inputs, while count(*) counts rows and count(column) counts non-null values.

**Example.**

```text
Three rows, amounts 5,NULL,7 → count(*)=3 → sum(amount)=12
```

**Diagram.**

```mermaid
flowchart TD
    N0["Three rows, amounts 5,NULL,7"]
    N1["count(*)=3"]
    N0 --> N1
    N2["sum(amount)=12"]
    N1 --> N2
```

### 20. What is a CTE?

**P0 — SQL fundamentals**

**Answer.** A common table expression names a query for a statement. PostgreSQL can inline suitable CTEs or materialize them depending on usage and options.

**Example.**

```text
WITH paid AS (SELECT * FROM orders WHERE status='paid') SELECT count(*) FROM paid
```

**Diagram.**

```mermaid
flowchart TD
    N0["Input records"]
    N1["WITH paid AS (SELECT * FROM orders WHERE status=&#x27;paid&#x27;) SELECT count(*) FROM paid"]
    N0 --> N1
    N2["Matching rows"]
    N1 --> N2
```

### 21. What is a recursive CTE?

**P0 — SQL fundamentals**

**Answer.** A recursive CTE combines an anchor with a recursive term over prior results. Ensure termination or detect cycles for graph data.

**Example.**

```text
Anchor at root manager → join direct reports → repeat until frontier empty
```

**Diagram.**

```mermaid
flowchart TD
    N0["Anchor at root manager"]
    N1["join direct reports"]
    N0 --> N1
    N2["repeat until frontier empty"]
    N1 --> N2
```

### 22. What are window functions?

**P0 — SQL fundamentals**

**Answer.** Window functions compute across related rows while preserving individual rows. Partition, ordering and frame control the result.

**Example.**

```text
sum(amount) OVER (PARTITION BY customer_id ORDER BY created_at,id ROWS UNBOUNDED PRECEDING)
```

**Diagram.**

```mermaid
flowchart TD
    N0["Input records"]
    N1["sum(amount) OVER (PARTITION BY customer_id ORDER BY created_at,id ROWS UNBOUNDED PRECEDING)"]
    N0 --> N1
    N2["Matching rows"]
    N1 --> N2
```

### 23. Explain ROW_NUMBER, RANK and DENSE_RANK.

**P0 — SQL fundamentals**

**Answer.** ROW_NUMBER assigns unique sequence positions. RANK shares tied positions with gaps. DENSE_RANK shares tied positions without gaps.

**Example.**

```text
Scores 90,90,80 → ranks 1,1,3 → dense ranks 1,1,2
```

**Diagram.**

```mermaid
flowchart TD
    N0["Scores 90,90,80"]
    N1["ranks 1,1,3"]
    N0 --> N1
    N2["dense ranks 1,1,2"]
    N1 --> N2
```

### 24. What is a database view?

**P0 — SQL fundamentals**

**Answer.** A view stores a named query and presents its current result when read. Check permissions and underlying query cost.

**Example.**

```text
Create view active_orders → query it → base rows determine current result
```

**Diagram.**

```mermaid
flowchart TD
    N0["Create view active_orders"]
    N1["query it"]
    N0 --> N1
    N2["base rows determine current result"]
    N1 --> N2
```

### 25. What is a materialized view?

**P0 — SQL fundamentals**

**Answer.** A materialized view stores query results for faster reads. Refresh to update contents and account for staleness.

**Example.**

```text
Daily revenue aggregation → refresh overnight → dashboard reads stored rows
```

**Diagram.**

```mermaid
flowchart TD
    N0["Daily revenue aggregation"]
    N1["refresh overnight"]
    N0 --> N1
    N2["dashboard reads stored rows"]
    N1 --> N2
```

### 26. What is an index?

**P0 — Indexing and performance**

**Answer.** An index is an auxiliary access structure maintained alongside table data. Its operator class and ordering determine usable predicates.

**Example.**

```text
Index orders(customer_id) → find matching index entries → retrieve order rows
```

**Diagram.**

```mermaid
flowchart TD
    N0["Index orders(customer_id)"]
    N1["find matching index entries"]
    N0 --> N1
    N2["retrieve order rows"]
    N1 --> N2
```

### 27. How does an index improve query performance?

**P0 — Indexing and performance**

**Answer.** A selective index can avoid scanning most table pages and can sometimes satisfy ordering. Nonselective lookups may be cheaper with a table scan.

**Example.**

```text
One order among millions → primary-key lookup → few page accesses
```

**Diagram.**

```mermaid
flowchart TD
    N0["One order among millions"]
    N1["primary-key lookup"]
    N0 --> N1
    N2["few page accesses"]
    N1 --> N2
```

### 28. How does a B-tree index work?

**P0 — Indexing and performance**

**Answer.** A B-tree maintains sorted keys in a balanced tree. Search descends to a leaf and can continue through adjacent leaves for a range.

**Example.**

```text
Seek first date in month → scan nearby leaves → stop at next month
```

**Diagram.**

```mermaid
flowchart TD
    N0["Seek first date in month"]
    N1["scan nearby leaves"]
    N0 --> N1
    N2["stop at next month"]
    N1 --> N2
```

### 29. What is a composite index?

**P0 — Indexing and performance**

**Answer.** A multicolumn index stores indexed keys together in a defined order. It can serve common combinations of filtering and ordering.

**Example.**

```text
Index (tenant_id,created_at,id) → one tenant's rows ordered by time and ID
```

**Diagram.**

```mermaid
flowchart TD
    N0["Index (tenant_id,created_at,id)"]
    N1["one tenant&#x27;s rows ordered by time and ID"]
    N0 --> N1
```

### 30. Why does the column order in a composite index matter?

**P0 — Indexing and performance**

**Answer.** A B-tree orders lexicographically. Leading equality predicates narrow the scanned range before later range predicates. Usability also depends on statistics and planner options.

**Example.**

```text
Equal tenant then date range → contiguous index span → ordered scan
```

**Diagram.**

```mermaid
flowchart TD
    N0["Equal tenant then date range"]
    N1["contiguous index span"]
    N0 --> N1
    N2["ordered scan"]
    N1 --> N2
```

### 31. What is a unique index?

**P0 — Indexing and performance**

**Answer.** A unique index enforces uniqueness as changes occur. Default PostgreSQL unique indexes generally allow multiple nulls unless configured otherwise.

**Example.**

```text
Unique tenant and external_id → concurrent duplicate insert → uniqueness conflict
```

**Diagram.**

```mermaid
flowchart TD
    N0["Unique tenant and external_id"]
    N1["concurrent duplicate insert"]
    N0 --> N1
    N2["uniqueness conflict"]
    N1 --> N2
```

### 32. What is a partial index?

**P0 — Indexing and performance**

**Answer.** A partial index covers only rows satisfying its predicate. The planner must establish that the query implies that predicate.

**Example.**

```text
Index unpaid orders WHERE paid_at IS NULL → unpaid lookup uses smaller candidate set
```

**Diagram.**

```mermaid
flowchart TD
    N0["Index unpaid orders WHERE paid_at IS NULL"]
    N1["unpaid lookup uses smaller candidate set"]
    N0 --> N1
```

### 33. What is an expression index?

**P0 — Indexing and performance**

**Answer.** An expression index stores a computed key. Match query expression and operator semantics and account for maintenance on writes.

**Example.**

```text
CREATE INDEX ON users (lower(email)) → lookup WHERE lower(email)=$1
```

**Diagram.**

```mermaid
flowchart TD
    N0["CREATE INDEX ON users (lower(email))"]
    N1["lookup WHERE lower(email)=$1"]
    N0 --> N1
```

### 34. What is an index-only scan?

**P0 — Indexing and performance**

**Answer.** An index-only scan can return requested data from the index. PostgreSQL's visibility map determines whether heap checks remain necessary.

**Example.**

```text
Included columns cover query → all-visible heap pages → heap fetches avoided
```

**Diagram.**

```mermaid
flowchart TD
    N0["Included columns cover query"]
    N1["all-visible heap pages"]
    N0 --> N1
    N2["heap fetches avoided"]
    N1 --> N2
```

### 35. What is a sequential scan?

**P0 — Indexing and performance**

**Answer.** A sequential scan reads table pages and evaluates filters. It often wins on small tables or when many rows qualify.

**Example.**

```text
Report needs 85% of orders → sequential read → filter remaining rows
```

**Diagram.**

```mermaid
flowchart TD
    N0["Report needs 85% of orders"]
    N1["sequential read"]
    N0 --> N1
    N2["filter remaining rows"]
    N1 --> N2
```

### 36. What is the difference between B-tree, Hash, GIN, GiST and BRIN indexes?

**P0 — Indexing and performance**

**Answer.** B-tree handles equality/ranges and ordering, Hash handles equality, GIN indexes component membership, GiST supports extensible spatial/range operations, and BRIN summarizes page ranges.

**Example.**

```text
Time-correlated append-only table → BRIN skips unrelated page ranges; JSON containment → consider GIN
```

**Diagram.**

```mermaid
flowchart TD
    N0["Time-correlated append-only table"]
    N1["BRIN skips unrelated page ranges; JSON containment"]
    N0 --> N1
    N2["consider GIN"]
    N1 --> N2
```

### 37. What is `EXPLAIN`?

**P0 — Indexing and performance**

**Answer.** EXPLAIN shows the planner's chosen nodes, estimated rows and relative costs without running the ordinary query.

**Example.**

```text
EXPLAIN SELECT * FROM orders WHERE id=7 → inspect scan choice and row estimate
```

**Diagram.**

```mermaid
flowchart TD
    N0["EXPLAIN SELECT * FROM orders WHERE id=7"]
    N1["inspect scan choice and row estimate"]
    N0 --> N1
```

### 38. What is `EXPLAIN ANALYZE`?

**P0 — Indexing and performance**

**Answer.** EXPLAIN ANALYZE executes the statement and reports observed rows, loops and timing. BUFFERS adds page activity. Use care with write statements.

**Example.**

```text
Estimate 10 rows → actual 100000 → investigate stale statistics or correlation
```

**Diagram.**

```mermaid
flowchart TD
    N0["Estimate 10 rows"]
    N1["actual 100000"]
    N0 --> N1
    N2["investigate stale statistics or correlation"]
    N1 --> N2
```

### 39. Why might PostgreSQL not use an existing index?

**P0 — Indexing and performance**

**Answer.** Reasons include low selectivity, a small table, incompatible expression or operator, stale statistics and expensive random heap reads.

**Example.**

```text
Filter matches most rows → compare estimated page cost → planner chooses sequential scan
```

**Diagram.**

```mermaid
flowchart TD
    N0["Filter matches most rows"]
    N1["compare estimated page cost"]
    N0 --> N1
    N2["planner chooses sequential scan"]
    N1 --> N2
```

### 40. How do indexes affect INSERT and UPDATE operations?

**P0 — Indexing and performance**

**Answer.** Indexes add storage, logging and maintenance on insert and relevant updates. More indexes can reduce the opportunity for heap-only tuple updates.

**Example.**

```text
Insert order → update heap and multiple indexes → higher write cost
```

**Diagram.**

```mermaid
flowchart TD
    N0["Insert order"]
    N1["update heap and multiple indexes"]
    N0 --> N1
    N2["higher write cost"]
    N1 --> N2
```

### 41. How do you optimize slow queries?

**P0 — Indexing and performance**

**Answer.** Start with representative parameters and actual execution plans. Compare estimates, buffers, loops and waits before changing query shape, indexes or statistics.

**Example.**

```text
Nested loop executes inner scan 50000 times → index join key → compare same workload
```

**Diagram.**

```mermaid
flowchart TD
    N0["Nested loop executes inner scan 50000 times"]
    N1["index join key"]
    N0 --> N1
    N2["compare same workload"]
    N1 --> N2
```

### 42. What is the N+1 query problem?

**P0 — Indexing and performance**

**Answer.** N+1 occurs when one list query triggers one extra lookup per item. Batch keys or use joins while avoiding accidental row multiplication.

**Example.**

```text
Load 100 orders → 100 separate customer lookups → replace with one batched query
```

**Diagram.**

```mermaid
flowchart TD
    N0["Load 100 orders"]
    N1["100 separate customer lookups"]
    N0 --> N1
    N2["replace with one batched query"]
    N1 --> N2
```

### 43. How do you optimize pagination for millions of records?

**P0 — Indexing and performance**

**Answer.** Use keyset pagination over deterministic indexed ordering. Encode complete sort tuple and preserve filter scope. Define behavior for concurrent updates.

**Example.**

```text
Index (tenant_id,created_at,id) → seek past last tuple → read next 50
```

**Diagram.**

```mermaid
flowchart TD
    N0["Index (tenant_id,created_at,id)"]
    N1["seek past last tuple"]
    N0 --> N1
    N2["read next 50"]
    N1 --> N2
```

### 44. How does PostgreSQL choose a query execution plan?

**P0 — Indexing and performance**

**Answer.** The optimizer estimates cardinalities from statistics, considers access paths and join strategies, and chooses a low estimated cost under its model.

**Example.**

```text
Analyze table → estimate filter selectivity → compare hash join and nested loop
```

**Diagram.**

```mermaid
flowchart TD
    N0["Analyze table"]
    N1["estimate filter selectivity"]
    N0 --> N1
    N2["compare hash join and nested loop"]
    N1 --> N2
```

### 45. What is database connection pooling?

**P0 — Indexing and performance**

**Answer.** A pool reuses a bounded number of connections and queues or rejects excess demand. Set wait deadlines and monitor saturation.

**Example.**

```text
100 incoming requests → 10 active database connections → remaining work queues
```

**Diagram.**

```mermaid
flowchart TD
    N0["100 incoming requests"]
    N1["10 active database connections"]
    N0 --> N1
    N2["remaining work queues"]
    N1 --> N2
```

### 46. What is a database transaction?

**P0 — Transactions and concurrency**

**Answer.** A transaction groups operations into an atomic commit or rollback under an isolation level. Use the same connection for every statement.

**Example.**

```text
Debit account → credit account → commit both
```

**Diagram.**

```mermaid
flowchart TD
    N0["Debit account"]
    N1["credit account"]
    N0 --> N1
    N2["commit both"]
    N1 --> N2
```

### 47. Explain ACID properties.

**P0 — Transactions and concurrency**

**Answer.** Atomicity makes a transaction all-or-nothing. Consistency preserves enforced invariants with correct application logic. Isolation controls concurrent visibility. Durability preserves acknowledged commits under configured guarantees.

**Example.**

```text
Transfer fails after debit → rollback both legs → constraints still hold
```

**Diagram.**

```mermaid
flowchart TD
    N0["Transfer fails after debit"]
    N1["rollback both legs"]
    N0 --> N1
    N2["constraints still hold"]
    N1 --> N2
```

### 48. What is a transaction isolation level?

**P0 — Transactions and concurrency**

**Answer.** Isolation defines which concurrent changes a transaction can observe and which anomalies are permitted. Stronger isolation may require retries.

**Example.**

```text
Read committed → fresh statement snapshot; repeatable read → stable transaction snapshot
```

**Diagram.**

```mermaid
flowchart TD
    N0["Read committed"]
    N1["fresh statement snapshot; repeatable read"]
    N0 --> N1
    N2["stable transaction snapshot"]
    N1 --> N2
```

### 49. What are dirty reads, non-repeatable reads and phantom reads?

**P0 — Transactions and concurrency**

**Answer.** Dirty reads see uncommitted changes. Non-repeatable reads see a row change between reads. Phantoms change the membership of a repeated predicate query.

**Example.**

```text
Read five open orders → another transaction inserts and commits → later query sees six
```

**Diagram.**

```mermaid
flowchart TD
    N0["Read five open orders"]
    N1["another transaction inserts and commits"]
    N0 --> N1
    N2["later query sees six"]
    N1 --> N2
```

### 50. How do PostgreSQL's isolation levels behave?

**P0 — Transactions and concurrency**

**Answer.** PostgreSQL maps read uncommitted to read committed. Read committed takes statement snapshots. Repeatable read uses a stable snapshot and prevents phantoms but permits some serialization anomalies. Serializable can abort transactions to preserve serial equivalence.

**Example.**

```text
Two transactions violate a cross-row invariant under snapshot isolation → serializable can abort one → retry entire transaction
```

**Diagram.**

```mermaid
flowchart TD
    N0["Two transactions violate a cross-row invariant under snapshot isolation"]
    N1["serializable can abort one"]
    N0 --> N1
    N2["retry entire transaction"]
    N1 --> N2
```

### 51. What is MVCC?

**P0 — Transactions and concurrency**

**Answer.** MVCC keeps row versions and chooses visible versions using snapshots. Ordinary readers and writers can often proceed concurrently. Obsolete versions eventually need vacuum.

**Example.**

```text
Writer updates row → older reader sees prior version → vacuum later reclaims dead space
```

**Diagram.**

```mermaid
flowchart TD
    N0["Writer updates row"]
    N1["older reader sees prior version"]
    N0 --> N1
    N2["vacuum later reclaims dead space"]
    N1 --> N2
```

### 52. What is optimistic locking?

**P0 — Transactions and concurrency**

**Answer.** Optimistic locking updates only when the expected version still matches. Zero updated rows indicates a conflict requiring re-read or user resolution.

**Example.**

```text
UPDATE items SET value=$1,version=version+1 WHERE id=$2 AND version=$3 RETURNING version
```

**Diagram.**

```mermaid
flowchart TD
    N0["Input records"]
    N1["UPDATE items SET value=$1,version=version+1 WHERE id=$2 AND version=$3 RETURNING version"]
    N0 --> N1
    N2["Matching rows"]
    N1 --> N2
```

### 53. What is pessimistic locking?

**P0 — Transactions and concurrency**

**Answer.** Pessimistic locking acquires a conflicting lock before deciding or writing. Keep the transaction short and use consistent lock ordering.

**Example.**

```text
Lock booking row → inspect availability → update and commit
```

**Diagram.**

```mermaid
flowchart TD
    N0["Lock booking row"]
    N1["inspect availability"]
    N0 --> N1
    N2["update and commit"]
    N1 --> N2
```

### 54. What is `SELECT FOR UPDATE`?

**P0 — Transactions and concurrency**

**Answer.** SELECT FOR UPDATE locks selected rows against conflicting writers and lockers until transaction end. Ordinary snapshot reads generally continue.

**Example.**

```text
BEGIN → SELECT inventory row FOR UPDATE → validate stock and write → COMMIT
```

**Diagram.**

```mermaid
flowchart TD
    N0["BEGIN"]
    N1["SELECT inventory row FOR UPDATE"]
    N0 --> N1
    N2["validate stock and write"]
    N1 --> N2
    N3["COMMIT"]
    N2 --> N3
```

### 55. What is a deadlock?

**P0 — Transactions and concurrency**

**Answer.** A deadlock is a cycle of transactions waiting for locks held by one another. PostgreSQL detects the cycle and aborts a participant.

**Example.**

```text
A holds row 1 and waits for 2 → B holds row 2 and waits for 1 → one aborts
```

**Diagram.**

```mermaid
flowchart TD
    N0["A holds row 1 and waits for 2"]
    N1["B holds row 2 and waits for 1"]
    N0 --> N1
    N2["one aborts"]
    N1 --> N2
```

### 56. How do you detect and prevent deadlocks?

**P0 — Transactions and concurrency**

**Answer.** Inspect lock waits and deadlock logs. Acquire shared resources in consistent order, keep transactions short and retry deadlock victims safely.

**Example.**

```text
Sort account IDs before locking → both transfers lock lower ID first → cycle avoided
```

**Diagram.**

```mermaid
flowchart TD
    N0["Sort account IDs before locking"]
    N1["both transfers lock lower ID first"]
    N0 --> N1
    N2["cycle avoided"]
    N1 --> N2
```

### 57. What are savepoints?

**P0 — Transactions and concurrency**

**Answer.** A savepoint marks a position inside a transaction. Roll back to it to discard later work while preserving earlier changes.

**Example.**

```text
BEGIN → SAVEPOINT item → failed item → ROLLBACK TO item → continue
```

**Diagram.**

```mermaid
flowchart TD
    N0["BEGIN"]
    N1["SAVEPOINT item"]
    N0 --> N1
    N2["failed item"]
    N1 --> N2
    N3["ROLLBACK TO item"]
    N2 --> N3
    N4["continue"]
    N3 --> N4
```

### 58. What is a race condition at the database level?

**P0 — Transactions and concurrency**

**Answer.** A race occurs when concurrent transactions make decisions from state that changes before their writes. Enforce invariants with constraints, conditional writes, locks or serializable transactions.

**Example.**

```text
Two readers see stock 1 → both approve purchase → conditional update arbitrates
```

**Diagram.**

```mermaid
flowchart TD
    N0["Two readers see stock 1"]
    N1["both approve purchase"]
    N0 --> N1
    N2["conditional update arbitrates"]
    N1 --> N2
```

### 59. How would you prevent two users from purchasing the same remaining item?

**P0 — Transactions and concurrency**

**Answer.** Decrement using a guarded update and create the order in the same transaction only when a row is returned. Retry transient conflicts with an idempotency key.

**Example.**

```text
UPDATE inventory SET stock=stock-1 WHERE sku=$1 AND stock>0 RETURNING sku
```

**Diagram.**

```mermaid
flowchart TD
    N0["Input records"]
    N1["UPDATE inventory SET stock=stock-1 WHERE sku=$1 AND stock&gt;0 RETURNING sku"]
    N0 --> N1
    N2["Matching rows"]
    N1 --> N2
```

### 60. How do you maintain consistency across multiple database updates?

**P0 — Transactions and concurrency**

**Answer.** Use a single database transaction, enforce constraints and check affected rows. For external services, use an outbox or compensating workflow.

**Example.**

```text
Insert order → reserve stock → insert outbox event → commit all together
```

**Diagram.**

```mermaid
flowchart TD
    N0["Insert order"]
    N1["reserve stock"]
    N0 --> N1
    N2["insert outbox event"]
    N1 --> N2
    N3["commit all together"]
    N2 --> N3
```

### 61. What is WAL (Write-Ahead Logging)?

**P1 — Advanced PostgreSQL**

**Answer.** WAL records changes before corresponding dirty data pages must reach disk. Recovery replays logged changes after a crash. WAL also supports replication and point-in-time recovery.

**Example.**

```text
Change logged → commit WAL flushed under durable settings → data page written later
```

**Diagram.**

```mermaid
flowchart TD
    N0["Change logged"]
    N1["commit WAL flushed under durable settings"]
    N0 --> N1
    N2["data page written later"]
    N1 --> N2
```

### 62. What are VACUUM and AUTOVACUUM?

**P1 — Advanced PostgreSQL**

**Answer.** VACUUM makes dead tuple space reusable and maintains visibility/freeze information. Autovacuum schedules maintenance and analyze automatically. Old snapshots can delay cleanup.

**Example.**

```text
Frequent updates → dead tuples accumulate → autovacuum marks space reusable
```

**Diagram.**

```mermaid
flowchart TD
    N0["Frequent updates"]
    N1["dead tuples accumulate"]
    N0 --> N1
    N2["autovacuum marks space reusable"]
    N1 --> N2
```

### 63. What is table bloat?

**P1 — Advanced PostgreSQL**

**Answer.** Bloat is excess allocated table or index space relative to live useful data. Measure it, resolve churn or old snapshots, and choose maintenance with appropriate locking costs.

**Example.**

```text
Long transaction pins versions → updates accumulate → table grows despite stable live rows
```

**Diagram.**

```mermaid
flowchart TD
    N0["Long transaction pins versions"]
    N1["updates accumulate"]
    N0 --> N1
    N2["table grows despite stable live rows"]
    N1 --> N2
```

### 64. What is database replication?

**P1 — Advanced PostgreSQL**

**Answer.** Replication copies changes to another server. Physical replication replays WAL; logical replication transmits selected logical changes. Replica lag affects freshness.

**Example.**

```text
Primary commits order → replica replays change → later replica read sees order
```

**Diagram.**

```mermaid
flowchart TD
    N0["Primary commits order"]
    N1["replica replays change"]
    N0 --> N1
    N2["later replica read sees order"]
    N1 --> N2
```

### 65. What is the difference between synchronous and asynchronous replication?

**P1 — Advanced PostgreSQL**

**Answer.** Synchronous replication can wait for configured standby acknowledgment levels and adds commit latency. Asynchronous replication allows lag and potential loss of recent commits on failover.

**Example.**

```text
Primary acknowledges before standby receives WAL → failover window exists
```

**Diagram.**

```mermaid
flowchart TD
    N0["Primary acknowledges before standby receives WAL"]
    N1["failover window exists"]
    N0 --> N1
```

### 66. What is database partitioning?

**P1 — Advanced PostgreSQL**

**Answer.** Partitioning splits one logical table into physical partitions by range, list or hash. Queries benefit when pruning excludes partitions.

**Example.**

```text
Orders partitioned by month → date predicate → only relevant partitions scanned
```

**Diagram.**

```mermaid
flowchart TD
    N0["Orders partitioned by month"]
    N1["date predicate"]
    N0 --> N1
    N2["only relevant partitions scanned"]
    N1 --> N2
```

### 67. What is the difference between partitioning and sharding?

**P1 — Advanced PostgreSQL**

**Answer.** Partitioning organizes a table into pieces. Sharding distributes ownership across nodes and introduces routing, rebalancing and cross-shard transaction concerns.

**Example.**

```text
Monthly partitions on one server → local pruning; tenant shards on several servers → route by tenant
```

**Diagram.**

```mermaid
flowchart TD
    N0["Monthly partitions on one server"]
    N1["local pruning; tenant shards on several servers"]
    N0 --> N1
    N2["route by tenant"]
    N1 --> N2
```

### 68. What are JSON and JSONB?

**P1 — Advanced PostgreSQL**

**Answer.** JSON stores input text including formatting. JSONB stores a decomposed representation suited to repeated queries and indexing, with differences such as duplicate-key handling.

**Example.**

```text
Search attributes by containment → JSONB with suitable GIN index → matching documents
```

**Diagram.**

```mermaid
flowchart TD
    N0["Search attributes by containment"]
    N1["JSONB with suitable GIN index"]
    N0 --> N1
    N2["matching documents"]
    N1 --> N2
```

### 69. When should you use JSONB rather than separate relational tables?

**P1 — Advanced PostgreSQL**

**Answer.** Use JSONB for variable, sparsely queried attributes with a clear ownership boundary. Normalize data needing foreign keys, frequent joins or independent updates.

**Example.**

```text
Product color metadata → JSONB; inventory quantity per warehouse → relational rows
```

**Diagram.**

```mermaid
flowchart TD
    N0["Product color metadata"]
    N1["JSONB; inventory quantity per warehouse"]
    N0 --> N1
    N2["relational rows"]
    N1 --> N2
```

### 70. What are database triggers?

**P1 — Advanced PostgreSQL**

**Answer.** A trigger executes a function on specified table events at row or statement scope. It centralizes invariants or audit work but adds implicit execution cost.

**Example.**

```text
UPDATE price → AFTER UPDATE trigger → append audit row in same transaction
```

**Diagram.**

```mermaid
flowchart TD
    N0["UPDATE price"]
    N1["AFTER UPDATE trigger"]
    N0 --> N1
    N2["append audit row in same transaction"]
    N1 --> N2
```

### 71. What is the difference between functions and stored procedures?

**P1 — Advanced PostgreSQL**

**Answer.** Functions can be used in expressions and return values or sets. Procedures are invoked by CALL and may control transactions in permitted invocation contexts.

**Example.**

```text
SELECT compute_tax(100) → scalar result; CALL process_batch() → procedural work
```

**Diagram.**

```mermaid
flowchart TD
    N0["SELECT compute_tax(100)"]
    N1["scalar result; CALL process_batch()"]
    N0 --> N1
    N2["procedural work"]
    N1 --> N2
```

### 72. How do you perform zero-downtime database migrations?

**P1 — Advanced PostgreSQL**

**Answer.** Use expand-migrate-contract. Add compatible structures, deploy compatible writers, backfill in bounded batches, validate, switch readers and remove obsolete structures after old clients drain.

**Example.**

```text
Add nullable column → dual-write and backfill → verify → enforce requirement
```

**Diagram.**

```mermaid
flowchart TD
    N0["Add nullable column"]
    N1["dual-write and backfill"]
    N0 --> N1
    N2["verify"]
    N1 --> N2
    N3["enforce requirement"]
    N2 --> N3
```

### 73. What is PgBouncer?

**P1 — Advanced PostgreSQL**

**Answer.** PgBouncer multiplexes client connections onto server connections. In transaction mode a backend belongs to a client for a transaction, so session-state assumptions require scrutiny.

**Example.**

```text
Hundreds of idle web clients → PgBouncer → bounded PostgreSQL backends
```

**Diagram.**

```mermaid
flowchart TD
    N0["Hundreds of idle web clients"]
    N1["PgBouncer"]
    N0 --> N1
    N2["bounded PostgreSQL backends"]
    N1 --> N2
```

### 74. How do you perform backup and recovery?

**P1 — Advanced PostgreSQL**

**Answer.** Take consistent backups and archive WAL for point-in-time recovery. Test restores in isolation and measure actual recovery time and data loss against objectives.

**Example.**

```text
Restore base backup → replay WAL to target time → verify application invariants
```

**Diagram.**

```mermaid
flowchart TD
    N0["Restore base backup"]
    N1["replay WAL to target time"]
    N0 --> N1
    N2["verify application invariants"]
    N1 --> N2
```

### 75. What is the difference between Prisma, Sequelize and raw SQL?

**P1 — Advanced PostgreSQL**

**Answer.** Prisma and Sequelize provide model-oriented query APIs and migrations with different typing and abstraction trade-offs. Raw SQL provides precise PostgreSQL control and needs careful parameterization.

**Example.**

```text
Routine CRUD → ORM query; complex window report → parameterized SQL
```

**Diagram.**

```mermaid
flowchart TD
    N0["Routine CRUD"]
    N1["ORM query; complex window report"]
    N0 --> N1
    N2["parameterized SQL"]
    N1 --> N2
```

### 76. When should you avoid an ORM?

**P1 — Advanced PostgreSQL**

**Answer.** Use SQL when the ORM obscures execution plans, produces many round trips or cannot express a required database feature well. Keep raw queries tested and parameterized.

**Example.**

```text
ORM loads children per parent → measured N+1 → one explicit join
```

**Diagram.**

```mermaid
flowchart TD
    N0["ORM loads children per parent"]
    N1["measured N+1"]
    N0 --> N1
    N2["one explicit join"]
    N1 --> N2
```

### 77. How do you implement UPSERT using `ON CONFLICT`?

**P1 — Advanced PostgreSQL**

**Answer.** ON CONFLICT uses a unique arbiter to choose an alternative action atomically. Reference proposed values through EXCLUDED.

**Example.**

```text
INSERT INTO counts(id,n) VALUES ($1,1) ON CONFLICT(id) DO UPDATE SET n=counts.n+1
```

**Diagram.**

```mermaid
flowchart TD
    N0["Input records"]
    N1["INSERT INTO counts(id,n) VALUES ($1,1) ON CONFLICT(id) DO UPDATE SET n=counts.n+1"]
    N0 --> N1
    N2["Matching rows"]
    N1 --> N2
```

### 78. How do you monitor database performance?

**P1 — Advanced PostgreSQL**

**Answer.** Track slow normalized queries, locks, active sessions, I/O, replication lag and vacuum progress. Correlate measurements with request latency and deployment changes.

**Example.**

```text
pg_stat_statements shows increased total time → inspect waits and plan → verify fix under load
```

**Diagram.**

```mermaid
flowchart TD
    N0["pg_stat_statements shows increased total time"]
    N1["inspect waits and plan"]
    N0 --> N1
    N2["verify fix under load"]
    N1 --> N2
```

### 79. What is row-level security?

**P1 — Advanced PostgreSQL**

**Answer.** RLS policies restrict visible and writable rows using USING and WITH CHECK. Ensure the application role cannot bypass policy and set trusted tenant context per transaction.

**Example.**

```text
Tenant A transaction → policy filters tenant_id → writes for B rejected
```

**Diagram.**

```mermaid
flowchart TD
    N0["Tenant A transaction"]
    N1["policy filters tenant_id"]
    N0 --> N1
    N2["writes for B rejected"]
    N1 --> N2
```

### 80. What is pgvector?

**P1 — Advanced PostgreSQL**

**Answer.** pgvector adds vector types, distance operators and exact or approximate nearest-neighbor search to PostgreSQL. Match the index operator class to the distance metric.

**Example.**

```text
Embed question → order documents by cosine distance → retrieve nearest candidates
```

**Diagram.**

```mermaid
flowchart TD
    N0["Embed question"]
    N1["order documents by cosine distance"]
    N0 --> N1
    N2["retrieve nearest candidates"]
    N1 --> N2
```

### 81. Find the second-highest salary.

**Practical SQL questions**

**Answer.** Sort distinct non-null salaries and skip one. Fewer than two distinct salaries yields no row.

**Example.**

```sql
SELECT DISTINCT salary FROM employees WHERE salary IS NOT NULL ORDER BY salary DESC OFFSET 1 LIMIT 1;
```

**Diagram.**

```mermaid
flowchart TD
    N0["Input rows"]
    N1["the second-highest salary"]
    N0 --> N1
    N2["Query result"]
    N1 --> N2
```

### 82. Find the Nth-highest distinct salary.

**Practical SQL questions**

**Answer.** Validate N as a positive integer. Remove duplicate salaries before skipping N minus one.

**Example.**

```sql
SELECT DISTINCT salary FROM employees WHERE salary IS NOT NULL ORDER BY salary DESC OFFSET ($1 - 1) LIMIT 1;
```

**Diagram.**

```mermaid
flowchart TD
    N0["Input rows"]
    N1["the Nth-highest distinct salary"]
    N0 --> N1
    N2["Query result"]
    N1 --> N2
```

### 83. Find duplicate records.

**Practical SQL questions**

**Answer.** Define duplication by business key. Group and count to report repeated keys.

**Example.**

```sql
SELECT tenant_id,email,count(*) FROM users GROUP BY tenant_id,email HAVING count(*) > 1;
```

**Diagram.**

```mermaid
flowchart TD
    N0["Input rows"]
    N1["duplicate records"]
    N0 --> N1
    N2["Query result"]
    N1 --> N2
```

### 84. Delete duplicates while retaining one record.

**Practical SQL questions**

**Answer.** Rank each duplicate group and retain its smallest ID. Preview the ranked rows, reconcile foreign keys and prevent concurrent duplicates before applying this in a migration.

**Example.**

```sql
WITH ranked AS (SELECT id,row_number() OVER (PARTITION BY tenant_id,email ORDER BY id) AS rn FROM users) DELETE FROM users u USING ranked r WHERE u.id=r.id AND r.rn>1;
```

**Diagram.**

```mermaid
flowchart TD
    N0["Input rows"]
    N1["Delete duplicates while retaining one record"]
    N0 --> N1
    N2["Query result"]
    N1 --> N2
```

### 85. Find employees earning more than their managers.

**Practical SQL questions**

**Answer.** Join each employee to their immediate manager and compare salaries. A root employee has no matching manager.

**Example.**

```sql
SELECT e.id,e.salary,m.salary AS manager_salary FROM employees e JOIN employees m ON m.id=e.manager_id WHERE e.salary>m.salary;
```

**Diagram.**

```mermaid
flowchart TD
    N0["Input rows"]
    N1["employees earning more than their managers"]
    N0 --> N1
    N2["Query result"]
    N1 --> N2
```

### 86. Find the highest-paid employee in every department.

**Practical SQL questions**

**Answer.** Rank within each department and keep all ties for first. Exclude missing salaries before ranking.

**Example.**

```sql
WITH r AS (SELECT e.*,rank() OVER (PARTITION BY department_id ORDER BY salary DESC) AS pos FROM employees e WHERE salary IS NOT NULL) SELECT * FROM r WHERE pos=1;
```

**Diagram.**

```mermaid
flowchart TD
    N0["Input rows"]
    N1["the highest-paid employee in every department"]
    N0 --> N1
    N2["Query result"]
    N1 --> N2
```

### 87. Find the top three salaries per department.

**Practical SQL questions**

**Answer.** Use dense rank to include everyone in the highest three distinct salary bands.

**Example.**

```sql
WITH r AS (SELECT e.*,dense_rank() OVER (PARTITION BY department_id ORDER BY salary DESC) AS pos FROM employees e WHERE salary IS NOT NULL) SELECT * FROM r WHERE pos<=3;
```

**Diagram.**

```mermaid
flowchart TD
    N0["Input rows"]
    N1["the top three salaries per department"]
    N0 --> N1
    N2["Query result"]
    N1 --> N2
```

### 88. Find customers who never placed an order.

**Practical SQL questions**

**Answer.** Use an anti-join expressed as NOT EXISTS. Multiple orders by the same customer do not affect the result.

**Example.**

```sql
SELECT c.* FROM customers c WHERE NOT EXISTS (SELECT 1 FROM orders o WHERE o.customer_id=c.id);
```

**Diagram.**

```mermaid
flowchart TD
    N0["Input rows"]
    N1["customers who never placed an order"]
    N0 --> N1
    N2["Query result"]
    N1 --> N2
```

### 89. Find users who placed more than five orders.

**Practical SQL questions**

**Answer.** Group orders by customer and apply a strict threshold to the group count.

**Example.**

```sql
SELECT customer_id,count(*) AS orders_placed FROM orders GROUP BY customer_id HAVING count(*)>5;
```

**Diagram.**

```mermaid
flowchart TD
    N0["Input rows"]
    N1["users who placed more than five orders"]
    N0 --> N1
    N2["Query result"]
    N1 --> N2
```

### 90. Calculate monthly sales.

**Practical SQL questions**

**Answer.** Sum paid order amounts by calendar month. Set the reporting time zone consistently and aggregate one currency at a time.

**Example.**

```sql
SELECT date_trunc('month',paid_at) AS month,currency,sum(amount) FROM orders WHERE status='paid' GROUP BY 1,2 ORDER BY 1,2;
```

**Diagram.**

```mermaid
flowchart TD
    N0["Input rows"]
    N1["monthly sales"]
    N0 --> N1
    N2["Query result"]
    N1 --> N2
```

### 91. Calculate cumulative revenue.

**Practical SQL questions**

**Answer.** Use an explicit rows frame and a unique tie-breaker. Compute each currency separately.

**Example.**

```sql
SELECT id,paid_at,currency,sum(amount) OVER (PARTITION BY currency ORDER BY paid_at,id ROWS UNBOUNDED PRECEDING) AS cumulative FROM orders WHERE status='paid';
```

**Diagram.**

```mermaid
flowchart TD
    N0["Input rows"]
    N1["cumulative revenue"]
    N0 --> N1
    N2["Query result"]
    N1 --> N2
```

### 92. Calculate a moving average.

**Practical SQL questions**

**Answer.** With one row per calendar day and no missing days, a seven-row frame covers seven days. Early rows use available history.

**Example.**

```sql
SELECT day,avg(revenue) OVER (ORDER BY day ROWS BETWEEN 6 PRECEDING AND CURRENT ROW) AS avg_7d FROM daily_sales;
```

**Diagram.**

```mermaid
flowchart TD
    N0["Input rows"]
    N1["a moving average"]
    N0 --> N1
    N2["Query result"]
    N1 --> N2
```

### 93. Find consecutive login dates.

**Practical SQL questions**

**Answer.** Deduplicate login days, then subtract sequence position to form a constant group key for consecutive dates. Return runs of at least two days.

**Example.**

```sql
WITH d AS (SELECT DISTINCT user_id,login_date::date AS day FROM logins), g AS (SELECT *,day-row_number() OVER (PARTITION BY user_id ORDER BY day)::int AS grp FROM d) SELECT user_id,min(day),max(day),count(*) FROM g GROUP BY user_id,grp HAVING count(*)>=2;
```

**Diagram.**

```mermaid
flowchart TD
    N0["Input rows"]
    N1["consecutive login dates"]
    N0 --> N1
    N2["Query result"]
    N1 --> N2
```

### 94. Find the latest order for every customer.

**Practical SQL questions**

**Answer.** DISTINCT ON keeps the first row in each ordered group. Use ID as the tie-breaker for equal timestamps.

**Example.**

```sql
SELECT DISTINCT ON (customer_id) * FROM orders ORDER BY customer_id,created_at DESC,id DESC;
```

**Diagram.**

```mermaid
flowchart TD
    N0["Input rows"]
    N1["the latest order for every customer"]
    N0 --> N1
    N2["Query result"]
    N1 --> N2
```

### 95. Find products that have never been sold.

**Practical SQL questions**

**Answer.** Use an anti-join against order lines. If cancelled orders should be excluded, add an order-status condition inside the subquery.

**Example.**

```sql
SELECT p.* FROM products p WHERE NOT EXISTS (SELECT 1 FROM order_items i WHERE i.product_id=p.id);
```

**Diagram.**

```mermaid
flowchart TD
    N0["Input rows"]
    N1["products that have never been sold"]
    N0 --> N1
    N2["Query result"]
    N1 --> N2
```

### 96. Calculate month-over-month revenue growth.

**Practical SQL questions**

**Answer.** Compare to exactly one calendar month earlier. Missing months or zero prior revenue produce NULL. Assume one monthly row per month for one currency.

**Example.**

```sql
SELECT m.month,100.0*(m.revenue-p.revenue)/NULLIF(p.revenue,0) AS growth_pct FROM monthly_sales m LEFT JOIN monthly_sales p ON p.month=m.month-interval '1 month';
```

**Diagram.**

```mermaid
flowchart TD
    N0["Input rows"]
    N1["month-over-month revenue growth"]
    N0 --> N1
    N2["Query result"]
    N1 --> N2
```

### 97. Rank employees within each department.

**Practical SQL questions**

**Answer.** Rank equal salaries together and skip subsequent positions for ties. The final ID ordering only determines display order.

**Example.**

```sql
SELECT id,department_id,rank() OVER (PARTITION BY department_id ORDER BY salary DESC) AS pos FROM employees WHERE salary IS NOT NULL ORDER BY department_id,pos,id;
```

**Diagram.**

```mermaid
flowchart TD
    N0["Input rows"]
    N1["Rank employees within each department"]
    N0 --> N1
    N2["Query result"]
    N1 --> N2
```

### 98. Fetch hierarchical employee-manager relationships.

**Practical SQL questions**

**Answer.** Anchor at employees without a manager and expand direct reports. The path records ancestry and prevents revisiting employees.

**Example.**

```sql
WITH RECURSIVE tree AS (SELECT id,manager_id,ARRAY[id] AS path FROM employees WHERE manager_id IS NULL UNION ALL SELECT e.id,e.manager_id,t.path||e.id FROM employees e JOIN tree t ON e.manager_id=t.id WHERE NOT e.id=ANY(t.path)) SELECT * FROM tree ORDER BY path;
```

**Diagram.**

```mermaid
flowchart TD
    N0["Input rows"]
    N1["hierarchical employee-manager relationships"]
    N0 --> N1
    N2["Query result"]
    N1 --> N2
```

### 99. Find overlapping bookings.

**Practical SQL questions**

**Answer.** Use half-open intervals with positive duration. Compare within one resource and output each distinct pair once.

**Example.**

```sql
SELECT a.id,b.id FROM bookings a JOIN bookings b ON a.resource_id=b.resource_id AND a.id<b.id AND a.starts_at<b.ends_at AND b.starts_at<a.ends_at;
```

**Diagram.**

```mermaid
flowchart TD
    N0["Input rows"]
    N1["overlapping bookings"]
    N0 --> N1
    N2["Query result"]
    N1 --> N2
```

### 100. Calculate customer retention.

**Practical SQL questions**

**Answer.** Define month-to-month retention as the fraction of prior-month active customers active this month. Parameters are consecutive month starts. Activity here means placing an order.

**Example.**

```sql
WITH active AS (SELECT DISTINCT customer_id,date_trunc('month',created_at) AS m FROM orders) SELECT count(b.customer_id)::numeric/NULLIF(count(*),0) AS retention FROM active a LEFT JOIN active b ON b.customer_id=a.customer_id AND b.m=$2 WHERE a.m=$1;
```

**Diagram.**

```mermaid
flowchart TD
    N0["Input rows"]
    N1["customer retention"]
    N0 --> N1
    N2["Query result"]
    N1 --> N2
```

### 101. Calculate total order value per customer.

**Practical SQL questions**

**Answer.** Start with customers to include zero-order customers. Assume order amounts use one reporting currency and exclude cancelled orders in the join.

**Example.**

```sql
SELECT c.id,coalesce(sum(o.amount),0) AS total FROM customers c LEFT JOIN orders o ON o.customer_id=c.id AND o.status<>'cancelled' GROUP BY c.id;
```

**Diagram.**

```mermaid
flowchart TD
    N0["Input rows"]
    N1["total order value per customer"]
    N0 --> N1
    N2["Query result"]
    N1 --> N2
```

### 102. Find missing dates in a data series.

**Practical SQL questions**

**Answer.** Generate the required date range and keep days missing from the table. The example assumes a DATE column and inclusive endpoints.

**Example.**

```sql
SELECT d::date AS missing FROM generate_series($1::date::timestamp,$2::date::timestamp,interval '1 day') AS days(d) WHERE NOT EXISTS (SELECT 1 FROM daily_sales s WHERE s.day=d::date);
```

**Diagram.**

```mermaid
flowchart TD
    N0["Input rows"]
    N1["missing dates in a data series"]
    N0 --> N1
    N2["Query result"]
    N1 --> N2
```

### 103. Fetch paginated records using cursor pagination.

**Practical SQL questions**

**Answer.** Use a descending tuple cursor with non-null keys and an index starting with tenant_id. The first page omits the tuple predicate.

**Example.**

```sql
SELECT * FROM orders WHERE tenant_id=$1 AND (created_at,id)<($2,$3) ORDER BY created_at DESC,id DESC LIMIT 50;
```

**Diagram.**

```mermaid
flowchart TD
    N0["Input rows"]
    N1["paginated records using cursor pagination"]
    N0 --> N1
    N2["Query result"]
    N1 --> N2
```

### 104. Optimize a slow JOIN query.

**Practical SQL questions**

**Answer.** Inspect actual rows and buffers first. For selective customer lookups, an index on the referencing key can avoid repeatedly scanning the order table. Compare plans before and after.

**Example.**

```sql
EXPLAIN (ANALYZE, BUFFERS) SELECT c.id,o.id FROM customers c JOIN orders o ON o.customer_id=c.id WHERE c.id=42;
CREATE INDEX orders_customer_idx ON orders(customer_id);
```

**Diagram.**

```mermaid
flowchart TD
    N0["Input rows"]
    N1["a slow JOIN query"]
    N0 --> N1
    N2["Query result"]
    N1 --> N2
```

### 105. Implement an atomic account balance transfer.

**Practical SQL questions**

**Answer.** Acquire both row locks in a consistent order and check every precondition before crediting the destination. Use integer minor units and reject mixed currencies. An error rolls back the function call. This gives atomic balance changes; an API that accepts retries also needs a unique, durable transfer-attempt ID.

**Example.**

```sql
-- Schema contract: id is a bigint primary key; currency and balance_cents are NOT NULL.
-- balance_cents is bigint with CHECK (balance_cents >= 0).
CREATE OR REPLACE FUNCTION transfer_cents(src bigint, dst bigint, amount bigint)
RETURNS void LANGUAGE plpgsql AS $$
DECLARE
    locked_count integer;
    source_currency text;
    destination_currency text;
BEGIN
    IF src IS NULL OR dst IS NULL OR src = dst OR amount IS NULL OR amount <= 0 THEN
        RAISE EXCEPTION 'Invalid transfer';
    END IF;

    PERFORM id FROM accounts WHERE id IN (src, dst) ORDER BY id FOR UPDATE;
    GET DIAGNOSTICS locked_count = ROW_COUNT;
    IF locked_count <> 2 THEN RAISE EXCEPTION 'Unknown account'; END IF;
    SELECT currency INTO source_currency FROM accounts WHERE id = src;
    SELECT currency INTO destination_currency FROM accounts WHERE id = dst;
    IF source_currency <> destination_currency THEN RAISE EXCEPTION 'Currency mismatch'; END IF;

    UPDATE accounts SET balance_cents = balance_cents - amount
    WHERE id = src AND balance_cents >= amount;
    IF NOT FOUND THEN RAISE EXCEPTION 'Insufficient funds'; END IF;
    UPDATE accounts SET balance_cents = balance_cents + amount WHERE id = dst;
END;
$$;

-- One statement. Any uncaught error rolls back both balance changes.
SELECT transfer_cents(1, 2, 250);
```

**Diagram.**

```mermaid
flowchart TD
    A["Lock both accounts by ID"] --> B{"Two accounts, same currency, sufficient funds?"}
    B -->|Yes| C["Debit and credit in one transaction"]
    B -->|No| D["Raise error; roll back"]
```

**Interviewer follow-up.** The database commits and the HTTP connection drops. Is it safe to call the function again? A second call can move the money again. Bind a caller-scoped transfer ID to the amount and accounts, and commit that record with the transfer. Concurrent duplicate requests must replay the recorded result.

### 106. Implement concurrent inventory updates safely.

**Practical SQL questions**

**Answer.** A single guarded update atomically checks and decrements stock. Require positive quantity, check one row returned and insert the corresponding order in the same transaction.

**Example.**

```sql
UPDATE inventory SET stock=stock-$2 WHERE sku=$1 AND $2>0 AND stock>=$2 RETURNING sku,stock;
```

**Diagram.**

```mermaid
flowchart TD
    N0["Input rows"]
    N1["concurrent inventory updates safely"]
    N0 --> N1
    N2["Query result"]
    N1 --> N2
```

### 107. Design indexes for a large orders table.

**Practical SQL questions**

**Answer.** Design around observed queries. For a tenant-scoped newest-first feed, match the equality prefix and ordered cursor tuple. Confirm with realistic plans and track write cost.

**Example.**

```sql
CREATE INDEX orders_tenant_feed ON orders(tenant_id,created_at DESC,id DESC);
EXPLAIN SELECT id,created_at FROM orders WHERE tenant_id=7 ORDER BY created_at DESC,id DESC LIMIT 50;
```

**Diagram.**

```mermaid
flowchart TD
    N0["Input rows"]
    N1["indexes for a large orders table"]
    N0 --> N1
    N2["Query result"]
    N1 --> N2
```

### 108. Implement nearest-neighbor vector search using pgvector.

**Practical SQL questions**

**Answer.** Use a compatible distance operator and fixed embedding dimensionality. This query asks for ascending cosine distance. An HNSW cosine index can trade recall for speed. Evaluate against exact search.

**Example.**

```sql
SELECT id,embedding <=> $1::vector AS distance FROM documents ORDER BY embedding <=> $1::vector LIMIT 5;
```

**Diagram.**

```mermaid
flowchart TD
    N0["Input rows"]
    N1["nearest-neighbor vector search using pgvector"]
    N0 --> N1
    N2["Query result"]
    N1 --> N2
```
