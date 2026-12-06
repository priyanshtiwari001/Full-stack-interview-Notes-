# AI Full-Stack Engineer — Complete Interview Question Bank & Roadmap

**Target:** 4–6 years of experience · ₹20 LPA+ · International MNCs and product companies  
**Primary roles:** AI Full-Stack Engineer, Applied AI Engineer, Backend Engineer — AI Platform  
**Approach:** Milestone-based preparation, without a daily or monthly schedule.

## How to use this bank

- **P0:** Must prepare.
- **P1:** Important for experienced developers.
- **P2:** Optional or company-specific.
- **Practical:** Implement independently, test edge cases and explain trade-offs.
- Self-assessment: L0 = new; L1 = familiar; L2 = explain without notes; L3 = implement; L4 = troubleshoot and justify trade-offs.

This is a comprehensive role-oriented study syllabus, not a guarantee of interview selection. Priorities are recommendations, not measured interview frequencies. Check version-specific documentation where relevant. Start with existing strengths and do not relearn topics already at L3–L4.

## Contents

1. [JavaScript](#1-javascript)
2. [TypeScript](#2-typescript)
3. [Practical JavaScript coding](#3-practical-javascript-coding)
4. [HTML, CSS and browser fundamentals](#4-html-css-and-browser-fundamentals)
5. [React.js](#5-reactjs)
6. [Next.js](#6-nextjs)
7. [Node.js](#7-nodejs)
8. [Express.js and REST APIs](#8-expressjs-and-rest-apis)
9. [PostgreSQL and SQL](#9-postgresql-and-sql)
10. [DSA and problem-solving](#10-dsa-and-problem-solving)
11. [Networking and web fundamentals](#11-networking-and-web-fundamentals)
12. [Authentication and security](#12-authentication-and-security)
13. [Redis and caching](#13-redis-and-caching)
14. [Message queues and event-driven systems](#14-message-queues-and-event-driven-systems)
15. [Low-level design and design patterns](#15-low-level-design-and-design-patterns)
16. [High-level system design](#16-high-level-system-design)
17. [Microservices and backend architecture](#17-microservices-and-backend-architecture)
18. [Testing](#18-testing)
19. [Git, Linux, Docker, AWS and CI/CD](#19-git-linux-docker-aws-and-cicd)
20. [Production scenarios](#20-production-scenarios)
21. [Python](#21-python)
22. [FastAPI](#22-fastapi)
23. [AI, ML and LLM fundamentals](#23-ai-ml-and-llm-fundamentals)
24. [LLM application development](#24-llm-application-development)
25. [Embeddings, vector databases and RAG](#25-embeddings-vector-databases-and-rag)
26. [Agents, LangChain, LangGraph and MCP](#26-agents-langchain-langgraph-and-mcp)
27. [AI evaluation, security and LLMOps](#27-ai-evaluation-security-and-llmops)
28. [Project-based interviews](#28-project-based-interviews)
29. [Behavioral and managerial interviews](#29-behavioral-and-managerial-interviews)
30. [Complete roadmap](#30-complete-roadmap)
31. [Top 30 priorities](#31-top-30-priorities)
32. [Learning resources and target roles](#32-learning-resources-and-target-roles)

---

# PART A — Core full-stack engineering

## 1. JavaScript

**Key topics:** closures, scope, hoisting, event loop, promises, prototypes, `this`, memory management and object manipulation.

### P0 — Must prepare

- [ ] What are the different JavaScript data types?
- [ ] What is the difference between primitive and reference values?
- [ ] Is JavaScript pass-by-value or pass-by-reference?
- [ ] What is the difference between `var`, `let` and `const`?
- [ ] What is lexical scope?
- [ ] What is hoisting?
- [ ] What is the temporal dead zone?
- [ ] What is an execution context?
- [ ] How does the call stack work?
- [ ] What is a closure? Explain a real-world use case.
- [ ] What is the difference between `undefined`, `null` and undeclared?
- [ ] What is the difference between `==` and `===`?
- [ ] How does type coercion work?
- [ ] What are truthy and falsy values?
- [ ] How does the `this` keyword work?
- [ ] What is the difference between arrow functions and regular functions?
- [ ] Explain `call`, `apply` and `bind`.
- [ ] What are first-class functions?
- [ ] What are higher-order functions?
- [ ] What is function currying?
- [ ] What is a pure function?
- [ ] Explain shallow copy and deep copy.
- [ ] What is the difference between spread and rest operators?
- [ ] Explain `map`, `filter`, `reduce`, `find` and `forEach`.
- [ ] What is the difference between `Map`, `Set`, arrays and objects?
- [ ] What is a prototype?
- [ ] How does prototype inheritance work?
- [ ] How does JavaScript implement classes?
- [ ] What is synchronous and asynchronous programming?
- [ ] Explain the JavaScript event loop.
- [ ] What is the difference between microtasks and tasks (macrotasks)?
- [ ] How do promises work?
- [ ] What are the states of a promise?
- [ ] Explain promise chaining and error propagation.
- [ ] How does `async/await` work?
- [ ] Explain `Promise.all`, `allSettled`, `race` and `any`.
- [ ] What is the difference between debouncing and throttling?
- [ ] What is the difference between CommonJS and ES modules?
- [ ] How does garbage collection work?
- [ ] What causes memory leaks in JavaScript?

### P1 — Experienced level

- [ ] What happens when an async function throws an exception?
- [ ] How do you cancel an asynchronous request?
- [ ] How do you limit concurrent asynchronous operations?
- [ ] What happens when the microtask queue continuously receives new tasks?
- [ ] How can closures contribute to memory leaks?
- [ ] What is the difference between mutable and immutable objects?
- [ ] Explain `Object.freeze`, `Object.seal` and `Object.preventExtensions`.
- [ ] What are property descriptors?
- [ ] What is the difference between `WeakMap` and `Map`?
- [ ] How do iterators and generators work?
- [ ] What are race conditions in asynchronous JavaScript?
- [ ] What is optional chaining and nullish coalescing?
- [ ] How do circular references affect object cloning and serialization?
- [ ] How do you optimize operations on very large arrays?
- [ ] Why does an asynchronous operation sometimes still block execution?
- [ ] How do dynamic imports work?
- [ ] How does event delegation work?
- [ ] How would you debug a memory leak?

### P2 — Optional

- [ ] Symbols and well-known symbols.
- [ ] Proxy and Reflect APIs.
- [ ] WeakRef and FinalizationRegistry.
- [ ] Advanced generator-based workflows.
- [ ] JavaScript engine optimization and JIT compilation.
- [ ] SharedArrayBuffer and Atomics.

**Completion:** Predict asynchronous code output, explain internals, and implement common utilities independently.

## 2. TypeScript

### P0 — Must prepare

- [ ] What is TypeScript, and why is it used?
- [ ] What is the difference between JavaScript and TypeScript?
- [ ] What is static type checking?
- [ ] What is the difference between `type` and `interface`?
- [ ] What is the difference between `any`, `unknown` and `never`?
- [ ] What is type inference?
- [ ] What is type assertion?
- [ ] What are union and intersection types?
- [ ] What is type narrowing?
- [ ] What are type guards?
- [ ] What are generics?
- [ ] How do generic constraints work?
- [ ] What are optional and readonly properties?
- [ ] Explain `keyof` and `typeof` in TypeScript.
- [ ] What are enums and literal types?
- [ ] What are utility types?
- [ ] Explain `Partial`, `Required`, `Pick`, `Omit`, `Record` and `Readonly`.
- [ ] What is a discriminated union?
- [ ] What is strict mode in TypeScript?
- [ ] Why does TypeScript not provide runtime validation?

### P1 — Experienced level

- [ ] What are mapped types?
- [ ] What are conditional types?
- [ ] What is structural typing?
- [ ] What are function overloads?
- [ ] What are declaration files?
- [ ] How do you type asynchronous functions and API responses?
- [ ] What does the `satisfies` operator do?
- [ ] How do you create reusable generic React components?
- [ ] How do you share types between frontend and backend?
- [ ] How do you validate external API responses using Zod or similar libraries?

### Practical assignments

- [ ] Generic API response type.
- [ ] Type-safe Express middleware.
- [ ] Reusable pagination interface.
- [ ] Generic React table component.
- [ ] Runtime-validated request schema.

## 3. Practical JavaScript coding

- [ ] P0 — Implement `Array.map()`.
- [ ] P0 — Implement `Array.filter()`.
- [ ] P0 — Implement `Array.reduce()`.
- [ ] P0 — Implement `Function.bind()`.
- [ ] P1 — Implement `call()` and `apply()`.
- [ ] P0 — Flatten a nested array.
- [ ] P0 — Flatten a nested object.
- [ ] P1 — Unflatten an object.
- [ ] P0 — Implement deep cloning.
- [ ] P0 — Compare two nested objects.
- [ ] P0 — Implement debounce.
- [ ] P0 — Implement throttle.
- [ ] P0 — Implement currying.
- [ ] P0 — Implement memoization.
- [ ] P0 — Implement `Promise.all()`.
- [ ] P0 — Implement `Promise.allSettled()`.
- [ ] P1 — Implement `Promise.race()`.
- [ ] P1 — Implement `Promise.any()`.
- [ ] P0 — Execute promises sequentially.
- [ ] P0 — Execute promises concurrently with a limit.
- [ ] P0 — Implement retry with exponential backoff.
- [ ] P0 — Implement a promise timeout.
- [ ] P1 — Implement cancellable asynchronous operations.
- [ ] P0 — Implement an EventEmitter.
- [ ] P0 — Implement an LRU cache.
- [ ] P0 — Implement an in-memory cache with TTL.
- [ ] P0 — Implement `groupBy()`.
- [ ] P0 — Remove duplicate objects from an array.
- [ ] P0 — Merge arrays of objects using an ID.
- [ ] P0 — Convert a flat array into a hierarchical tree.
- [ ] P1 — Convert a tree into a flat array.
- [ ] P0 — Sort objects using multiple properties.
- [ ] P1 — Implement a task scheduler.
- [ ] P0 — Implement a basic rate limiter.
- [ ] P1 — Implement publish-subscribe.
- [ ] P1 — Implement function composition and piping.
- [ ] P0 — Implement chunked batch processing.
- [ ] P1 — Implement a singleton.
- [ ] P2 — Implement a simplified Promise class.
- [ ] P1 — Deduplicate simultaneous API requests.

For every solution, explain edge cases, errors, complexity and tests.

## 4. HTML, CSS and browser fundamentals

### P0/P1 — Important

- [ ] What is semantic HTML?
- [ ] What is the difference between DOM and BOM?
- [ ] How does the browser render a web page?
- [ ] Explain the critical rendering path.
- [ ] What is the difference between reflow and repaint?
- [ ] What is event bubbling and capturing?
- [ ] What is event delegation?
- [ ] What is the difference between `preventDefault` and `stopPropagation`?
- [ ] Explain cookies, localStorage, sessionStorage and IndexedDB.
- [ ] What is the CSS box model?
- [ ] Explain Flexbox and Grid.
- [ ] What is CSS specificity?
- [ ] What are relative, absolute, fixed and sticky positioning?
- [ ] What is responsive design?
- [ ] How do you optimize frontend performance?
- [ ] What are Core Web Vitals?
- [ ] What is accessibility? How do ARIA and keyboard navigation help?
- [ ] What is lazy loading?
- [ ] What is the difference between `async` and `defer` scripts?
- [ ] How does browser caching work?

### Practical assignments

- [ ] Responsive dashboard.
- [ ] Accessible modal.
- [ ] Dropdown with keyboard navigation.
- [ ] Virtualized table.
- [ ] Responsive AI chat interface.

## 5. React.js

**Key topics:** hooks, reconciliation, rendering, state management, performance, asynchronous data fetching and component architecture.

### P0 — Must prepare

- [ ] What is React?
- [ ] What is JSX?
- [ ] What is the virtual DOM?
- [ ] How does reconciliation work?
- [ ] What is the difference between props and state?
- [ ] What causes a React component to re-render?
- [ ] What is the importance of keys?
- [ ] What are controlled and uncontrolled components?
- [ ] What are functional and class components?
- [ ] What are hooks?
- [ ] What are the rules of hooks?
- [ ] How does `useState` work?
- [ ] Why are state updates scheduled and batched?
- [ ] How does `useEffect` work?
- [ ] How does the dependency array work?
- [ ] What is an effect cleanup function?
- [ ] What is a stale closure?
- [ ] What is `useRef`?
- [ ] What is the difference between `useRef` and `useState`?
- [ ] What is `useMemo`?
- [ ] What is `useCallback`?
- [ ] What is `React.memo`?
- [ ] What is the difference between these three memoization techniques?
- [ ] What is prop drilling?
- [ ] How does Context API work?
- [ ] What is `useReducer`?
- [ ] What are custom hooks?
- [ ] What is state lifting?
- [ ] What is component composition?
- [ ] What are error boundaries?
- [ ] What is React Suspense?
- [ ] What is code splitting?
- [ ] What is lazy loading in React?
- [ ] What is React Strict Mode?
- [ ] What is the difference between client state and server state?

### P1 — Experienced level

- [ ] How does React Fiber work at a conceptual level?
- [ ] How does automatic batching work?
- [ ] Explain render and commit phases.
- [ ] How do you identify unnecessary re-renders?
- [ ] When can memoization reduce performance?
- [ ] What causes an infinite `useEffect` loop?
- [ ] How do you handle race conditions in data fetching?
- [ ] How do you cancel requests when a component unmounts?
- [ ] What is Redux Toolkit?
- [ ] When should you use Redux, Zustand or Context?
- [ ] What is TanStack Query (React Query)?
- [ ] How do optimistic updates work?
- [ ] How do you design reusable component libraries?
- [ ] What is list virtualization?
- [ ] What are `useTransition` and `useDeferredValue`?
- [ ] What are React portals?
- [ ] How do you test custom hooks and components?
- [ ] How do you implement authentication in React?
- [ ] How would you design a large-scale React application?
- [ ] How would you handle streamed AI responses efficiently?
- [ ] How do React Actions and optimistic state APIs help with mutations?

### Machine coding

- [ ] P0 — Search with debouncing.
- [ ] P0 — Pagination.
- [ ] P0 — Infinite scrolling.
- [ ] P0 — Todo application with filtering.
- [ ] P0 — Reusable modal.
- [ ] P0 — Autocomplete search.
- [ ] P0 — Shopping cart.
- [ ] P0 — Custom `useFetch` hook.
- [ ] P0 — Custom `useDebounce` hook.
- [ ] P0 — Data table with sorting and filtering.
- [ ] P0 — Form validation.
- [ ] P1 — Nested comments.
- [ ] P1 — File explorer.
- [ ] P1 — Kanban board.
- [ ] P1 — Multi-step form.
- [ ] P1 — Toast notification system.
- [ ] P0 — Streaming AI chat interface.

P2: deep Fiber source-code internals, legacy lifecycle methods and advanced animation libraries.

## 6. Next.js

Prepare App Router primarily; understand Pages Router for legacy projects. Caching and rendering behavior depend on version.

### P0 — Must prepare

- [ ] What is Next.js, and how is it different from React?
- [ ] What is client-side rendering?
- [ ] What is server-side rendering?
- [ ] What is static site generation?
- [ ] What is incremental static regeneration?
- [ ] When should you choose CSR, SSR, SSG or ISR?
- [ ] What is hydration?
- [ ] What causes hydration mismatch errors?
- [ ] What is the App Router?
- [ ] What is the difference between App Router and Pages Router?
- [ ] How does file-based routing work?
- [ ] Explain layouts, pages and nested routes.
- [ ] What are dynamic routes?
- [ ] What are React Server Components?
- [ ] What are Client Components?
- [ ] What does the `use client` directive mean?
- [ ] What are Server Functions and Server Actions?
- [ ] What are Route Handlers?
- [ ] How does data fetching work in Server Components?
- [ ] How does caching work in Next.js?
- [ ] How do revalidation and cache invalidation work?
- [ ] How do loading and error boundaries work?
- [ ] How does streaming work?
- [ ] How do you implement authentication and authorization?
- [ ] How do you manage environment variables?

### P1 — Experienced level

- [ ] How do you prevent exposing server secrets to the client?
- [ ] What are middleware/proxy request-handling conventions?
- [ ] How does Next.js optimize images and fonts?
- [ ] How do metadata and SEO work?
- [ ] How do you prevent request waterfalls?
- [ ] How do you handle dynamic and static rendering together?
- [ ] How do you deploy a Next.js application?
- [ ] What is the difference between Edge and Node.js runtimes?
- [ ] When should you use a separate Express backend instead of Next.js Route Handlers?
- [ ] How would you implement streaming AI chat in Next.js?
- [ ] How would you design a multi-tenant Next.js application?
- [ ] How do you handle authentication across Server Components and Route Handlers?

**Practical:** Build an authenticated dashboard with server-rendered data, client interactivity, protected routes, cache invalidation and streaming.

---

# PART B — Backend engineering

## 7. Node.js

**Key topics:** event loop, libuv, thread pool, streams, buffers, concurrency, worker threads, memory management and scalability.

### P0 — Must prepare

- [ ] What is Node.js?
- [ ] How does Node.js work internally?
- [ ] What is the V8 engine?
- [ ] What is libuv?
- [ ] Is Node.js single-threaded or multithreaded?
- [ ] How does Node.js handle concurrent requests?
- [ ] Explain the Node.js event loop and its phases.
- [ ] What is non-blocking I/O?
- [ ] What is the difference between blocking and non-blocking operations?
- [ ] How does the libuv thread pool work?
- [ ] Which operations use the thread pool?
- [ ] What is the difference between `setTimeout`, `setImmediate` and `process.nextTick`?
- [ ] How are promises scheduled in Node.js?
- [ ] What is an EventEmitter?
- [ ] What are buffers?
- [ ] What are streams?
- [ ] Explain readable, writable, duplex and transform streams.
- [ ] What is stream backpressure?
- [ ] What is the difference between `pipe()` and `pipeline()`?
- [ ] What is the difference between `fs.readFile()` and `fs.createReadStream()`?
- [ ] Explain CommonJS and ES modules.
- [ ] How does module caching work?
- [ ] What is the difference between dependencies and devDependencies?
- [ ] What is the purpose of package-lock.json?
- [ ] How does semantic versioning work?
- [ ] What is the difference between `npm install` and `npm ci`?
- [ ] How do you manage environment variables?
- [ ] How do you handle asynchronous errors?
- [ ] What are uncaught exceptions and unhandled rejections?
- [ ] What are worker threads?
- [ ] What are child processes?
- [ ] What is clustering?
- [ ] What is the difference between clustering and worker threads?
- [ ] How do you scale a Node.js application?
- [ ] How do you manage database connection pools?

### P1 — Experienced level

- [ ] Why is Node.js not ideal for certain CPU-intensive tasks?
- [ ] How do you prevent blocking the event loop?
- [ ] How do you detect event loop lag?
- [ ] What is graceful shutdown?
- [ ] How do you handle SIGTERM and SIGINT?
- [ ] How do you identify memory leaks?
- [ ] What is the difference between heap memory and stack memory?
- [ ] What are heap snapshots?
- [ ] What is CPU profiling?
- [ ] How does garbage collection affect performance?
- [ ] What is AsyncLocalStorage?
- [ ] How do you track a request across asynchronous operations?
- [ ] How do you handle millions of records without exhausting memory?
- [ ] How would you optimize a Node.js API experiencing high latency?
- [ ] How do you implement background processing?
- [ ] How do you handle backpressure in an API?
- [ ] How do you prevent resource exhaustion?
- [ ] How do you handle large file uploads?
- [ ] How do you manage WebSocket connections across multiple instances?
- [ ] How do you prevent a third-party API failure from crashing your service?

### Practical assignments

- [ ] Process a large CSV using streams.
- [ ] Create an EventEmitter-based notification service.
- [ ] Offload a CPU-intensive operation to a worker thread.
- [ ] Implement graceful shutdown and database cleanup.
- [ ] Build a concurrent background task processor.
- [ ] Profile an intentionally slow application.

P2: native C++ addons, V8 source code and deep libuv internals.

## 8. Express.js and REST APIs

### P0 — Must prepare

- [ ] What is Express.js?
- [ ] How does Express middleware work?
- [ ] Explain the Express request-response lifecycle.
- [ ] What is the difference between `app.use()` and `app.get()`?
- [ ] What is the purpose of `next()`?
- [ ] What are application-level and router-level middleware?
- [ ] What is error-handling middleware?
- [ ] How do you handle asynchronous errors in Express?
- [ ] What is the difference between Express 4 and Express 5 error handling?
- [ ] What is the difference between route parameters and query parameters?
- [ ] What is REST?
- [ ] What are the principles of REST APIs?
- [ ] What is the difference between PUT, PATCH and POST?
- [ ] What are safe and idempotent HTTP methods?
- [ ] Explain HTTP status codes.
- [ ] How do you validate request data?
- [ ] How do you implement centralized error handling?
- [ ] How do you implement authentication middleware?
- [ ] How do you implement role-based authorization?
- [ ] What is CORS?
- [ ] How do you prevent SQL injection?
- [ ] How do you implement pagination?
- [ ] What is offset-based versus cursor-based pagination?
- [ ] How do you implement filtering and sorting?
- [ ] How do you implement rate limiting?
- [ ] How do you structure a large Express application?
- [ ] What is the controller-service-repository pattern?
- [ ] What is dependency injection?
- [ ] How do you implement API versioning?
- [ ] How do you document APIs using OpenAPI?

### P1 — Experienced level

- [ ] How do you prevent duplicate API requests from creating duplicate records?
- [ ] How do you implement idempotency keys?
- [ ] How do you secure public-facing APIs?
- [ ] How do you implement webhooks?
- [ ] How do you verify webhook signatures?
- [ ] How do you implement file uploading and downloading?
- [ ] What is content negotiation?
- [ ] How do you compress API responses?
- [ ] How do you implement request tracing?
- [ ] How do you implement integration tests?
- [ ] How do you handle slow clients and request timeouts?
- [ ] When should you use REST, GraphQL or gRPC?
- [ ] How do you implement bulk operations?
- [ ] How do you support backward compatibility?
- [ ] How do you design APIs for multi-tenant applications?

**Practical:** Production REST API with controller/service/repository layers, PostgreSQL, access and refresh tokens, RBAC, Zod or Joi validation, centralized errors, cursor and offset pagination, rate limits, secure headers, parameterized queries, OpenAPI, tests, structured logs, request IDs and Docker.

## 9. PostgreSQL and SQL

### P0 — SQL fundamentals

- [ ] What is the difference between SQL and NoSQL?
- [ ] What is a relational database?
- [ ] What are primary and foreign keys?
- [ ] What are candidate, composite and unique keys?
- [ ] What are database constraints?
- [ ] What is normalization?
- [ ] Explain 1NF, 2NF and 3NF.
- [ ] What is denormalization?
- [ ] What is the difference between INNER, LEFT, RIGHT and FULL JOIN?
- [ ] What is a CROSS JOIN?
- [ ] What is a SELF JOIN?
- [ ] What is the difference between WHERE and HAVING?
- [ ] What is the difference between GROUP BY and ORDER BY?
- [ ] What is the difference between UNION and UNION ALL?
- [ ] What is a subquery?
- [ ] What is a correlated subquery?
- [ ] What is the difference between IN and EXISTS?
- [ ] What is the difference between DELETE, TRUNCATE and DROP?
- [ ] What are aggregate functions?
- [ ] What is a CTE?
- [ ] What is a recursive CTE?
- [ ] What are window functions?
- [ ] Explain ROW_NUMBER, RANK and DENSE_RANK.
- [ ] What is a database view?
- [ ] What is a materialized view?

### P0 — Indexing and performance

- [ ] What is an index?
- [ ] How does an index improve query performance?
- [ ] How does a B-tree index work?
- [ ] What is a composite index?
- [ ] Why does the column order in a composite index matter?
- [ ] What is a unique index?
- [ ] What is a partial index?
- [ ] What is an expression index?
- [ ] What is an index-only scan?
- [ ] What is a sequential scan?
- [ ] What is the difference between B-tree, Hash, GIN, GiST and BRIN indexes?
- [ ] What is `EXPLAIN`?
- [ ] What is `EXPLAIN ANALYZE`?
- [ ] Why might PostgreSQL not use an existing index?
- [ ] How do indexes affect INSERT and UPDATE operations?
- [ ] How do you optimize slow queries?
- [ ] What is the N+1 query problem?
- [ ] How do you optimize pagination for millions of records?
- [ ] How does PostgreSQL choose a query execution plan?
- [ ] What is database connection pooling?

### P0 — Transactions and concurrency

- [ ] What is a database transaction?
- [ ] Explain ACID properties.
- [ ] What is a transaction isolation level?
- [ ] What are dirty reads, non-repeatable reads and phantom reads?
- [ ] How do PostgreSQL's isolation levels behave?
- [ ] What is MVCC?
- [ ] What is optimistic locking?
- [ ] What is pessimistic locking?
- [ ] What is `SELECT FOR UPDATE`?
- [ ] What is a deadlock?
- [ ] How do you detect and prevent deadlocks?
- [ ] What are savepoints?
- [ ] What is a race condition at the database level?
- [ ] How would you prevent two users from purchasing the same remaining item?
- [ ] How do you maintain consistency across multiple database updates?

### P1 — Advanced PostgreSQL

- [ ] What is WAL (Write-Ahead Logging)?
- [ ] What are VACUUM and AUTOVACUUM?
- [ ] What is table bloat?
- [ ] What is database replication?
- [ ] What is the difference between synchronous and asynchronous replication?
- [ ] What is database partitioning?
- [ ] What is the difference between partitioning and sharding?
- [ ] What are JSON and JSONB?
- [ ] When should you use JSONB rather than separate relational tables?
- [ ] What are database triggers?
- [ ] What is the difference between functions and stored procedures?
- [ ] How do you perform zero-downtime database migrations?
- [ ] What is PgBouncer?
- [ ] How do you perform backup and recovery?
- [ ] What is the difference between Prisma, Sequelize and raw SQL?
- [ ] When should you avoid an ORM?
- [ ] How do you implement UPSERT using `ON CONFLICT`?
- [ ] How do you monitor database performance?
- [ ] What is row-level security?
- [ ] What is pgvector?

### Practical SQL questions

- [ ] Find the second-highest salary.
- [ ] Find the Nth-highest distinct salary.
- [ ] Find duplicate records.
- [ ] Delete duplicates while retaining one record.
- [ ] Find employees earning more than their managers.
- [ ] Find the highest-paid employee in every department.
- [ ] Find the top three salaries per department.
- [ ] Find customers who never placed an order.
- [ ] Find users who placed more than five orders.
- [ ] Calculate monthly sales.
- [ ] Calculate cumulative revenue.
- [ ] Calculate a moving average.
- [ ] Find consecutive login dates.
- [ ] Find the latest order for every customer.
- [ ] Find products that have never been sold.
- [ ] Calculate month-over-month revenue growth.
- [ ] Rank employees within each department.
- [ ] Fetch hierarchical employee-manager relationships.
- [ ] Find overlapping bookings.
- [ ] Calculate customer retention.
- [ ] Calculate total order value per customer.
- [ ] Find missing dates in a data series.
- [ ] Fetch paginated records using cursor pagination.
- [ ] Optimize a slow JOIN query.
- [ ] Implement an atomic account balance transfer.
- [ ] Implement concurrent inventory updates safely.
- [ ] Design indexes for a large orders table.
- [ ] Implement nearest-neighbor vector search using pgvector.

P2: database extension development and storage-engine source code.

---

# PART C — Coding and problem-solving

## 10. DSA and problem-solving

Use JavaScript. Learn Big-O, time and space complexity, recursion, sorting, arrays, strings, hash maps, linked lists, stacks, queues, trees and graphs. Solve the starting problem, then solve variations independently.

| Pattern | Start with | Additional practice | Priority |
|---|---|---|---|
| Array traversal | Best Time to Buy and Sell Stock | Maximum Subarray; Move Zeroes | P0 |
| Hash map | Two Sum | Group Anagrams; Valid Anagram | P0 |
| Hash set | Contains Duplicate | Longest Consecutive Sequence | P0 |
| Two pointers | Valid Palindrome | 3Sum; Container With Most Water | P0 |
| Fixed sliding window | Maximum Average Subarray I | Find All Anagrams in a String | P0 |
| Variable sliding window | Longest Substring Without Repeating Characters | Minimum Size Subarray Sum | P0 |
| Prefix sum | Range Sum Query – Immutable | Subarray Sum Equals K | P0 |
| Binary search | Binary Search | Search in Rotated Sorted Array | P0 |
| Binary search on answer | Koko Eating Bananas | Capacity to Ship Packages Within D Days | P1 |
| Stack | Valid Parentheses | Min Stack; Evaluate Reverse Polish Notation | P0 |
| Monotonic stack | Daily Temperatures | Next Greater Element I | P1 |
| Queue | Implement Queue Using Stacks | Number of Recent Calls | P1 |
| Fast and slow pointers | Linked List Cycle | Middle of the Linked List; Happy Number | P0 |
| Linked list reversal | Reverse Linked List | Merge Two Sorted Lists | P0 |
| Linked list manipulation | Remove Nth Node From End | Intersection of Two Linked Lists | P1 |
| Sorting | Sort Colors | Merge Sorted Array | P0 |
| Merge intervals | Merge Intervals | Insert Interval; Non-overlapping Intervals | P0 |
| Matrix traversal | Spiral Matrix | Rotate Image; Set Matrix Zeroes | P1 |
| Tree DFS | Maximum Depth of Binary Tree | Diameter of Binary Tree; Invert Binary Tree | P0 |
| Tree BFS | Binary Tree Level Order Traversal | Binary Tree Right Side View | P0 |
| Binary search tree | Validate Binary Search Tree | Kth Smallest Element in a BST | P1 |
| Tree recursion | Same Tree | Balanced Binary Tree; Lowest Common Ancestor | P1 |
| Heap / priority queue | Top K Frequent Elements | Kth Largest Element in an Array | P0 |
| Backtracking | Subsets | Permutations; Combination Sum | P1 |
| Graph DFS | Number of Islands | Max Area of Island | P1 |
| Graph BFS | Rotting Oranges | Flood Fill | P1 |
| Topological sorting | Course Schedule | Course Schedule II | P1 |
| Greedy | Jump Game | Gas Station | P1 |
| 1D dynamic programming | Climbing Stairs | House Robber; Coin Change | P1 |
| 2D dynamic programming | Unique Paths | Longest Common Subsequence | P2 |
| Trie | Implement Trie | Design Add and Search Words | P2 |
| Union find | Redundant Connection | Number of Provinces | P2 |
| Bit manipulation | Single Number | Counting Bits | P2 |
| Shortest path | Network Delay Time | Path With Minimum Effort | P2 |

### Pattern recognition

| Clue | Candidate pattern |
|---|---|
| Pair with a target value | Hash map / two pointers |
| Longest or shortest contiguous substring | Sliding window, when constraints permit |
| Sum of contiguous subarray | Prefix sum |
| Sorted array or monotonic search space | Binary search |
| Matching brackets or nested structures | Stack |
| Next greater or smaller element | Monotonic stack |
| Detect a linked-list cycle | Fast and slow pointers |
| Overlapping meetings or ranges | Merge intervals |
| Top K or changing priorities | Heap |
| Tree levels or shortest unweighted path | BFS |
| Explore all combinations | Backtracking |
| Repeated overlapping subproblems | Dynamic programming |

These clues are not rigid rules. Not every contiguous subarray problem supports sliding windows.

### Learning sequence

- [ ] Arrays, strings and hash maps.
- [ ] Two pointers and sliding window.
- [ ] Prefix sum and binary search.
- [ ] Stacks and queues.
- [ ] Linked lists and intervals.
- [ ] Trees, BFS and DFS.
- [ ] Heaps and graphs.
- [ ] Basic recursion, backtracking, greedy and dynamic programming.

For algorithm-heavy employers, deepen P1 and company-specific problems. Hard DSA is optional initially. Practice: [LeetCode](https://leetcode.com/problemset/) and [NeetCode](https://neetcode.io/roadmap).

---

# PART D — Architecture and experienced engineering

## 11. Networking and web fundamentals

### P0 — Important

- [ ] What happens when you enter a URL in the browser?
- [ ] How does DNS resolution work?
- [ ] What is an IP address?
- [ ] What is the difference between TCP and UDP?
- [ ] What is the TCP three-way handshake?
- [ ] What is HTTP?
- [ ] What is the difference between HTTP and HTTPS?
- [ ] How does TLS work?
- [ ] What is the difference between HTTP/1.1, HTTP/2 and HTTP/3?
- [ ] What is a persistent HTTP connection?
- [ ] What are HTTP request and response headers?
- [ ] What is a proxy?
- [ ] What is a reverse proxy?
- [ ] What is a load balancer?
- [ ] What is a CDN?
- [ ] What is the difference between polling and long polling?
- [ ] What are WebSockets?
- [ ] What are Server-Sent Events?
- [ ] When should you choose WebSockets over SSE?
- [ ] What is a network timeout?
- [ ] What is latency versus throughput?
- [ ] What are cookies and their security attributes?
- [ ] How do Cache-Control, ETag and conditional requests work?
- [ ] What is DNS load balancing?
- [ ] How does Nginx work as a reverse proxy?

AI-specific priority: SSE and HTTP streaming.

## 12. Authentication and security

### P0 — Must prepare

- [ ] What is authentication versus authorization?
- [ ] What is session-based authentication?
- [ ] What is token-based authentication?
- [ ] What is a JWT?
- [ ] What are the components of a JWT?
- [ ] Is a JWT encrypted or signed?
- [ ] What is the difference between access and refresh tokens?
- [ ] How does refresh-token rotation work?
- [ ] How do you revoke JWT-based sessions?
- [ ] Where should authentication tokens be stored?
- [ ] What is password hashing?
- [ ] What is salting?
- [ ] What is bcrypt versus Argon2?
- [ ] What is the difference between hashing and encryption?
- [ ] What is symmetric versus asymmetric encryption?
- [ ] What is OAuth 2.0?
- [ ] What is OpenID Connect?
- [ ] What is the authorization-code flow with PKCE?
- [ ] What is single sign-on?
- [ ] What is RBAC?
- [ ] What is ABAC?
- [ ] What is SQL injection?
- [ ] What is cross-site scripting (XSS)?
- [ ] What is cross-site request forgery (CSRF)?
- [ ] What is server-side request forgery (SSRF)?
- [ ] What is CORS, and what security does it provide?
- [ ] What is Content Security Policy?
- [ ] What is broken object-level authorization?
- [ ] What is input validation?
- [ ] How do you secure file uploads?

### P1 — Experienced level

- [ ] How do you implement multi-factor authentication?
- [ ] How do you secure secrets and API keys?
- [ ] How do you prevent brute-force login attempts?
- [ ] How do you implement account lockout safely?
- [ ] How do you secure service-to-service communication?
- [ ] What is the principle of least privilege?
- [ ] How do you implement tenant isolation?
- [ ] How do you protect sensitive user data in logs?
- [ ] How do you rotate application secrets?
- [ ] How do you audit user actions?
- [ ] How do you prevent insecure direct object references?
- [ ] How do you secure dependencies and prevent supply-chain risks?

**Practical:** Signup, login, token rotation, logout, password reset, RBAC, audit logging and integration tests. Reference: [OWASP Top 10](https://owasp.org/www-project-top-ten/).

## 13. Redis and caching

### P0 — Must prepare

- [ ] What is Redis?
- [ ] Why is Redis fast?
- [ ] What data structures does Redis support?
- [ ] What is the difference between Redis and PostgreSQL?
- [ ] What is caching?
- [ ] What is cache-aside?
- [ ] What is write-through caching?
- [ ] What is write-behind caching?
- [ ] What is write-around caching?
- [ ] What is TTL?
- [ ] What is cache invalidation?
- [ ] What is a cache hit and cache miss?
- [ ] What is a cache hit ratio?
- [ ] What is LRU versus LFU eviction?
- [ ] What is a cache stampede?
- [ ] What is a cache penetration problem?
- [ ] How do you prevent simultaneous cache expiration?
- [ ] How do you implement distributed rate limiting?
- [ ] How do you store sessions in Redis?
- [ ] How do you implement cache invalidation after a database update?

### P1 — Experienced level

- [ ] What is Redis Pub/Sub?
- [ ] What is the difference between Pub/Sub and Redis Streams?
- [ ] What are RDB and AOF persistence?
- [ ] What is Redis replication?
- [ ] What is Redis Sentinel?
- [ ] What is Redis Cluster?
- [ ] How do Redis transactions and Lua scripts work?
- [ ] What are distributed locks and their limitations?
- [ ] What happens when Redis becomes unavailable?
- [ ] How do you handle stale cache data?
- [ ] How do you avoid caching sensitive information?
- [ ] How do you monitor Redis memory usage?

### Practical

- [ ] Cache-aside.
- [ ] Redis-backed rate limiter.
- [ ] Session management.
- [ ] Cache stampede protection.
- [ ] Database fallback when Redis fails.

## 14. Message queues and event-driven systems

Start with BullMQ and Redis; understand RabbitMQ and Kafka conceptually before mastering additional brokers.

### P0 — Important

- [ ] What is a message queue?
- [ ] Why do we use asynchronous background jobs?
- [ ] What are producers and consumers?
- [ ] What is the difference between a queue and a publish-subscribe system?
- [ ] What is a message broker?
- [ ] What is message acknowledgment?
- [ ] What happens when a consumer crashes while processing a message?
- [ ] What is a dead-letter queue?
- [ ] How do message retries work?
- [ ] What is exponential backoff with jitter?
- [ ] What is a poison message?
- [ ] What is message idempotency?
- [ ] What is at-most-once delivery?
- [ ] What is at-least-once delivery?
- [ ] What does exactly-once processing mean, and what are its limitations?
- [ ] How do you handle duplicate messages?
- [ ] How do you preserve ordering?
- [ ] What is the transactional outbox pattern?
- [ ] How do you scale queue consumers?
- [ ] What is backpressure in message processing?

### P1 — Advanced

- [ ] What is the difference between Kafka and RabbitMQ?
- [ ] What are Kafka topics and partitions?
- [ ] What are consumer groups?
- [ ] What are offsets?
- [ ] What is event replay?
- [ ] How do you implement delayed and scheduled jobs?
- [ ] How do you monitor queue lag?
- [ ] How do you handle failed background jobs?
- [ ] How do you version event schemas?
- [ ] What is event-driven architecture versus request-response architecture?

**Practical:** Queue uploaded documents, process them in workers, retry failures and track job status. Reuse this for RAG ingestion.

## 15. Low-level design and design patterns

### P0 — Object-oriented design

- [ ] What is encapsulation?
- [ ] What is abstraction?
- [ ] What is inheritance?
- [ ] What is polymorphism?
- [ ] What is composition versus inheritance?
- [ ] What are SOLID principles?
- [ ] Explain the Single Responsibility Principle.
- [ ] Explain the Open/Closed Principle.
- [ ] Explain the Liskov Substitution Principle.
- [ ] Explain Interface Segregation.
- [ ] Explain Dependency Inversion.
- [ ] What is dependency injection?
- [ ] What is tight coupling versus loose coupling?
- [ ] What is cohesion?
- [ ] What is separation of concerns?
- [ ] What are DRY, KISS and YAGNI?

### Design patterns

| Pattern | Interview question / use case | Priority |
|---|---|---|
| Singleton | Manage a single shared service instance? | P0 |
| Factory | Create different payment providers? | P0 |
| Strategy | Switch between pricing strategies? | P0 |
| Observer | Notify subscribers of state changes? | P0 |
| Adapter | Integrate incompatible provider APIs? | P0 |
| Repository | Separate data access and business logic? | P0 |
| Dependency injection | Make services testable and interchangeable? | P0 |
| Decorator | Add logging or caching to existing functions? | P1 |
| Facade | Simplify access to complex services? | P1 |
| Builder | Construct complex objects? | P1 |
| Command | Encapsulate operations as objects? | P1 |
| State | Model an order lifecycle? | P1 |
| Chain of responsibility | How does middleware processing work? | P1 |
| Abstract factory | Create families of related objects? | P2 |
| Template method | Define reusable processing steps? | P2 |

### Practical LLD (TypeScript)

- [ ] P0 — Design a notification service.
- [ ] P0 — Design a parking lot.
- [ ] P0 — Design a shopping cart.
- [ ] P0 — Design an order management system.
- [ ] P0 — Design an LRU cache.
- [ ] P0 — Design a rate limiter.
- [ ] P0 — Design a payment processing module.
- [ ] P1 — Design a logging framework.
- [ ] P1 — Design a file storage system.
- [ ] P1 — Design a meeting room booking system.
- [ ] P1 — Design a library management system.
- [ ] P1 — Design a movie ticket booking system.
- [ ] P0 — Design an extensible LLM provider interface.
- [ ] P1 — Design an AI tool execution framework.

## 16. High-level system design

### P0 — Fundamentals

- [ ] What is scalability?
- [ ] What is horizontal versus vertical scaling?
- [ ] What is availability?
- [ ] What is reliability?
- [ ] What is fault tolerance?
- [ ] What is latency versus throughput?
- [ ] What is a single point of failure?
- [ ] What is load balancing?
- [ ] What are common load-balancing algorithms?
- [ ] What is stateless versus stateful architecture?
- [ ] What is database replication?
- [ ] What is database sharding?
- [ ] What is consistent hashing?
- [ ] What is the CAP theorem?
- [ ] What is strong consistency?
- [ ] What is eventual consistency?
- [ ] What is the PACELC theorem?
- [ ] What is a distributed system?
- [ ] What is a distributed transaction?
- [ ] What are distributed locks?
- [ ] What is an API gateway?
- [ ] What is a CDN?
- [ ] What is object storage?
- [ ] What is data partitioning?
- [ ] What is a database read replica?
- [ ] What is a read-heavy versus write-heavy system?
- [ ] How do you choose between SQL and NoSQL?
- [ ] How do you estimate storage requirements?
- [ ] How do you estimate requests per second?
- [ ] How do you identify and eliminate system bottlenecks?

### P1 — Experienced level

- [ ] What are SLI, SLO and SLA?
- [ ] What is redundancy?
- [ ] What are RPO and RTO?
- [ ] What is disaster recovery?
- [ ] What is geographical replication?
- [ ] What is leader-follower replication?
- [ ] What is quorum-based consistency?
- [ ] What is a hot partition?
- [ ] How do you implement distributed rate limiting?
- [ ] What is a Snowflake-style ID generator?
- [ ] How do you design an audit logging system?
- [ ] What is graceful degradation?
- [ ] How do you handle cascading failures?
- [ ] How do you manage data consistency across services?
- [ ] How do you design for traffic spikes?
- [ ] How do you design multi-tenant systems?
- [ ] How do you choose between synchronous and asynchronous communication?
- [ ] How do you design a resilient third-party integration?

### HLD practice

| Design problem | Concepts covered | Priority |
|---|---|---|
| URL shortener | Caching, database design, unique IDs | P0 |
| Rate limiter | Redis, atomic operations, distributed systems | P0 |
| Notification service | Queues, retries, multiple channels | P0 |
| E-commerce platform | Inventory, orders, transactions | P0 |
| Payment system | Idempotency, consistency, failure handling | P0 |
| File upload service | Object storage, CDN, background workers | P0 |
| Real-time chat | WebSockets, persistence, messaging | P0 |
| Job scheduler | Queues, workers, scheduling | P1 |
| Logging system | Data ingestion, indexing, observability | P1 |
| Search autocomplete | Indexing, caching, tries | P1 |
| News feed | Fan-out, ranking, pagination | P1 |
| Video streaming | CDN, object storage, transcoding | P2 |
| Ride-booking platform | Location, matching, distributed state | P2 |
| AI document assistant | RAG, vector search, LLM APIs | P0 |
| Multi-tenant AI chatbot | Security, scaling, cost management | P0 |
| AI agent platform | Tool execution, queues, approvals | P1 |
| LLM API gateway | Model routing, caching, quotas | P1 |

### System design interview framework

1. Clarify functional and non-functional requirements.
2. Estimate users, requests, traffic and storage.
3. Design APIs, contracts and operations.
4. Design database schema, indexes and access patterns.
5. Draw architecture: services, databases, caches and queues.
6. Identify bottlenecks, traffic and expensive operations.
7. Handle failures: retries, fallbacks, replication and monitoring.
8. Explain trade-offs and why the design fits requirements.

Do not introduce infrastructure before establishing why it is necessary.

## 17. Microservices and backend architecture

### P0 — Must prepare

- [ ] What is monolithic architecture?
- [ ] What is a modular monolith?
- [ ] What is microservices architecture?
- [ ] What is the difference between monolith and microservices?
- [ ] When should you avoid microservices?
- [ ] How do you define service boundaries?
- [ ] What is a bounded context?
- [ ] What is an API gateway?
- [ ] What is service discovery?
- [ ] How do microservices communicate?
- [ ] What is synchronous versus asynchronous communication?
- [ ] What is REST versus gRPC?
- [ ] Should microservices share a database?
- [ ] How do you implement authentication across services?
- [ ] What is a circuit breaker?
- [ ] What is a retry pattern?
- [ ] What is the bulkhead pattern?
- [ ] What is the timeout pattern?
- [ ] What is the Saga pattern?
- [ ] What is choreography versus orchestration?
- [ ] What is the transactional outbox pattern?
- [ ] What is eventual consistency?
- [ ] How do you maintain idempotency?
- [ ] How do you implement distributed tracing?
- [ ] How do you prevent cascading service failures?

### P1 — Experienced level

- [ ] What is Domain-Driven Design?
- [ ] What is clean architecture?
- [ ] What is hexagonal architecture?
- [ ] What is CQRS?
- [ ] What is event sourcing?
- [ ] What is the strangler-fig migration pattern?
- [ ] How do you migrate a monolith into microservices?
- [ ] What is a backend-for-frontend architecture?
- [ ] How do you version APIs and events across services?
- [ ] How do you perform contract testing?
- [ ] How do you handle distributed configuration?
- [ ] How do you handle compensating transactions?
- [ ] How do you deploy services independently?
- [ ] How do you manage shared business logic?
- [ ] How do you prevent retry storms?

P2: service mesh internals, advanced event sourcing, distributed consensus and Kubernetes operators.

---

# PART E — Production engineering

## 18. Testing

### P0/P1 — Important

- [ ] What is unit testing?
- [ ] What is integration testing?
- [ ] What is end-to-end testing?
- [ ] What is regression testing?
- [ ] What is smoke testing?
- [ ] What is the testing pyramid?
- [ ] What is Test-Driven Development?
- [ ] What is the difference between mocks, stubs, spies and fakes?
- [ ] How do you test asynchronous functions?
- [ ] How do you test Express APIs?
- [ ] What is Jest?
- [ ] What is Vitest?
- [ ] What is Supertest?
- [ ] What is React Testing Library?
- [ ] What is Playwright?
- [ ] How do you test React components?
- [ ] How do you test database transactions?
- [ ] How do you test authentication middleware?
- [ ] How do you test a failed third-party API?
- [ ] What is test coverage?
- [ ] Why does 100% coverage not guarantee reliable software?
- [ ] What is contract testing?
- [ ] How do you reduce flaky tests?
- [ ] How do you test WebSocket or streaming APIs?
- [ ] How do you integrate tests into CI/CD?
- [ ] How do you test non-deterministic AI responses?

Tools: Vitest or Jest, Supertest, React Testing Library, Playwright.

## 19. Git, Linux, Docker, AWS and CI/CD

### Git

- [ ] What is the difference between Git and GitHub?
- [ ] What is the difference between `git fetch` and `git pull`?
- [ ] What is the difference between merge and rebase?
- [ ] What is a fast-forward merge?
- [ ] What are divergent branches?
- [ ] What is cherry-picking?
- [ ] What is the difference between reset and revert?
- [ ] Explain soft, mixed and hard reset.
- [ ] What is Git stash?
- [ ] What is reflog?
- [ ] How do you resolve merge conflicts?
- [ ] What is a detached HEAD?
- [ ] How do you recover a deleted commit?
- [ ] What is a squash merge?
- [ ] What is force-with-lease?
- [ ] What is trunk-based development versus GitFlow?
- [ ] How do you manage releases and hotfixes?

### Linux

- [ ] How do you check CPU and memory utilization?
- [ ] How do you find a process using a particular port?
- [ ] How do you inspect application logs?
- [ ] What are file permissions?
- [ ] What are environment variables?
- [ ] What are SIGTERM and SIGKILL?
- [ ] How do you monitor disk space?
- [ ] What are pipes and redirection?
- [ ] What is SSH?
- [ ] What are cron jobs?
- [ ] How do you debug network connectivity?
- [ ] How do you troubleshoot a crashed process?

Commands: `ps`, `top`, `htop`, `free`, `df`, `du`, `grep`, `tail`, `curl`, `ss`, `chmod`, `journalctl`, `kill`.

### Docker

- [ ] What is Docker?
- [ ] What is the difference between containers and virtual machines?
- [ ] What is a Docker image?
- [ ] What is a container?
- [ ] What is a Dockerfile?
- [ ] What is the difference between CMD and ENTRYPOINT?
- [ ] What is the difference between COPY and ADD?
- [ ] What are Docker volumes?
- [ ] What is Docker networking?
- [ ] What is Docker Compose?
- [ ] What is a multi-stage Docker build?
- [ ] How does Docker layer caching work?
- [ ] How do you reduce Docker image size?
- [ ] How do you pass environment variables securely?
- [ ] How do you persist PostgreSQL data in Docker?
- [ ] How do you configure container health checks?
- [ ] How do you debug a crashing container?
- [ ] How do you handle container resource limits?
- [ ] Why should containers avoid running as root?
- [ ] How do you deploy a multi-container application?

### AWS

| AWS service | Questions / topics to prepare | Priority |
|---|---|---|
| IAM | Users, roles, policies, least privilege | P0 |
| EC2 | Instances, security groups, deployment | P0 |
| S3 | Object storage, presigned URLs, permissions | P0 |
| RDS | Managed databases, backups, replicas, Multi-AZ | P0 |
| VPC | Public/private subnets, NAT and routing | P1 |
| ELB | Load balancing and health checks | P0 |
| Auto Scaling | Horizontal scaling and policies | P1 |
| CloudWatch | Logging, metrics and alerts | P0 |
| Lambda | Serverless execution and cold starts | P1 |
| ECS / Fargate | Container deployment | P1 |
| SQS | Queues, retries, visibility timeout | P1 |
| SNS | Publish-subscribe notifications | P1 |
| CloudFront | CDN and caching | P1 |
| Route 53 | DNS and routing | P1 |
| Secrets Manager | Secure application credentials | P0 |
| API Gateway | API routing, authorization and quotas | P1 |
| Bedrock | Managed foundation models and AI services | P1 |
| EKS | Managed Kubernetes fundamentals | P2 |

AWS first; learn Azure or GCP if a target role requires it.

### CI/CD

- [ ] What is continuous integration?
- [ ] What is continuous delivery versus continuous deployment?
- [ ] What is a build pipeline?
- [ ] How do GitHub Actions work?
- [ ] How do you run automated tests before deployment?
- [ ] What are deployment environments?
- [ ] What is blue-green deployment?
- [ ] What is canary deployment?
- [ ] What is rolling deployment?
- [ ] How do you implement rollback?
- [ ] How do you manage deployment secrets?
- [ ] How do you perform database migrations safely during deployment?
- [ ] How do you deploy without downtime?
- [ ] How do you scan dependencies and container images for vulnerabilities?
- [ ] What happens when a deployment succeeds but the application is unhealthy?

**Practical:** Deploy frontend, backend, PostgreSQL and Redis with Docker, automated tests, CI/CD, HTTPS, monitoring and a rollback procedure.

## 20. Production scenarios

| # | Scenario | Concepts being tested |
|---|---|---|
| 1 | API suddenly becomes slow | Logs, metrics, tracing |
| 2 | CPU utilization reaches 100% | Profiling, blocking operations |
| 3 | Memory usage keeps increasing | Heap snapshots, leaks |
| 4 | PostgreSQL queries take five seconds | EXPLAIN, indexes |
| 5 | Database connections are exhausted | Connection pooling |
| 6 | Two requests update the same record | Transactions, locking |
| 7 | Customers are charged twice | Idempotency |
| 8 | Inventory becomes negative | Atomic operations |
| 9 | Redis becomes unavailable | Fallback, resilience |
| 10 | Cache data is outdated | Invalidation |
| 11 | Thousands of requests encounter an empty cache | Stampede prevention |
| 12 | A queue processes the same message twice | Idempotent consumers |
| 13 | Worker crashes during processing | Acknowledgment, retries |
| 14 | Background jobs keep failing | DLQ, monitoring |
| 15 | Third-party API becomes unavailable | Circuit breaker, fallback |
| 16 | Third-party API responds slowly | Timeouts, backoff |
| 17 | Traffic increases tenfold | Scaling, load balancing |
| 18 | Application crashes after deployment | Rollback, health checks |
| 19 | Database migration locks a large table | Online migration strategies |
| 20 | One microservice failure affects others | Failure isolation |
| 21 | Large file upload exhausts memory | Streams, backpressure |
| 22 | Users report stale frontend data | Cache and state management |
| 23 | React page re-renders continuously | Effects, state dependencies |
| 24 | Frontend page loads very slowly | Rendering, network, profiling |
| 25 | Unauthorized user accesses another user's records | Authorization |
| 26 | Authentication token is stolen | Session revocation, security |
| 27 | API credentials appear in Git | Secret rotation, incident response |
| 28 | Logs contain sensitive customer data | Redaction, privacy |
| 29 | WebSocket connections disconnect frequently | Heartbeats, reconnection |
| 30 | Deployment must occur without downtime | Rolling deployment |
| 31 | Database primary crashes | Failover, recovery |
| 32 | System generates duplicate notifications | Deduplication |
| 33 | Application works locally but fails in production | Configuration, environments |
| 34 | Users experience failures but monitoring reports success | SLIs, business metrics |
| 35 | Scheduled job runs twice across instances | Distributed coordination |
| 36 | Customers complain about intermittent errors | Correlation IDs, tracing |
| 37 | New feature significantly increases infrastructure costs | Resource analysis |
| 38 | Production bug cannot be reproduced locally | Observability, regression tests |
| 39 | External provider changes its API contract | Validation, compatibility |
| 40 | Incorrect configuration is deployed | Incident handling, recovery |

For every scenario, answer: **Detection → Investigation → Root cause → Immediate mitigation → Permanent fix → Prevention.**

---

# PART F — AI engineering specialization

Focus on applied AI engineering: integrating models into secure, scalable and reliable applications, not training models from scratch.

## 21. Python

### P0 — Must prepare

- [ ] What is Python, and how is it different from JavaScript?
- [ ] What are Python's built-in data types?
- [ ] What is the difference between list, tuple, set and dictionary?
- [ ] What are mutable and immutable objects?
- [ ] How does slicing work?
- [ ] What is list comprehension?
- [ ] What is dictionary comprehension?
- [ ] What are `*args` and `**kwargs`?
- [ ] What are lambda functions?
- [ ] What is the difference between `is` and `==`?
- [ ] What is a shallow copy versus deep copy?
- [ ] How does exception handling work?
- [ ] What are decorators?
- [ ] What are generators?
- [ ] What are iterators?
- [ ] What is the `yield` keyword?
- [ ] What are modules and packages?
- [ ] What is a virtual environment?
- [ ] How does Python package management work?
- [ ] What are classes and objects?
- [ ] What is `self`?
- [ ] What is `__init__`?
- [ ] What are static methods and class methods?
- [ ] What are dataclasses?
- [ ] What are type hints?
- [ ] What are context managers?
- [ ] How does asynchronous programming work in Python?
- [ ] What is asyncio?
- [ ] What is the difference between threading and multiprocessing?
- [ ] What is the Global Interpreter Lock, and how do free-threaded Python builds affect it?

### P1 — Experienced level

- [ ] What is Pydantic?
- [ ] What are Python protocols and abstract base classes?
- [ ] What is method resolution order?
- [ ] How does Python garbage collection work?
- [ ] How do you handle concurrent HTTP requests using asyncio?
- [ ] How do you manage asynchronous task cancellation?
- [ ] What is pytest?
- [ ] How do you mock external API calls in Python?
- [ ] What are NumPy and Pandas?
- [ ] How do you structure a production Python application?
- [ ] How do you manage dependency versions using pyproject.toml and tools such as uv?
- [ ] How do you profile a slow Python application?

### Practical

- [ ] Asynchronous HTTP client.
- [ ] Retry decorator.
- [ ] File-processing utility.
- [ ] Document parser.
- [ ] Concurrent API caller.
- [ ] Typed LLM client.

P2: advanced metaclasses, CPython source code, scientific computing and complex Pandas operations.

## 22. FastAPI

### P0/P1 — Important

- [ ] What is FastAPI?
- [ ] What is the difference between FastAPI, Flask and Django?
- [ ] What is ASGI versus WSGI?
- [ ] What is Uvicorn?
- [ ] How does asynchronous request handling work?
- [ ] What is the difference between `def` and `async def` endpoints?
- [ ] What is Pydantic validation?
- [ ] How do request and response models work?
- [ ] How does dependency injection work in FastAPI?
- [ ] How do you implement middleware?
- [ ] How do you implement centralized error handling?
- [ ] How do you implement JWT authentication?
- [ ] How do you connect FastAPI to PostgreSQL?
- [ ] What is SQLAlchemy?
- [ ] What is Alembic?
- [ ] How do you implement background tasks?
- [ ] When should you use a separate queue instead of FastAPI background tasks?
- [ ] How do you implement file uploads?
- [ ] How do you stream LLM responses?
- [ ] How do you implement Server-Sent Events?
- [ ] How do you configure application lifespan events?
- [ ] How do you implement API tests?
- [ ] How do you generate OpenAPI documentation?
- [ ] How do you scale FastAPI applications?
- [ ] How do you deploy FastAPI using Docker?

**Practical:** Build a service that accepts a document, processes it, generates and stores embeddings, and offers a streaming question-answering API. FastAPI complements Node.js rather than replacing it.

## 23. AI, ML and LLM fundamentals

### P0 — AI and ML concepts

- [ ] What is artificial intelligence?
- [ ] What is machine learning?
- [ ] What is deep learning?
- [ ] What is generative AI?
- [ ] What is the difference between traditional ML and generative AI?
- [ ] What is supervised learning?
- [ ] What is unsupervised learning?
- [ ] What is reinforcement learning?
- [ ] What is model training versus inference?
- [ ] What is overfitting?
- [ ] What is underfitting?
- [ ] What are training, validation and test datasets?
- [ ] What is a neural network?
- [ ] What are model parameters?
- [ ] What is a foundation model?

### P0 — LLM fundamentals

- [ ] What is a Large Language Model?
- [ ] How does an LLM generate text?
- [ ] What is tokenization?
- [ ] What is a token?
- [ ] What is a context window?
- [ ] What is next-token prediction?
- [ ] What is a transformer?
- [ ] What is the attention mechanism?
- [ ] What is self-attention?
- [ ] What are positional representations?
- [ ] What is an autoregressive model?
- [ ] What is a decoder-only model?
- [ ] What is pretraining?
- [ ] What is instruction tuning?
- [ ] What is fine-tuning?
- [ ] What is temperature?
- [ ] What is top-p sampling?
- [ ] What is top-k sampling?
- [ ] What is an output token limit?
- [ ] Why can LLM responses be non-deterministic?
- [ ] What is hallucination?
- [ ] Why do LLMs hallucinate?
- [ ] What is a reasoning model?
- [ ] What is a multimodal model?
- [ ] How do you choose an LLM for a particular task?
- [ ] What is the difference between open-weight and proprietary models?
- [ ] What is the difference between using a hosted API and self-hosting a model?

### P1 — Additional concepts

- [ ] What is quantization?
- [ ] What is model distillation?
- [ ] What are LoRA and QLoRA?
- [ ] What is preference optimization?
- [ ] What is inference latency?
- [ ] What is time to first token?
- [ ] What is tokens-per-second throughput?
- [ ] What is a KV cache?
- [ ] What is context caching?
- [ ] What is context engineering?
- [ ] What is the difference between a small language model and a large language model?

P2: backpropagation mathematics, gradient descent derivations, transformers from scratch, GPU kernels, distributed training and advanced statistical learning theory.

## 24. LLM application development

### P0 — Must prepare

- [ ] How do you integrate an LLM API into an application?
- [ ] What are system, developer and user instructions?
- [ ] What is prompt engineering?
- [ ] What is zero-shot prompting?
- [ ] What is few-shot prompting?
- [ ] How do you design reliable prompts?
- [ ] How do you provide structured input to an LLM?
- [ ] What are structured outputs?
- [ ] How do you enforce JSON schema responses?
- [ ] How do you validate model-generated output?
- [ ] What is tool calling?
- [ ] What is the difference between tool calling and structured outputs?
- [ ] How do you maintain conversation history?
- [ ] What is conversation summarization?
- [ ] How do you handle long conversations exceeding context limits?
- [ ] What is context management?
- [ ] How do you implement streaming responses?
- [ ] How do you cancel a streaming response?
- [ ] How do you handle incomplete model responses?
- [ ] How do you handle API rate limits?
- [ ] How do you handle provider outages?
- [ ] How do you implement model fallback?
- [ ] How do you calculate token costs?
- [ ] How do you control token consumption?
- [ ] How do you optimize prompt length?
- [ ] How do you process multiple LLM requests concurrently?
- [ ] How do you implement response caching?
- [ ] How do you manage LLM API keys?
- [ ] How do you handle provider-specific differences?
- [ ] How do you choose between expensive and inexpensive models?
- [ ] How do you implement a model-provider abstraction layer?
- [ ] When should you avoid using an LLM?
- [ ] How do you ensure deterministic business logic is handled by normal code?
- [ ] How do you implement model output retries safely?
- [ ] How do you validate citations generated by an LLM?

### P1 — Advanced concepts

- [ ] What is a multi-model architecture?
- [ ] What is model routing?
- [ ] What is semantic caching?
- [ ] What is prompt versioning?
- [ ] What is batch inference?
- [ ] How do you implement multimodal input?
- [ ] How do you process image and document input?
- [ ] How do you build a speech-enabled AI assistant?
- [ ] What is the difference between prompt tuning and fine-tuning?
- [ ] When is fine-tuning preferable to prompting or retrieval?

### Practical AI coding

- [ ] Build a simple chatbot using an LLM API.
- [ ] Implement streaming responses.
- [ ] Implement persistent conversation history.
- [ ] Generate structured JSON from unstructured text.
- [ ] Validate model outputs using Zod or Pydantic.
- [ ] Build an AI document summarizer.
- [ ] Build an AI-powered classification API.
- [ ] Implement retry and timeout handling.
- [ ] Implement fallback between two LLM providers.
- [ ] Track per-request token usage and costs.
- [ ] Implement model selection based on request complexity.
- [ ] Build a conversation summarization strategy.
- [ ] Implement asynchronous batch processing.
- [ ] Build a provider-independent LLM interface.
- [ ] Implement cancellation of streamed AI responses.

Start in JavaScript/TypeScript, then implement selected services in Python.

## 25. Embeddings, vector databases and RAG

### Architecture

```mermaid
flowchart TD
    A[Documents] --> B[Parse and chunk]
    B --> C[Generate embeddings]
    C --> D[(PostgreSQL + pgvector)]
    E[User question] --> F[Query embedding]
    F --> G[Retrieve relevant chunks with access filters]
    D --> G
    G --> H[Optional reranking]
    H --> I[Combine context with prompt]
    I --> J[LLM generation]
    J --> K[Answer with source citations]
```

### P0 — Embeddings

- [ ] What is an embedding?
- [ ] Why are embeddings useful?
- [ ] What is semantic similarity?
- [ ] What are embedding dimensions?
- [ ] What is cosine similarity?
- [ ] What is Euclidean distance?
- [ ] What is dot-product similarity?
- [ ] What is the difference between keyword search and semantic search?
- [ ] How are documents converted into vectors?
- [ ] Why do embedding models need to be compatible between ingestion and retrieval?
- [ ] How do you select an embedding model?
- [ ] How do you store embeddings efficiently?
- [ ] How do you handle multilingual embeddings?
- [ ] How do you update embeddings when documents change?

### P0 — Vector databases

- [ ] What is a vector database?
- [ ] How is a vector database different from a traditional relational database?
- [ ] What is similarity search?
- [ ] What is nearest-neighbor search?
- [ ] What is approximate nearest-neighbor search?
- [ ] What is pgvector?
- [ ] What is HNSW?
- [ ] What is IVFFlat?
- [ ] What is the difference between HNSW and IVFFlat?
- [ ] What is metadata filtering?
- [ ] What is hybrid search?
- [ ] What is the difference between pgvector, Pinecone, Weaviate, Qdrant and Chroma?
- [ ] When should you use PostgreSQL with pgvector instead of a dedicated vector database?
- [ ] How do you scale a vector search system?
- [ ] How do you isolate documents belonging to different tenants?
- [ ] How do you delete and re-index vector data?

### P0 — RAG fundamentals

- [ ] What is Retrieval-Augmented Generation?
- [ ] Why is RAG used?
- [ ] What is the difference between RAG and fine-tuning?
- [ ] What is the difference between RAG and putting an entire document into the prompt?
- [ ] What are the stages of a RAG pipeline?
- [ ] What is document ingestion?
- [ ] What is chunking?
- [ ] What is chunk overlap?
- [ ] How do you determine an appropriate chunk size?
- [ ] What is recursive chunking?
- [ ] What is semantic chunking?
- [ ] What is top-K retrieval?
- [ ] What is reranking?
- [ ] How does a reranker improve retrieval?
- [ ] How do you generate source citations?
- [ ] How do you handle questions for which no relevant context exists?
- [ ] How do you reduce hallucinations in RAG?
- [ ] How do you handle large PDF documents?
- [ ] How do you process tables and scanned documents?
- [ ] How do you handle frequently changing documents?
- [ ] How do you prevent duplicate document ingestion?
- [ ] How do you evaluate retrieval quality?
- [ ] How do you evaluate the generated response?
- [ ] What are the limitations of RAG?

### P1 — Advanced RAG

- [ ] What is BM25?
- [ ] How do you combine keyword and vector search?
- [ ] What is Reciprocal Rank Fusion?
- [ ] What is query rewriting?
- [ ] What is multi-query retrieval?
- [ ] What is hypothetical document embedding (HyDE)?
- [ ] What is parent-child retrieval?
- [ ] What is contextual retrieval?
- [ ] What is query decomposition?
- [ ] What is agentic RAG?
- [ ] What is GraphRAG?
- [ ] What is hierarchical retrieval?
- [ ] How do you handle conflicting retrieved information?
- [ ] How do you optimize RAG latency?
- [ ] How do you measure retrieval recall?
- [ ] How do you prevent unauthorized document retrieval?
- [ ] How do you version your RAG pipeline?
- [ ] How do you evaluate a new embedding model before switching?

### Practical RAG assignments

- [ ] P0 — Generate embeddings.
- [ ] P0 — Store embeddings in pgvector.
- [ ] P0 — Perform semantic search.
- [ ] P0 — Build a document ingestion pipeline.
- [ ] P0 — Implement different chunking strategies.
- [ ] P0 — Build a PDF question-answering system.
- [ ] P0 — Generate citations linked to original documents.
- [ ] P0 — Implement tenant-aware retrieval.
- [ ] P0 — Implement incremental document updates.
- [ ] P1 — Implement hybrid search.
- [ ] P1 — Add a reranker.
- [ ] P0 — Evaluate chunking and retrieval strategies.
- [ ] P1 — Implement query rewriting.
- [ ] P1 — Build an agentic RAG workflow.

Start with PostgreSQL + pgvector to leverage existing database knowledge.

## 26. Agents, LangChain, LangGraph and MCP

### Architecture

```mermaid
flowchart TD
    A[User task] --> B[Agent or LLM]
    B --> C{Next permitted action?}
    C -->|Tool| D[Validate schema, permissions and limits]
    D --> E[Execute tool with approval if required]
    E --> F[Return tool result]
    F --> B
    C -->|Complete| G[Final response]
    C -->|Approval needed| H[Request human approval]
```

### P0 — Agent fundamentals

- [ ] What is an AI agent?
- [ ] What is agentic AI?
- [ ] What is the difference between a chatbot and an agent?
- [ ] What is the difference between an agent and a deterministic workflow?
- [ ] What is an agent loop?
- [ ] What is tool calling?
- [ ] What is the difference between function calling and direct API execution?
- [ ] How does an LLM decide which tool to call?
- [ ] How do you validate tool arguments?
- [ ] How do you provide tool results back to an LLM?
- [ ] What is agent state?
- [ ] What is short-term versus persistent memory?
- [ ] What is planning in an agent?
- [ ] What is the ReAct pattern?
- [ ] What is human-in-the-loop?
- [ ] When should an agent request user approval?
- [ ] How do you prevent infinite agent loops?
- [ ] How do you implement maximum tool-call limits?
- [ ] How do you manage tool failures?
- [ ] How do you prevent unauthorized tool usage?
- [ ] How do you handle long-running agent tasks?
- [ ] How do you make agent tool operations idempotent?
- [ ] How do you resume a failed agent workflow?
- [ ] When should you not use an agent?

### P1 — Agent orchestration

- [ ] What is LangChain?
- [ ] What is LangGraph?
- [ ] What is the difference between LangChain and LangGraph?
- [ ] What is a state graph?
- [ ] What are nodes and edges?
- [ ] What is conditional routing?
- [ ] What is checkpointing?
- [ ] What is durable execution?
- [ ] How do you implement interruption and resume?
- [ ] What is a supervisor agent?
- [ ] What is a multi-agent system?
- [ ] When should you use multiple agents?
- [ ] How do you control multi-agent communication?
- [ ] What is agent handoff?
- [ ] How do you evaluate agent performance?
- [ ] How do you design a predictable agent workflow?

### P0/P1 — Model Context Protocol (MCP)

- [ ] What is MCP?
- [ ] What problem does MCP solve?
- [ ] What is an MCP host?
- [ ] What is an MCP client?
- [ ] What is an MCP server?
- [ ] What are MCP tools?
- [ ] What are MCP resources?
- [ ] What are MCP prompts?
- [ ] What is the difference between MCP and provider-specific function calling?
- [ ] How does tool discovery work?
- [ ] What are stdio and Streamable HTTP transports?
- [ ] How do you create an MCP server?
- [ ] How do you connect an MCP client?
- [ ] How do you authenticate an MCP connection?
- [ ] How do you implement authorization for MCP tools?
- [ ] How do you secure an MCP server against untrusted inputs?
- [ ] How do you manage tool permissions?
- [ ] How do you handle sensitive tool results?
- [ ] What is the difference between MCP and agent-to-agent communication protocols?
- [ ] When should you use MCP instead of a normal REST integration?

### Practical

- [ ] Build an agent that searches documents, queries a read-only database and retrieves external API information.
- [ ] Add execution limits, retries, persistent state and human approval for consequential actions.
- [ ] Expose selected capabilities through an MCP server.

Learning order: direct LLM SDK → tool calling → controlled workflows → LangGraph → MCP → multi-agent systems.

## 27. AI evaluation, security and LLMOps

### P0 — Evaluation

- [ ] What is LLM evaluation?
- [ ] Why is traditional exact-match testing insufficient for many AI responses?
- [ ] What is a golden evaluation dataset?
- [ ] What is offline versus online evaluation?
- [ ] What is human evaluation?
- [ ] What is LLM-as-a-judge?
- [ ] What are the limitations of LLM judges?
- [ ] What is groundedness?
- [ ] What is faithfulness?
- [ ] What is answer relevance?
- [ ] What is context relevance?
- [ ] What is retrieval precision?
- [ ] What is retrieval recall?
- [ ] What is Recall@K?
- [ ] What are MRR and NDCG?
- [ ] How do you evaluate a RAG pipeline?
- [ ] How do you detect hallucinations?
- [ ] How do you evaluate citation correctness?
- [ ] How do you compare two prompts?
- [ ] How do you compare two models?
- [ ] How do you detect quality regressions?
- [ ] How do you evaluate agent task completion?
- [ ] How do you evaluate tool-selection accuracy?
- [ ] How do you build automated AI evaluation tests?

### P0 — Security

- [ ] What is prompt injection?
- [ ] What is direct versus indirect prompt injection?
- [ ] What is a jailbreak?
- [ ] What is sensitive data leakage?
- [ ] What is retrieval-based data leakage?
- [ ] How do you prevent unauthorized access to tenant documents?
- [ ] What is PII?
- [ ] How do you redact sensitive user information?
- [ ] How do you validate model-generated SQL?
- [ ] How do you safely execute AI-generated tool calls?
- [ ] Why should an LLM not be treated as an authorization mechanism?
- [ ] What are AI guardrails?
- [ ] Why are guardrails alone insufficient for security?
- [ ] How do you implement human approval?
- [ ] How do you prevent excessive agent autonomy?
- [ ] How do you protect LLM API credentials?
- [ ] How do you defend against malicious documents?
- [ ] What is insecure output handling?
- [ ] How do you prevent excessive token consumption?
- [ ] How do you audit AI-generated actions?

### P1 — LLMOps and observability

- [ ] What is LLMOps?
- [ ] What is prompt versioning?
- [ ] What is model versioning?
- [ ] What is evaluation-driven development?
- [ ] What is tracing in an AI workflow?
- [ ] What metrics should you track for an LLM application?
- [ ] How do you measure time to first token?
- [ ] How do you monitor model latency?
- [ ] How do you monitor token consumption and cost?
- [ ] How do you identify slow retrieval?
- [ ] How do you trace an agent's tool calls?
- [ ] What is model drift or behavior drift?
- [ ] How do you detect changes after a provider updates a model?
- [ ] What is an A/B test for AI systems?
- [ ] How do you roll back a problematic prompt or model?
- [ ] How do you implement per-user token budgets?
- [ ] How do you monitor cost per successful task?
- [ ] How do you maintain auditability in AI workflows?

### AI production scenarios

| Scenario | Expected knowledge |
|---|---|
| RAG retrieves correct documents but generates incorrect answers | Prompting, grounding, generation evaluation |
| Relevant documents are not retrieved | Chunking, embeddings, retrieval, reranking |
| Users receive other customers' private documents | Tenant isolation, authorization |
| Uploaded document contains malicious instructions | Indirect prompt injection defense |
| Agent repeatedly calls the same tool | Execution limits, state management |
| LLM generates invalid JSON | Structured outputs, validation |
| AI application latency exceeds limits | Tracing, retrieval and model optimization |
| LLM costs unexpectedly increase | Token tracking, quotas, routing |
| Model provider becomes unavailable | Fallback, circuit breaker |
| Agent executes an operation twice | Idempotency, execution tracking |
| New model produces worse answers | Evaluation, rollback |
| Model generates fabricated citations | Citation validation |
| Document ingestion fails halfway through | Retryable jobs, checkpointing |
| User uploads a very large PDF | Chunking, background processing |
| Agent attempts an unauthorized operation | Least privilege, approval enforcement |
| AI response contains sensitive information | Access controls, redaction, monitoring |

### Recommended AI tools

| Purpose | Starting tools |
|---|---|
| LLM integration | Official provider SDKs |
| JavaScript AI | Vercel AI SDK or direct SDK |
| Python AI | Python SDKs, Pydantic |
| RAG storage | PostgreSQL + pgvector |
| Agent orchestration | LangGraph |
| Evaluation | Custom harness, Ragas or DeepEval |
| Observability | Langfuse or OpenTelemetry-compatible tracing |
| Local model experimentation | Ollama |
| Background processing | BullMQ or Python task queue |
| Deployment | Docker and AWS |

Choose one tool per requirement initially.

---

# PART G — Project and behavioral interviews

## 28. Project-based interviews

Prepare using genuine professional projects, not just personal AI projects.

### Project explanation

- [ ] Explain your current project.
- [ ] What business problem does it solve?
- [ ] Who are the users?
- [ ] What is the architecture?
- [ ] What technology stack are you using?
- [ ] Why did you choose that stack?
- [ ] What are your responsibilities?
- [ ] Which features did you develop independently?
- [ ] What is the most complex feature you implemented?
- [ ] What is the most challenging problem you solved?
- [ ] How is the database designed?
- [ ] How do frontend and backend communicate?
- [ ] How is authentication implemented?
- [ ] How do you manage application state?
- [ ] How do you structure the codebase?

### Experienced-level project questions

- [ ] How many users does the application support?
- [ ] How much traffic does it handle?
- [ ] What is the response time of critical APIs?
- [ ] What performance improvements did you implement?
- [ ] How did you optimize database queries?
- [ ] What production incidents did you resolve?
- [ ] How is error handling implemented?
- [ ] How is monitoring implemented?
- [ ] What caching strategy do you use?
- [ ] How do you handle concurrent requests?
- [ ] How is the application deployed?
- [ ] How does your CI/CD pipeline work?
- [ ] How do you manage database migrations?
- [ ] What testing strategy do you follow?
- [ ] How do you ensure security?
- [ ] What technical debt exists in the project?
- [ ] How did you improve code quality?
- [ ] What architectural trade-offs did you make?
- [ ] How would you scale the application tenfold?
- [ ] What would you change if you rebuilt it?
- [ ] What technical decision did you make that initially failed?
- [ ] How did you handle third-party API failures?
- [ ] How do you ensure backward compatibility?
- [ ] How did your work impact the business?
- [ ] What parts of the system did you personally design and own?

### AI project questions

- [ ] Why did you choose RAG instead of fine-tuning?
- [ ] Why did you select your embedding model?
- [ ] How did you choose your chunking strategy?
- [ ] How did you evaluate retrieval quality?
- [ ] How did you evaluate model responses?
- [ ] How did you handle prompt injection?
- [ ] How did you implement tenant isolation?
- [ ] How did you manage token costs?
- [ ] How did you handle failed model requests?
- [ ] How did you monitor AI response latency?
- [ ] Why did you select pgvector?
- [ ] Why did you use Node.js or Python for particular services?
- [ ] What would happen if your application received thousands of simultaneous AI requests?
- [ ] How would you improve the system based on user feedback?
- [ ] What limitations does your AI application have?

## 29. Behavioral and managerial interviews

### P0 — Must prepare

- [ ] Tell me about yourself.
- [ ] Why are you looking for a job change?
- [ ] Why do you want to move into AI engineering?
- [ ] Why should we hire you?
- [ ] What are your strengths?
- [ ] What is an area you are working to improve?
- [ ] Explain a challenging technical problem you solved.
- [ ] Tell me about a production incident you handled.
- [ ] Tell me about a mistake you made.
- [ ] Describe a technical decision you regret.
- [ ] Describe a disagreement with a colleague.
- [ ] Tell me about a difficult deadline.
- [ ] Tell me about a time when requirements were unclear.
- [ ] Describe a situation where you took ownership.
- [ ] Tell me about a time you improved performance.
- [ ] Describe a time when you reduced technical debt.
- [ ] Tell me about a time you received critical feedback.
- [ ] Describe a situation where you challenged an existing decision.
- [ ] How do you prioritize competing tasks?
- [ ] How do you communicate technical decisions to non-technical stakeholders?
- [ ] How do you perform code reviews?
- [ ] How do you mentor junior developers?
- [ ] How do you handle pressure?
- [ ] How do you learn unfamiliar technologies?
- [ ] How do you ensure code quality?
- [ ] What do you do when you disagree with your manager?
- [ ] Describe a feature you owned from requirement to deployment.
- [ ] Tell me about a time you exceeded expectations.
- [ ] How do you balance delivery speed and quality?
- [ ] What are your salary expectations?
- [ ] How do you collaborate with geographically distributed teams?
- [ ] How do you communicate blockers in remote teams?
- [ ] What would you do if you discovered a serious security problem?
- [ ] What are your long-term career goals?
- [ ] Why are you interested in this company?

### STAR framework

| Component | What to explain |
|---|---|
| Situation | What was happening? |
| Task | What was your responsibility? |
| Action | What did you personally do? |
| Result | What changed because of your actions? |
| Learning | What would you do differently? |

Prepare genuine stories around ownership, failure, conflict, performance, architecture, production incidents, mentoring and business value. Do not invent metrics.

---

# PART H — Milestone-based preparation

## 30. Complete roadmap

No time limits. Move forward based on completion criteria. Keep practical JavaScript, SQL coding, easy-to-medium DSA, project stories and communication as parallel tracks, rather than allowing DSA to block all other learning.

### Phase 0 — Assess existing knowledge

| Level | Meaning |
|---|---|
| L0 | Never studied |
| L1 | Recognize the concept |
| L2 | Explain without notes |
| L3 | Implement independently |
| L4 | Explain trade-offs and troubleshoot production scenarios |

Existing technologies: aim for L3–L4 on important topics. New AI technologies: progress from L0–L1 toward L3 and production understanding.

### Phase 1 — JavaScript and TypeScript

**Study order:** Fundamentals → execution context → closures → prototypes → event loop → promises → async programming → memory management → TypeScript.

**Practice:** Polyfills, debounce, throttle, deep clone, promise utilities, concurrency limiter, retry mechanisms, data transformations, LRU cache.

- [ ] Explain JavaScript execution and asynchronous behavior without notes.
- [ ] Implement important utilities independently.
- [ ] Write reusable, strictly typed TypeScript code.
- [ ] Distinguish runtime validation from static type checking.

### Phase 2 — Backend engineering

**Study order:** Node.js internals → streams → buffers → worker threads → Express architecture → REST APIs → authentication → PostgreSQL → indexes → transactions → query optimization.

**Project 1 — Production-grade order management backend:**

- [ ] TypeScript and Express.
- [ ] PostgreSQL relational schema.
- [ ] Authentication and refresh tokens.
- [ ] Role-based authorization.
- [ ] Inventory transactions.
- [ ] Cursor pagination.
- [ ] Request validation.
- [ ] Centralized error handling.
- [ ] Unit and integration tests.

**Completion:** Independently explain, implement, optimize and troubleshoot the entire backend.

### Phase 3 — Frontend and full-stack development

**Study order:** Browser fundamentals → React hooks → rendering → state management → performance → TanStack Query → Next.js App Router → server components → caching → streaming.

**Practical:** Add dashboard, tables, filters, pagination, loading states, authentication and error handling to Project 1.

- [ ] Build a maintainable frontend independently.
- [ ] Diagnose unnecessary renders and API failures.
- [ ] Justify rendering and state-management choices.

### Phase 4 — Architecture and distributed systems

**Study order:** SOLID → design patterns → LLD → caching → Redis → queues → system design → replication → partitioning → consistency → microservices → resilience.

**Practical:** Add caching, background notifications, idempotency, retries and monitoring to Project 1.

- [ ] Design APIs and database architecture.
- [ ] Estimate load, identify bottlenecks and handle failures.
- [ ] Defend architectural choices with trade-offs.

### Phase 5 — Production engineering

**Study order:** Git → Linux → networking → testing → Docker → GitHub Actions → AWS → monitoring → deployment → incidents.

**Practical:** Containerize and deploy Project 1.

- [ ] Deploy and monitor independently.
- [ ] Troubleshoot failures and recover using a rollback plan.
- [ ] Understand the difference between local and production environments.

### Phase 6 — Python and AI foundations

**Study order:** Python syntax → data structures → OOP → typing → decorators → generators → asyncio → FastAPI → AI fundamentals → transformers → tokens → context windows → inference.

**Practical:** Build a FastAPI service interacting with an LLM API.

- [ ] Write asynchronous Python services.
- [ ] Explain model behavior, limitations and selection.

### Phase 7 — Applied AI and RAG

**Study order:** LLM APIs → prompting → structured outputs → streaming → embeddings → similarity search → pgvector → chunking → retrieval → RAG → reranking → citations.

**Project 2 — Enterprise AI knowledge assistant:**

- [ ] Document upload and processing.
- [ ] Background ingestion queue.
- [ ] Embeddings and vector search.
- [ ] Document-based question answering.
- [ ] Conversation history.
- [ ] Streaming responses.
- [ ] Source citations.
- [ ] Tenant-aware document permissions.
- [ ] Retrieval and response evaluation.
- [ ] Token usage and cost tracking.

**Completion:** Build complete RAG, diagnose poor retrieval, improve answer quality and handle model failures.

### Phase 8 — Agents and tool-based AI systems

**Study order:** Function calling → schema validation → agent loop → state → memory → controlled workflows → LangGraph → checkpointing → human-in-the-loop → MCP.

**Project 3 — AI support operations assistant:**

- [ ] Search internal knowledge base.
- [ ] Retrieve customer or order information.
- [ ] Classify support requests.
- [ ] Draft customer responses.
- [ ] Execute permitted tools.
- [ ] Request approval before sensitive actions.
- [ ] Persist execution state.
- [ ] Expose selected tools through MCP.
- [ ] Maintain audit logs.

Extend Project 2 instead of starting a separate codebase if appropriate.

**Completion:** Explain agent versus deterministic workflow choices and prevent unsafe or uncontrolled execution.

### Phase 9 — Production AI engineering

**Study order:** Evaluation datasets → retrieval metrics → answer evaluation → regression testing → prompt injection defense → permissions → guardrails → observability → cost optimization → deployment.

**Practical:** Harden Projects 2 and 3 with authorization, evaluations, tracing, monitoring, retries, fallbacks, tenant isolation and human approval.

- [ ] Measure reliability rather than merely demonstrating a working chatbot.
- [ ] Test quality, security, latency, cost and failure scenarios.

### Phase 10 — Interviews and applications

| Interview round | Preparation |
|---|---|
| Recruiter screening | Introduction, experience, target role |
| JavaScript technical | JS, TypeScript, asynchronous behavior |
| Coding | Practical JavaScript and DSA |
| Frontend | React, Next.js, machine coding |
| Backend | Node.js, Express, PostgreSQL |
| Database | SQL, indexes, transactions |
| LLD | SOLID, patterns, implementation |
| HLD | Architecture, distributed systems |
| AI engineering | LLMs, RAG, agents, evaluations |
| Production scenarios | Debugging, security, reliability |
| Project deep-dive | Architecture, ownership, impact |
| Behavioral | STAR-based professional stories |
| Hiring manager | Judgment and communication |

Apply when ready for the essential requirements of specific roles; do not wait to finish every optional topic. Use feedback to guide further learning.

## 31. Top 30 priorities

- [ ] JavaScript — Closures, scope, execution context and hoisting.
- [ ] JavaScript — Event loop, promises and asynchronous programming.
- [ ] TypeScript — Generics, narrowing and utility types.
- [ ] Practical coding — Debounce, throttle, cloning and currying.
- [ ] Practical coding — Promise utilities, concurrency limits and retries.
- [ ] DSA — Arrays, hash maps, two pointers and sliding window.
- [ ] DSA — Binary search, stacks, trees and BFS/DFS.
- [ ] React — Hooks, reconciliation and rendering performance.
- [ ] Next.js — App Router, server components, caching and streaming.
- [ ] Node.js — Event loop, libuv, streams and worker threads.
- [ ] Express.js — Production REST API architecture.
- [ ] Security — JWT, refresh tokens, OAuth and authorization.
- [ ] PostgreSQL — Indexes and query optimization.
- [ ] PostgreSQL — Transactions, isolation levels, locks and MVCC.
- [ ] SQL — Joins, CTEs and window functions.
- [ ] Architecture — Redis and caching strategies.
- [ ] Architecture — Message queues, retries and idempotency.
- [ ] LLD — SOLID, factory, strategy and dependency injection.
- [ ] HLD — Scalability, load balancing and distributed systems.
- [ ] Production — Testing, monitoring and debugging.
- [ ] DevOps — Docker, AWS and CI/CD.
- [ ] Python — Fundamentals, typing and asyncio.
- [ ] FastAPI — Production Python APIs.
- [ ] AI — LLM fundamentals and integration.
- [ ] AI — Structured outputs, prompting and streaming.
- [ ] RAG — Embeddings and vector databases.
- [ ] RAG — Chunking, retrieval, reranking and citations.
- [ ] Agents — Tool calling, workflows, LangGraph and MCP.
- [ ] AI production — Evaluation, prompt injection and observability.
- [ ] Interviews — Ownership, trade-offs and behavioral stories.

### Interview readiness self-assessment

Enter your level (L0–L4) for each subject. Use this to prioritize actual gaps, not as a selection probability.

| Subject | Level | Notes / remaining gaps |
|---|---|---|
| JavaScript | | |
| TypeScript | | |
| Practical JavaScript | | |
| React.js | | |
| Next.js | | |
| Node.js | | |
| Express.js | | |
| PostgreSQL / SQL | | |
| DSA | | |
| Networking and security | | |
| Redis and queues | | |
| Low-level design | | |
| High-level design | | |
| Backend architecture | | |
| Testing and production | | |
| Docker / AWS / CI/CD | | |
| Python / FastAPI | | |
| LLM fundamentals | | |
| LLM application development | | |
| RAG and vector databases | | |
| AI agents / MCP | | |
| AI evaluation and security | | |
| Project and behavioral | | |

## 32. Learning resources and target roles

### Learning resources

| Subject | Resource |
|---|---|
| JavaScript | [JavaScript.info](https://javascript.info/), [MDN](https://developer.mozilla.org/en-US/docs/Web/JavaScript) |
| TypeScript | [TypeScript Handbook](https://www.typescriptlang.org/docs/handbook/intro.html) |
| React | [React documentation](https://react.dev/learn) |
| Next.js | [Next.js documentation](https://nextjs.org/docs) |
| Node.js | [Node.js Learn](https://nodejs.org/en/learn) |
| Express | [Express documentation](https://expressjs.com/) |
| PostgreSQL | [PostgreSQL documentation](https://www.postgresql.org/docs/) |
| SQL practice | [SQLBolt](https://sqlbolt.com/) |
| DSA | [NeetCode roadmap](https://neetcode.io/roadmap) |
| Coding practice | [LeetCode](https://leetcode.com/) |
| System design | [System Design Primer](https://github.com/donnemartin/system-design-primer) |
| Design patterns | [Refactoring Guru](https://refactoring.guru/design-patterns) |
| Redis | [Redis documentation](https://redis.io/docs/latest/) |
| Docker | [Docker documentation](https://docs.docker.com/) |
| AWS | [AWS Skill Builder](https://skillbuilder.aws/) |
| Python | [Python tutorial](https://docs.python.org/3/tutorial/) |
| FastAPI | [FastAPI documentation](https://fastapi.tiangolo.com/) |
| AI fundamentals | [Hugging Face LLM Course](https://huggingface.co/learn/llm-course/) |
| LLM development | [OpenAI API documentation](https://platform.openai.com/docs/) |
| JavaScript AI | [Vercel AI SDK](https://ai-sdk.dev/docs) |
| Vector search | [pgvector](https://github.com/pgvector/pgvector) |
| LangGraph | [LangChain documentation](https://docs.langchain.com/) |
| MCP | [Model Context Protocol](https://modelcontextprotocol.io/) |
| AI security | [OWASP GenAI Security Project](https://genai.owasp.org/) |
| MNC interview preparation | [Amazon software development interview topics](https://amazon.jobs/content/en-gb/how-we-hire/interview-prep/software-development-topics) |

### Target stack

| Layer | Technologies |
|---|---|
| Languages | JavaScript, TypeScript, Python |
| Frontend | React, Next.js, Tailwind CSS, TanStack Query |
| Backend | Node.js, Express.js, FastAPI, REST APIs |
| Data and infrastructure | PostgreSQL, pgvector, Redis, BullMQ |
| AI engineering | LLM APIs, RAG, embeddings, tool calling, LangGraph, MCP |
| AI reliability | Evaluations, guardrails, AI security, observability |
| Production and cloud | Docker, AWS, GitHub Actions, Nginx |
| Engineering skills | DSA, LLD, HLD, testing, debugging, architecture |

### Target job titles

| Job title | Priority |
|---|---|
| AI Full-Stack Engineer | Highest |
| Software Engineer — Applied AI | Highest |
| Full-Stack Engineer — Generative AI | Highest |
| Backend Engineer — AI Platform | Highest |
| Senior Full-Stack Developer | High |
| Senior Node.js Developer | High |
| Applied AI Engineer | High |
| Generative AI Application Engineer | High |
| AI Solutions Engineer | High |
| Software Development Engineer II | High |
| AI Integration Engineer | High |
| LLM Application Engineer | High |
| Agentic AI Engineer | After agent preparation |
| Machine Learning Engineer | Secondary |
| Data Engineer | Separate career path |

### Four parallel tracks

1. Existing skills: JavaScript, TypeScript, React, Next.js, Node.js, Express, PostgreSQL.
2. Senior engineering: architecture, security, production, cloud and system design.
3. AI specialization: Python, LLMs, RAG, vectors, agents, MCP and evaluation.
4. Interview coding: practical JS, SQL, DSA and machine coding.

### Avoid unnecessary preparation

- Do not abandon JavaScript and Node.js to learn Python as your only language.
- Do not spend all your preparation on DSA, or entirely postpone DSA.
- Do not memorize theory without implementing important concepts.
- Do not learn several vector databases or orchestration frameworks simultaneously.
- Do not prioritize training models from scratch over AI application development.
- Do not build only basic chatbots that call an LLM API.
- Do not claim professional AI experience if you have built only personal projects.
- Do not wait for the entire question bank to be complete before interviewing.

**Target positioning:** A full-stack software engineer with 4+ years of experience specializing in scalable backend systems, modern web applications and production-grade AI-powered solutions.

**Final principle:** Learn to explain, implement, design and troubleshoot. P0 is essential; P1 builds depth; P2 depends on the employer. The goal is interview readiness, not simply completing checkboxes.
