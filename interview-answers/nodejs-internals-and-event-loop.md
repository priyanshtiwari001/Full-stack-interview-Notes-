# Inside Node.js, from a request to a response

Suppose an orders service receives two requests. A needs a file from disk. B can answer from memory. Why can B finish first if the server normally runs one JavaScript callback at a time?

The answer depends on **who is doing the work**. JavaScript starts the file read. A native worker can wait for disk while the JavaScript thread serves B. When the bytes are available, Node arranges for A's JavaScript to continue. If A then spends 200 ms synchronously parsing those bytes, B can wait for those 200 ms. The disk wait and the parsing occupy different resources.

## Follow request A across the runtime

| Plain-language step | Term you will hear | What it means here |
|---|---|---|
| The operating system notices activity on a connection | Kernel I/O notification | The OS reports readiness or completion using a platform-specific mechanism. A waiting socket generally needs no dedicated worker thread. |
| Node delivers a request to your function | Event loop and callback | The loop coordinates ready work. Node's HTTP implementation parses the incoming data and invokes your registered handler. |
| Your function starts executing | V8 isolate and call stack | V8 executes the JavaScript. The stack holds active calls. A synchronous helper runs on that same stack until it returns or throws. |
| You request file contents | Native binding | Node's JavaScript API crosses into native code. Many asynchronous filesystem operations use the libuv worker pool. |
| Your handler reaches await | Suspension and continuation | The async function saves enough state to continue later and returns control. Its pending promise represents the eventual result. |
| File work finishes | I/O completion | The native result becomes available to the loop. Node can settle the promise that represents the read. |
| Your function continues after await | Promise reaction or microtask | At a microtask checkpoint, JavaScript continues with the bytes or receives an exception if the read failed. |
| You send the response | Writable stream | Node buffers or sends bytes according to socket capacity. A successful local write does not establish that the client processed them. |

```mermaid
sequenceDiagram
    participant C as Client
    participant J as Node and JavaScript thread
    participant W as Native file worker
    C->>J: Request A
    J->>W: Read file
    Note over J: A suspends at await
    C->>J: Request B
    J-->>C: Cached answer for B
    W-->>J: A's bytes available
    Note over J: Promise settles and A resumes
    J-->>C: Answer for A
```

## What a phase actually does

A **phase** is a part of the loop responsible for a particular kind of callback. Imagine stepping into the loop just as it is waiting for I/O. Follow it around once. A phase with no ready callbacks may pass almost instantly. A busy callback can delay everything that follows on its thread.

| Phase | In plain language | Detail that matters in an interview |
|---|---|---|
| Poll | Wait for I/O or process available I/O callbacks. | The loop can sleep efficiently when idle. An outstanding immediate gives the loop a reason to proceed to check. |
| Check | Run callbacks registered with setImmediate. | An immediate scheduled inside an I/O callback runs before a zero-delay timer scheduled in that same callback. |
| Close callbacks | Deliver certain close notifications. | A socket destroyed abruptly can deliver its close callback here. Different APIs can deliver other cleanup notifications through different mechanisms. |
| Timers | Run callbacks whose delay thresholds have elapsed. | A 10 ms delay gives an eligibility threshold. It does not reserve time on the JavaScript thread. |
| Pending callbacks | Deliver certain I/O callbacks deferred to a later iteration. | An example is a deferred TCP connection error on some operating systems. This queue is distinct from promise microtasks. |
| Idle and prepare | Let Node and libuv perform internal work before polling. | Application code ordinarily interacts with this indirectly. Then poll can process more I/O. |

