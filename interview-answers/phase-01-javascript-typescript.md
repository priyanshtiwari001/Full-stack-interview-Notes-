# Phase 1 — JavaScript and TypeScript

Source: [original question bank](../ai_full_stack_interview_question_bank.md#1-javascript).

JavaScript snippets are independent. TypeScript examples assume strict checking unless stated otherwise.

## JavaScript

Covered in this section: 64 of 64 source prompts.

### 1. What are the different JavaScript data types?

**P0**

**Answer.** JavaScript has seven primitive types—undefined, null, boolean, number, bigint, string and symbol—and one Object type. Arrays and functions are objects. Values carry their type at runtime, so a variable can hold values of different types over time.

**Example.**

```js
console.log([undefined, null, true, 42, 42n, "hi", Symbol("id"), {}, [], () => {}].map(value => typeof value));
// ["undefined", "object", "boolean", "number", "bigint", "string", "symbol", "object", "object", "function"]
```
Use `value === null` for null and `Array.isArray(value)` for arrays. The result of `typeof null` is historical.

**Diagram.**

```mermaid
flowchart TD
    A["JavaScript values"] --> B["Primitive types"]
    A --> C["Object type"]
    B --> D["undefined, null, boolean, number, bigint, string, symbol"]
    C --> E["Plain objects, arrays, functions, and others"]
```

### 2. What is the difference between primitive and reference values?

**P0**

**Answer.** Primitives are immutable values. An object value identifies an object, and two variables can identify the same mutable object. Assignment copies the value in both cases.

**Example.**

```js
let a = { count: 1 }; let b = a; b.count++; console.log(a.count);
```

The snippet prints `2`. With `let a = 1; let b = a; b++;`, `a` stays `1`.

**Diagram.**

```mermaid
flowchart LR
    N0["Assign an object value to b"]
    N1["a and b identify the same object"]
    N0 --> N1
    N2["Mutation is visible through both"]
    N1 --> N2
```

### 3. Is JavaScript pass-by-value or pass-by-reference?

**P0**

**Answer.** Arguments are passed by value. When the value identifies an object, the parameter can mutate that object. Reassigning the parameter changes only the local binding.

**Example.**

```js
const item = { n: 0 }; function update(x) { x.n++; x = { n: 99 }; } update(item); console.log(item.n);
```

The snippet prints `1`.

**Diagram.**

```mermaid
flowchart LR
    N0["Argument value copied to parameter"]
    N1["Mutation reaches shared object"]
    N0 --> N1
    N2["Reassignment changes local parameter"]
    N1 --> N2
```

### 4. What is the difference between `var`, `let` and `const`?

**P0**

**Answer.** `var` has function scope within a function and is initialized to undefined before execution reaches its declaration. `let` and `const` are block-scoped and remain uninitialized until their declaration executes. `const` also prevents reassignment of the binding.

**Example.**

```js
function inspectScope() {
  if (true) {
    var count = 1;
    const box = { count: 1 };
    box.count++;
  }
  return count; // box is out of scope here.
}
console.assert(inspectScope() === 1);
```

**Diagram.**

```mermaid
flowchart LR
    N0["Enter block"]
    N1["let and const belong to block"]
    N0 --> N1
    N2["var belongs to enclosing function"]
    N1 --> N2
```

### 5. What is lexical scope?

**P0**

**Answer.** Lexical scope means a name is resolved according to where the code was written. Lookup starts in the current scope and proceeds through enclosing scopes.

**Example.**

```js
const n = 1; function read() { return n; } function run() { const n = 2; return read(); } console.log(run());
```

The snippet prints `1`.

**Diagram.**

```mermaid
flowchart LR
    N0["Read identifier in function"]
    N1["Search local scope"]
    N0 --> N1
    N2["Search defining outer scope"]
    N1 --> N2
```

### 6. What is hoisting?

**P0**

**Answer.** Hoisting describes how declarations establish bindings before their statement executes. Function declarations in ordinary function bodies are initialized early. `var` starts as undefined, while `let`, `const`, and classes start uninitialized.

**Example.**

```js
console.log(x); var x = 3;
```

The snippet prints `undefined`. In a separate run, `console.log(y); let y = 3;` throws a ReferenceError.

**Diagram.**

```mermaid
flowchart LR
    N0["Enter scope"]
    N1["Create declaration bindings"]
    N0 --> N1
    N2["Execute statements and initialize lexical bindings"]
    N1 --> N2
```

### 7. What is the temporal dead zone?

**P0**

**Answer.** The temporal dead zone is the interval between entering a lexical binding's scope and initializing it. Access during that interval throws a ReferenceError, including with `typeof`.

**Example.**

```js
const x = 1; { console.log(x); let x = 2; }
```

This example throws because the inner declaration shadows the outer binding throughout the block.

**Diagram.**

```mermaid
flowchart LR
    N0["Enter inner block"]
    N1["Inner binding shadows outer one"]
    N0 --> N1
    N2["Reading before initialization throws"]
    N1 --> N2
```

### 8. What is an execution context?

**P0**

**Answer.** An execution context is the specification's record of the state needed to execute code, including the current lexical environment. A function call creates a context for that invocation. The runtime tracks running contexts on a stack.

**Example.**

```text
In function twice(x) { return x * 2; } twice(3); twice(7);, the two calls have independent parameter bindings and produce 6 and 14.
```

**Diagram.**

```mermaid
flowchart LR
    N0["Call twice"]
    N1["Create context with local x"]
    N0 --> N1
    N2["Return and restore caller"]
    N1 --> N2
```

### 9. How does the call stack work?

**P0**

**Answer.** The stack follows last-in, first-out order. A call pushes a frame, and returning or unwinding after an exception removes it. Deep recursion can exceed the available stack.

**Example.**

```js
function a() { return b(); } function b() { return 3; } a();
```

This example runs global → a → b, then returns through a.

**Diagram.**

```mermaid
flowchart LR
    N0["Push a"]
    N1["Push b"]
    N0 --> N1
    N2["Pop b"]
    N1 --> N2
    N3["Pop a"]
    N2 --> N3
```

### 10. What is a closure? Explain a real-world use case.

**P0**

**Answer.** A closure is a function together with access to its lexical environment. It can keep captured bindings accessible after the outer call returns, which is useful for private state and callbacks.

**Example.**

```js
function counter() { let n = 0; return () => ++n; } const next = counter(); console.log(next(), next());
```

The snippet prints `1 2`.

**Diagram.**

```mermaid
flowchart LR
    N0["Create counter binding"]
    N1["Return function capturing binding"]
    N0 --> N1
    N2["Each call updates same n"]
    N1 --> N2
```

### 11. What is the difference between `undefined`, `null` and undeclared?

**P0**

**Answer.** `undefined` is a primitive commonly returned for missing values. `null` is a primitive conventionally used for intentional absence. An undeclared identifier has no resolvable binding, so a direct read throws.

**Example.**

```js
let x; console.log(x, null, typeof missingName);
```

The snippet prints `undefined null undefined` when `missingName` has no binding. Reading `missingName` directly throws.

**Diagram.**

```mermaid
flowchart LR
    N0["Resolve identifier"]
    N1["Existing binding yields a value"]
    N0 --> N1
    N2["Missing binding throws on direct read"]
    N1 --> N2
```

### 12. What is the difference between `==` and `===`?

**P0**

**Answer.** Strict equality (`===`) compares without converting the operands. Loose equality (`==`) follows conversion rules that depend on operand types. Both compare objects by identity.

**Example.**

```text
"5" == 5 is true, "5" === 5 is false, and {} === {} is false. NaN === NaN is also false.
```

**Diagram.**

```mermaid
flowchart LR
    N0["Select comparison operator"]
    N1["Apply its comparison rules"]
    N0 --> N1
    N2["Produce boolean"]
    N1 --> N2
```

### 13. How does type coercion work?

**P0**

**Answer.** Coercion converts values according to the operation. Binary `+` can concatenate when a primitive operand is a string, while subtraction requires numeric operands and applies numeric conversion. Boolean contexts use truthiness rules.

**Example.**

```text
"5" + 2 yields "52" and "5" - 2 yields 3. Adding 1n + 2 throws because the numeric operand types differ.
```

**Diagram.**

```mermaid
flowchart LR
    N0["Operator receives operands"]
    N1["Operator applies conversions"]
    N0 --> N1
    N2["Operation yields a value or throws"]
    N1 --> N2
```

### 14. What are truthy and falsy values?

**P0**

**Answer.** A truthy value converts to true in a Boolean context. The standard falsy primitive values are false, zero (including negative zero and bigint zero), NaN, the empty string, null, and undefined. Browsers also have the legacy falsy object `document.all`.

**Example.**

```text
Boolean([]) and Boolean("0") are true. Boolean(0n) and Boolean("") are false.
```

**Diagram.**

```mermaid
flowchart LR
    N0["Value enters Boolean context"]
    N1["Apply truthiness conversion"]
    N0 --> N1
    N2["Choose branch"]
    N1 --> N2
```

### 15. How does the `this` keyword work?

**P0**

**Answer.** For ordinary functions, the call form determines `this`: method calls use the receiver, strict plain calls use undefined, and explicit binding can supply a receiver. An arrow uses `this` from its enclosing context.

**Example.**

```text
"use strict"; const o = { get() { return this; } }; const get = o.get; console.log(o.get() === o, get() === undefined); prints true true.
```

**Diagram.**

```mermaid
flowchart LR
    N0["Evaluate call form"]
    N1["Determine this binding"]
    N0 --> N1
    N2["Run function body"]
    N1 --> N2
```

### 16. What is the difference between arrow functions and regular functions?

**P0**

**Answer.** Arrow functions capture `this` and `arguments` lexically, and they cannot be used as constructors. An ordinary function can receive `this` from its call site. Methods and some other function forms also lack constructor behavior.

**Example.**

```js
const o = { n: 4, read() { return [1].map(() => this.n); } }; console.log(o.read());
```

The snippet prints `[4]` because the arrow captures the method receiver.

**Diagram.**

```mermaid
flowchart LR
    N0["Call ordinary method with receiver"]
    N1["Create arrow inside method"]
    N0 --> N1
    N2["Arrow reads enclosing this"]
    N1 --> N2
```

### 17. Explain `call`, `apply` and `bind`.

**P0**

**Answer.** `call` invokes a function with explicit `this` and individual arguments. `apply` takes arguments as an array-like value. `bind` returns a callable with a fixed receiver and optional leading arguments for ordinary calls.

**Example.**

```js
function add(a, b) { return this.base + a + b; } const o = { base: 10 }; console.log(add.call(o, 1, 2), add.apply(o, [1, 2]), add.bind(o, 1)(2));
```

The snippet prints `13 13 13`.

**Diagram.**

```mermaid
flowchart LR
    N0["Choose receiver"]
    N1["Supply arguments now or pre-bind them"]
    N0 --> N1
    N2["Invoke target"]
    N1 --> N2
```

### 18. What are first-class functions?

**P0**

**Answer.** Functions are first-class values. You can store them in variables and data structures, pass them as arguments, and return them from functions.

**Example.**

```js
const handlers = { greet: name => "Hi " + name }; handlers.greet("Asha");
```

The snippet returns `"Hi Asha"`.

**Diagram.**

```mermaid
flowchart LR
    N0["Create a function value"]
    N1["Store it in an object"]
    N0 --> N1
    N2["Invoke it later"]
    N1 --> N2
```

### 19. What are higher-order functions?

**P0**

**Answer.** A higher-order function accepts one or more functions, returns a function, or both. It lets callers supply behavior independently of the surrounding algorithm.

**Example.**

```text
[1, 2, 3].filter(n => n > 1) returns [2, 3]. The caller supplies the predicate and filter handles iteration.
```

**Diagram.**

```mermaid
flowchart LR
    N0["Collection and predicate"]
    N1["Higher-order function calls predicate"]
    N0 --> N1
    N2["Selected results"]
    N1 --> N2
```

### 20. What is function currying?

**P0**

**Answer.** Currying turns a function of several parameters into a sequence of unary functions. Each call captures one argument until the final call computes the result.

**Example.**

```js
const add = a => b => a + b; const addTax = add(2); console.log(addTax(10));
```

The snippet prints `12`.

**Diagram.**

```mermaid
flowchart LR
    N0["Supply a"]
    N1["Return function capturing a"]
    N0 --> N1
    N2["Supply b and compute result"]
    N1 --> N2
```

### 21. What is a pure function?

**P0**

**Answer.** A pure function returns the same result for the same inputs and has no observable side effects. It can depend on immutable data and can create new local objects.

**Example.**

```js
const addItem = (items, item) => [...items, item];
```

The snippet returns a new array, leaving the original array unchanged.

**Diagram.**

```mermaid
flowchart LR
    N0["Explicit inputs"]
    N1["Deterministic computation"]
    N0 --> N1
    N2["Result without external mutation"]
    N1 --> N2
```

### 22. Explain shallow copy and deep copy.

**P0**

**Answer.** A shallow copy duplicates the outer container and shares nested object identities. A deep copy creates independent nested objects within the supported input domain. `structuredClone` supports cycles and many built-ins but rejects functions.

**Example.**

```js
const a = { nested: { n: 1 } }; const b = { ...a }; const c = structuredClone(a); b.nested.n++; console.log(a.nested.n, c.nested.n);
```

The snippet prints `2 1`.

**Diagram.**

```mermaid
flowchart LR
    N0["Choose copy depth"]
    N1["Copy outer container"]
    N0 --> N1
    N2["Shallow shares nested nodes while deep duplicates them"]
    N1 --> N2
```

### 23. What is the difference between spread and rest operators?

**P0**

**Answer.** Spread expands iterable values into arrays or arguments and copies own enumerable properties in object literals. Rest collects remaining arguments or destructured values.

**Example.**

```js
const [first, ...rest] = [1, 2, 3]; const again = [first, ...rest];
```

This example collects `[2, 3]` and then expands it.

**Diagram.**

```mermaid
flowchart LR
    N0["Input sequence"]
    N1["Rest collects remaining items"]
    N0 --> N1
    N2["Spread expands items into new sequence"]
    N1 --> N2
```

### 24. Explain `map`, `filter`, `reduce`, `find` and `forEach`.

**P0**

**Answer.** `map` transforms elements, `filter` keeps matches, `reduce` accumulates a result, `find` returns the first match or undefined, and `forEach` calls a callback for each present element and returns undefined.

**Example.**

```text
On [1, 2, 3], doubling with map gives [2, 4, 6], filtering values above 1 gives [2, 3], summing with reduce gives 6, and finding a value above 1 gives 2. Use forEach for a side effect such as logging.
```

**Diagram.**

```mermaid
flowchart LR
    N0["Identify operation"]
    N1["Choose transform, select, aggregate, lookup or side effect"]
    N0 --> N1
    N2["Read the corresponding result"]
    N1 --> N2
```

### 25. What is the difference between `Map`, `Set`, arrays and objects?

**P0**

**Answer.** Use arrays for ordered indexed sequences, plain objects for named string or symbol properties, Maps for key-value collections with arbitrary key values, and Sets for unique values. Maps and Sets iterate in insertion order.

**Example.**

```js
const key = {}; const lookup = new Map([[key, "found"]]); console.log(lookup.get(key), new Set([2, 2]).size);
```

The snippet prints `found 1`.

**Diagram.**

```mermaid
flowchart LR
    N0["Identify access pattern"]
    N1["Select sequence, record, lookup or unique collection"]
    N0 --> N1
    N2["Use matching container"]
    N1 --> N2
```

### 26. What is a prototype?

**P0**

**Answer.** A prototype is an object consulted during inherited property lookup. An object's internal prototype link is distinct from a constructor function's public `prototype` property, which normally supplies the link for instances created by `new`.

**Example.**

```js
const parent = { role: "reader" }; const user = Object.create(parent); console.log(user.role, Object.hasOwn(user, "role"));
```

The snippet prints `reader false`.

**Diagram.**

```mermaid
flowchart LR
    N0["Look for own property"]
    N1["Follow internal prototype link"]
    N0 --> N1
    N2["Resolve inherited property"]
    N1 --> N2
```

### 27. How does prototype inheritance work?

**P0**

**Answer.** Lookup checks own properties first, then walks the prototype chain until a property is found or the chain reaches null. An own property can shadow an inherited property with the same key.

**Example.**

```js
const child = Object.create({ label: "parent" }); child.label = "child"; delete child.label; console.log(child.label);
```

The snippet prints `parent`.

**Diagram.**

```mermaid
flowchart LR
    N0["Check child"]
    N1["Check ancestor objects in order"]
    N0 --> N1
    N2["Return first match or undefined"]
    N1 --> N2
```

### 28. How does JavaScript implement classes?

**P0**

**Answer.** Classes provide constructor syntax and prototype-based inheritance. Public instance methods are shared on the prototype, public instance fields belong to each instance, and static methods belong to the class constructor.

**Example.**

```js
class User { name = "Asha"; greet() { return this.name; } } const a = new User(); console.log(Object.hasOwn(a, "name"), a.greet === User.prototype.greet);
```

The snippet prints `true true`.

**Diagram.**

```mermaid
flowchart LR
    N0["new User creates instance"]
    N1["Initialize instance fields"]
    N0 --> N1
    N2["Shared greet resolves on prototype"]
    N1 --> N2
```

### 29. What is synchronous and asynchronous programming?

**P0**

**Answer.** Synchronous code finishes its current work before the caller continues. Asynchronous APIs arrange for completion to be observed later through mechanisms such as promises or callbacks, allowing the event loop to handle ready work in the meantime.

**Example.**

```js
console.log("A"); setTimeout(() => console.log("C"), 0); console.log("B");
```

The snippet prints A, B, C.

**Diagram.**

```mermaid
flowchart LR
    N0["Run current JavaScript"]
    N1["Schedule timer callback with host"]
    N0 --> N1
    N2["Execute callback in a later turn"]
    N1 --> N2
```

### 30. Explain the JavaScript event loop.

**P0**

**Answer.** In the browser, the event loop selects a task, runs it, and ordinarily drains microtasks before selecting another task. The browser can render at appropriate opportunities between turns. Node.js uses its own loop phases and additional scheduling rules.

**Example.**

```js
console.log("sync"); setTimeout(() => console.log("task"), 0); Promise.resolve().then(() => console.log("microtask"));
```

The snippet prints sync, microtask, task.

**Diagram.**

```mermaid
flowchart LR
    N0["Run current task"]
    N1["Drain queued microtasks"]
    N0 --> N1
    N2["Next task becomes eligible"]
    N1 --> N2
```

### 31. What is the difference between microtasks and tasks (macrotasks)?

**P0**

**Answer.** Tasks include sources such as timers and events. Promise reactions and `queueMicrotask` callbacks are microtasks. At a microtask checkpoint, the browser keeps draining microtasks added during that checkpoint before proceeding.

**Example.**

```text
setTimeout(() => console.log("timer"), 0); queueMicrotask(() => console.log("microtask")); logs the microtask before the timer.
```

**Diagram.**

```mermaid
flowchart LR
    N0["Current task completes"]
    N1["Microtask checkpoint drains queue"]
    N0 --> N1
    N2["Timer task can run"]
    N1 --> N2
```

### 32. How do promises work?

**P0**

**Answer.** A promise represents eventual completion or failure. Its executor runs synchronously when constructed. Settlement queues registered reactions asynchronously, and `then` creates a new promise for the result of its handler.

**Example.**

```js
const p = new Promise(resolve => { console.log("executor"); resolve(2); }); p.then(n => n * 3).then(console.log); console.log("sync");
```

The snippet prints executor, sync, 6.

**Diagram.**

```mermaid
flowchart LR
    N0["Create promise and run executor"]
    N1["Settle promise"]
    N0 --> N1
    N2["Run reactions as microtasks"]
    N1 --> N2
```

### 33. What are the states of a promise?

**P0**

**Answer.** A promise starts pending, then may become fulfilled with a value or rejected with a reason. Fulfillment and rejection are collectively called settlement. Resolving a promise with another pending promise can lock in its eventual outcome while leaving it pending.

**Example.**

```js
const pending = new Promise(() => {}); const adopted = Promise.resolve().then(() => pending);
```

The snippet leaves `adopted` pending while `pending` remains pending.

**Diagram.**

```mermaid
flowchart LR
    N0["Pending promise"]
    N1["Settlement determines outcome"]
    N0 --> N1
    N2["Fulfilled with value or rejected with reason"]
    N1 --> N2
```

### 34. Explain promise chaining and error propagation.

**P0**

**Answer.** Each `then` returns a new promise. Returning a value fulfills it, returning a promise adopts its outcome, and throwing rejects it. Rejection propagates until a rejection handler handles it.

**Example.**

```js
Promise.resolve(2).then(() => { throw Error("failed"); }).catch(() => 0).then(console.log);
```

The snippet prints `0` because the catch returns a recovery value.

**Diagram.**

```mermaid
flowchart LR
    N0["Run then handler"]
    N1["Handler throws and rejects child"]
    N0 --> N1
    N2["Catch recovers by returning a value"]
    N1 --> N2
```

### 35. How does `async/await` work?

**P0**

**Answer.** An async function returns a promise. `await` suspends the continuation of that function until its operand is fulfilled or rejected and resumes asynchronously. Surrounding code can run while the function is suspended.

**Example.**

```js
async function run() { console.log("A"); await 0; console.log("C"); } run(); console.log("B");
```

The snippet prints A, B, C.

**Diagram.**

```mermaid
flowchart LR
    N0["Enter async function"]
    N1["Await suspends continuation"]
    N0 --> N1
    N2["Resume through microtask"]
    N1 --> N2
```

### 36. Explain `Promise.all`, `allSettled`, `race` and `any`.

**P0**

**Answer.** `all` fulfills with values in input order or rejects on the first observed rejection. `allSettled` waits for all outcome records. `race` adopts the first settlement. `any` fulfills on the first fulfillment or rejects with AggregateError when all reject. None cancels the input work.

**Example.**

```js
Promise.any([Promise.reject("timeout"), Promise.resolve("backup")]).then(console.log);
```

The snippet prints `backup`. Using `allSettled` would expose both outcomes.

**Diagram.**

```mermaid
flowchart LR
    N0["Start input operations"]
    N1["Observe outcomes"]
    N0 --> N1
    N2["Apply selected combinator rule"]
    N1 --> N2
```

### 37. What is the difference between debouncing and throttling?

**P0**

**Answer.** Debouncing waits for a quiet interval before calling a handler in its common trailing form. Throttling caps call frequency while activity continues. Specify leading and trailing behavior when implementing either.

**Example.**

```text
For search input with a 300 ms trailing debounce, keystrokes at 0, 80 and 150 ms trigger one search around 450 ms. A leading-only 300 ms throttle would run at 0 ms and suppress the other two.
```

**Diagram.**

```mermaid
flowchart LR
    N0["Burst of events"]
    N1["Apply quiet-window or rate-window rule"]
    N0 --> N1
    N2["Invoke selected events"]
    N1 --> N2
```

### 38. What is the difference between CommonJS and ES modules?

**P0**

**Answer.** CommonJS uses `require` and `module.exports`. ECMAScript modules use `import` and `export`; static imports can be analyzed before execution and imported bindings reflect updates from the exporter. Node determines how a file is interpreted from its extension and package configuration.

**Example.**

```js
module.exports = { add };
```

The snippet exposes a CommonJS export, while `export { add };` exposes a named ES module export. The consumer can import the latter with `import { add } from "./math.mjs";`.

**Diagram.**

```mermaid
flowchart LR
    N0["Determine module format"]
    N1["Load and connect dependencies"]
    N0 --> N1
    N2["Evaluate module"]
    N1 --> N2
```

### 39. How does garbage collection work?

**P0**

**Answer.** Garbage collection reclaims objects that are unreachable from roots such as active execution state and globals. Engines select when to collect and can use several strategies to limit pause times.

**Example.**

```js
let obj = { data: [1, 2] }; obj.self = obj; obj = null;
```

The snippet makes the cycle eligible for collection when no other reachable reference points into it.

**Diagram.**

```mermaid
flowchart LR
    N0["Start from roots"]
    N1["Traverse reachable objects"]
    N0 --> N1
    N2["Reclaim unreachable objects when collected"]
    N1 --> N2
```

### 40. What causes memory leaks in JavaScript?

**P0**

**Answer.** A leak occurs when reachable data remains retained beyond its intended lifetime. Common retainers include long-lived listeners, timers, unrestricted caches, and closures reachable through those mechanisms.

**Example.**

```text
A component subscribes on every mount. If unmount leaves the listener attached to a global event target, the listener can retain component data. Unsubscribe using the same handler reference during cleanup.
```

**Diagram.**

```mermaid
flowchart LR
    N0["Global event target"]
    N1["Listener retains component data"]
    N0 --> N1
    N2["Cleanup breaks retaining path"]
    N1 --> N2
```

### 41. What happens when an async function throws an exception?

**P1**

**Answer.** An uncaught throw in an async function rejects its returned promise, including when the throw occurs before the first await. Handle it with await inside try/catch or attach a rejection handler.

**Example.**

```js
async function fail() { throw Error("offline"); } fail().catch(e => console.log(e.message));
```

The snippet prints `offline`.

**Diagram.**

```mermaid
flowchart LR
    N0["Async function throws"]
    N1["Returned promise rejects"]
    N0 --> N1
    N2["Caller handles rejection"]
    N1 --> N2
```

### 42. How do you cancel an asynchronous request?

**P1**

**Answer.** Use an AbortController when the underlying operation accepts an AbortSignal. Pass the signal into the operation and call abort when the result is no longer needed. Cancellation is cooperative.

**Example.**

```text
In a browser, const c = new AbortController(); const p = fetch("/orders", { signal: c.signal }); c.abort(); p.catch(console.error); asks fetch to abort.
```

**Diagram.**

```mermaid
flowchart LR
    N0["Create controller"]
    N1["Operation observes signal"]
    N0 --> N1
    N2["Abort interrupts supported work"]
    N1 --> N2
```

### 43. How do you limit concurrent asynchronous operations?

**P1**

**Answer.** Queue functions that start the work. Run at most N workers, each pulling a new function when its current one settles. Decide how errors and cancellation affect queued work.

**Example.**

```text
With a limit of two, start jobs A and B. When B settles, start C even if A is still pending. Store results by input index if callers expect input order.
```

**Diagram.**

```mermaid
flowchart LR
    N0["Queue job functions"]
    N1["Start two workers"]
    N0 --> N1
    N2["Freed slot takes next job"]
    N1 --> N2
```

### 44. What happens when the microtask queue continuously receives new tasks?

**P1**

**Answer.** A self-replenishing microtask queue can starve timers, input and rendering because the checkpoint keeps draining before the event loop moves on.

**Example.**

```text
A callback that always requeues itself with queueMicrotask prevents a ready timer from running. Process a bounded batch and yield with a task boundary instead.
```

**Diagram.**

```mermaid
flowchart LR
    N0["Microtask runs"]
    N1["Enqueues another microtask"]
    N0 --> N1
    N2["Checkpoint continues and task waits"]
    N1 --> N2
```

### 45. How can closures contribute to memory leaks?

**P1**

**Answer.** A reachable closure can keep references from its lexical environment alive. A listener on a long-lived object can make that closure reachable long after the data stopped being useful.

**Example.**

```text
If a window resize callback reads a large report model, remove the callback when its view is destroyed.
```

**Diagram.**

```mermaid
flowchart LR
    N0["Window retains listener"]
    N1["Listener closes over model"]
    N0 --> N1
    N2["Removing listener releases retaining path"]
    N1 --> N2
```

### 46. What is the difference between mutable and immutable objects?

**P1**

**Answer.** Mutable objects can change while retaining their identity. Immutable update styles create a new value for each changed part, often sharing branches that stay the same.

**Example.**

```js
const updated = { ...state, user: { ...state.user, name: "Asha" } };
```

This example replaces the changed path and shares any other nested branches.

**Diagram.**

```mermaid
flowchart LR
    N0["Existing state"]
    N1["Create new containers along changed path"]
    N0 --> N1
    N2["Reuse unaffected branches"]
    N1 --> N2
```

### 47. Explain `Object.freeze`, `Object.seal` and `Object.preventExtensions`.

**P1**

**Answer.** `preventExtensions` blocks adding own properties. `seal` also makes existing own properties non-configurable. `freeze` additionally makes own data properties non-writable. All three apply at the object's own level.

**Example.**

```js
const o = Object.freeze({ nested: { n: 0 } }); o.nested.n++; console.log(o.nested.n);
```

The snippet prints `1`.

**Diagram.**

```mermaid
flowchart LR
    N0["Prevent extensions"]
    N1["Seal adds non-configurability"]
    N0 --> N1
    N2["Freeze adds non-writability for own data properties"]
    N1 --> N2
```

### 48. What are property descriptors?

**P1**

**Answer.** A property descriptor defines whether a property is enumerable and configurable. A data descriptor holds a value and a writable flag. An accessor descriptor holds a getter, setter or both.

**Example.**

```js
const o = {}; Object.defineProperty(o, "id", { value: 7 }); console.log(o.id, Object.keys(o));
```

The snippet prints `7 []` because enumerable defaults to false.

**Diagram.**

```mermaid
flowchart LR
    N0["Define property"]
    N1["Descriptor controls access and enumeration"]
    N0 --> N1
    N2["Inspect descriptor or read property"]
    N1 --> N2
```

### 49. What is the difference between `WeakMap` and `Map`?

**P1**

**Answer.** Map retains keys and supports iteration and size. WeakMap keys are objects or non-registered symbols, and WeakMap does not keep keys alive on its own. It omits iteration and size.

**Example.**

```js
const metadata = new WeakMap(); const request = {}; metadata.set(request, { started: Date.now() });
```

The snippet associates data with an object without holding the object alive through the map.

**Diagram.**

```mermaid
flowchart LR
    N0["Set metadata by object identity"]
    N1["Weak key has an independent lifetime"]
    N0 --> N1
    N2["Entry can disappear when key is collected"]
    N1 --> N2
```

### 50. How do iterators and generators work?

**P1**

**Answer.** An iterator provides `next()`, which returns a value and a done flag. An iterable exposes an iterator via `Symbol.iterator`. A generator function produces a generator that implements both protocols and suspends at each yield.

**Example.**

```js
function* ids() { yield 1; yield 2; } console.log([...ids()]);
```

The snippet prints `[1, 2]`.

**Diagram.**

```mermaid
flowchart LR
    N0["Call generator function"]
    N1["next resumes to yield"]
    N0 --> N1
    N2["Final next reports done"]
    N1 --> N2
```

### 51. What are race conditions in asynchronous JavaScript?

**P1**

**Answer.** Asynchronous work can interleave at suspension points. A result can depend on completion order even when the JavaScript callbacks run on one thread.

**Example.**

```text
Two handlers read a balance of 10, await independently, then each write 11. One increment is lost. Use a database atomic update for shared persistent balances.
```

**Diagram.**

```mermaid
flowchart LR
    N0["Both handlers read old balance"]
    N1["Both await"]
    N0 --> N1
    N2["Second write overwrites first result"]
    N1 --> N2
```

### 52. What is optional chaining and nullish coalescing?

**P1**

**Answer.** Optional chaining short-circuits on null or undefined along a continuous chain. Nullish coalescing provides a fallback only for null or undefined, preserving values such as zero and false.

**Example.**

```js
const cfg = { retryCount: 0 }; console.log(cfg?.retryCount ?? 3);
```

The snippet prints `0`.

**Diagram.**

```mermaid
flowchart LR
    N0["Safely read optional path"]
    N1["Check result for null or undefined"]
    N0 --> N1
    N2["Keep zero or use fallback"]
    N1 --> N2
```

### 53. How do circular references affect object cloning and serialization?

**P1**

**Answer.** JSON serialization throws on cycles in ordinary objects. A graph-aware clone tracks already visited identities, so it can reproduce a cycle without recursing indefinitely. structuredClone handles supported cyclic values.

**Example.**

```js
const a = {}; a.self = a; const b = structuredClone(a); console.log(b !== a, b.self === b);
```

The snippet prints `true true`.

**Diagram.**

```mermaid
flowchart LR
    N0["Visit object"]
    N1["Register its clone before visiting children"]
    N0 --> N1
    N2["Reuse clone on cycle"]
    N1 --> N2
```

### 54. How do you optimize operations on very large arrays?

**P1**

**Answer.** Profile the actual bottleneck. Use one pass when possible, use a Map for repeated key lookups, and stream or batch when retaining the full input is too expensive. Move heavy work onto a worker when responsiveness matters.

**Example.**

```text
Use a Map keyed by ID to join two large arrays in linear expected time instead of calling find on the second array for each row.
```

**Diagram.**

```mermaid
flowchart LR
    N0["Measure nested lookup cost"]
    N1["Index one input by key"]
    N0 --> N1
    N2["Scan other input once"]
    N1 --> N2
```

### 55. Why does an asynchronous operation sometimes still block execution?

**P1**

**Answer.** Async scheduling does not make synchronous computation parallel. Work before the first await and CPU-heavy continuations still occupy the JavaScript thread.

**Example.**

```js
async function run() { JSON.parse(largeJson); await save(); }
```

The snippet blocks while parsing. A worker can parse independently if transfer and serialization costs are acceptable.

**Diagram.**

```mermaid
flowchart LR
    N0["Call async function"]
    N1["CPU work occupies current thread"]
    N0 --> N1
    N2["Await later suspends function"]
    N1 --> N2
```

### 56. How do dynamic imports work?

**P1**

**Answer.** `import(specifier)` returns a promise for a module namespace object after the module is loaded and evaluated. Use it for conditional loading and handle a rejection when loading fails.

**Example.**

```js
async function exportReport(data) { const { toCsv } = await import("./csv.mjs"); return toCsv(data); }
```

The snippet loads the formatter when an export is requested.

**Diagram.**

```mermaid
flowchart LR
    N0["Export requested"]
    N1["Load module and evaluate dependencies"]
    N0 --> N1
    N2["Access module namespace"]
    N1 --> N2
```

### 57. How does event delegation work?

**P1**

**Answer.** Delegate events by attaching a handler to an ancestor and identifying a matching descendant from the event target. Use an event that bubbles or choose an appropriate capture strategy.

**Example.**

```text
For a list, check that the click target is an Element, use target.closest("button[data-id]"), then confirm the match is inside the list before reading its ID.
```

**Diagram.**

```mermaid
flowchart LR
    N0["Child click bubbles"]
    N1["Ancestor resolves matching control"]
    N0 --> N1
    N2["Handler acts on its ID"]
    N1 --> N2
```

### 58. How would you debug a memory leak?

**P1**

**Answer.** Reproduce repeated activity, allow cleanup to run and compare heap snapshots over multiple cycles. Inspect retaining paths from growing objects to their roots, then repeat the experiment after the fix.

**Example.**

```text
Open and close the same view twenty times. If detached DOM nodes keep growing and their path leads to a global listener, remove the listener on teardown and repeat.
```

**Diagram.**

```mermaid
flowchart LR
    N0["Repeat workload"]
    N1["Compare retained objects"]
    N0 --> N1
    N2["Fix retaining path and remeasure"]
    N1 --> N2
```

### 59. Symbols and well-known symbols.

**P2**

**Answer.** Symbols are unique primitive property keys. `Symbol.for` uses a shared registry, and well-known symbols such as `Symbol.iterator` customize built-in language protocols.

**Example.**

```js
const items = { *[Symbol.iterator]() { yield 3; } }; console.log([...items]);
```

The snippet prints `[3]`.

**Diagram.**

```mermaid
flowchart LR
    N0["Spread requests iterator"]
    N1["Lookup Symbol.iterator"]
    N0 --> N1
    N2["Consume yielded values"]
    N1 --> N2
```

### 60. Proxy and Reflect APIs.

**P2**

**Answer.** Proxy intercepts operations on a target through traps. Reflect exposes default operations and gives traps a way to forward arguments such as the receiver. Traps must respect invariants of the target.

**Example.**

```js
const p = new Proxy({ n: 1 }, { get(target, key, receiver) { console.log(key); return Reflect.get(target, key, receiver); } }); p.n;
```

The snippet logs `n`.

**Diagram.**

```mermaid
flowchart LR
    N0["Read property on proxy"]
    N1["Run get trap"]
    N0 --> N1
    N2["Forward through Reflect"]
    N1 --> N2
```

### 61. WeakRef and FinalizationRegistry.

**P2**

**Answer.** WeakRef lets you observe an object if it is still available without retaining it through the reference. FinalizationRegistry can schedule cleanup callbacks, with timing left to the runtime. Use explicit disposal when correctness depends on cleanup.

**Example.**

```js
const ref = new WeakRef({ name: "report" }); const name = ref.deref()?.name;
```

The snippet allows the result to be undefined on a later turn if the target has been collected.

**Diagram.**

```mermaid
flowchart LR
    N0["Hold weak reference"]
    N1["Runtime may collect target"]
    N0 --> N1
    N2["deref returns object or undefined"]
    N1 --> N2
```

### 62. Advanced generator-based workflows.

**P2**

**Answer.** Generators support lazy pipelines and delegated iteration with `yield*`. Async generators can await while producing items and let callers consume them using `for await...of`.

**Example.**

```js
async function* rows(pages) { for await (const page of pages) yield* page; }
```

The snippet emits individual rows from asynchronously produced pages.

**Diagram.**

```mermaid
flowchart LR
    N0["Await next page"]
    N1["Delegate iteration to rows"]
    N0 --> N1
    N2["Consumer requests next item"]
    N1 --> N2
```

### 63. JavaScript engine optimization and JIT compilation.

**P2**

**Answer.** Some engines collect runtime feedback and compile hot code using assumptions about types and shapes. They can deoptimize when an assumption fails. Treat these details as engine-specific and prioritize measurements.

**Example.**

```text
A property lookup repeatedly seeing the same object shape can be easier to specialize. Benchmark representative inputs before rewriting production code around that assumption.
```

**Diagram.**

```mermaid
flowchart LR
    N0["Execute and collect feedback"]
    N1["Optimize hot path"]
    N0 --> N1
    N2["Fall back if assumptions fail"]
    N1 --> N2
```

### 64. SharedArrayBuffer and Atomics.

**P2**

**Answer.** SharedArrayBuffer allows multiple workers to access shared bytes. Atomics coordinates reads, writes and read-modify-write operations on compatible integer typed arrays. Browser sharing is subject to cross-origin isolation requirements.

**Example.**

```js
const count = new Int32Array(new SharedArrayBuffer(4)); Atomics.add(count, 0, 1); console.log(Atomics.load(count, 0));
```

The snippet prints `1`.

**Diagram.**

```mermaid
flowchart LR
    N0["Workers share backing memory"]
    N1["Atomically increment counter"]
    N0 --> N1
    N2["Read consistent counter value"]
    N1 --> N2
```

## TypeScript

Covered in this section: 35 of 35 source prompts.

### 1. What is TypeScript, and why is it used?

**P0**

**Answer.** TypeScript adds a static type system and related tooling to JavaScript. It checks the relationships between values before execution and can emit JavaScript.

**Example.**

```ts
function total(price: number, quantity: number) { return price * quantity; }
```

The snippet accepts `total(5, 2)` and reports a type error for `total("5", 2)`.

**Diagram.**

```mermaid
flowchart LR
    N0["TypeScript source"]
    N1["Static checker reports mistakes"]
    N0 --> N1
    N2["JavaScript executes"]
    N1 --> N2
```

### 2. What is the difference between JavaScript and TypeScript?

**P0**

**Answer.** JavaScript defines runtime behavior. TypeScript also checks types at development time. Type annotations are erased during compilation; some constructs, such as ordinary enums, can generate runtime JavaScript.

**Example.**

```ts
const count: number = 2;
```

The snippet can emit `const count = 2;` for a modern target.

**Diagram.**

```mermaid
flowchart LR
    N0["Typed declaration"]
    N1["Erase annotation in emitted JavaScript"]
    N0 --> N1
    N2["Runtime stores number"]
    N1 --> N2
```

### 3. What is static type checking?

**P0**

**Answer.** Static checking analyzes source without executing it. It verifies that operations and assignments are compatible with declared or inferred types.

**Example.**

```ts
const count: number = "2";
```

This example is rejected before execution.

**Diagram.**

```mermaid
flowchart LR
    N0["Infer initializer type"]
    N1["Compare with declared type"]
    N0 --> N1
    N2["Report incompatible assignment"]
    N1 --> N2
```

### 4. What is the difference between `type` and `interface`?

**P0**

**Answer.** Interfaces describe object shapes and support declaration merging. Type aliases can also name primitives, unions, tuples and computed types. Both can describe an object contract.

**Example.**

```ts
interface User { id: string } interface User { name: string }
```

This example merges both fields. `type Status = "draft" | "published";` names a union.

**Diagram.**

```mermaid
flowchart LR
    N0["Choose contract shape"]
    N1["Use interface for mergeable object shape"]
    N0 --> N1
    N2["Use alias for union or type expression"]
    N1 --> N2
```

### 5. What is the difference between `any`, `unknown` and `never`?

**P0**

**Answer.** `any` relaxes checking and can propagate unchecked values. `unknown` accepts any input and requires narrowing before most operations. `never` represents values that cannot occur, such as a function's successful return when it always throws.

**Example.**

```ts
function length(x: unknown) { return typeof x === "string" ? x.length : 0; }
```

This example safely handles unknown input.

**Diagram.**

```mermaid
flowchart LR
    N0["Receive unknown value"]
    N1["Narrow with runtime check"]
    N0 --> N1
    N2["Use string members on matching path"]
    N1 --> N2
```

### 6. What is type inference?

**P0**

**Answer.** The checker derives a type from an initializer, a return expression, context, or generic input. Inference can widen mutable values, while a const variable initialized to a primitive literal can preserve the literal type.

**Example.**

```ts
let count = 1;
```

The snippet infers number. `const one = 1;` infers the literal type `1`.

**Diagram.**

```mermaid
flowchart LR
    N0["Inspect initializer and context"]
    N1["Infer type"]
    N0 --> N1
    N2["Use inferred type in later checks"]
    N1 --> N2
```

### 7. What is type assertion?

**P0**

**Answer.** A type assertion instructs the checker to treat an expression as a compatible specified type. It does not convert the value or check its shape at runtime.

**Example.**

```ts
const el = document.querySelector("#email") as HTMLInputElement;
```

The snippet can still yield null at runtime. Use `el instanceof HTMLInputElement` on the original query result when correctness depends on the element type.

**Diagram.**

```mermaid
flowchart LR
    N0["Runtime expression yields value"]
    N1["Assertion affects static view"]
    N0 --> N1
    N2["Actual value stays the same"]
    N1 --> N2
```

### 8. What are union and intersection types?

**P0**

**Answer.** A union allows a value of any of its alternatives. An intersection requires the value to satisfy all constituent types at once.

**Example.**

```ts
type ID = string | number; type AuditUser = { id: ID } & { createdAt: Date };
```

The snippet allows either ID type while requiring both properties on AuditUser.

**Diagram.**

```mermaid
flowchart LR
    N0["Union accepts alternatives"]
    N1["Intersection combines requirements"]
    N0 --> N1
    N2["Check assigned value"]
    N1 --> N2
```

### 9. What is type narrowing?

**P0**

**Answer.** Narrowing refines the type of an expression as the checker follows reachable control-flow paths. Common sources include equality tests, typeof and discriminants.

**Example.**

```ts
function format(x: number | string) { return typeof x === "number" ? x.toFixed(2) : x.trim(); }
```

**Diagram.**

```mermaid
flowchart LR
    N0["Enter with number or string"]
    N1["Test typeof"]
    N0 --> N1
    N2["Use branch-specific members"]
    N1 --> N2
```

### 10. What are type guards?

**P0**

**Answer.** A type guard is a condition or predicate that lets the checker refine a type. A user-defined predicate uses a signature such as `value is User`; its implementation must justify that claim.

**Example.**

```ts
function isString(x: unknown): x is string { return typeof x === "string"; }
```

The snippet lets `values.filter(isString)` return a string array for `values: unknown[]`.

**Diagram.**

```mermaid
flowchart LR
    N0["Unknown input"]
    N1["Predicate checks runtime value"]
    N0 --> N1
    N2["True path receives refined type"]
    N1 --> N2
```

### 11. What are generics?

**P0**

**Answer.** Generics parameterize types or functions and preserve relationships among their inputs and outputs.

**Example.**

```ts
function first<T>(xs: readonly T[]): T | undefined { return xs[0]; }
```

The snippet returns `number | undefined` when called with `[1, 2]`.

**Diagram.**

```mermaid
flowchart LR
    N0["Input supplies element type"]
    N1["Bind type parameter"]
    N0 --> N1
    N2["Preserve type in result"]
    N1 --> N2
```

### 12. How do generic constraints work?

**P0**

**Answer.** A constraint sets the minimum structure a type argument must satisfy. The implementation can use members specified by the constraint while preserving the caller's more specific type.

**Example.**

```ts
function idOf<T extends { id: string }>(row: T) { return row.id; }
```

The snippet accepts `{ id: "a", active: true }`.

**Diagram.**

```mermaid
flowchart LR
    N0["Infer candidate type"]
    N1["Check required id property"]
    N0 --> N1
    N2["Access id safely"]
    N1 --> N2
```

### 13. What are optional and readonly properties?

**P0**

**Answer.** An optional property may be omitted. Reading one must account for undefined. A readonly property cannot be assigned through that type after initialization; the annotation does not freeze the runtime object or its nested members.

**Example.**

```ts
type User = { readonly id: string; nickname?: string };
```

The snippet allows `{ id: "u1" }` and rejects an assignment to `user.id` through the User type.

**Diagram.**

```mermaid
flowchart LR
    N0["Declare field modifiers"]
    N1["Check object creation"]
    N0 --> N1
    N2["Check reads and writes against modifiers"]
    N1 --> N2
```

### 14. Explain `keyof` and `typeof` in TypeScript.

**P0**

**Answer.** `keyof T` obtains a union of a type's property keys. Type-position `typeof` obtains the static type of a value expression such as a variable name.

**Example.**

```ts
const config = { port: 3000, host: "localhost" }; type ConfigKey = keyof typeof config;
```

The snippet gives `"port" | "host"`.

**Diagram.**

```mermaid
flowchart LR
    N0["Value declaration"]
    N1["typeof obtains shape"]
    N0 --> N1
    N2["keyof obtains keys"]
    N1 --> N2
```

### 15. What are enums and literal types?

**P0**

**Answer.** Literal types restrict a value to specific literals and can form unions. Ordinary enums define named members and generally emit runtime objects. Choose based on whether callers need a runtime enum representation and how the type crosses boundaries.

**Example.**

```ts
type Status = "open" | "closed"; enum Direction { Up = "UP", Down = "DOWN" }
```

The snippet allows `Direction.Up` as a runtime member.

**Diagram.**

```mermaid
flowchart LR
    N0["Define allowed values"]
    N1["Checker constrains usage"]
    N0 --> N1
    N2["Ordinary enum also provides runtime members"]
    N1 --> N2
```

### 16. What are utility types?

**P0**

**Answer.** Utility types transform existing types. They help derive closely related shapes from one contract.

**Example.**

```ts
type Patch = Partial<{ name: string; active: boolean }>;
```

The snippet permits `{ active: true }`.

**Diagram.**

```mermaid
flowchart LR
    N0["Source contract"]
    N1["Utility transforms shape"]
    N0 --> N1
    N2["Reuse transformed type"]
    N1 --> N2
```

### 17. Explain `Partial`, `Required`, `Pick`, `Omit`, `Record` and `Readonly`.

**P0**

**Answer.** `Partial` makes properties optional and `Required` makes them required. `Pick` selects keys and `Omit` excludes keys. `Record<K, V>` gives keys K values of type V, and `Readonly` prevents assignment through the resulting top-level type.

**Example.**

```ts
type User = { id: string; name: string }; type Patch = Partial<Omit<User, "id">>; type ById = Record<string, Readonly<User>>;
```

The snippet permits a name-only patch and represents a dictionary of read-only user views.

**Diagram.**

```mermaid
flowchart LR
    N0["Start with User"]
    N1["Remove id from patch contract"]
    N0 --> N1
    N2["Make remaining fields optional"]
    N1 --> N2
```

### 18. What is a discriminated union?

**P0**

**Answer.** A discriminated union gives each alternative a common property with a distinct literal value. Testing that property narrows the variant, and an exhaustive switch can be checked with never.

**Example.**

```ts
type Result = { ok: true; data: string } | { ok: false; error: Error }; function message(r: Result) { return r.ok ? r.data : r.error.message; }
```

**Diagram.**

```mermaid
flowchart LR
    N0["Read common tag"]
    N1["Select matching variant"]
    N0 --> N1
    N2["Access variant-specific fields"]
    N1 --> N2
```

### 19. What is strict mode in TypeScript?

**P0**

**Answer.** The TypeScript `strict` compiler option enables a family of checks, including strict null checking and noImplicitAny. Individual checks can be configured and the set can vary by compiler version.

**Example.**

```text
With strict null checking, function len(s: string | null) { return s.length; } is flagged until the null case is handled.
```

**Diagram.**

```mermaid
flowchart LR
    N0["Enable strict checks"]
    N1["Compiler detects unsafe access"]
    N0 --> N1
    N2["Refine input or handle missing case"]
    N1 --> N2
```

### 20. Why does TypeScript not provide runtime validation?

**P0**

**Answer.** Type annotations are erased. Values arriving from the network, files, or user input need runtime validation if your program depends on their structure.

**Example.**

```ts
const raw: unknown = JSON.parse('{"port":"3000"}');
```

This example preserves uncertainty. Check the object's port type before treating it as a number.

**Diagram.**

```mermaid
flowchart LR
    N0["Parse external data"]
    N1["Validate shape at runtime"]
    N0 --> N1
    N2["Pass checked value to application"]
    N1 --> N2
```

### 21. What are mapped types?

**P1**

**Answer.** A mapped type iterates over a union of keys to construct a type. It can transform property values and modifiers or remap keys.

**Example.**

```ts
type Flags<T> = { [K in keyof T]: boolean }; type ConfigFlags = Flags<{ cache: string; retries: number }>;
```

The snippet gives two Boolean properties.

**Diagram.**

```mermaid
flowchart LR
    N0["Get source keys"]
    N1["Map each key to boolean"]
    N0 --> N1
    N2["Produce derived shape"]
    N1 --> N2
```

### 22. What are conditional types?

**P1**

**Answer.** A conditional type chooses a result based on type assignability. A conditional with a naked type parameter on the left distributes over union members.

**Example.**

```ts
type KeepStrings<T> = T extends string ? T : never; type Kept = KeepStrings<"a" | 2>;
```

The snippet gives `"a"`.

**Diagram.**

```mermaid
flowchart LR
    N0["Split union members"]
    N1["Evaluate condition for each"]
    N0 --> N1
    N2["Recombine surviving types"]
    N1 --> N2
```

### 23. What is structural typing?

**P1**

**Answer.** Structural typing checks whether a value has the required shape, subject to rules such as excess property checks on fresh object literals and special compatibility rules for private members.

**Example.**

```ts
const item = { id: "u1", name: "Asha" }; const identified: { id: string } = item;
```

This example is accepted.

**Diagram.**

```mermaid
flowchart LR
    N0["Inspect supplied shape"]
    N1["Compare required members"]
    N0 --> N1
    N2["Accept compatible assignment"]
    N1 --> N2
```

### 24. What are function overloads?

**P1**

**Answer.** Overloads expose multiple call signatures with one implementation. Callers see the overload signatures. The implementation must handle the supported input forms.

**Example.**

```ts
function label(input: string): string;
function label(input: number): string;
function label(input: string | number): string {
  return String(input);
}
label(42);
```

**Diagram.**

```mermaid
flowchart LR
    N0["Caller selects matching signature"]
    N1["Shared implementation handles actual input"]
    N0 --> N1
    N2["Return result"]
    N1 --> N2
```

### 25. What are declaration files?

**P1**

**Answer.** A declaration file describes types and exports that exist elsewhere. It can tell TypeScript about a JavaScript library, but cannot create its runtime implementation.

**Example.**

```text
A file beside a JavaScript module can declare export function slugify(input: string): string; when that module really exports slugify.
```

**Diagram.**

```mermaid
flowchart LR
    N0["Import JavaScript module"]
    N1["Checker reads declaration"]
    N0 --> N1
    N2["Runtime loads actual implementation"]
    N1 --> N2
```

### 26. How do you type asynchronous functions and API responses?

**P1**

**Answer.** Use `Promise<T>` for an asynchronous result and validate external data before assigning it an application type. Distinguish transport failure, HTTP status failure and schema failure as needed.

**Example.**

```ts
async function getCount(read: () => Promise<unknown>): Promise<number> { const value = await read(); if (typeof value !== "number") throw Error("Invalid count"); return value; }
```

**Diagram.**

```mermaid
flowchart LR
    N0["Await external response"]
    N1["Narrow unknown data"]
    N0 --> N1
    N2["Fulfill with validated value"]
    N1 --> N2
```

### 27. What does the `satisfies` operator do?

**P1**

**Answer.** `satisfies` checks that an expression is assignable to a target type while retaining a more specific inferred expression type when applicable.

**Example.**

```ts
const routes = { home: "/", admin: "/admin" } satisfies Record<string, string>;
```

This example checks the values while keeping the known keys home and admin.

**Diagram.**

```mermaid
flowchart LR
    N0["Infer object shape"]
    N1["Validate against target contract"]
    N0 --> N1
    N2["Keep specific keys"]
    N1 --> N2
```

### 28. How do you create reusable generic React components?

**P1**

**Answer.** Give the component a type parameter for row data and derive column APIs from that parameter. Let JSX infer the type from props when possible.

**Example.**

```text
In TSX, function List<T>({ items, render }: { items: readonly T[]; render: (item: T) => string }) { return <>{items.map(render).join(", ")}</>; } infers number for item with numeric items.
```

**Diagram.**

```mermaid
flowchart LR
    N0["Infer row type from items"]
    N1["Check renderer against that type"]
    N0 --> N1
    N2["Render items"]
    N1 --> N2
```

### 29. How do you share types between frontend and backend?

**P1**

**Answer.** Share wire contracts through a small shared package or generate client types from an API schema. Validate at runtime and version contracts where services ship independently.

**Example.**

```text
An OpenAPI response schema defines OrderDTO. Generate frontend types from it and validate the backend's outgoing response in a contract test.
```

**Diagram.**

```mermaid
flowchart LR
    N0["Version wire schema"]
    N1["Generate client types"]
    N0 --> N1
    N2["Test server against schema"]
    N1 --> N2
```

### 30. How do you validate external API responses using Zod or similar libraries?

**P1**

**Answer.** Treat the parsed API response as unknown and validate it with a schema. Use a successful parse's typed data. Handle failures with a clear boundary error.

**Example.**

```ts
const result = z.object({ id: z.string() }).safeParse(raw);
```

The snippet returns typed data on success and validation details on failure. This assumes `z` is imported from Zod.

**Diagram.**

```mermaid
flowchart LR
    N0["External JSON"]
    N1["Safe parse with schema"]
    N0 --> N1
    N2["Typed data or validation error"]
    N1 --> N2
```

### 31. Generic API response type.

**Practical assignments**

**Answer.** Use a discriminated generic union so a successful result carries T and a failed result carries an error. Keep corresponding HTTP status and response-body rules explicit.

**Example.**

```ts
type ApiResult<T> = { ok: true; data: T } | { ok: false; error: { code: string; message: string } }; const result: ApiResult<number> = { ok: true, data: 42 };
```

**Diagram.**

```mermaid
flowchart LR
    N0["Choose success or error branch"]
    N1["Attach branch-specific fields"]
    N0 --> N1
    N2["Narrow using ok"]
    N1 --> N2
```

### 32. Type-safe Express middleware.

**Practical assignments**

**Answer.** Type middleware parameters for the route and validate unknown input at the boundary. Pass validated data in a typed channel such as response locals, and place the middleware before the consuming handler.

**Example.**

```text
For Express, type a request body as unknown, parse it with a user schema, assign the parsed value to res.locals.user using a matching Locals type, and call next() only on success.
```

**Diagram.**

```mermaid
flowchart LR
    N0["Unknown body"]
    N1["Validate in middleware"]
    N0 --> N1
    N2["Handler reads typed locals"]
    N1 --> N2
```

### 33. Reusable pagination interface.

**Practical assignments**

**Answer.** Use a generic page interface with item type T and a nullable next cursor. Agree on ordering and a unique tie-breaker as part of the API contract.

**Example.**

```ts
interface Page<T> { items: T[]; nextCursor: string | null } const page: Page<number> = { items: [4, 5], nextCursor: "opaque" };
```

**Diagram.**

```mermaid
flowchart LR
    N0["Request page"]
    N1["Return typed items and cursor"]
    N0 --> N1
    N2["Client requests next page when cursor exists"]
    N1 --> N2
```

### 34. Generic React table component.

**Practical assignments**

**Answer.** Parameterize rows and columns with T, and give each column a cell-render function so computed cells and formatting stay type-checked. Use stable row and column keys.

**Example.**

```ts
type Column<T> = { id: string; cell: (row: T) => React.ReactNode };
```

The snippet lets a table of `{ cents: number }` define a cell formatter that reads cents.

**Diagram.**

```mermaid
flowchart LR
    N0["Infer T from rows"]
    N1["Validate cell renderers"]
    N0 --> N1
    N2["Render by stable row and column keys"]
    N1 --> N2
```

### 35. Runtime-validated request schema.

**Practical assignments**

**Answer.** Define and validate a request schema at the HTTP boundary. Return a clear client error for invalid input and use the inferred data type in business logic.

**Example.**

```text
With Zod imported as z, const CreateOrder = z.object({ sku: z.string().min(1), quantity: z.number().int().positive() }); type CreateOrderInput = z.infer<typeof CreateOrder>; requires a positive integer quantity.
```

**Diagram.**

```mermaid
flowchart LR
    N0["Untrusted HTTP body"]
    N1["Parse and validate"]
    N0 --> N1
    N2["Typed order input or structured error"]
    N1 --> N2
```

## Practical JavaScript coding

Covered in this section: 40 of 40 source prompts.

### 1. Implement `Array.map()`.

**P0**

**Answer.** This array-only implementation captures the initial length, skips holes, preserves the result's holes and passes the callback the value, index and source. It omits subclass species and generic array-like behavior. Time O(n), result space O(n).

**Example.**

```js
function mapArray(array, callback, receiver) {
  const length = array.length;
  const result = new Array(length);
  for (let index = 0; index < length; index++) {
    if (index in array) {
      result[index] = callback.call(receiver, array[index], index, array);
    }
  }
  return result;
}

const result = mapArray([2, , 4], number => number * 2);
console.assert(result[0] === 4 && !(1 in result) && result[2] === 8);
```

**Diagram.**

```mermaid
flowchart LR
    N0["Capture length"]
    N1["Visit existing indexes"]
    N0 --> N1
    N2["Place transformed value at same index"]
    N1 --> N2
```

### 2. Implement `Array.filter()`.

**P0**

**Answer.** Filter keeps original values for which the predicate is truthy. Capture the original length, skip holes and append matches densely. This version supports arrays and callable predicates. Time O(n), result space O(k).

**Example.**

```js
function filterArray(array, predicate, receiver) {
  const length = array.length;
  const result = [];
  for (let index = 0; index < length; index++) {
    if (!(index in array)) continue;
    const value = array[index];
    if (predicate.call(receiver, value, index, array)) result.push(value);
  }
  return result;
}

console.assert(JSON.stringify(filterArray([, 1, 2, 3], n => n > 1)) === "[2,3]");
```

**Diagram.**

```mermaid
flowchart LR
    N0["Visit present item"]
    N1["Evaluate predicate"]
    N0 --> N1
    N2["Append matching original value"]
    N1 --> N2
```

### 3. Implement `Array.reduce()`.

**P0**

**Answer.** Without an explicit initial value, use the first present element. An empty or wholly sparse array then throws. This array-only version distinguishes an omitted initial value from an explicit undefined. Time O(n), extra space O(1).

**Example.**

```js
function reduceArray(array, callback, ...initial) {
  const length = array.length;
  let index = 0;
  let accumulator = initial[0];
  if (initial.length === 0) {
    while (index < length && !(index in array)) index++;
    if (index === length) throw new TypeError("No initial value");
    accumulator = array[index++];
  }
  for (; index < length; index++) {
    if (index in array) {
      accumulator = callback(accumulator, array[index], index, array);
    }
  }
  return accumulator;
}

console.assert(reduceArray([, 2, 3], (sum, n) => sum + n) === 5);
console.assert(reduceArray([], () => 0, undefined) === undefined);
```

**Diagram.**

```mermaid
flowchart LR
    N0["Choose seed"]
    N1["Visit present values in order"]
    N0 --> N1
    N2["Return final accumulator"]
    N1 --> N2
```

### 4. Implement `Function.bind()`.

**P0**

**Answer.** Bind stores a receiver and a prefix of arguments. This wrapper also forwards constructor calls and handles a direct new by using the original target as new.target. Native bound function metadata and prototype behavior are outside its scope. Invocation needs O(p + n) argument assembly.

**Example.**

```js
function bindFunction(target, receiver, ...prefix) {
  if (typeof target !== "function") throw new TypeError("Expected function");
  function bound(...suffix) {
    const args = [...prefix, ...suffix];
    if (new.target) {
      return Reflect.construct(target, args, new.target === bound ? target : new.target);
    }
    return Reflect.apply(target, receiver, args);
  }
  return bound;
}

function User(name) { this.name = name; }
const BoundUser = bindFunction(User, {}, "Asha");
console.assert(new BoundUser() instanceof User);
console.assert(bindFunction(function (n) { return this.base + n; }, { base: 2 }, 3)() === 5);
```

**Diagram.**

```mermaid
flowchart LR
    N0["Store receiver and prefix"]
    N1["Combine arguments at invocation"]
    N0 --> N1
    N2["Dispatch call or construction"]
    N1 --> N2
```

### 5. Implement `call()` and `apply()`.

**P1**

**Answer.** Both operations invoke immediately with an explicit receiver. Reflect.apply handles receiver semantics and array-like arguments. Treat nullish apply arguments as empty. Time and space for constructing the argument list scale with its length.

**Example.**

```js
function invokeCall(target, receiver, ...args) {
  return Reflect.apply(target, receiver, args);
}

function invokeApply(target, receiver, args) {
  return Reflect.apply(target, receiver, args ?? []);
}

function sum(a = 0, b = 0) { return this.base + a + b; }
console.assert(invokeCall(sum, { base: 1 }, 2, 3) === 6);
console.assert(invokeApply(sum, { base: 1 }, { 0: 2, 1: 3, length: 2 }) === 6);
console.assert(invokeApply(sum, { base: 1 }, null) === 1);
```

**Diagram.**

```mermaid
flowchart LR
    N0["Receive individual arguments or array-like value"]
    N1["Normalize argument list"]
    N0 --> N1
    N2["Invoke target with receiver"]
    N1 --> N2
```

### 6. Flatten a nested array.

**P0**

**Answer.** Walk nested arrays depth-first, skipping sparse holes. The recursive version assumes acyclic arrays and bounded nesting. It takes O(n) time across input positions and O(depth) stack plus output.

**Example.**

```js
function flatten(items, output = []) {
  for (let index = 0; index < items.length; index++) {
    if (!(index in items)) continue;
    const item = items[index];
    if (Array.isArray(item)) flatten(item, output);
    else output.push(item);
  }
  return output;
}

console.assert(JSON.stringify(flatten([1, [, 2, [3]]])) === "[1,2,3]");
```

**Diagram.**

```mermaid
flowchart LR
    N0["Read next slot"]
    N1["Recurse into nested array or append leaf"]
    N0 --> N1
    N2["Preserve traversal order"]
    N1 --> N2
```

### 7. Flatten a nested object.

**P0**

**Answer.** Flatten JSON objects into path-value entries. Encode path segments as JSON arrays so keys containing dots remain unambiguous. Treat arrays, null, primitives and empty objects as leaves. The input assumes acyclic JSON data. Work and memory scale with the emitted path data.

**Example.**

```js
function flattenObject(value) {
  const result = new Map();
  function visit(node, path) {
    const entries = node && typeof node === "object" && !Array.isArray(node)
      ? Object.entries(node) : [];
    if (!entries.length) {
      result.set(JSON.stringify(path), node);
      return;
    }
    for (const [key, child] of entries) visit(child, [...path, key]);
  }
  visit(value, []);
  return result;
}

const paths = flattenObject({ "a.b": { x: 2 }, empty: {} });
console.assert(paths.get('["a.b","x"]') === 2);
```

**Diagram.**

```mermaid
flowchart LR
    N0["Visit JSON object fields"]
    N1["Encode key segments"]
    N0 --> N1
    N2["Store leaf at encoded path"]
    N1 --> N2
```

### 8. Unflatten an object.

**P1**

**Answer.** Rebuild paths produced by the paired flatten operation. Null-prototype containers keep user-controlled keys ordinary. This version accepts a canonical set of paths from flattenObject, with no ancestor/leaf conflict. Work is proportional to the total input path length.

**Example.**

```js
function unflatten(paths) {
  if (paths.has("[]")) return paths.get("[]");
  const root = Object.create(null);
  for (const [encoded, value] of paths) {
    const parts = JSON.parse(encoded);
    let parent = root;
    for (const part of parts.slice(0, -1)) {
      parent[part] ??= Object.create(null);
      parent = parent[part];
    }
    parent[parts.at(-1)] = value;
  }
  return root;
}

const nested = unflatten(new Map([['["a.b","x"]', 2], ['["empty"]', {}]]));
console.assert(nested["a.b"].x === 2 && Object.keys(nested.empty).length === 0);
```

**Diagram.**

```mermaid
flowchart LR
    N0["Decode path"]
    N1["Create missing containers"]
    N0 --> N1
    N2["Assign leaf"]
    N1 --> N2
```

### 9. Implement deep cloning.

**P0**

**Answer.** Use structuredClone for supported graphs. It preserves cycles and internal sharing and supports values such as Dates, Maps and Sets. Functions cause a DataCloneError, and custom prototypes and descriptors are outside this contract. Work scales with the reachable graph and copied payload.

**Example.**

```js
const source = { date: new Date(0) };
source.self = source;
const clone = structuredClone(source);
console.assert(clone !== source && clone.self === clone);
console.assert(clone.date !== source.date && clone.date.getTime() === 0);
```

**Diagram.**

```mermaid
flowchart LR
    N0["Traverse supported graph"]
    N1["Reuse previously visited clones"]
    N0 --> N1
    N2["Return independent graph"]
    N1 --> N2
```

### 10. Compare two nested objects.

**P0**

**Answer.** Compare JSON values recursively by own keys, requiring matching array order and ignoring object key order. This version assumes acyclic JSON values. Time O(n) over matching value graphs, with recursive depth and temporary key arrays using extra space.

**Example.**

```js
function equalJson(left, right) {
  if (left === right) return true;
  if (!left || !right || typeof left !== "object" || typeof right !== "object") return false;
  if (Array.isArray(left) !== Array.isArray(right)) return false;
  const keys = Object.keys(left);
  if (keys.length !== Object.keys(right).length) return false;
  return keys.every(key => Object.hasOwn(right, key) && equalJson(left[key], right[key]));
}

console.assert(equalJson({ x: [1, 2], y: null }, { y: null, x: [1, 2] }));
console.assert(!equalJson({ x: [1, 2] }, { x: [2, 1] }));
```

**Diagram.**

```mermaid
flowchart LR
    N0["Check kind and key counts"]
    N1["Compare each corresponding value"]
    N0 --> N1
    N2["Stop on mismatch"]
    N1 --> N2
```

### 11. Implement debounce.

**P0**

**Answer.** A trailing debounce keeps one timer. Each call replaces the timer and captures the latest arguments and receiver. Cancel clears pending work. Scheduling takes O(1) per call, apart from arguments.

**Example.**

```js
function debounce(fn, delay) {
  let timer;
  function debounced(...args) {
    clearTimeout(timer);
    timer = setTimeout(() => {
      timer = undefined;
      fn.apply(this, args);
    }, delay);
  }
  debounced.cancel = () => { clearTimeout(timer); timer = undefined; };
  return debounced;
}

const calls = [];
const search = debounce(value => calls.push(value), 5);
search("a");
search("ab");
setTimeout(() => console.assert(calls.join() === "ab"), 20);
```

**Diagram.**

```mermaid
flowchart LR
    N0["Call arrives"]
    N1["Replace previous timer"]
    N0 --> N1
    N2["Invoke latest call after quiet period"]
    N1 --> N2
```

### 12. Implement throttle.

**P0**

**Answer.** This leading-only throttle invokes on the first call and suppresses calls within the interval. A monotonic clock avoids wall-clock changes. State and time per call are O(1), apart from forwarding arguments.

**Example.**

```js
function throttle(fn, interval, now = () => performance.now()) {
  let lastRun = -Infinity;
  return function (...args) {
    const time = now();
    if (time - lastRun < interval) return;
    lastRun = time;
    return fn.apply(this, args);
  };
}

let time = 0;
const calls = [];
const run = throttle(n => calls.push(n), 10, () => time);
run(1);
run(2);
time = 10;
run(3);
console.assert(calls.join() === "1,3");
```

**Diagram.**

```mermaid
flowchart LR
    N0["Compare elapsed time"]
    N1["Accept when interval elapsed"]
    N0 --> N1
    N2["Save invocation time"]
    N1 --> N2
```

### 13. Implement currying.

**P0**

**Answer.** Collect one argument per call until an explicit arity is reached. This version supports positive integer arity and functions that do not require a receiver. Repeated copying makes collection O(k²) over k calls.

**Example.**

```js
function curry(fn, arity) {
  if (!Number.isInteger(arity) || arity < 1) throw new RangeError("Invalid arity");
  function collect(previous) {
    return value => {
      const args = [...previous, value];
      return args.length === arity ? fn(...args) : collect(args);
    };
  }
  return collect([]);
}

console.assert(curry((a, b, c) => a + b + c, 3)(1)(2)(3) === 6);
```

**Diagram.**

```mermaid
flowchart LR
    N0["Capture one argument"]
    N1["Check collected arity"]
    N0 --> N1
    N2["Recur or invoke original"]
    N1 --> N2
```

### 14. Implement memoization.

**P0**

**Answer.** A Map caches results keyed by input identity for a pure unary function. Use has so an undefined return can be cached. Expected O(1) cache lookup, O(k) entries after k distinct keys. Add a bound or eviction for unbounded workloads.

**Example.**

```js
function memoize(fn) {
  const cache = new Map();
  return key => {
    if (!cache.has(key)) cache.set(key, fn(key));
    return cache.get(key);
  };
}

let calls = 0;
const read = memoize(() => { calls++; return undefined; });
read("a");
read("a");
console.assert(calls === 1);
```

**Diagram.**

```mermaid
flowchart LR
    N0["Check key in cache"]
    N1["Compute on miss"]
    N0 --> N1
    N2["Return cached result"]
    N1 --> N2
```

### 15. Implement `Promise.all()`.

**P0**

**Answer.** Attach handlers to each input, store fulfillments in iteration order and reject on the first observed failure. This version accepts finite iterables and eagerly materializes them. Empty input fulfills with an empty array. O(n) time to register and O(n) space.

**Example.**

```js
function all(iterable) {
  return new Promise((resolve, reject) => {
    const values = Array.from(iterable);
    let remaining = values.length;
    if (!remaining) resolve([]);
    values.forEach((value, index) => {
      Promise.resolve(value).then(result => {
        values[index] = result;
        if (--remaining === 0) resolve(values);
      }, reject);
    });
  });
}

all([Promise.resolve(1), 2]).then(values => console.assert(values.join() === "1,2"));
all([]).then(values => console.assert(values.length === 0));
```

**Diagram.**

```mermaid
flowchart LR
    N0["Enumerate inputs"]
    N1["Register handlers by index"]
    N0 --> N1
    N2["Resolve when all fulfill or reject on failure"]
    N1 --> N2
```

### 16. Implement `Promise.allSettled()`.

**P0**

**Answer.** Turn each result into a fulfilled outcome record so a rejection is represented as data. Preserve input order and support empty iterables. Iteration errors reject the outer promise. O(n) setup and space.

**Example.**

```js
async function allSettled(iterable) {
  return Promise.all(Array.from(iterable, value => Promise.resolve(value).then(
    value => ({ status: "fulfilled", value }),
    reason => ({ status: "rejected", reason })
  )));
}

allSettled([Promise.reject("offline"), 2]).then(([first, second]) => {
  console.assert(first.reason === "offline" && second.value === 2);
});
```

**Diagram.**

```mermaid
flowchart LR
    N0["Observe each input"]
    N1["Convert settlement to outcome record"]
    N0 --> N1
    N2["Return ordered records"]
    N1 --> N2
```

### 17. Implement `Promise.race()`.

**P1**

**Answer.** Forward both reactions to the outer promise. Promise settlement is single-use, so the first observed outcome wins. An empty iterable leaves the wrapper pending. O(n) setup and O(n) registered reactions.

**Example.**

```js
function race(iterable) {
  return new Promise((resolve, reject) => {
    for (const item of iterable) Promise.resolve(item).then(resolve, reject);
  });
}

race([new Promise(() => {}), 2]).then(value => console.assert(value === 2));
```

**Diagram.**

```mermaid
flowchart LR
    N0["Register fulfillment and rejection handlers"]
    N1["First reaction settles outer promise"]
    N0 --> N1
    N2["Later settlements have no effect"]
    N1 --> N2
```

### 18. Implement `Promise.any()`.

**P1**

**Answer.** Resolve on the first fulfillment. If every input rejects, reject with an AggregateError containing reasons in input order. The empty case rejects with an empty reason list. O(n) setup and space.

**Example.**

```js
function any(iterable) {
  return new Promise((resolve, reject) => {
    const values = Array.from(iterable);
    const errors = new Array(values.length);
    let remaining = values.length;
    if (!remaining) reject(new AggregateError(errors, "All inputs rejected"));
    values.forEach((value, index) => {
      Promise.resolve(value).then(resolve, reason => {
        errors[index] = reason;
        if (--remaining === 0) reject(new AggregateError(errors, "All inputs rejected"));
      });
    });
  });
}

any([Promise.reject("offline"), 2]).then(value => console.assert(value === 2));
any([]).catch(error => console.assert(error instanceof AggregateError && !error.errors.length));
```

**Diagram.**

```mermaid
flowchart LR
    N0["Observe inputs"]
    N1["Resolve on fulfillment"]
    N0 --> N1
    N2["Aggregate failures if no input fulfills"]
    N1 --> N2
```

### 19. Execute promises sequentially.

**P0**

**Answer.** Take functions that start work. Await each function before calling the next. A rejection ends the loop and later jobs remain unstarted. O(n) result storage and total latency approximately equal to the sum of job latencies.

**Example.**

```js
async function sequential(jobs) {
  const results = [];
  for (const job of jobs) results.push(await job());
  return results;
}

const events = [];
sequential([async () => { events.push("A"); }, () => events.push("B")])
  .then(() => console.assert(events.join() === "A,B"));
```

**Diagram.**

```mermaid
flowchart LR
    N0["Start first job"]
    N1["Await settlement"]
    N0 --> N1
    N2["Start next only after success"]
    N1 --> N2
```

### 20. Execute promises concurrently with a limit.

**P0**

**Answer.** Use N workers sharing an index and store per-item outcomes in input order. Validate the limit and accept an array of job functions. This design keeps draining after a failed job. O(n) bookkeeping and result space.

**Example.**

```js
async function limited(jobs, limit) {
  if (!Number.isInteger(limit) || limit < 1) throw new RangeError("Invalid limit");
  let cursor = 0;
  const results = new Array(jobs.length);
  async function worker() {
    while (cursor < jobs.length) {
      const index = cursor++;
      try {
        results[index] = { ok: true, value: await jobs[index]() };
      } catch (error) {
        results[index] = { ok: false, error };
      }
    }
  }
  await Promise.all(Array.from({ length: Math.min(limit, jobs.length) }, worker));
  return results;
}

limited([() => 1, () => { throw Error("failed"); }, () => 3], 2)
  .then(results => console.assert(results.map(result => result.ok).join() === "true,false,true"));
```

**Diagram.**

```mermaid
flowchart LR
    N0["Create bounded workers"]
    N1["Claim index before awaiting"]
    N0 --> N1
    N2["Save outcome and claim another job"]
    N1 --> N2
```

### 21. Implement retry with exponential backoff.

**P0**

**Answer.** Retry only classified transient failures on safe or idempotent operations. Use a bounded attempt count and capped exponential delay with jitter to avoid synchronized retries. The wrapper uses O(1) state and makes at most the configured number of attempts.

**Example.**

```js
async function retry(run, {
  attempts = 4, baseMs = 100, maxMs = 2000, isRetryable,
  sleep = ms => new Promise(resolve => setTimeout(resolve, ms))
}) {
  if (!Number.isInteger(attempts) || attempts < 1) throw new RangeError("Invalid attempts");
  for (let index = 0; ; index++) {
    try {
      return await run();
    } catch (error) {
      if (index + 1 === attempts || !isRetryable(error)) throw error;
      const cap = Math.min(maxMs, baseMs * 2 ** index);
      await sleep(Math.random() * cap);
    }
  }
}

let calls = 0;
retry(() => {
  if (++calls === 1) throw Error("transient");
  return 42;
}, { isRetryable: () => true, sleep: async () => {} })
  .then(value => console.assert(value === 42 && calls === 2));
```

**Diagram.**

```mermaid
flowchart LR
    N0["Attempt work"]
    N1["Classify failure and remaining budget"]
    N0 --> N1
    N2["Wait with jitter or propagate error"]
    N1 --> N2
```

### 22. Implement a promise timeout.

**P0**

**Answer.** Race the operation against a timer and clear the timer when the race settles. The timeout bounds the caller's wait. Use a signal-aware operation if you also want underlying work to stop. O(1) wrapper state.

**Example.**

```js
async function withTimeout(value, ms) {
  let timer;
  try {
    const timeout = new Promise((_, reject) => {
      timer = setTimeout(() => reject(new Error("Timed out")), ms);
    });
    return await Promise.race([value, timeout]);
  } finally {
    clearTimeout(timer);
  }
}

withTimeout(Promise.resolve(7), 10).then(value => console.assert(value === 7));
withTimeout(new Promise(() => {}), 5).catch(error => console.assert(error.message === "Timed out"));
```

**Diagram.**

```mermaid
flowchart LR
    N0["Start timeout and observe work"]
    N1["First settlement wins"]
    N0 --> N1
    N2["Clear timer"]
    N1 --> N2
```

### 23. Implement cancellable asynchronous operations.

**P1**

**Answer.** Cancellation uses a shared signal. Check an already-aborted signal, register a one-time abort listener and remove it when work finishes. Release resources on cancellation. This timer example uses O(1) state.

**Example.**

```js
function delay(ms, signal) {
  return new Promise((resolve, reject) => {
    if (signal.aborted) { reject(signal.reason); return; }
    const timer = setTimeout(() => {
      signal.removeEventListener("abort", onAbort);
      resolve();
    }, ms);
    function onAbort() {
      clearTimeout(timer);
      reject(signal.reason);
    }
    signal.addEventListener("abort", onAbort, { once: true });
  });
}

const controller = new AbortController();
const pending = delay(100, controller.signal);
controller.abort(new Error("cancelled"));
pending.catch(error => console.assert(error.message === "cancelled"));
```

**Diagram.**

```mermaid
flowchart LR
    N0["Observe cancellation signal"]
    N1["Clear timer on abort"]
    N0 --> N1
    N2["Reject with abort reason"]
    N1 --> N2
```

### 24. Implement an EventEmitter.

**P0**

**Answer.** Keep listeners by event name and snapshot the list before emitting so edits during dispatch affect later emissions. This version deduplicates listeners by identity and propagates listener exceptions. Emission uses O(k) time and snapshot space for k listeners.

**Example.**

```js
class Emitter {
  #events = new Map();
  on(event, listener) {
    if (!this.#events.has(event)) this.#events.set(event, new Set());
    const listeners = this.#events.get(event);
    listeners.add(listener);
    return () => {
      listeners.delete(listener);
      if (!listeners.size && this.#events.get(event) === listeners) this.#events.delete(event);
    };
  }
  emit(event, ...args) {
    for (const listener of [...(this.#events.get(event) ?? [])]) listener(...args);
  }
}

const emitter = new Emitter();
const received = [];
const off = emitter.on("ready", value => received.push(value));
emitter.emit("ready", 3);
off();
emitter.emit("ready", 4);
console.assert(received.join() === "3");
```

**Diagram.**

```mermaid
flowchart LR
    N0["Register listener by event"]
    N1["Snapshot current listeners"]
    N0 --> N1
    N2["Invoke listeners in order"]
    N1 --> N2
```

### 25. Implement an LRU cache.

**P0**

**Answer.** Use Map insertion order as recency order. On a hit or write, delete and reinsert the key. At capacity, evict the first key. This implementation has expected constant-time operations under conventional Map implementations and O(capacity) space.

**Example.**

```js
class LruCache {
  #data = new Map();
  constructor(capacity) {
    if (!Number.isInteger(capacity) || capacity < 1) throw new RangeError("Invalid capacity");
    this.capacity = capacity;
  }
  get(key) {
    if (!this.#data.has(key)) return undefined;
    const value = this.#data.get(key);
    this.set(key, value);
    return value;
  }
  set(key, value) {
    this.#data.delete(key);
    this.#data.set(key, value);
    if (this.#data.size > this.capacity) this.#data.delete(this.#data.keys().next().value);
  }
}

const cache = new LruCache(2);
cache.set("a", 1);
cache.set("b", 2);
cache.get("a");
cache.set("c", 3);
console.assert(cache.get("b") === undefined && cache.get("a") === 1);
```

**Diagram.**

```mermaid
flowchart LR
    N0["Read or write key"]
    N1["Move key to most recent end"]
    N0 --> N1
    N2["Evict least recent key if full"]
    N1 --> N2
```

### 26. Implement an in-memory cache with TTL.

**P0**

**Answer.** Store a deadline per value and remove expired entries on reads. Inject a clock for deterministic tests. Unread expired entries remain until cleanup, so add periodic eviction or a size bound for long-lived production use. Expected O(1) lookup.

**Example.**

```js
function ttlCache(now = () => performance.now()) {
  const data = new Map();
  return {
    set(key, value, ttlMs) {
      if (!Number.isFinite(ttlMs) || ttlMs < 0) throw new RangeError("Invalid TTL");
      data.set(key, { value, deadline: now() + ttlMs });
    },
    get(key) {
      const entry = data.get(key);
      if (!entry) return undefined;
      if (now() >= entry.deadline) { data.delete(key); return undefined; }
      return entry.value;
    }
  };
}

let time = 0;
const cache = ttlCache(() => time);
cache.set("a", 7, 10);
console.assert(cache.get("a") === 7);
time = 10;
console.assert(cache.get("a") === undefined);
```

**Diagram.**

```mermaid
flowchart LR
    N0["Store value and deadline"]
    N1["Compare clock on lookup"]
    N0 --> N1
    N2["Return fresh value or remove expired entry"]
    N1 --> N2
```

### 27. Implement `groupBy()`.

**P0**

**Answer.** Compute one group key per item and accumulate buckets in a Map. Map preserves key identity and per-bucket insertion order. An empty iterable produces an empty Map. Expected O(n) time and O(n) output space.

**Example.**

```js
function groupBy(items, keyOf) {
  const groups = new Map();
  for (const item of items) {
    const key = keyOf(item);
    if (!groups.has(key)) groups.set(key, []);
    groups.get(key).push(item);
  }
  return groups;
}

console.assert(groupBy(["aj", "bb", "ax"], text => text[0]).get("a").join() === "aj,ax");
```

**Diagram.**

```mermaid
flowchart LR
    N0["Derive group key"]
    N1["Find or create bucket"]
    N0 --> N1
    N2["Append item"]
    N1 --> N2
```

### 28. Remove duplicate objects from an array.

**P0**

**Answer.** Define duplication using a business key. This implementation retains the first occurrence and uses a Set to track seen IDs. Expected O(n) time and O(k) auxiliary space. Choose composite key semantics explicitly if one field is insufficient.

**Example.**

```js
function uniqueBy(items, keyOf) {
  const seen = new Set();
  return items.filter(item => {
    const key = keyOf(item);
    if (seen.has(key)) return false;
    seen.add(key);
    return true;
  });
}

const first = { id: 1, name: "first" };
console.assert(uniqueBy([first, { id: 1, name: "later" }], row => row.id)[0] === first);
```

**Diagram.**

```mermaid
flowchart LR
    N0["Compute business key"]
    N1["Check seen keys"]
    N0 --> N1
    N2["Retain first object for each key"]
    N1 --> N2
```

### 29. Merge arrays of objects using an ID.

**P0**

**Answer.** Index rows by ID and merge fields in input order. Later fields overwrite earlier fields with the same name, and the key's result position follows its first occurrence. Expected O(n) lookups plus copying proportional to the accumulated object sizes.

**Example.**

```js
function mergeById(left, right) {
  const rows = new Map();
  for (const collection of [left, right]) {
    for (const row of collection) rows.set(row.id, { ...rows.get(row.id), ...row });
  }
  return [...rows.values()];
}

const [row] = mergeById([{ id: 1, name: "Asha" }], [{ id: 1, active: true }]);
console.assert(row.name === "Asha" && row.active);
```

**Diagram.**

```mermaid
flowchart LR
    N0["Scan both arrays"]
    N1["Merge each row with its indexed ID"]
    N0 --> N1
    N2["Return records in first-seen order"]
    N1 --> N2
```

### 30. Convert a flat array into a hierarchical tree.

**P0**

**Answer.** Create nodes before linking so parents can appear anywhere in the input. This implementation expects unique IDs, existing parent IDs and an acyclic forest. It rejects duplicates, missing parents and cycles. Expected O(n) time and O(n) space.

**Example.**

```js
function toForest(rows) {
  const nodes = new Map();
  for (const row of rows) {
    if (nodes.has(row.id)) throw Error("Duplicate ID");
    nodes.set(row.id, { ...row, children: [] });
  }
  const roots = [];
  for (const node of nodes.values()) {
    if (node.parentId === null) roots.push(node);
    else {
      const parent = nodes.get(node.parentId);
      if (!parent) throw Error("Missing parent");
      parent.children.push(node);
    }
  }
  const queue = [...roots];
  for (let i = 0; i < queue.length; i++) {
    for (const child of queue[i].children) queue.push(child);
  }
  if (queue.length !== nodes.size) throw Error("Parent cycle");
  return roots;
}

const forest = toForest([{ id: 2, parentId: 1 }, { id: 1, parentId: null }]);
console.assert(forest[0].children[0].id === 2);
```

**Diagram.**

```mermaid
flowchart LR
    N0["Index all nodes"]
    N1["Link parents and children"]
    N0 --> N1
    N2["Verify all nodes are reachable from roots"]
    N1 --> N2
```

### 31. Convert a tree into a flat array.

**P1**

**Answer.** Use iterative depth-first traversal to emit flat records in preorder. Preserve sibling order by pushing children in reverse order. This accepts an acyclic forest with child arrays. O(n) time and O(n) worst-case space, including results.

**Example.**

```js
function flattenForest(roots) {
  const output = [];
  const stack = roots.slice().reverse().map(node => ({ node, parentId: null }));
  while (stack.length) {
    const { node, parentId } = stack.pop();
    const { children, ...fields } = node;
    output.push({ ...fields, parentId });
    for (let index = children.length - 1; index >= 0; index--) {
      stack.push({ node: children[index], parentId: node.id });
    }
  }
  return output;
}

const rows = flattenForest([{ id: 1, children: [{ id: 2, children: [] }] }]);
console.assert(rows[1].parentId === 1);
```

**Diagram.**

```mermaid
flowchart LR
    N0["Push roots in reverse order"]
    N1["Emit current node with parent ID"]
    N0 --> N1
    N2["Push children in reverse order"]
    N1 --> N2
```

### 32. Sort objects using multiple properties.

**P0**

**Answer.** Compare fields in priority order. Apply the secondary comparator only when the primary ties. This example orders numeric scores descending and names ascending using an English collator. Copy the input first. Typical comparison sort cost is O(n log n) comparisons.

**Example.**

```js
const collator = new Intl.Collator("en");
function sortPeople(rows) {
  return [...rows].sort((left, right) =>
    right.score - left.score || collator.compare(left.name, right.name)
  );
}

const rows = [{ name: "Zoe", score: 3 }, { name: "Asha", score: 3 }];
console.assert(sortPeople(rows)[0].name === "Asha" && rows[0].name === "Zoe");
```

**Diagram.**

```mermaid
flowchart LR
    N0["Compare scores"]
    N1["Break ties by name"]
    N0 --> N1
    N2["Return sorted copy"]
    N1 --> N2
```

### 33. Implement a task scheduler.

**P1**

**Answer.** This scheduler runs tasks FIFO with a single active task. Remove settled tasks from the queue, and isolate rejection so later jobs still run. Promise chaining gives O(1) enqueue work and O(n) retained pending jobs.

**Example.**

```js
function scheduler() {
  let tail = Promise.resolve();
  return job => {
    const result = tail.then(job);
    tail = result.catch(() => {});
    return result;
  };
}

const schedule = scheduler();
const failed = schedule(() => { throw Error("first"); });
const next = schedule(() => 2);
Promise.all([failed.catch(error => error.message), next])
  .then(values => console.assert(values.join() === "first,2"));
```

**Diagram.**

```mermaid
flowchart LR
    N0["Queue job after current tail"]
    N1["Return individual result to caller"]
    N0 --> N1
    N2["Recover internal tail after failure"]
    N1 --> N2
```

### 34. Implement a basic rate limiter.

**P0**

**Answer.** Use a fixed window for a simple per-key limit. Derive window identity from a monotonic clock. This permits bursts across a boundary and needs expiry or bounded keys in long-lived services. Expected O(1) work per request and O(k) state for tracked keys.

**Example.**

```js
function fixedWindow(limit, windowMs, now = () => performance.now()) {
  if (!Number.isInteger(limit) || limit < 1 || !(windowMs > 0)) throw new RangeError("Invalid window");
  const buckets = new Map();
  return key => {
    const window = Math.floor(now() / windowMs);
    let bucket = buckets.get(key);
    if (!bucket || bucket.window !== window) {
      bucket = { window, count: 0 };
      buckets.set(key, bucket);
    }
    if (bucket.count >= limit) return false;
    bucket.count++;
    return true;
  };
}

let time = 0;
const allow = fixedWindow(1, 10, () => time);
console.assert(allow("a") && !allow("a") && allow("b"));
time = 10;
console.assert(allow("a"));
```

**Diagram.**

```mermaid
flowchart LR
    N0["Identify window by time"]
    N1["Check per-key count"]
    N0 --> N1
    N2["Increment if allowed"]
    N1 --> N2
```

### 35. Implement publish-subscribe.

**P1**

**Answer.** A local pub/sub registry decouples producers and consumers by topic. This async variant snapshots subscribers and returns each delivery outcome. It provides no durable delivery, and concurrent publications can interleave. O(k) work to dispatch to k subscribers.

**Example.**

```js
function pubSub() {
  const topics = new Map();
  return {
    subscribe(topic, receive) {
      const subscriptions = topics.get(topic) ?? new Map();
      const id = Symbol();
      subscriptions.set(id, receive);
      topics.set(topic, subscriptions);
      return () => {
        subscriptions.delete(id);
        if (!subscriptions.size && topics.get(topic) === subscriptions) topics.delete(topic);
      };
    },
    publish(topic, value) {
      const receivers = [...(topics.get(topic)?.values() ?? [])];
      return Promise.allSettled(receivers.map(async receive => receive(value)));
    }
  };
}

const bus = pubSub();
const unsubscribe = bus.subscribe("orders", value => value.id);
bus.publish("orders", { id: 7 }).then(([outcome]) => console.assert(outcome.value === 7));
unsubscribe();
```

**Diagram.**

```mermaid
flowchart LR
    N0["Subscribe independently by topic"]
    N1["Publish to topic"]
    N0 --> N1
    N2["Collect subscriber outcomes"]
    N1 --> N2
```

### 36. Implement function composition and piping.

**P1**

**Answer.** Pipe applies unary functions left to right. Compose applies them right to left. With no functions, both return the input unchanged. O(k) calls and O(1) accumulator state after construction.

**Example.**

```js
const pipe = (...functions) => input =>
  functions.reduce((value, transform) => transform(value), input);
const compose = (...functions) => pipe(...functions.reverse());

const add = n => n + 1;
const double = n => n * 2;
console.assert(pipe(add, double)(3) === 8);
console.assert(compose(add, double)(3) === 7);
```

**Diagram.**

```mermaid
flowchart LR
    N0["Take input"]
    N1["Apply functions in selected order"]
    N0 --> N1
    N2["Return the final value"]
    N1 --> N2
```

### 37. Implement chunked batch processing.

**P0**

**Answer.** Read an array in bounded slices and await each batch before proceeding. Reject invalid sizes. A failure stops later batches, so persistent writes may need idempotency and resumable offsets. O(n) traversal and O(batchSize) extra slice space.

**Example.**

```js
async function processBatches(items, size, process) {
  if (!Number.isInteger(size) || size < 1) throw new RangeError("Invalid batch size");
  for (let offset = 0; offset < items.length; offset += size) {
    await process(items.slice(offset, offset + size), offset);
  }
}

const sizes = [];
processBatches([1, 2, 3, 4, 5], 2, batch => sizes.push(batch.length))
  .then(() => console.assert(sizes.join() === "2,2,1"));
```

**Diagram.**

```mermaid
flowchart LR
    N0["Take next slice"]
    N1["Await batch processing"]
    N0 --> N1
    N2["Advance offset"]
    N1 --> N2
```

### 38. Implement a singleton.

**P1**

**Answer.** Export one initialized instance from a module when one instance per module evaluation is appropriate. It is shared by importers in the same module graph, with separate instances possible across processes, workers or distinct module resolutions. Prefer explicit dependencies when isolation matters.

**Example.**

```js
// metrics.mjs
class Metrics {
  #counts = new Map();
  increment(name) {
    const count = (this.#counts.get(name) ?? 0) + 1;
    this.#counts.set(name, count);
    return count;
  }
}
export const metrics = new Metrics();

// Import { metrics } from "./metrics.mjs" in both consumers.
console.assert(metrics.increment("requests") === 1);
```

**Diagram.**

```mermaid
flowchart LR
    N0["Evaluate module"]
    N1["Construct shared instance"]
    N0 --> N1
    N2["Importers receive same exported value"]
    N1 --> N2
```

### 39. Implement a simplified Promise class.

**P2**

**Answer.** Keep the settlement state, subscribers and settled value on the instance. Call the executor synchronously, run reactions as microtasks, and resolve each child from its handler’s return value. The first call to resolve or reject locks the outcome even if it adopts a still-pending thenable. This implementation covers these core instance semantics; native static combinators, subclass species and host rejection reporting are outside the exercise.

**Example.**

```js
class MiniPromise {
  #state = "pending";
  #value;
  #subscribers = [];

  constructor(executor) {
    if (typeof executor !== "function") throw new TypeError("Expected executor");
    let locked = false;
    const resolve = value => {
      if (locked) return;
      locked = true;
      this.#adopt(value);
    };
    const reject = reason => {
      if (locked) return;
      locked = true;
      this.#settle("rejected", reason);
    };
    try { executor(resolve, reject); } catch (error) { reject(error); }
  }

  #adopt(value) {
    if (value === this) {
      this.#settle("rejected", new TypeError("Self-resolution"));
      return;
    }
    if (value !== null && (typeof value === "object" || typeof value === "function")) {
      let then;
      try { then = value.then; }
      catch (error) { this.#settle("rejected", error); return; }
      if (typeof then === "function") {
        queueMicrotask(() => {
          let called = false;
          try {
            then.call(value, next => {
              if (!called) { called = true; this.#adopt(next); }
            }, error => {
              if (!called) { called = true; this.#settle("rejected", error); }
            });
          } catch (error) {
            if (!called) this.#settle("rejected", error);
          }
        });
        return;
      }
    }
    this.#settle("fulfilled", value);
  }

  #settle(state, value) {
    this.#state = state;
    this.#value = value;
    for (const run of this.#subscribers) queueMicrotask(run);
    this.#subscribers = [];
  }

  then(onValue, onError) {
    return new MiniPromise((resolve, reject) => {
      const run = () => {
        const fulfilled = this.#state === "fulfilled";
        const handler = fulfilled ? onValue : onError;
        if (typeof handler !== "function") {
          (fulfilled ? resolve : reject)(this.#value);
          return;
        }
        try { resolve(handler(this.#value)); } catch (error) { reject(error); }
      };
      if (this.#state === "pending") this.#subscribers.push(run);
      else queueMicrotask(run);
    });
  }

  catch(handler) { return this.then(undefined, handler); }
}

const events = [];
new MiniPromise(resolve => resolve(2))
  .then(value => { events.push(value); return { then: done => done(value * 3) }; })
  .then(value => console.assert(value === 6 && events.join() === "sync,2"));
events.push("sync");
```

**Diagram.**

```mermaid
flowchart LR
    A["Executor resolves with thenable"] --> B["Lock outcome; wait for thenable"]
    B --> C["Settle and queue subscribers"]
    C --> D["Each handler determines its child promise"]
```

**Interviewer follow-up.** Why have both a lock and a pending state? If resolve adopts a pending promise and the executor immediately calls reject, the outer promise must still follow the adopted promise. A pending-state check alone would let the second call win.

### 40. Deduplicate simultaneous API requests.

**P1**

**Answer.** Store one in-flight promise per request key. Attach cleanup to both outcomes so a failure can be retried. Include all response-affecting inputs such as tenant and filters in the key. Lookup is expected O(1), and memory scales with simultaneous unique requests.

**Example.**

```js
function dedupe(run) {
  const pending = new Map();
  return key => {
    if (!pending.has(key)) {
      const promise = Promise.resolve().then(() => run(key)).finally(() => pending.delete(key));
      pending.set(key, promise);
    }
    return pending.get(key);
  };
}

let calls = 0;
const load = dedupe(async key => { calls++; return key; });
const first = load("orders");
const second = load("orders");
console.assert(first === second);
Promise.all([first, second]).then(() => console.assert(calls === 1));
```

**Diagram.**

```mermaid
flowchart LR
    N0["Check in-flight key"]
    N1["Start one request or share existing promise"]
    N0 --> N1
    N2["Remove entry at settlement"]
    N1 --> N2
```