The phase names describe a repeating cycle. Exact implementation details depend on the libuv version. Beginning with libuv 1.45, the regular timers pass runs after poll rather than both before and after it as in older implementations. Inspect the runtime used for a particular trace. [Node.js event-loop guide](https://nodejs.org/en/learn/asynchronous-work/event-loop-timers-and-nexttick) · [libuv design overview](https://docs.libuv.org/en/v1.x/design.html)

```js
console.log({ node: process.versions.node, uv: process.versions.uv, v8: process.versions.v8 });
```

## A checkpoint inside one I/O callback

Save this example as a CommonJS file with the extension .cjs. Predict the order before running it. Four callbacks are scheduled inside the same file-read callback, which gives the comparison a defined context.

```js
const { readFile } = require("node:fs");

readFile(__filename, error => {
  if (error) throw error;
  console.log("1. file callback starts");
  setTimeout(() => console.log("6. timer"), 0);
  setImmediate(() => console.log("5. immediate"));
  Promise.resolve().then(() => console.log("4. promise reaction"));
  process.nextTick(() => console.log("3. next tick"));
  console.log("2. file callback returns");
});
```

1. Both synchronous logs run while the file callback is on the stack.
2. After that callback returns, Node services the next-tick queue, then the V8 microtask queue in this example. The already fulfilled promise still schedules its handler asynchronously.
3. The immediate runs in check. The timer runs when its threshold and the loop allow it.

The phrase **next tick** is easy to misread. Here it means a callback scheduled before returning to ordinary event-loop work. It does not mean “after another complete lap.” Likewise, an immediate gives control back to the loop. Moving this experiment to top-level code changes the setup. Top-level zero-delay timers and immediates do not have a portable fixed relative order. ES module evaluation also runs in an asynchronous context, which can change top-level nextTick versus promise observations.

## Why await can still delay everybody

```js
async function parseReport(readBytes) {
  const bytes = await readBytes();
  return JSON.parse(bytes.toString("utf8"));
}
```

While the read is pending, other requests can run. After the await, decoding and JSON.parse run synchronously on the JavaScript thread. A promise around parsing would change how the caller receives the result. The parsing would still occupy that thread. Bound the input, use incremental processing where the format permits it, or send sustained CPU work to a bounded worker-thread pool.

**Worker pool** can refer to two different resources. libuv's native pool handles selected built-in operations such as asynchronous file access and some cryptographic operations. A pool you build with node:worker_threads runs application JavaScript in separate isolates. Increasing the libuv pool size does not move JSON.parse into a worker. A worker thread has its own JavaScript heap and uses messages, transferable buffers or explicitly shared memory to communicate.

## Three ways an apparently idle request gets slow

| Observation | Likely mechanism | Measurement that distinguishes it |
|---|---|---|
| Timers, cached routes and file routes all get delayed during a large parse | Main JavaScript thread occupied | Event-loop delay rises and a CPU profile shows the parsing stack. |
| File reads slow down during heavy password hashing while cached routes stay responsive | Jobs contend for libuv workers | Measure file and hash completion latency under controlled concurrency. Event-loop delay can stay low. |
| One endpoint is slow while local scheduling and file reads remain healthy | Waiting for a downstream service or connection | Trace connection acquisition and query execution separately. A pool wait and a slow query need different remedies. |

A fourth failure is **starvation**. If a next-tick callback keeps scheduling another next-tick callback, the loop may get no opportunity to service I/O. A self-replenishing promise microtask chain can cause a similar problem. Yield through setImmediate between bounded chunks when other loop work needs a turn.

## Interview walkthrough

**Why did a 10 ms timer fire 100 ms late?** Its threshold elapsed while JavaScript was busy, while higher-priority queued work kept draining, or while the process itself was delayed. Inspect event-loop delay, CPU profiles and host scheduling before attributing the delay to a specific cause.

**Can two requests make progress together?** Yes. Their I/O waits can overlap, and an ordinary handler can run while another is suspended. Two synchronous callbacks on the same JavaScript thread execute one at a time. This also explains a common race: two requests can read the same value, each await, then both write based on that old value. Protect shared database invariants in the database.

**When does Node exit?** Ordinarily when no referenced handles or active requests keep the loop alive and queued work has drained. A listening server or referenced timer can keep the process alive. A pending promise with no underlying work does not by itself keep Node running.
