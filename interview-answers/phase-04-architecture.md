# Phase 4 — Architecture and distributed systems

## Start here — Follow one order through a distributed system

Imagine you own a small online shop. There is one blue mug left. Asha and Ravi both see “in stock,” tap **Buy**, and expect an accurate answer. Asha's phone loses its connection just as the confirmation should appear. Can she tap Buy again? What should Ravi see? Will the shop charge either customer twice?

These questions explain why architecture matters. **Architecture** describes where work happens, who owns each piece of data, and how the pieces communicate. A **distributed system** has independently running components that communicate over a network. Even a single application server talking to a separate database has a distributed boundary. A particularly important consequence is **partial failure**: the database can finish its work while the network carrying the reply fails.

### Lesson 1 — Start with the smallest design that can keep the promise

A browser sends an HTTP request to the order application. The application asks PostgreSQL to reserve the mug and record an order. PostgreSQL is the **source of truth** for inventory: when two screens disagree, the database's committed stock count decides whether a sale can proceed.

```mermaid
sequenceDiagram
    participant B as Browser
    participant A as Order application
    participant D as PostgreSQL
    B->>A: Buy one blue mug
    A->>D: Reserve stock and create order in one transaction
    D-->>A: Commit succeeds with order 817
    A-->>B: Order 817 confirmed
```

The rule “stock never drops below zero” is an **invariant**. Say the rule aloud before drawing boxes. It tells you which operations must coordinate. Reading stock and then deciding in JavaScript leaves a gap in which a second request can also read one. Moving the check inside the write lets the database arbitrate.

```sql
-- Execute on one connection inside an open transaction.
UPDATE inventory
SET available = available - 1
WHERE sku = 'blue-mug' AND available >= 1
RETURNING sku, available;
```

At PostgreSQL's usual Read Committed isolation level, two concurrent updates to the same row cannot both immediately modify it. One acquires the row lock. If it commits, the waiting update rechecks its predicate against the updated row. With zero mugs available, it returns zero rows. The application creates the order only if reservation succeeded, using the same transaction. A failure to insert the order rolls back the reservation. **Atomicity** means these local writes commit together. A separate payment provider needs a different coordination strategy, covered in Lesson 5.

### Lesson 2 — A timeout leaves a question open

Asha sees “request timed out.” From her phone, three histories look identical: the request never arrived, it arrived and failed before commit, or it committed and the reply was lost. Retrying is sensible in the first history and dangerous in the third if every request creates a new order.

Give each **purchase attempt** an identifier. The browser generates it once, keeps it through retries, and creates a fresh one when the user intentionally starts a different purchase. An **idempotent** checkout can receive the same attempt repeatedly while applying its business effect once.

```http
POST /orders HTTP/1.1
Idempotency-Key: checkout-a17
Content-Type: application/json

{"sku":"blue-mug","quantity":1}
```

Enforce a unique key on the pair of customer and attempt ID. In one database transaction, claim the key, reserve inventory, create the order, and store the outcome with a fingerprint of the request. On a duplicate, check the fingerprint and return the recorded outcome. If another transaction is still processing it, wait within a deadline or tell the caller it is pending. Reusing the key with changed purchase details is a conflict. Set retention long enough to cover permitted retries.

```mermaid
flowchart TD
    A["Receive checkout attempt"] --> B{"Can this transaction claim the key?"}
    B -->|Yes| C["Reserve stock and record order and outcome"]
    C --> D["Commit together"]
    B -->|Already committed| E{"Same purchase details?"}
    E -->|Yes| F["Return recorded outcome"]
    E -->|No| G["Reject conflicting reuse"]
```

**Check your understanding.** If the connection drops *after commit but before the reply*, where is the evidence that Asha bought the mug? It is the committed attempt and order in PostgreSQL. A log line saying “starting checkout” cannot establish the outcome.

### Lesson 3 — Add a second server and decide where state lives

Suppose requests queue at the application because its CPU is saturated while the database has spare capacity. A **replica** of the application is another running copy of its code. A **load balancer** chooses a healthy copy for an incoming request. Adding copies is **horizontal scaling**. Giving the existing machine more CPU or memory is **vertical scaling**.

```mermaid
flowchart LR
    B["Browser"] --> L["Load balancer"]
    L --> A["Application A"]
    L --> C["Application B"]
    A --> D["Order database"]
    C --> D
```

If A remembers checkout attempts only in a local Map, a retry routed to B finds an empty Map and can create a duplicate. Both servers must consult the same durable record. This is what **stateless application replica** means here: each replica can handle the next request using data supplied by the client and shared stores. Each replica can still keep temporary variables and connection pools.

**Worked estimate.** At 100 requests per second with an average of 0.2 seconds spent in the system, a stable service has about 20 requests in flight on average. This follows from throughput × average time in system. It does not imply 20 CPU cores: some requests wait on I/O. Look at CPU saturation, database wait time and queue depth before deciding where to add capacity. Adding application servers when PostgreSQL is already saturated can increase contention.

### Lesson 4 — Let the catalog be fast and checkout be correct

The catalog displays the mug 10,000 times for every purchase. Repeatedly reading the same product description from PostgreSQL is expensive. **Redis** can keep a temporary copy in memory. In **cache-aside**, the application first checks Redis; after a miss it reads PostgreSQL and fills the cache. A **TTL**, or time to live, limits how long an entry remains eligible to be served.

```text
09:00:00  Catalog reads PostgreSQL: blue mug, 1 available. Cache entry lives 30 seconds.
09:00:05  Asha buys the mug. PostgreSQL now records 0 available.
09:00:06  Ravi's open page still displays 1. His checkout reaches PostgreSQL.
09:00:06  Conditional stock update returns zero rows. Ravi sees “Sold out.”
```

This is **stale data**: an older answer that once was correct. Invalidate the catalog entry after a successful inventory update to shorten the stale period. An open browser page can still show its earlier value. An in-flight cache fill can also race with invalidation. The checkout invariant therefore belongs at the authoritative write, even when the read path uses caching.

If a popular entry expires during a sale, thousands of misses can reach PostgreSQL together. That is a **cache stampede**. Coalescing concurrent loads for one key reduces duplicate work. Staggered expiry times help when many *different* keys expire together. When Redis fails, bound fallback concurrency so a cache outage does not overwhelm the database.

### Lesson 5 — Move a slow side effect off the checkout path

A confirmation email takes two seconds to send. If checkout waits for email, a mail outage delays purchases that the database could otherwise accept. A **queue** holds work for later. The checkout service produces a message and a **worker** consumes it. The worker **acknowledges** the message when it has completed the required work.

There is a gap if the application commits the order and then publishes a message as a separate step. A crash in that gap leaves a paid order with no notification job. A **transactional outbox** closes that gap by inserting both the order and an event row in the same database transaction. A relay publishes committed events later.

```mermaid
sequenceDiagram
    participant A as Checkout
    participant D as Order database
    participant R as Outbox relay
    participant Q as Queue
    participant W as Email worker
    A->>D: Commit order and OrderConfirmed event together
    R->>D: Read pending event
    R->>Q: Publish event 91
    Q->>W: Deliver event 91
    W->>W: Request email using stable operation ID
    W-->>Q: Acknowledge after successful processing
```

**Failure exercise.** The relay publishes event 91 and crashes before marking it sent. On restart it publishes 91 again. With **at-least-once delivery**, the consumer must expect duplicates. For a local database effect, commit the effect and its processed-event marker together. For an external effect, such as a payment or email, a local marker alone leaves a crash window. Use a provider's idempotency facility when available, persist its reference and reconcile ambiguous outcomes. Without equivalent support, state the duplicate-versus-loss trade-off.

Payment also introduces a business decision. The order might move through *pending payment*, *confirmed* and *cancelled*. If a reservation expires after payment succeeds, a workflow must reconcile that case, potentially issuing a refund. This is **compensation**: a new business operation that addresses a previous effect. A refund leaves an audit history of both the charge and refund.

### Lesson 6 — Read a design diagram as a set of promises

| If someone proposes… | Ask what happens when… | Evidence that the design works |
|---|---|---|
| A read replica for faster order history | Asha reads immediately after purchasing and the replica is behind | The confirmation uses the committed result or a read path that guarantees read-your-writes. |
| Three retries for every timeout | Every caller retries during a provider outage | Requests share a deadline, retries are bounded and spaced with jitter, and queue growth stays bounded. |
| A queue to absorb a sale spike | Jobs arrive at 120/s and workers finish 100/s for five minutes | Backlog grows by about 6,000 jobs. Track oldest-job age as well as count. Capacity above incoming demand is needed to drain it. |
| A second database region | The regions lose contact and both receive a request for the last mug | A designated authority can reject or delay writes on the disconnected side, or inventory can be preallocated by region. Explain which purchases may be refused. |
| A separate inventory microservice | The order commits and the inventory service times out | The order has a durable pending state, a stable reservation ID and a recovery path. A network boundary introduces partial outcomes. |

**Practice explaining it aloud.** Start with the rule the customer cares about: “One mug can be sold once, and retrying a checkout must not create another order.” Draw the first database transaction. Then introduce the lost response, the stale catalog and the slow email one at a time. For each addition, name the new component, the failure it handles and the failure it introduces. This sequence takes you from a working single-server application to a defensible distributed design.

## Networking and web fundamentals

### 1. What happens when you enter a URL in the browser?

**P0**

**Answer.** The browser parses the URL, checks applicable caches, resolves the host and establishes or reuses a connection. For HTTPS it authenticates the endpoint, exchanges HTTP messages and renders the response while discovering subresources.

**Example.**

```text
First uncached HTTPS visit → DNS lookup → secure connection → GET → HTML and subresources
```

**Diagram.**

```mermaid
flowchart TD
    N0["First uncached HTTPS visit"]
    N1["DNS lookup"]
    N0 --> N1
    N2["secure connection"]
    N1 --> N2
    N3["GET"]
    N2 --> N3
    N4["HTML and subresources"]
    N3 --> N4
```

### 2. How does DNS resolution work?

**P0**

**Answer.** The browser or OS asks a recursive resolver. On a cache miss the resolver follows referrals from root to TLD to authoritative servers and caches records under their TTLs. Aliases may require additional lookups.

**Example.**

```text
shop.example.com → resolver follows delegation → address returned → browser connects
```

**Diagram.**

```mermaid
flowchart TD
    N0["shop.example.com"]
    N1["resolver follows delegation"]
    N0 --> N1
    N2["address returned"]
    N1 --> N2
    N3["browser connects"]
    N2 --> N3
```

### 3. What is an IP address?

**P0**

**Answer.** An IP address identifies a network interface or endpoint for routing IP packets. Ports distinguish services at the transport layer. Addresses can change or be shared through NAT.

**Example.**

```text
Packet for 192.0.2.8 → router forwards toward prefix → TCP port 443 selects service
```

**Diagram.**

```mermaid
flowchart TD
    N0["Packet for 192.0.2.8"]
    N1["router forwards toward prefix"]
    N0 --> N1
    N2["TCP port 443 selects service"]
    N1 --> N2
```

### 4. What is the difference between TCP and UDP?

**P0**

**Answer.** TCP offers an ordered reliable byte stream with congestion and flow control. UDP exchanges datagrams and preserves message boundaries without built-in delivery or ordering guarantees. Protocols such as QUIC can build reliability above UDP.

**Example.**

```text
File download over TCP → missing bytes retransmitted; voice datagram → application may skip late audio
```

**Diagram.**

```mermaid
flowchart TD
    N0["File download over TCP"]
    N1["missing bytes retransmitted; voice datagram"]
    N0 --> N1
    N2["application may skip late audio"]
    N1 --> N2
```

### 5. What is the TCP three-way handshake?

**P0**

**Answer.** TCP synchronizes sequence numbers in both directions and confirms reachability for a new connection. TLS authentication is a separate step.

**Example.**

```text
Client SYN with sequence x → server SYN-ACK with sequence y and ack x+1 → client ACK y+1
```

**Diagram.**

```mermaid
flowchart TD
    N0["Client SYN with sequence x"]
    N1["server SYN-ACK with sequence y and ack x+1"]
    N0 --> N1
    N2["client ACK y+1"]
    N1 --> N2
```

### 6. What is HTTP?

**P0**

**Answer.** HTTP defines request methods, resources, headers, status codes and representations. Its semantics apply across several transport versions.

**Example.**

```text
Client GET /orders/7 → server checks authorization → 200 with JSON representation
```

**Diagram.**

```mermaid
flowchart TD
    N0["Client GET /orders/7"]
    N1["server checks authorization"]
    N0 --> N1
    N2["200 with JSON representation"]
    N1 --> N2
```

### 7. What is the difference between HTTP and HTTPS?

**P0**

**Answer.** HTTPS transports HTTP over a secure channel. TLS provides encryption, integrity and endpoint authentication under the certificate trust model.

**Example.**

```text
Connect to shop domain → verify certificate and handshake → exchange protected HTTP data
```

**Diagram.**

```mermaid
flowchart TD
    N0["Connect to shop domain"]
    N1["verify certificate and handshake"]
    N0 --> N1
    N2["exchange protected HTTP data"]
    N1 --> N2
```

### 8. How does TLS work?

**P0**

**Answer.** In a typical TLS 1.3 handshake the peers negotiate parameters, establish shared keys, authenticate the server and verify the handshake transcript. Application data then uses symmetric authenticated encryption.

**Example.**

```text
ClientHello and key share → server key share and authenticated handshake → protected application records
```

**Diagram.**

```mermaid
flowchart TD
    N0["ClientHello and key share"]
    N1["server key share and authenticated handshake"]
    N0 --> N1
    N2["protected application records"]
    N1 --> N2
```

### 9. What is the difference between HTTP/1.1, HTTP/2 and HTTP/3?

**P0**

**Answer.** HTTP/1.1 commonly reuses TCP connections with limited practical concurrency per connection. HTTP/2 multiplexes streams over one TCP connection. HTTP/3 uses QUIC streams over UDP so loss on one stream need not block delivery on another.

**Example.**

```text
Two HTTP/2 responses share TCP → lost bytes can delay both; QUIC streams → independent ordered delivery
```

**Diagram.**

```mermaid
flowchart TD
    N0["Two HTTP/2 responses share TCP"]
    N1["lost bytes can delay both; QUIC streams"]
    N0 --> N1
    N2["independent ordered delivery"]
    N1 --> N2
```

### 10. What is a persistent HTTP connection?

**P0**

**Answer.** A persistent connection carries multiple request-response exchanges, amortizing handshake overhead. Both sides must handle idle timeout and reconnect.

**Example.**

```text
First request opens connection → response ends → second request reuses connection
```

**Diagram.**

```mermaid
flowchart TD
    N0["First request opens connection"]
    N1["response ends"]
    N0 --> N1
    N2["second request reuses connection"]
    N1 --> N2
```

### 11. What are HTTP request and response headers?

**P0**

**Answer.** Headers carry metadata about the message or representation, including authorization, accepted formats, content type and cache policy. Some fields have direction-specific semantics.

**Example.**

```text
Client sends Accept: application/json → server chooses representation → returns Content-Type: application/json
```

**Diagram.**

```mermaid
flowchart TD
    N0["Client sends Accept: application/json"]
    N1["server chooses representation"]
    N0 --> N1
    N2["returns Content-Type: application/json"]
    N1 --> N2
```

### 12. What is a proxy?

**P0**

**Answer.** A forward proxy acts on behalf of clients when reaching destinations. It can enforce egress policy, relay connections and log permitted metadata.

**Example.**

```text
Corporate browser → configured forward proxy → external website
```

**Diagram.**

```mermaid
flowchart TD
    N0["Corporate browser"]
    N1["configured forward proxy"]
    N0 --> N1
    N2["external website"]
    N1 --> N2
```

### 13. What is a reverse proxy?

**P0**

**Answer.** A reverse proxy accepts traffic on behalf of origin services. It can terminate TLS, route by host or path and enforce timeouts or size limits.

**Example.**

```text
Public HTTPS request → reverse proxy → internal application
```

**Diagram.**

```mermaid
flowchart TD
    N0["Public HTTPS request"]
    N1["reverse proxy"]
    N0 --> N1
    N2["internal application"]
    N1 --> N2
```

### 14. What is a load balancer?

**P0**

**Answer.** A load balancer distributes traffic across healthy backends. Layer 4 decisions use connection information; layer 7 decisions can use HTTP properties. Connection lifetime and sticky sessions affect distribution.

**Example.**

```text
New request → select healthy replica → forward and track health
```

**Diagram.**

```mermaid
flowchart TD
    N0["New request"]
    N1["select healthy replica"]
    N0 --> N1
    N2["forward and track health"]
    N1 --> N2
```

### 15. What is a CDN?

**P0**

**Answer.** A CDN serves content from distributed locations near users. Correct cache keys, freshness and access rules determine what can be shared.

**Example.**

```text
First regional image request → edge misses and fills from origin → later requests hit edge
```

**Diagram.**

```mermaid
flowchart TD
    N0["First regional image request"]
    N1["edge misses and fills from origin"]
    N0 --> N1
    N2["later requests hit edge"]
    N1 --> N2
```

### 16. What is the difference between polling and long polling?

**P0**

**Answer.** Polling sends repeated requests at intervals. Long polling holds a request until an event or deadline, responds, and immediately reconnects. Clients should resume from a cursor to avoid gaps.

**Example.**

```text
Client asks for events after 19 → server waits for event 20 → client reconnects after 20
```

**Diagram.**

```mermaid
flowchart TD
    N0["Client asks for events after 19"]
    N1["server waits for event 20"]
    N0 --> N1
    N2["client reconnects after 20"]
    N1 --> N2
```

### 17. What are WebSockets?

**P0**

**Answer.** WebSocket establishes a long-lived full-duplex channel carrying message frames. Design heartbeat, reconnect, authorization and buffers for slow peers.

**Example.**

```text
Connect to collaboration room → client sends edit → server pushes remote edit
```

**Diagram.**

```mermaid
flowchart TD
    N0["Connect to collaboration room"]
    N1["client sends edit"]
    N0 --> N1
    N2["server pushes remote edit"]
    N1 --> N2
```

### 18. What are Server-Sent Events?

**P0**

**Answer.** SSE streams UTF-8 event records over HTTP from server to client. EventSource supports reconnection and event IDs; retaining replay history is an application responsibility.

**Example.**

```text
Server emits id 20 and data field → browser dispatches event → reconnect can send Last-Event-ID
```

**Diagram.**

```mermaid
flowchart TD
    N0["Server emits id 20 and data field"]
    N1["browser dispatches event"]
    N0 --> N1
    N2["reconnect can send Last-Event-ID"]
    N1 --> N2
```

### 19. When should you choose WebSockets over SSE?

**P0**

**Answer.** Choose WebSocket when both peers frequently initiate messages or need binary frames. SSE fits text updates predominantly flowing downstream, with ordinary HTTP requests for user actions.

**Example.**

```text
Multiplayer inputs and updates → WebSocket; export progress updates → SSE
```

**Diagram.**

```mermaid
flowchart TD
    N0["Multiplayer inputs and updates"]
    N1["WebSocket; export progress updates"]
    N0 --> N1
    N2["SSE"]
    N1 --> N2
```

### 20. What is a network timeout?

**P0**

**Answer.** A timeout bounds waiting at a specific layer. Connect, first-byte, idle and total deadlines cover different failures. Expiring locally does not prove the remote write failed.

**Example.**

```text
Payment response times out → check existing operation ID → retry only with idempotency protection
```

**Diagram.**

```mermaid
flowchart TD
    N0["Payment response times out"]
    N1["check existing operation ID"]
    N0 --> N1
    N2["retry only with idempotency protection"]
    N1 --> N2
```

### 21. What is latency versus throughput?

**P0**

**Answer.** Latency measures time per operation. Throughput measures completed work per unit time. Concurrency can increase throughput until queueing raises tail latency.

**Example.**

```text
100 simultaneous requests finish in one second → about 100 requests per second → measure individual p95 separately
```

**Diagram.**

```mermaid
flowchart TD
    N0["100 simultaneous requests finish in one second"]
    N1["about 100 requests per second"]
    N0 --> N1
    N2["measure individual p95 separately"]
    N1 --> N2
```

### 22. What are cookies and their security attributes?

**P0**

**Answer.** Cookies attach state to matching HTTP requests. Secure restricts transport, HttpOnly restricts script access and SameSite controls cross-site sending. Scope Domain and Path deliberately and protect state-changing endpoints.

**Example.**

```text
Server sets session cookie with Secure and HttpOnly → browser sends it on eligible requests → server resolves session
```

**Diagram.**

```mermaid
flowchart TD
    N0["Server sets session cookie with Secure and HttpOnly"]
    N1["browser sends it on eligible requests"]
    N0 --> N1
    N2["server resolves session"]
    N1 --> N2
```

### 23. How do Cache-Control, ETag and conditional requests work?

**P0**

**Answer.** Cache-Control governs reuse and freshness. ETag identifies a representation version; If-None-Match allows revalidation that returns 304 when unchanged. Private data needs appropriate cache scope.

**Example.**

```text
Cache stale → GET with If-None-Match → 304 permits reuse of stored body
```

**Diagram.**

```mermaid
flowchart TD
    N0["Cache stale"]
    N1["GET with If-None-Match"]
    N0 --> N1
    N2["304 permits reuse of stored body"]
    N1 --> N2
```

### 24. What is DNS load balancing?

**P0**

**Answer.** DNS can return or select different addresses based on policy, geography or health. Resolver caching and existing connections mean traffic does not shift instantly.

**Example.**

```text
Healthy region A removed from answer after failure → cached records expire → new clients favor region B
```

**Diagram.**

```mermaid
flowchart TD
    N0["Healthy region A removed from answer after failure"]
    N1["cached records expire"]
    N0 --> N1
    N2["new clients favor region B"]
    N1 --> N2
```

### 25. How does Nginx work as a reverse proxy?

**P0**

**Answer.** Nginx receives requests on a public listener, matches server and location configuration, and forwards to an upstream. Configure trusted forwarding headers, buffering and stream-specific timeouts deliberately.

**Example.**

```text
Browser HTTPS → Nginx TLS termination and route match → Node upstream → proxied response
```

**Diagram.**

```mermaid
flowchart TD
    N0["Browser HTTPS"]
    N1["Nginx TLS termination and route match"]
    N0 --> N1
    N2["Node upstream"]
    N1 --> N2
    N3["proxied response"]
    N2 --> N3
```

## Authentication and security

### 1. What is authentication versus authorization?

**Answer.** Authentication establishes who is calling. Authorization decides whether that caller may perform this action on this resource. One successful login can therefore be followed by many distinct permission checks.

**Worked example**

```text
Asha signs in → asks for order 817 → verify that 817 belongs to her tenant and account
```

**Diagram**

```mermaid
flowchart TD
    N0["Asha signs in"]
    N1["asks for order 817"]
    N0 --> N1
    N2["verify that 817 belongs to her tenant and account"]
    N1 --> N2
```

### 2. What is session-based authentication?

**Answer.** A session keeps login state on the server. The browser typically holds an unpredictable opaque cookie that indexes that state. Rotate its identifier at login and expire the server record on logout.

**Worked example**

```text
Browser sends session ID → server loads active session → request gains verified identity
```

**Diagram**

```mermaid
flowchart TD
    N0["Browser sends session ID"]
    N1["server loads active session"]
    N0 --> N1
    N2["request gains verified identity"]
    N1 --> N2
```

### 3. What is token-based authentication?

**Answer.** A client presents a credential issued earlier. The resource server validates it locally or consults the issuer. Limit the token's audience, permissions and lifetime because possession often suffices for use.

**Worked example**

```text
Mobile app presents access token → orders API checks issuer and audience → authorize order read
```

**Diagram**

```mermaid
flowchart TD
    N0["Mobile app presents access token"]
    N1["orders API checks issuer and audience"]
    N0 --> N1
    N2["authorize order read"]
    N1 --> N2
```

### 4. What is a JWT?

**Answer.** A JSON Web Token carries claims such as subject, issuer and expiration in a standardized format. Claims become trustworthy only under an explicit verification policy and still need application-level authorization.

**Worked example**

```text
Token names Asha → validate signature and required claims → check order access
```

**Diagram**

```mermaid
flowchart TD
    N0["Token names Asha"]
    N1["validate signature and required claims"]
    N0 --> N1
    N2["check order access"]
    N1 --> N2
```

### 5. What are the components of a JWT?

**Answer.** A compact signed JWT has three encoded parts: protected header, payload and signature. The header identifies cryptographic metadata, the payload holds claims, and the signature binds the first two parts. Encrypted JWTs have a different structure.

**Worked example**

```text
Header and payload → signature verification with trusted key → evaluate claims
```

**Diagram**

```mermaid
flowchart TD
    N0["Header and payload"]
    N1["signature verification with trusted key"]
    N0 --> N1
    N2["evaluate claims"]
    N1 --> N2
```

### 6. Is a JWT encrypted or signed?

**Answer.** JWT describes a token format. A signed token protects integrity and usually leaves claims readable. Encryption protects confidentiality. Require the form your system expects and keep secrets out of readable claims.

**Worked example**

```text
Recipient decodes signed token → can read claims → edits invalidate signature
```

**Diagram**

```mermaid
flowchart TD
    N0["Recipient decodes signed token"]
    N1["can read claims"]
    N0 --> N1
    N2["edits invalidate signature"]
    N1 --> N2
```

### 7. What is the difference between access and refresh tokens?

**Answer.** An access token lets a client call an API for a limited time. A refresh token is a longer-lived credential used at the issuer to obtain new access tokens. Store it with greater protection and plan for revocation.

**Worked example**

```text
Access token expires → client presents refresh credential to issuer → receives fresh access token
```

**Diagram**

```mermaid
flowchart TD
    N0["Access token expires"]
    N1["client presents refresh credential to issuer"]
    N0 --> N1
    N2["receives fresh access token"]
    N1 --> N2
```

### 8. How does refresh-token rotation work?

**Answer.** Replace a refresh token on each successful use and mark the old one consumed atomically. Unexpected reuse can signal theft. Handle concurrent legitimate refreshes deliberately to avoid needless session termination.

**Worked example**

```text
Refresh R1 succeeds → return R2 and retire R1 → investigate later use of R1
```

**Diagram**

```mermaid
flowchart TD
    N0["Refresh R1 succeeds"]
    N1["return R2 and retire R1"]
    N0 --> N1
    N2["investigate later use of R1"]
    N1 --> N2
```

### 9. How do you revoke JWT-based sessions?

**Answer.** Revoke the refresh session to prevent renewal. Existing self-contained access tokens can remain valid until expiry unless APIs consult a denylist, session version or introspection endpoint. Immediate revocation adds shared state or lookup cost.

**Worked example**

```text
User logs out → revoke refresh family → access expires soon or online session check denies immediately
```

**Diagram**

```mermaid
flowchart TD
    N0["User logs out"]
    N1["revoke refresh family"]
    N0 --> N1
    N2["access expires soon or online session check denies immediately"]
    N1 --> N2
```

### 10. Where should authentication tokens be stored?

**Answer.** Choose storage by client and threat model. A browser can use a server-managed session with a Secure HttpOnly cookie and CSRF controls. Native clients can protect renewal credentials with platform secure storage. Avoid exposing durable bearer credentials to page scripts.

**Worked example**

```text
Web app starts session → browser stores protected cookie → server validates on each request
```

**Diagram**

```mermaid
flowchart TD
    N0["Web app starts session"]
    N1["browser stores protected cookie"]
    N0 --> N1
    N2["server validates on each request"]
    N1 --> N2
```

### 11. What is password hashing?

**Answer.** Password hashing stores a slow, salted verifier. At login the library uses the stored algorithm parameters and salt to check the candidate. The server need not recover the original password.

**Worked example**

```text
Registration → generate verifier → later verify submitted password against stored record
```

**Diagram**

```mermaid
flowchart TD
    N0["Registration"]
    N1["generate verifier"]
    N0 --> N1
    N2["later verify submitted password against stored record"]
    N1 --> N2
```

### 12. What is salting?

**Answer.** A salt is a fresh random value per password hash. It makes identical passwords produce different stored verifiers and prevents reuse of the same precomputed tables across accounts. It may be stored with the verifier.

**Worked example**

```text
Two customers choose same password → different salts → different stored hashes
```

**Diagram**

```mermaid
flowchart TD
    N0["Two customers choose same password"]
    N1["different salts"]
    N0 --> N1
    N2["different stored hashes"]
    N1 --> N2
```

### 13. What is bcrypt versus Argon2?

**Answer.** bcrypt is an established adjustable-cost password hash. Argon2id also has adjustable memory cost, increasing the resource cost of large-scale guessing. Benchmark supported parameters under login load and rehash older records after successful verification.

**Worked example**

```text
Verify legacy bcrypt record → login succeeds → store fresh Argon2id verifier under current policy
```

**Diagram**

```mermaid
flowchart TD
    N0["Verify legacy bcrypt record"]
    N1["login succeeds"]
    N0 --> N1
    N2["store fresh Argon2id verifier under current policy"]
    N1 --> N2
```

### 14. What is the difference between hashing and encryption?

**Answer.** Hashing maps input to a digest and has no decryption key. Encryption is reversible with the correct key. Passwords need an adaptive password hash, while a private document that must be recovered needs encryption.

**Worked example**

```text
Password → stored verifier; private invoice → encrypted bytes → authorized decryption
```

**Diagram**

```mermaid
flowchart TD
    N0["Password"]
    N1["stored verifier; private invoice"]
    N0 --> N1
    N2["encrypted bytes"]
    N1 --> N2
    N3["authorized decryption"]
    N2 --> N3
```

### 15. What is symmetric versus asymmetric encryption?

**Answer.** Symmetric cryptography uses shared secret key material. Asymmetric cryptography uses related public and private keys. Real systems often combine key agreement or signatures with efficient symmetric encryption for bulk data.

**Worked example**

```text
TLS authenticates endpoint and derives session keys → symmetric encryption protects request bytes
```

**Diagram**

```mermaid
flowchart TD
    N0["TLS authenticates endpoint and derives session keys"]
    N1["symmetric encryption protects request bytes"]
    N0 --> N1
```

### 16. What is OAuth 2.0?

**Answer.** OAuth delegates limited access from a resource owner to a client. An authorization server issues access tokens intended for a resource server. Scope limits what the client can request, and the API still enforces its own rules.

**Worked example**

```text
Asha authorizes calendar read access → app receives scoped token → calendar API checks token
```

**Diagram**

```mermaid
flowchart TD
    N0["Asha authorizes calendar read access"]
    N1["app receives scoped token"]
    N0 --> N1
    N2["calendar API checks token"]
    N1 --> N2
```

### 17. What is OpenID Connect?

**Answer.** OpenID Connect adds authentication to OAuth. The client verifies an ID token intended for that client. Access tokens serve APIs with their own audiences.

**Worked example**

```text
Sign in through identity provider → client validates ID token → local application session begins
```

**Diagram**

```mermaid
flowchart TD
    N0["Sign in through identity provider"]
    N1["client validates ID token"]
    N0 --> N1
    N2["local application session begins"]
    N1 --> N2
```

### 18. What is the authorization-code flow with PKCE?

**Answer.** The client creates a random verifier and sends its derived challenge with the authorization request. At token exchange it supplies the original verifier, binding the returned code to the initiating client. Validate redirect and request correlation as well.

**Worked example**

```text
Generate verifier → send SHA-256 challenge → redeem returned code with verifier
```

**Diagram**

```mermaid
flowchart TD
    N0["Generate verifier"]
    N1["send SHA-256 challenge"]
    N0 --> N1
    N2["redeem returned code with verifier"]
    N1 --> N2
```

### 19. What is single sign-on?

**Answer.** Single sign-on lets applications rely on a common identity provider. An existing provider session can remove the need to type credentials again. Each relying application still owns its local permissions and session behavior.

**Worked example**

```text
Sign in to company portal → open expenses app → provider recognizes session → expenses checks role
```

**Diagram**

```mermaid
flowchart TD
    N0["Sign in to company portal"]
    N1["open expenses app"]
    N0 --> N1
    N2["provider recognizes session"]
    N1 --> N2
    N3["expenses checks role"]
    N2 --> N3
```

### 20. What is RBAC?

**Answer.** Role-based access control groups permissions into roles. Assign roles in the relevant scope and verify permissions server-side. A tenant administrator should remain bounded to that tenant.

**Worked example**

```text
Billing viewer role → may read tenant invoices → cannot issue refunds
```

**Diagram**

```mermaid
flowchart TD
    N0["Billing viewer role"]
    N1["may read tenant invoices"]
    N0 --> N1
    N2["cannot issue refunds"]
    N1 --> N2
```

### 21. What is ABAC?

**Answer.** Attribute-based access control evaluates facts about the actor, resource, action and environment. It supports rules that a simple role list cannot express alone.

**Worked example**

```text
Agent has refund permission → order belongs to agent's region → amount is within approval limit
```

**Diagram**

```mermaid
flowchart TD
    N0["Agent has refund permission"]
    N1["order belongs to agent&#x27;s region"]
    N0 --> N1
    N2["amount is within approval limit"]
    N1 --> N2
```

### 22. What is SQL injection?

**Answer.** SQL injection occurs when untrusted values influence SQL structure. Bind data values as parameters, allowlist dynamic identifiers and give the database role only necessary privileges.

**Worked example**

```text
User supplies order reference → driver binds value separately → fixed query structure executes
```

**Diagram**

```mermaid
flowchart TD
    N0["User supplies order reference"]
    N1["driver binds value separately"]
    N0 --> N1
    N2["fixed query structure executes"]
    N1 --> N2
```

### 23. What is cross-site scripting (XSS)?

**Answer.** Cross-site scripting allows untrusted content to execute script in a user's page context. Render ordinary text through safe text APIs and sanitize deliberately supported rich HTML. Context matters for URLs and attributes too.

**Worked example**

```text
Customer review → render as escaped text → browser displays the review as content
```

**Diagram**

```mermaid
flowchart TD
    N0["Customer review"]
    N1["render as escaped text"]
    N0 --> N1
    N2["browser displays the review as content"]
    N1 --> N2
```

### 24. What is cross-site request forgery (CSRF)?

**Answer.** CSRF tricks a browser into sending an unintended state-changing request with credentials it attaches automatically. Use appropriate SameSite cookies, validated anti-CSRF tokens or origin checks and safe HTTP method semantics.

**Worked example**

```text
Browser submits order change → server verifies session and request origin/token → accept only intended action
```

**Diagram**

```mermaid
flowchart TD
    N0["Browser submits order change"]
    N1["server verifies session and request origin/token"]
    N0 --> N1
    N2["accept only intended action"]
    N1 --> N2
```

### 25. What is server-side request forgery (SSRF)?

**Answer.** SSRF arises when a server fetches an untrusted destination using its own network access. Restrict permitted destinations, enforce outbound network policy, validate redirects and bound request time and size.

**Worked example**

```text
User submits image import URL → approved fetch service validates destination → permitted image fetched under limits
```

**Diagram**

```mermaid
flowchart TD
    N0["User submits image import URL"]
    N1["approved fetch service validates destination"]
    N0 --> N1
    N2["permitted image fetched under limits"]
    N1 --> N2
```

### 26. What is CORS, and what security does it provide?

**Answer.** CORS governs browser script access to cross-origin responses. For some requests the browser first sends a preflight. The API must authenticate and authorize every sensitive operation independently.

**Worked example**

```text
Frontend origin requests orders → server allows exact trusted origin → browser exposes response to script
```

**Diagram**

```mermaid
flowchart TD
    N0["Frontend origin requests orders"]
    N1["server allows exact trusted origin"]
    N0 --> N1
    N2["browser exposes response to script"]
    N1 --> N2
```

### 27. What is Content Security Policy?

**Answer.** CSP is a response policy limiting permitted resource and script execution sources. Nonces can authorize specific scripts. Use it alongside safe rendering and monitor a policy before enforcement.

**Worked example**

```text
Server generates fresh nonce → trusted script has matching nonce → browser enforces script policy
```

**Diagram**

```mermaid
flowchart TD
    N0["Server generates fresh nonce"]
    N1["trusted script has matching nonce"]
    N0 --> N1
    N2["browser enforces script policy"]
    N1 --> N2
```

### 28. What is broken object-level authorization?

**Answer.** Broken object-level authorization occurs when an endpoint permits access to a selected object without checking the caller's rights over that object. Check each read and mutation, including bulk operations.

**Worked example**

```text
Authenticated customer requests invoice 81 → query also filters authorized customer → no unrelated invoice returned
```

**Diagram**

```mermaid
flowchart TD
    N0["Authenticated customer requests invoice 81"]
    N1["query also filters authorized customer"]
    N0 --> N1
    N2["no unrelated invoice returned"]
    N1 --> N2
```

### 29. What is input validation?

**Answer.** Validation checks that input has an allowed type, shape, size and range. Domain validation adds rules such as valid status transitions. Validation complements authorization.

**Worked example**

```text
Quantity must be a positive integer → SKU must exist → caller may order for this account
```

**Diagram**

```mermaid
flowchart TD
    N0["Quantity must be a positive integer"]
    N1["SKU must exist"]
    N0 --> N1
    N2["caller may order for this account"]
    N1 --> N2
```

### 30. How do you secure file uploads?

**Answer.** Accept only expected formats and sizes, inspect content, use generated object keys, store privately and authorize download. Process untrusted files in restricted workers with cleanup deadlines.

**Worked example**

```text
Upload invoice → enforce byte limit → inspect content → private storage → authorized retrieval
```

**Diagram**

```mermaid
flowchart TD
    N0["Upload invoice"]
    N1["enforce byte limit"]
    N0 --> N1
    N2["inspect content"]
    N1 --> N2
    N3["private storage"]
    N2 --> N3
    N4["authorized retrieval"]
    N3 --> N4
```

### 31. How do you implement multi-factor authentication?

**Answer.** Require independent factors and design secure enrollment, replacement and recovery. Passkeys can provide phishing-resistant authentication. Protect recovery and factor changes as carefully as the login itself.

**Worked example**

```text
Existing user reauthenticates → enrolls factor → future sensitive action requires step-up verification
```

**Diagram**

```mermaid
flowchart TD
    N0["Existing user reauthenticates"]
    N1["enrolls factor"]
    N0 --> N1
    N2["future sensitive action requires step-up verification"]
    N1 --> N2
```

### 32. How do you secure secrets and API keys?

**Answer.** Use a secrets manager or scoped workload identity, grant only necessary access, separate environments and rotate credentials. Avoid sending secrets to clients or logs.

**Worked example**

```text
Order worker gets short-lived credential → reads allowed queue only → credential expires
```

**Diagram**

```mermaid
flowchart TD
    N0["Order worker gets short-lived credential"]
    N1["reads allowed queue only"]
    N0 --> N1
    N2["credential expires"]
    N1 --> N2
```

### 33. How do you prevent brute-force login attempts?

**Answer.** Rate-limit attempts across account and source signals, slow suspicious traffic, support MFA and monitor failures. Keep failure responses from revealing whether an account exists.

**Worked example**

```text
Repeated failed sign-ins → temporary throttling and monitoring → verified user can recover access
```

**Diagram**

```mermaid
flowchart TD
    N0["Repeated failed sign-ins"]
    N1["temporary throttling and monitoring"]
    N0 --> N1
    N2["verified user can recover access"]
    N1 --> N2
```

### 34. How do you implement account lockout safely?

**Answer.** Use temporary escalating restrictions and safe recovery. A hard indefinite lock on every account after a few bad requests allows others to deny service to users.

**Worked example**

```text
Several failures → short cooldown and step-up → legitimate owner verifies identity
```

**Diagram**

```mermaid
flowchart TD
    N0["Several failures"]
    N1["short cooldown and step-up"]
    N0 --> N1
    N2["legitimate owner verifies identity"]
    N1 --> N2
```

### 35. How do you secure service-to-service communication?

**Answer.** Authenticate workload identities, encrypt transport and authorize each service operation. Distinguish the calling service from the end user whose request it is handling.

**Worked example**

```text
Orders service authenticates to billing → billing checks permission for charge creation → record both actors
```

**Diagram**

```mermaid
flowchart TD
    N0["Orders service authenticates to billing"]
    N1["billing checks permission for charge creation"]
    N0 --> N1
    N2["record both actors"]
    N1 --> N2
```

### 36. What is the principle of least privilege?

**Answer.** Give each identity the smallest set of actions, resources and duration required for its job. Limiting scope reduces the impact of a leaked credential or bug.

**Worked example**

```text
Email worker reads notification queue → sends mail → has no permission to alter account balances
```

**Diagram**

```mermaid
flowchart TD
    N0["Email worker reads notification queue"]
    N1["sends mail"]
    N0 --> N1
    N2["has no permission to alter account balances"]
    N1 --> N2
```

### 37. How do you implement tenant isolation?

**Answer.** Derive tenant identity from verified membership and enforce it in queries, cache keys, storage paths and background jobs. Add cross-tenant tests with overlapping resource IDs.

**Worked example**

```text
Tenant A requests order 7 → scoped database predicate → cache key includes tenant A
```

**Diagram**

```mermaid
flowchart TD
    N0["Tenant A requests order 7"]
    N1["scoped database predicate"]
    N0 --> N1
    N2["cache key includes tenant A"]
    N1 --> N2
```

### 38. How do you protect sensitive user data in logs?

**Answer.** Use structured logs with an allowlist of fields, redact sensitive values before export and restrict retention and reader access. Correlate requests through opaque identifiers.

**Worked example**

```text
Checkout logs request ID and error class → token and payment fields omitted → support traces incident
```

**Diagram**

```mermaid
flowchart TD
    N0["Checkout logs request ID and error class"]
    N1["token and payment fields omitted"]
    N0 --> N1
    N2["support traces incident"]
    N1 --> N2
```

### 39. How do you rotate application secrets?

**Answer.** Introduce the new credential, let consumers accept or use it during a bounded overlap, deploy the switch, verify use and retire the old credential. Leaked credentials may require faster revocation.

**Worked example**

```text
Publish new signing key → issue with new key ID → expire old tokens → retire previous key
```

**Diagram**

```mermaid
flowchart TD
    N0["Publish new signing key"]
    N1["issue with new key ID"]
    N0 --> N1
    N2["expire old tokens"]
    N1 --> N2
    N3["retire previous key"]
    N2 --> N3
```

### 40. How do you audit user actions?

**Answer.** Capture actor, action, target, timestamp, scope and outcome in an access-controlled append-oriented audit trail. Correlate sensitive changes with their committed results and protect integrity and retention.

**Worked example**

```text
Refund approved → commit refund plus audit event → authorized reviewer can reconstruct decision
```

**Diagram**

```mermaid
flowchart TD
    N0["Refund approved"]
    N1["commit refund plus audit event"]
    N0 --> N1
    N2["authorized reviewer can reconstruct decision"]
    N1 --> N2
```

### 41. How do you prevent insecure direct object references?

**Answer.** Check access to every referenced object using an ownership or policy-scoped query. Random IDs reduce guessability but do not establish permission.

**Worked example**

```text
GET invoice by UUID → filter by verified tenant and entitlement → return permitted invoice
```

**Diagram**

```mermaid
flowchart TD
    N0["GET invoice by UUID"]
    N1["filter by verified tenant and entitlement"]
    N0 --> N1
    N2["return permitted invoice"]
    N1 --> N2
```

### 42. How do you secure dependencies and prevent supply-chain risks?

**Answer.** Pin and review dependency changes, verify provenance where available, scan for known issues, minimize installation privileges and test upgrades. Track deployed versions so a newly disclosed issue can be located.

**Worked example**

```text
Lockfile change → review transitive changes and origin → test build → deploy recorded artifact
```

**Diagram**

```mermaid
flowchart TD
    N0["Lockfile change"]
    N1["review transitive changes and origin"]
    N0 --> N1
    N2["test build"]
    N1 --> N2
    N3["deploy recorded artifact"]
    N2 --> N3
```

## Redis and caching

### 1. What is Redis?

**Answer.** Redis is a network-accessible data store commonly used for fast shared state. Choose a data structure that matches the operation, and decide explicitly what happens if an entry disappears.

**Worked example**

```text
Catalog service looks up product:7 → Redis returns cached description → database read avoided
```

**Diagram**

```mermaid
flowchart TD
    N0["Catalog service looks up product:7"]
    N1["Redis returns cached description"]
    N0 --> N1
    N2["database read avoided"]
    N1 --> N2
```

### 2. Why is Redis fast?

**Answer.** Common operations work on in-memory structures with efficient algorithms. Network round trips, large values and expensive commands can dominate latency even when the dataset fits in RAM.

**Worked example**

```text
One key lookup returns quickly → thousands of serial round trips still add delay → batch independent reads
```

**Diagram**

```mermaid
flowchart TD
    N0["One key lookup returns quickly"]
    N1["thousands of serial round trips still add delay"]
    N0 --> N1
    N2["batch independent reads"]
    N1 --> N2
```

### 3. What data structures does Redis support?

**Answer.** Strings hold bytes or counters, hashes hold fields, sets track membership, sorted sets order members by score, lists hold sequences and streams retain ordered entries.

**Worked example**

```text
Leaderboard update → sorted set stores player and score → range query returns leaders
```

**Diagram**

```mermaid
flowchart TD
    N0["Leaderboard update"]
    N1["sorted set stores player and score"]
    N0 --> N1
    N2["range query returns leaders"]
    N1 --> N2
```

### 4. What is the difference between Redis and PostgreSQL?

**Answer.** PostgreSQL supports relational queries, constraints and multi-row transactions. Redis offers direct operations on keys and structures with configurable persistence. Choose ownership according to the invariants you must enforce.

**Worked example**

```text
Order and inventory commit in PostgreSQL → public product summary cached in Redis
```

**Diagram**

```mermaid
flowchart TD
    N0["Order and inventory commit in PostgreSQL"]
    N1["public product summary cached in Redis"]
    N0 --> N1
```

### 5. What is caching?

**Answer.** Caching saves a reusable result closer to the reader. The gain depends on repeated reads and the cost of keeping copies acceptably fresh.

**Worked example**

```text
First catalog lookup costs 40 ms → repeated lookup returns stored result → version changes require refresh
```

**Diagram**

```mermaid
flowchart TD
    N0["First catalog lookup costs 40 ms"]
    N1["repeated lookup returns stored result"]
    N0 --> N1
    N2["version changes require refresh"]
    N1 --> N2
```

### 6. What is cache-aside?

**Answer.** The application manages reads from cache and source. On a miss, fetch from the authoritative store, save with expiry and return. A cache fill can race a writer, so define staleness tolerance.

**Worked example**

```text
GET product key misses → read product row → store for 30 seconds → return
```

**Diagram**

```mermaid
flowchart TD
    N0["GET product key misses"]
    N1["read product row"]
    N0 --> N1
    N2["store for 30 seconds"]
    N1 --> N2
    N3["return"]
    N2 --> N3
```

### 7. What is write-through caching?

**Answer.** A write-through interface updates the backing store as part of the write path before acknowledging success. This improves immediate cache availability but increases write latency and needs defined partial-failure semantics.

**Worked example**

```text
Update via cache layer → persist authoritative write → install new cached version → acknowledge
```

**Diagram**

```mermaid
flowchart TD
    N0["Update via cache layer"]
    N1["persist authoritative write"]
    N0 --> N1
    N2["install new cached version"]
    N1 --> N2
    N3["acknowledge"]
    N2 --> N3
```

### 8. What is write-behind caching?

**Answer.** Write-behind acknowledges a buffered change and persists it later. It can absorb bursts, but unpersisted writes need durable buffering, replay and ordering if loss is unacceptable.

**Worked example**

```text
Update accepted into buffer → background writer batches changes → source catches up later
```

**Diagram**

```mermaid
flowchart TD
    N0["Update accepted into buffer"]
    N1["background writer batches changes"]
    N0 --> N1
    N2["source catches up later"]
    N1 --> N2
```

### 9. What is write-around caching?

**Answer.** Write directly to the source and leave the cache unpopulated on write. Invalidate any old cached value. This suits records written often but rarely read.

**Worked example**

```text
New archived product → write database → first later read fills cache
```

**Diagram**

```mermaid
flowchart TD
    N0["New archived product"]
    N1["write database"]
    N0 --> N1
    N2["first later read fills cache"]
    N1 --> N2
```

### 10. What is TTL?

**Answer.** TTL is the permitted lifetime of an entry. Short lifetimes reduce stale exposure and increase misses. Expiry can trigger a load spike if many popular keys expire together.

**Worked example**

```text
Cache product at 10:00 with 60s TTL → lookup after expiry misses → refresh from source
```

**Diagram**

```mermaid
flowchart TD
    N0["Cache product at 10:00 with 60s TTL"]
    N1["lookup after expiry misses"]
    N0 --> N1
    N2["refresh from source"]
    N1 --> N2
```

### 11. What is cache invalidation?

**Answer.** Invalidation removes or retires cached data when source changes. Enumerate every dependent representation, including detail pages and lists, or use versioned keys.

**Worked example**

```text
Price changes → invalidate product and affected listing → later read refills
```

**Diagram**

```mermaid
flowchart TD
    N0["Price changes"]
    N1["invalidate product and affected listing"]
    N0 --> N1
    N2["later read refills"]
    N1 --> N2
```

### 12. What is a cache hit and cache miss?

**Answer.** A hit finds a usable cached result. A miss requires another path, often a database read. A cached empty result can still be a hit.

**Worked example**

```text
Request product 7 → key exists and usable → hit; expired key → miss
```

**Diagram**

```mermaid
flowchart TD
    N0["Request product 7"]
    N1["key exists and usable"]
    N0 --> N1
    N2["hit; expired key"]
    N1 --> N2
    N3["miss"]
    N2 --> N3
```

### 13. What is a cache hit ratio?

**Answer.** Divide hits by all lookups over the same scope and interval. Also inspect miss cost and tail latency: a high aggregate ratio can hide one expensive endpoint.

**Worked example**

```text
900 hits plus 100 misses → 900 divided by 1000 → 90 percent hit ratio
```

**Diagram**

```mermaid
flowchart TD
    N0["900 hits plus 100 misses"]
    N1["900 divided by 1000"]
    N0 --> N1
    N2["90 percent hit ratio"]
    N1 --> N2
```

### 14. What is LRU versus LFU eviction?

**Answer.** LRU favors recently accessed keys. LFU favors frequently accessed keys. Redis policies can approximate these choices and apply to all keys or only expiring keys depending on configuration.

**Worked example**

```text
Brief scan touches many one-time keys → compare eviction of frequently reused catalog keys under LFU and LRU
```

**Diagram**

```mermaid
flowchart TD
    N0["Brief scan touches many one-time keys"]
    N1["compare eviction of frequently reused catalog keys under LFU and LRU"]
    N0 --> N1
```

### 15. What is a cache stampede?

**Answer.** A stampede happens when many callers recompute the same missing or expired value simultaneously. Coalesce loads per key, bound waits and plan for the loader crashing.

**Worked example**

```text
1000 requests miss mug price → one loader queries database → waiting requests reuse result
```

**Diagram**

```mermaid
flowchart TD
    N0["1000 requests miss mug price"]
    N1["one loader queries database"]
    N0 --> N1
    N2["waiting requests reuse result"]
    N1 --> N2
```

### 16. What is a cache penetration problem?

**Answer.** Repeated requests for absent records can bypass ordinary positive caching and repeatedly hit the source. Use short negative caching where absence is safe to share and validate keys first.

**Worked example**

```text
Missing product 999 → cache absence briefly → avoid repeated database lookups until expiry
```

**Diagram**

```mermaid
flowchart TD
    N0["Missing product 999"]
    N1["cache absence briefly"]
    N0 --> N1
    N2["avoid repeated database lookups until expiry"]
    N1 --> N2
```

### 17. How do you prevent simultaneous cache expiration?

**Answer.** Spread expiry deadlines with random jitter while keeping each within the freshness budget. For hot keys, consider refresh-ahead or stale-while-revalidate when stale reads are acceptable.

**Worked example**

```text
Base TTL 50s plus 0–10s jitter → keys expire across window → fewer simultaneous refills
```

**Diagram**

```mermaid
flowchart TD
    N0["Base TTL 50s plus 0–10s jitter"]
    N1["keys expire across window"]
    N0 --> N1
    N2["fewer simultaneous refills"]
    N1 --> N2
```

### 18. How do you implement distributed rate limiting?

**Answer.** Store the budget under a shared identity key and perform the decision and update atomically. Choose fixed window, sliding window or token bucket according to burst requirements.

**Worked example**

```text
Two API replicas receive same tenant → both consult one atomic bucket → combined limit enforced
```

**Diagram**

```mermaid
flowchart TD
    N0["Two API replicas receive same tenant"]
    N1["both consult one atomic bucket"]
    N0 --> N1
    N2["combined limit enforced"]
    N1 --> N2
```

### 19. How do you store sessions in Redis?

**Answer.** Use a high-entropy opaque session identifier in a protected cookie and store the verified identity and expiry on the server. Rotate after login and terminate the record on logout.

**Worked example**

```text
Cookie session ID → Redis lookup → valid session → authorization check
```

**Diagram**

```mermaid
flowchart TD
    N0["Cookie session ID"]
    N1["Redis lookup"]
    N0 --> N1
    N2["valid session"]
    N1 --> N2
    N3["authorization check"]
    N2 --> N3
```

### 20. How do you implement cache invalidation after a database update?

**Answer.** Commit the database write before invalidation and handle lost invalidation with durable events or a TTL. If strict freshness is required, account for older concurrent readers refilling the cache.

**Worked example**

```text
Database commits price v2 → outbox sends invalidation → version-aware fill prevents v1 replacing v2
```

**Diagram**

```mermaid
flowchart TD
    N0["Database commits price v2"]
    N1["outbox sends invalidation"]
    N0 --> N1
    N2["version-aware fill prevents v1 replacing v2"]
    N1 --> N2
```

### 21. What is Redis Pub/Sub?

**Answer.** Pub/Sub pushes messages to subscribers currently connected to a channel. A disconnected subscriber misses messages. Use it for ephemeral notifications where missing one is tolerable.

**Worked example**

```text
Product change broadcast → online UI gateways refresh → disconnected gateway reloads current data later
```

**Diagram**

```mermaid
flowchart TD
    N0["Product change broadcast"]
    N1["online UI gateways refresh"]
    N0 --> N1
    N2["disconnected gateway reloads current data later"]
    N1 --> N2
```

### 22. What is the difference between Pub/Sub and Redis Streams?

**Answer.** Pub/Sub delivers live messages without replay. Streams retain entries under a retention policy and support consumer groups, acknowledgments and recovery of pending entries.

**Worked example**

```text
Worker disconnects → reconnects to retained stream → claims pending work and acknowledges
```

**Diagram**

```mermaid
flowchart TD
    N0["Worker disconnects"]
    N1["reconnects to retained stream"]
    N0 --> N1
    N2["claims pending work and acknowledges"]
    N1 --> N2
```

### 23. What are RDB and AOF persistence?

**Answer.** RDB captures point-in-time snapshots. AOF records write commands with configurable synchronization. Compare acceptable loss window, recovery time and overhead, and test restore independently.

**Worked example**

```text
Crash after last snapshot → newer changes may be lost → AOF durability depends on flush settings
```

**Diagram**

```mermaid
flowchart TD
    N0["Crash after last snapshot"]
    N1["newer changes may be lost"]
    N0 --> N1
    N2["AOF durability depends on flush settings"]
    N1 --> N2
```

### 24. What is Redis replication?

**Answer.** A primary propagates changes to replicas, commonly asynchronously. Replicas can lag and failover may lose recent acknowledged writes under some configurations.

**Worked example**

```text
Primary records session → replica temporarily lacks it → replica read can appear logged out
```

**Diagram**

```mermaid
flowchart TD
    N0["Primary records session"]
    N1["replica temporarily lacks it"]
    N0 --> N1
    N2["replica read can appear logged out"]
    N1 --> N2
```

### 25. What is Redis Sentinel?

**Answer.** Sentinel monitors a non-clustered primary/replica deployment and coordinates failover and primary discovery. Clients need to reconnect and transient errors are possible.

**Worked example**

```text
Primary unavailable → Sentinels agree on failover → replica promoted → clients discover new primary
```

**Diagram**

```mermaid
flowchart TD
    N0["Primary unavailable"]
    N1["Sentinels agree on failover"]
    N0 --> N1
    N2["replica promoted"]
    N1 --> N2
    N3["clients discover new primary"]
    N2 --> N3
```

### 26. What is Redis Cluster?

**Answer.** Cluster partitions keys into hash slots served by different primaries. Related keys can use a shared hash tag for same-slot operations, which can concentrate load.

**Worked example**

```text
Keys for one cart share hash tag → same slot → supported multi-key update
```

**Diagram**

```mermaid
flowchart TD
    N0["Keys for one cart share hash tag"]
    N1["same slot"]
    N0 --> N1
    N2["supported multi-key update"]
    N1 --> N2
```

### 27. How do Redis transactions and Lua scripts work?

**Answer.** MULTI/EXEC executes queued commands together without interleaving; runtime errors do not roll back previous commands. WATCH provides optimistic conflict detection. Lua executes bounded server-side logic atomically relative to other commands.

**Worked example**

```text
Read quota and update in one short script → competing request waits → sees updated budget
```

**Diagram**

```mermaid
flowchart TD
    N0["Read quota and update in one short script"]
    N1["competing request waits"]
    N0 --> N1
    N2["sees updated budget"]
    N1 --> N2
```

### 28. What are distributed locks and their limitations?

**Answer.** A lease gives an owner temporary exclusive access under specific assumptions. An expired owner can resume and write late. Use ownership-checked release and have the protected resource enforce fencing tokens for correctness-critical writes.

**Worked example**

```text
Worker A pauses past expiry → B gets newer token → storage rejects A's stale token
```

**Diagram**

```mermaid
flowchart TD
    N0["Worker A pauses past expiry"]
    N1["B gets newer token"]
    N0 --> N1
    N2["storage rejects A&#x27;s stale token"]
    N1 --> N2
```

### 29. What happens when Redis becomes unavailable?

**Answer.** Failure policy depends on the role. A catalog cache can bypass to a bounded database fallback. Session verification and hard quotas may require denying requests until trusted state is available.

**Worked example**

```text
Redis timeout → catalog uses limited fallback → session endpoint requires fresh verification
```

**Diagram**

```mermaid
flowchart TD
    N0["Redis timeout"]
    N1["catalog uses limited fallback"]
    N0 --> N1
    N2["session endpoint requires fresh verification"]
    N1 --> N2
```

### 30. How do you handle stale cache data?

**Answer.** Define permitted staleness per operation. Display a cached product description during refresh, but verify stock and price at the authoritative checkout boundary.

**Worked example**

```text
Stale catalog says available → checkout uses current row → no oversell
```

**Diagram**

```mermaid
flowchart TD
    N0["Stale catalog says available"]
    N1["checkout uses current row"]
    N0 --> N1
    N2["no oversell"]
    N1 --> N2
```

### 31. How do you avoid caching sensitive information?

**Answer.** Cache the minimum necessary data and include tenant, identity or permission scope when results differ by viewer. Bound retention and control network and operator access.

**Worked example**

```text
Public product description shared → private invoice key scoped and authorized → expiration limits retention
```

**Diagram**

```mermaid
flowchart TD
    N0["Public product description shared"]
    N1["private invoice key scoped and authorized"]
    N0 --> N1
    N2["expiration limits retention"]
    N1 --> N2
```

### 32. How do you monitor Redis memory usage?

**Answer.** Track used memory, resident memory, fragmentation, evictions and key size distribution. Relate memory growth to workload and budgets for replication or persistence overhead.

**Worked example**

```text
Evictions rise before traffic peak → inspect largest keys and TTL distribution → shorten or reshape entries
```

**Diagram**

```mermaid
flowchart TD
    N0["Evictions rise before traffic peak"]
    N1["inspect largest keys and TTL distribution"]
    N0 --> N1
    N2["shorten or reshape entries"]
    N1 --> N2
```

### 33. Cache-aside.

**Answer.** Implement cache-aside with an explicit result for missing records. Treat cache errors separately from database errors so a Redis timeout never fabricates a missing product.

**Worked example**

```text
Read product key → on miss load database → cache found record → return authoritative result
```

**Diagram**

```mermaid
flowchart TD
    N0["Read product key"]
    N1["on miss load database"]
    N0 --> N1
    N2["cache found record"]
    N1 --> N2
    N3["return authoritative result"]
    N2 --> N3
```

### 34. Redis-backed rate limiter.

**Answer.** For a fixed-window limiter use an atomic increment and first-use expiry together. A split increment and expiry can leave a key without a TTL after a crash. Choose a bounded window and document boundary bursts.

**Worked example**

```text
First request atomically sets count 1 and expiry → 101st exceeds limit 100 → reply 429
```

**Diagram**

```mermaid
flowchart TD
    N0["First request atomically sets count 1 and expiry"]
    N1["101st exceeds limit 100"]
    N0 --> N1
    N2["reply 429"]
    N1 --> N2
```

### 35. Session management.

**Answer.** Create an opaque session only after verification, store server-side expiry and scope, rotate on elevation and delete on logout. Test stale cookies after deletion.

**Worked example**

```text
Login creates S1 → privilege change creates S2 and retires S1 → logout deletes S2
```

**Diagram**

```mermaid
flowchart TD
    N0["Login creates S1"]
    N1["privilege change creates S2 and retires S1"]
    N0 --> N1
    N2["logout deletes S2"]
    N1 --> N2
```

### 36. Cache stampede protection.

**Answer.** Coalesce in-flight loads. Across replicas a short lease may reduce duplicate refreshes; correctness must tolerate occasional overlapping loaders. Use bounded waits and version checks if stale fills matter.

**Worked example**

```text
Hot key expires → one replica loads → others wait briefly or serve approved stale version
```

**Diagram**

```mermaid
flowchart TD
    N0["Hot key expires"]
    N1["one replica loads"]
    N0 --> N1
    N2["others wait briefly or serve approved stale version"]
    N1 --> N2
```

### 37. Database fallback when Redis fails.

**Answer.** Give cache calls a short deadline and limit database fallback concurrency. When capacity is exhausted, decline optional reads or serve allowed stale data. Measure how much load the database can absorb.

**Worked example**

```text
Redis goes offline → first bounded set falls back → excess requests receive controlled degradation
```

**Diagram**

```mermaid
flowchart TD
    N0["Redis goes offline"]
    N1["first bounded set falls back"]
    N0 --> N1
    N2["excess requests receive controlled degradation"]
    N1 --> N2
```

## Message queues and event-driven systems

### 1. What is a message queue?

**Answer.** A queue holds units of work until a consumer can process them. It separates the arrival rate from the processing rate, but a growing backlog eventually needs capacity or admission control.

**Worked example**

```text
Checkout accepts export request → queue holds job → worker generates export
```

**Diagram**

```mermaid
flowchart TD
    N0["Checkout accepts export request"]
    N1["queue holds job"]
    N0 --> N1
    N2["worker generates export"]
    N1 --> N2
```

### 2. Why do we use asynchronous background jobs?

**Answer.** Jobs let a request finish once work is durably accepted. The user needs a status resource or another completion signal, and workers need retries and failure reporting.

**Worked example**

```text
POST export → 202 with job ID → poll status until file is ready
```

**Diagram**

```mermaid
flowchart TD
    N0["POST export"]
    N1["202 with job ID"]
    N0 --> N1
    N2["poll status until file is ready"]
    N1 --> N2
```

### 3. What are producers and consumers?

**Answer.** A producer publishes work or events. A consumer receives and processes them. Their contract includes schema, identifiers, retry behavior and delivery expectations.

**Worked example**

```text
Order service emits OrderConfirmed → notification worker consumes event → sends receipt
```

**Diagram**

```mermaid
flowchart TD
    N0["Order service emits OrderConfirmed"]
    N1["notification worker consumes event"]
    N0 --> N1
    N2["sends receipt"]
    N1 --> N2
```

### 4. What is the difference between a queue and a publish-subscribe system?

**Answer.** A work queue shares jobs among competing workers. Publish-subscribe gives each independent subscription its own logical delivery; the workers inside a subscription can still share work.

**Worked example**

```text
One order event → billing subscription processes once logically → analytics subscription processes independently
```

**Diagram**

```mermaid
flowchart TD
    N0["One order event"]
    N1["billing subscription processes once logically"]
    N0 --> N1
    N2["analytics subscription processes independently"]
    N1 --> N2
```

### 5. What is a message broker?

**Answer.** A broker accepts, routes and delivers messages according to configured durability and acknowledgment policies. A publish call returning locally may differ from receiving durable broker confirmation.

**Worked example**

```text
Producer publishes → broker confirms durable acceptance → consumer receives later
```

**Diagram**

```mermaid
flowchart TD
    N0["Producer publishes"]
    N1["broker confirms durable acceptance"]
    N0 --> N1
    N2["consumer receives later"]
    N1 --> N2
```

### 6. What is message acknowledgment?

**Answer.** An acknowledgment tells the broker that processing has reached the agreed completion point. Acknowledging too early risks loss; acknowledging after effects can permit redelivery after a crash.

**Worked example**

```text
Worker commits result → acknowledges delivery → broker advances or removes pending work
```

**Diagram**

```mermaid
flowchart TD
    N0["Worker commits result"]
    N1["acknowledges delivery"]
    N0 --> N1
    N2["broker advances or removes pending work"]
    N1 --> N2
```

### 7. What happens when a consumer crashes while processing a message?

**Answer.** With recoverable delivery, unacknowledged work can return after a lease expires or a connection closes. A crash after a side effect but before acknowledgment can duplicate that effect.

**Worked example**

```text
Worker writes invoice → crashes before ack → next worker receives same message ID
```

**Diagram**

```mermaid
flowchart TD
    N0["Worker writes invoice"]
    N1["crashes before ack"]
    N0 --> N1
    N2["next worker receives same message ID"]
    N1 --> N2
```

### 8. What is a dead-letter queue?

**Answer.** A dead-letter queue isolates messages that could not be processed under policy. Preserve reason and attempt history, alert an owner and redrive only after the cause is understood.

**Worked example**

```text
Malformed job exhausts policy → move to DLQ → correct producer and safely replay
```

**Diagram**

```mermaid
flowchart TD
    N0["Malformed job exhausts policy"]
    N1["move to DLQ"]
    N0 --> N1
    N2["correct producer and safely replay"]
    N1 --> N2
```

### 9. How do message retries work?

**Answer.** Retry transient failures with bounded attempts and a total deadline. Permanent validation failures should be quarantined or reported directly. Side effects need an idempotency strategy.

**Worked example**

```text
Temporary provider outage → delay retry → success acknowledges; repeated failure reaches DLQ
```

**Diagram**

```mermaid
flowchart TD
    N0["Temporary provider outage"]
    N1["delay retry"]
    N0 --> N1
    N2["success acknowledges; repeated failure reaches DLQ"]
    N1 --> N2
```

### 10. What is exponential backoff with jitter?

**Answer.** Exponential backoff increases the delay between attempts and jitter randomizes it across callers. Cap delay and total attempts to keep recovery bounded.

**Worked example**

```text
Backoff ceilings 1s, 2s, 4s → choose random delay below each ceiling → retries spread across time
```

**Diagram**

```mermaid
flowchart TD
    N0["Backoff ceilings 1s, 2s, 4s"]
    N1["choose random delay below each ceiling"]
    N0 --> N1
    N2["retries spread across time"]
    N1 --> N2
```

### 11. What is a poison message?

**Answer.** A poison message consistently fails processing due to its contents or an incompatible consumer. Endless immediate retry can starve valid work or block an ordered partition.

**Worked example**

```text
Unknown required schema version → repeated parser failure → quarantine and alert
```

**Diagram**

```mermaid
flowchart TD
    N0["Unknown required schema version"]
    N1["repeated parser failure"]
    N0 --> N1
    N2["quarantine and alert"]
    N1 --> N2
```

### 12. What is message idempotency?

**Answer.** An idempotent handler gives the same intended business effect under repeated delivery. Use a stable event ID and atomically record local effects with consumption state.

**Worked example**

```text
Event 91 delivered twice → unique processed-event key gates credit → balance increases once
```

**Diagram**

```mermaid
flowchart TD
    N0["Event 91 delivered twice"]
    N1["unique processed-event key gates credit"]
    N0 --> N1
    N2["balance increases once"]
    N1 --> N2
```

### 13. What is at-most-once delivery?

**Answer.** At-most-once delivery permits lost work and avoids broker redelivery under that contract. It can suit low-value transient updates that are soon superseded.

**Worked example**

```text
Acknowledge before processing → worker crashes → update is lost
```

**Diagram**

```mermaid
flowchart TD
    N0["Acknowledge before processing"]
    N1["worker crashes"]
    N0 --> N1
    N2["update is lost"]
    N1 --> N2
```

### 14. What is at-least-once delivery?

**Answer.** At-least-once delivery retries until acknowledgment within the system's retention and failure assumptions. Design consumers for duplicates.

**Worked example**

```text
Write commits → ack lost → redelivery → deduplicated business effect
```

**Diagram**

```mermaid
flowchart TD
    N0["Write commits"]
    N1["ack lost"]
    N0 --> N1
    N2["redelivery"]
    N1 --> N2
    N3["deduplicated business effect"]
    N2 --> N3
```

### 15. What does exactly-once processing mean, and what are its limitations?

**Answer.** Exactly-once guarantees must name their boundary. A broker transaction can coordinate consumed offsets and produced broker records, while an unrelated email provider still needs its own idempotency contract.

**Worked example**

```text
Transactional stream processor commits output and offset → email call outside transaction remains separately recoverable
```

**Diagram**

```mermaid
flowchart TD
    N0["Transactional stream processor commits output and offset"]
    N1["email call outside transaction remains separately recoverable"]
    N0 --> N1
```

### 16. How do you handle duplicate messages?

**Answer.** Insert the message ID into a unique inbox and commit the local business write in the same transaction. Keep deduplication records for the possible replay interval.

**Worked example**

```text
First event inserts inbox ID and updates row → duplicate hits uniqueness constraint → acknowledge existing result
```

**Diagram**

```mermaid
flowchart TD
    N0["First event inserts inbox ID and updates row"]
    N1["duplicate hits uniqueness constraint"]
    N0 --> N1
    N2["acknowledge existing result"]
    N1 --> N2
```

### 17. How do you preserve ordering?

**Answer.** Choose the ordering scope. Partition by entity ID and process that entity's transitions in order. Retries, parallel workers and replay may need sequence numbers or gap detection.

**Worked example**

```text
Order 7 events share key → sequence 3 arrives after 1 → wait for or recover sequence 2
```

**Diagram**

```mermaid
flowchart TD
    N0["Order 7 events share key"]
    N1["sequence 3 arrives after 1"]
    N0 --> N1
    N2["wait for or recover sequence 2"]
    N1 --> N2
```

### 18. What is the transactional outbox pattern?

**Answer.** Write business state and an event row in one local transaction. A relay reads committed rows and publishes later. Duplicate publication is possible if the relay crashes before marking success.

**Worked example**

```text
Order and outbox commit together → relay publishes → consumer deduplicates
```

**Diagram**

```mermaid
flowchart TD
    N0["Order and outbox commit together"]
    N1["relay publishes"]
    N0 --> N1
    N2["consumer deduplicates"]
    N1 --> N2
```

### 19. How do you scale queue consumers?

**Answer.** Increase consumers while monitoring broker partitions, database limits and downstream quotas. More workers help only if the bottleneck accepts additional parallelism.

**Worked example**

```text
Backlog growing → measure worker service time → add workers within downstream budget
```

**Diagram**

```mermaid
flowchart TD
    N0["Backlog growing"]
    N1["measure worker service time"]
    N0 --> N1
    N2["add workers within downstream budget"]
    N1 --> N2
```

### 20. What is backpressure in message processing?

**Answer.** Backpressure limits work in flight when downstream capacity is lower. Use bounded prefetch, concurrency caps, admission limits and queue-age alerts.

**Worked example**

```text
Email provider slows → workers reduce in-flight sends → queue buffers bounded work → admission responds to overload
```

**Diagram**

```mermaid
flowchart TD
    N0["Email provider slows"]
    N1["workers reduce in-flight sends"]
    N0 --> N1
    N2["queue buffers bounded work"]
    N1 --> N2
    N3["admission responds to overload"]
    N2 --> N3
```

### 21. What is the difference between Kafka and RabbitMQ?

**Answer.** Kafka organizes retained append-only partition logs with consumer offsets. RabbitMQ offers exchanges and queues with routing and acknowledgments, among other features. Decide from replay, ordering, routing and operating needs.

**Worked example**

```text
Replay a month of events → retained log; route jobs to work queues → broker routing and acknowledgments
```

**Diagram**

```mermaid
flowchart TD
    N0["Replay a month of events"]
    N1["retained log; route jobs to work queues"]
    N0 --> N1
    N2["broker routing and acknowledgments"]
    N1 --> N2
```

### 22. What are Kafka topics and partitions?

**Answer.** A topic names a stream of records. A partition is an ordered sequence within it. Parallelism and ordering depend on partition count and key choice.

**Worked example**

```text
Order ID selects partition 2 → events append in order → consumer reads partition 2
```

**Diagram**

```mermaid
flowchart TD
    N0["Order ID selects partition 2"]
    N1["events append in order"]
    N0 --> N1
    N2["consumer reads partition 2"]
    N1 --> N2
```

### 23. What are consumer groups?

**Answer.** A Kafka consumer group shares partitions so each partition is assigned to one active consumer within that group at a time under normal group assignment. Other groups consume independently.

**Worked example**

```text
Three partitions and two consumers → one consumer owns two partitions → another group reads all records separately
```

**Diagram**

```mermaid
flowchart TD
    N0["Three partitions and two consumers"]
    N1["one consumer owns two partitions"]
    N0 --> N1
    N2["another group reads all records separately"]
    N1 --> N2
```

### 24. What are offsets?

**Answer.** An offset identifies a record position within a partition. A committed consumer position normally identifies where to resume. Commit timing controls the loss or duplication window.

**Worked example**

```text
Process offset 40 → persist effect → commit next position 41
```

**Diagram**

```mermaid
flowchart TD
    N0["Process offset 40"]
    N1["persist effect"]
    N0 --> N1
    N2["commit next position 41"]
    N1 --> N2
```

### 25. What is event replay?

**Answer.** Replay reprocesses retained history from an earlier position. Build derived views in isolation or suppress external effects to avoid re-sending notifications or charging again.

**Worked example**

```text
New analytics projection → read retained events from beginning → verify and switch readers
```

**Diagram**

```mermaid
flowchart TD
    N0["New analytics projection"]
    N1["read retained events from beginning"]
    N0 --> N1
    N2["verify and switch readers"]
    N1 --> N2
```

### 26. How do you implement delayed and scheduled jobs?

**Answer.** Persist a due time and stable job ID. A scheduler claims due jobs atomically and publishes or executes them. Define time zone, missed-run and duplicate-run behavior.

**Worked example**

```text
Reminder due at 09:00 UTC → scheduler claims lease → worker sends once logically
```

**Diagram**

```mermaid
flowchart TD
    N0["Reminder due at 09:00 UTC"]
    N1["scheduler claims lease"]
    N0 --> N1
    N2["worker sends once logically"]
    N1 --> N2
```

### 27. How do you monitor queue lag?

**Answer.** Measure unprocessed records, age of oldest work, arrival and completion rates. Count alone hides urgency when job cost varies.

**Worked example**

```text
Lag grows 20 jobs/s for 300s → 6000 additional jobs → compare oldest age with target
```

**Diagram**

```mermaid
flowchart TD
    N0["Lag grows 20 jobs/s for 300s"]
    N1["6000 additional jobs"]
    N0 --> N1
    N2["compare oldest age with target"]
    N1 --> N2
```

### 28. How do you handle failed background jobs?

**Answer.** Classify failures, persist diagnostics safely, retry transient causes, isolate permanent failures and provide an operator recovery path. Track failures separately from completed jobs.

**Worked example**

```text
File temporarily unavailable → retry; corrupt format → mark failed with actionable reason
```

**Diagram**

```mermaid
flowchart TD
    N0["File temporarily unavailable"]
    N1["retry; corrupt format"]
    N0 --> N1
    N2["mark failed with actionable reason"]
    N1 --> N2
```

### 29. How do you version event schemas?

**Answer.** Add optional fields with defaults, preserve meaning of existing fields, test old consumers against new producers and version incompatible semantics. Plan for retained old records during replay.

**Worked example**

```text
New optional currency field → old readers ignore it → new readers handle historical events without it
```

**Diagram**

```mermaid
flowchart TD
    N0["New optional currency field"]
    N1["old readers ignore it"]
    N0 --> N1
    N2["new readers handle historical events without it"]
    N1 --> N2
```

### 30. What is event-driven architecture versus request-response architecture?

**Answer.** Request-response gives the caller an immediate outcome or error within a deadline. Event-driven consumers react independently after a fact occurs. Combining them can keep checkout responsive while downstream views converge.

**Worked example**

```text
Synchronous stock reservation commits → publish confirmed fact → asynchronous analytics and notifications
```

**Diagram**

```mermaid
flowchart TD
    N0["Synchronous stock reservation commits"]
    N1["publish confirmed fact"]
    N0 --> N1
    N2["asynchronous analytics and notifications"]
    N1 --> N2
```

## 15. Low-level design and design patterns

Low-level design (LLD) explains what happens *inside* a component. Start with a concrete operation such as cancelling an order. Write down who may request it, which states permit it, and what must change together. Those answers give the objects and methods a purpose.

### Object-oriented design

#### What is encapsulation?

**Answer.** Encapsulation gives one component control over its data and the operations that can change it. A cart exposes add and remove operations so every caller goes through the same quantity checks.

**Worked example**

```text
Cart.add("mug", 2) → reject negative quantities → update private lines
```

**Diagram**

```mermaid
flowchart TD
    N0["Cart.add(&quot;mug&quot;, 2)"]
    N1["reject negative quantities"]
    N0 --> N1
    N2["update private lines"]
    N1 --> N2
```

#### What is abstraction?

**Answer.** Abstraction describes a useful capability while hiding implementation decisions. Checkout needs a way to reserve stock. SQL and locking belong behind that interface, but an out-of-stock outcome must remain visible.

**Worked example**

```text
Checkout requests reserve → inventory arbitrates → reserved or sold out
```

**Diagram**

```mermaid
flowchart TD
    N0["Checkout requests reserve"]
    N1["inventory arbitrates"]
    N0 --> N1
    N2["reserved or sold out"]
    N1 --> N2
```

#### What is inheritance?

**Answer.** Inheritance lets a specialized type reuse or refine behavior from a base type. Use it when callers can rely on the same behavioral contract for every subtype.

**Worked example**

```text
Base report exporter defines export → CSV exporter specializes formatting → caller receives the promised artifact
```

**Diagram**

```mermaid
flowchart TD
    N0["Base report exporter defines export"]
    N1["CSV exporter specializes formatting"]
    N0 --> N1
    N2["caller receives the promised artifact"]
    N1 --> N2
```

#### What is polymorphism?

**Answer.** Polymorphism lets one caller invoke the same operation on different implementations. Define what success and failures mean so substitution preserves correctness.

**Worked example**

```text
Receipt service calls send → email or SMS adapter → delivery receipt
```

**Diagram**

```mermaid
flowchart TD
    N0["Receipt service calls send"]
    N1["email or SMS adapter"]
    N0 --> N1
    N2["delivery receipt"]
    N1 --> N2
```

#### What is composition versus inheritance?

**Answer.** Composition gives an object collaborators it can combine. Inheritance specializes a base type. If channel and retry policy vary independently, composing them avoids a subclass for every combination.

**Worked example**

```text
Email sender plus retry policy → same sender plus different policy → no change to message formatting
```

**Diagram**

```mermaid
flowchart TD
    N0["Email sender plus retry policy"]
    N1["same sender plus different policy"]
    N0 --> N1
    N2["no change to message formatting"]
    N1 --> N2
```

#### What are SOLID principles?

**Answer.** SOLID groups five heuristics about responsibility, extension, substitution, small interfaces and dependency direction. Apply one to a specific source of change and explain its cost.

**Worked example**

```text
Provider adds a refund API → extend refund capability separately → existing read-only clients stay simple
```

**Diagram**

```mermaid
flowchart TD
    N0["Provider adds a refund API"]
    N1["extend refund capability separately"]
    N0 --> N1
    N2["existing read-only clients stay simple"]
    N1 --> N2
```

#### Explain the Single Responsibility Principle.

**Answer.** Give a module one coherent reason to change. Tax policy and PDF layout have different owners, tests and release triggers even if both affect the invoice.

**Worked example**

```text
Change tax rule → test calculator → invoice layout unaffected
```

**Diagram**

```mermaid
flowchart TD
    N0["Change tax rule"]
    N1["test calculator"]
    N0 --> N1
    N2["invoice layout unaffected"]
    N1 --> N2
```

#### Explain the Open/Closed Principle.

**Answer.** Leave a stable extension point when a family of behaviors changes frequently. Too many speculative extension points make a small problem harder.

**Worked example**

```text
New seasonal pricing rule → implement pricing interface → register policy at composition root
```

**Diagram**

```mermaid
flowchart TD
    N0["New seasonal pricing rule"]
    N1["implement pricing interface"]
    N0 --> N1
    N2["register policy at composition root"]
    N1 --> N2
```

#### Explain the Liskov Substitution Principle.

**Answer.** A subtype must preserve promises made to callers, including allowed inputs, outcomes and invariants. A subtype that unexpectedly throws for a promised operation breaks substitution.

**Worked example**

```text
Reader contract promises any existing key → adapter rejects large keys → contract test exposes mismatch
```

**Diagram**

```mermaid
flowchart TD
    N0["Reader contract promises any existing key"]
    N1["adapter rejects large keys"]
    N0 --> N1
    N2["contract test exposes mismatch"]
    N1 --> N2
```

#### Explain Interface Segregation.

**Answer.** Split contracts by consumer need. A receipt viewer should only depend on reading invoices, so a storage implementation can support viewing without exposing deletion.

**Worked example**

```text
Viewer receives InvoiceReader → reads receipt → no administrative operations in its API
```

**Diagram**

```mermaid
flowchart TD
    N0["Viewer receives InvoiceReader"]
    N1["reads receipt"]
    N0 --> N1
    N2["no administrative operations in its API"]
    N1 --> N2
```

#### Explain Dependency Inversion.

**Answer.** High-level policy depends on an interface expressed in business terms. Infrastructure implements it. The checkout policy can then be tested without a real payment network.

**Worked example**

```text
Checkout owns PaymentPort → provider adapter implements it → startup connects the two
```

**Diagram**

```mermaid
flowchart TD
    N0["Checkout owns PaymentPort"]
    N1["provider adapter implements it"]
    N0 --> N1
    N2["startup connects the two"]
    N1 --> N2
```

#### What is dependency injection?

**Answer.** Pass an object's dependencies in from outside. This is a construction technique; the interface's meaning still determines whether the dependency design is sound.

**Worked example**

```text
Construct checkout with fake clock → advance time → assert reservation expires deterministically
```

**Diagram**

```mermaid
flowchart TD
    N0["Construct checkout with fake clock"]
    N1["advance time"]
    N0 --> N1
    N2["assert reservation expires deterministically"]
    N1 --> N2
```

#### What is tight coupling versus loose coupling?

**Answer.** Tightly coupled code relies on another component's internals or release timing. A stable narrow contract reduces that dependence, although behavior changes can still affect consumers.

**Worked example**

```text
Checkout reads provider-specific response fields → adapter maps them to PaymentResult → checkout handles stable outcomes
```

**Diagram**

```mermaid
flowchart TD
    N0["Checkout reads provider-specific response fields"]
    N1["adapter maps them to PaymentResult"]
    N0 --> N1
    N2["checkout handles stable outcomes"]
    N1 --> N2
```

#### What is cohesion?

**Answer.** Cohesion measures how closely the responsibilities of a module belong together. Keeping reservation rules together makes it easier to find every path that can release stock.

**Worked example**

```text
Reserve, expire and release → inventory reservation module → one owner for stock transitions
```

**Diagram**

```mermaid
flowchart TD
    N0["Reserve, expire and release"]
    N1["inventory reservation module"]
    N0 --> N1
    N2["one owner for stock transitions"]
    N1 --> N2
```

#### What is separation of concerns?

**Answer.** Separate transport, business decisions and persistence so each can change independently. Carry the right transaction boundary across the layers.

**Worked example**

```text
HTTP controller validates shape → use case decides eligibility → repository persists transaction
```

**Diagram**

```mermaid
flowchart TD
    N0["HTTP controller validates shape"]
    N1["use case decides eligibility"]
    N0 --> N1
    N2["repository persists transaction"]
    N1 --> N2
```

#### What are DRY, KISS and YAGNI?

**Answer.** DRY removes duplicate knowledge, KISS favors a design a team can understand, and YAGNI postpones unsupported requirements. Two similar lines may represent two business rules that will evolve separately.

**Worked example**

```text
One verified tax policy used by two checkout flows → extract calculator → leave hypothetical currencies for a real requirement
```

**Diagram**

```mermaid
flowchart TD
    N0["One verified tax policy used by two checkout flows"]
    N1["extract calculator"]
    N0 --> N1
    N2["leave hypothetical currencies for a real requirement"]
    N1 --> N2
```

### Design patterns

#### Singleton — Manage a single shared service instance? (P0)

**Answer.** Share one instance within an explicitly defined lifetime. A module-level pool is typically one pool per process. Replicas each create their own, so count total connections.

**Worked example**

```text
4 processes × 8 pool slots → up to 32 connections
```

**Diagram**

```mermaid
flowchart TD
    N0["4 processes × 8 pool slots"]
    N1["up to 32 connections"]
    N0 --> N1
```

#### Factory — Create different payment providers? (P0)

**Answer.** A factory selects and constructs a compatible implementation. Keep selection separate from charging so the checkout use case never needs provider credentials or constructors.

**Worked example**

```text
Merchant configuration → provider factory → configured payment adapter
```

**Diagram**

```mermaid
flowchart TD
    N0["Merchant configuration"]
    N1["provider factory"]
    N0 --> N1
    N2["configured payment adapter"]
    N1 --> N2
```

#### Strategy — Switch between pricing strategies? (P0)

**Answer.** A strategy packages one interchangeable algorithm. Require every strategy to use the same units and rounding rules.

**Worked example**

```text
Cart subtotal → choose wholesale strategy → price in minor currency units
```

**Diagram**

```mermaid
flowchart TD
    N0["Cart subtotal"]
    N1["choose wholesale strategy"]
    N0 --> N1
    N2["price in minor currency units"]
    N1 --> N2
```

#### Observer — Notify subscribers of state changes? (P0)

**Answer.** An observer subscribes to local state changes. Define cleanup and what happens when a listener fails. In-process notification alone provides no durable delivery guarantee.

**Worked example**

```text
Order changes state → observers update local views → unsubscribe on teardown
```

**Diagram**

```mermaid
flowchart TD
    N0["Order changes state"]
    N1["observers update local views"]
    N0 --> N1
    N2["unsubscribe on teardown"]
    N1 --> N2
```

#### Adapter — Integrate incompatible provider APIs? (P0)

**Answer.** An adapter translates an external API into the application's contract. Preserve ambiguous outcomes rather than converting every timeout into a decline.

**Worked example**

```text
Provider times out → adapter returns unknown outcome → reconcile by provider reference
```

**Diagram**

```mermaid
flowchart TD
    N0["Provider times out"]
    N1["adapter returns unknown outcome"]
    N0 --> N1
    N2["reconcile by provider reference"]
    N1 --> N2
```

#### Repository — Separate data access and business logic? (P0)

**Answer.** A repository exposes domain-oriented reads and writes and owns their database translation. Keep transaction ownership explicit for multi-step changes.

**Worked example**

```text
Order service asks for pending orders → repository runs indexed query → returns domain records
```

**Diagram**

```mermaid
flowchart TD
    N0["Order service asks for pending orders"]
    N1["repository runs indexed query"]
    N0 --> N1
    N2["returns domain records"]
    N1 --> N2
```

#### Dependency injection — Make services testable and interchangeable? (P0)

**Answer.** Supply dependencies at construction. Pick production adapters in startup code and substitutes in tests.

**Worked example**

```text
new Checkout(fakeGateway) → simulate provider timeout → assert pending order outcome
```

**Diagram**

```mermaid
flowchart TD
    N0["new Checkout(fakeGateway)"]
    N1["simulate provider timeout"]
    N0 --> N1
    N2["assert pending order outcome"]
    N1 --> N2
```

#### Decorator — Add logging or caching to existing functions? (P1)

**Answer.** Wrap the same interface to add behavior around a call. Decide where measurements start and whether retries count individually.

**Worked example**

```text
Metrics decorator starts timer → gateway call → record outcome and duration
```

**Diagram**

```mermaid
flowchart TD
    N0["Metrics decorator starts timer"]
    N1["gateway call"]
    N0 --> N1
    N2["record outcome and duration"]
    N1 --> N2
```

#### Facade — Simplify access to complex services? (P1)

**Answer.** A facade offers a simpler entry point over several collaborators. Its contract should expose meaningful failure states when the underlying work can partially complete.

**Worked example**

```text
startCheckout → reserve inventory and initiate payment → return order state
```

**Diagram**

```mermaid
flowchart TD
    N0["startCheckout"]
    N1["reserve inventory and initiate payment"]
    N0 --> N1
    N2["return order state"]
    N1 --> N2
```

#### Builder — Construct complex objects? (P1)

**Answer.** A builder collects configuration progressively and validates the complete result at build time. It suits many optional fields with cross-field constraints.

**Worked example**

```text
Choose delivery channel and recipient → build → reject missing address for email
```

**Diagram**

```mermaid
flowchart TD
    N0["Choose delivery channel and recipient"]
    N1["build"]
    N0 --> N1
    N2["reject missing address for email"]
    N1 --> N2
```

#### Command — Encapsulate operations as objects? (P1)

**Answer.** A command represents intent as data. Include actor, target and operation ID when it may be queued or replayed. Validate permission again at the point of execution.

**Worked example**

```text
CancelOrder command → load current state → cancel only if still eligible
```

**Diagram**

```mermaid
flowchart TD
    N0["CancelOrder command"]
    N1["load current state"]
    N0 --> N1
    N2["cancel only if still eligible"]
    N1 --> N2
```

#### State — Model an order lifecycle? (P1)

**Answer.** A state machine defines permitted transitions and their effects. It prevents impossible combinations such as shipped and awaiting payment at once.

**Worked example**

```text
Pending payment → confirmed → shipped; cancel after shipment requires return workflow
```

**Diagram**

```mermaid
flowchart TD
    N0["Pending payment"]
    N1["confirmed"]
    N0 --> N1
    N2["shipped; cancel after shipment requires return workflow"]
    N1 --> N2
```

#### Chain of responsibility — How does middleware processing work? (P1)

**Answer.** Pass a request through ordered handlers. A handler may stop the chain, so authentication and validation order changes behavior.

**Worked example**

```text
Authenticate → authorize → validate payload → invoke use case
```

**Diagram**

```mermaid
flowchart TD
    N0["Authenticate"]
    N1["authorize"]
    N0 --> N1
    N2["validate payload"]
    N1 --> N2
    N3["invoke use case"]
    N2 --> N3
```

#### Abstract factory — Create families of related objects? (P2)

**Answer.** An abstract factory supplies a compatible family of collaborators. Use when mixing components from different providers would break a shared assumption.

**Worked example**

```text
Select region-specific provider → create matching charger and refund client → shared account configuration
```

**Diagram**

```mermaid
flowchart TD
    N0["Select region-specific provider"]
    N1["create matching charger and refund client"]
    N0 --> N1
    N2["shared account configuration"]
    N1 --> N2
```

#### Template method — Define reusable processing steps? (P2)

**Answer.** A template method fixes the sequence of an algorithm while subclasses supply selected steps. Keep failure and cleanup behavior in the common flow.

**Worked example**

```text
Import template opens input → specialized parser reads rows → common code commits and closes
```

**Diagram**

```mermaid
flowchart TD
    N0["Import template opens input"]
    N1["specialized parser reads rows"]
    N0 --> N1
    N2["common code commits and closes"]
    N1 --> N2
```

### Practical TypeScript designs

#### P0 — Design a notification service.

**Answer.** Separate message construction, routing and delivery. Record delivery attempts by notification ID and channel, and test a timeout after provider acceptance.

**Worked example**

```ts
interface Sender { send(message: { id: string; body: string }): Promise<{ receipt: string }> }
```

**Diagram**

```mermaid
flowchart TD
    N0["Notification"]
    N1["select channel"]
    N0 --> N1
    N2["persist delivery outcome"]
    N1 --> N2
```

#### P0 — Design a parking lot.

**Answer.** Model spots, vehicles and tickets. A spot allocator chooses compatible capacity and atomically claims it. Test two drivers targeting the last spot.

**Worked example**

```ts
type Spot = { id: string; size: "small" | "large"; ticketId: string | null };
```

**Diagram**

```mermaid
flowchart TD
    N0["Entry request"]
    N1["claim compatible spot"]
    N0 --> N1
    N2["issue ticket"]
    N1 --> N2
```

#### P0 — Design a shopping cart.

**Answer.** Own lines by SKU and derive totals in integer minor units within one currency. Recheck stock and price at checkout because a cart is only a draft.

**Worked example**

```ts
type CartLine = { sku: string; quantity: number; unitCents: number };
```

**Diagram**

```mermaid
flowchart TD
    N0["Add item"]
    N1["validate quantity"]
    N0 --> N1
    N2["derive subtotal"]
    N1 --> N2
```

#### P0 — Design an order management system.

**Answer.** Model order state transitions and an idempotent purchase attempt. Persist reservation, order and outbox event in one local transaction where they share a database.

**Worked example**

```ts
type OrderState = "pendingPayment" | "confirmed" | "cancelled" | "shipped";
```

**Diagram**

```mermaid
flowchart TD
    N0["Attempt key"]
    N1["reserve and record"]
    N0 --> N1
    N2["confirm or reconcile"]
    N1 --> N2
```

#### P0 — Design an LRU cache.

**Answer.** Use a key lookup plus recency order. A successful get moves the entry to newest; eviction removes the oldest. Test updating an existing key at capacity.

**Worked example**

```ts
interface Cache<K,V> { get(key: K): V | undefined; set(key: K, value: V): void }
```

**Diagram**

```mermaid
flowchart TD
    N0["Capacity 2 holds A,B"]
    N1["read A then add C"]
    N0 --> N1
    N2["evict B"]
    N1 --> N2
```

#### P0 — Design a rate limiter.

**Answer.** Encapsulate policy, clock and atomic storage. In a token bucket refill by elapsed time, cap at capacity and consume only when enough tokens remain.

**Worked example**

```ts
type LimitResult = { allowed: true } | { allowed: false; retryAfterMs: number };
```

**Diagram**

```mermaid
flowchart TD
    N0["Empty bucket"]
    N1["time elapses"]
    N0 --> N1
    N2["compute refill and decide atomically"]
    N1 --> N2
```

#### P0 — Design a payment processing module.

**Answer.** Use stable attempt IDs and explicit uncertain outcomes. Store provider references; retry with the same ID or query status after a timeout.

**Worked example**

```ts
type ChargeResult = { status: "paid"; reference: string } | { status: "declined" | "pending" };
```

**Diagram**

```mermaid
flowchart TD
    N0["Submit payment"]
    N1["response lost"]
    N0 --> N1
    N2["reconcile original attempt"]
    N1 --> N2
```

#### P1 — Design a logging framework.

**Answer.** Separate structured records, level filtering, redaction and output sinks. Bound buffering when a sink is slow and decide which records require durable delivery.

**Worked example**

```ts
interface LogSink { write(record: { level: string; event: string; requestId: string }): Promise<void> }
```

**Diagram**

```mermaid
flowchart TD
    N0["Build event"]
    N1["redact sensitive fields"]
    N0 --> N1
    N2["dispatch to sink"]
    N1 --> N2
```

#### P1 — Design a file storage system.

**Answer.** Separate file metadata and authorization from byte storage. Finalize the metadata only after validating upload completion; expire abandoned uploads.

**Worked example**

```ts
type FileState = "uploading" | "ready" | "rejected";
```

**Diagram**

```mermaid
flowchart TD
    N0["Authorize upload"]
    N1["store and validate bytes"]
    N0 --> N1
    N2["mark file ready"]
    N1 --> N2
```

#### P1 — Design a meeting room booking system.

**Answer.** Represent bookings as half-open intervals. Enforce non-overlap for active bookings at the storage boundary; application-only prechecks can race.

**Worked example**

```ts
const overlaps = (a: {start:number; end:number}, b: {start:number; end:number}) => a.start < b.end && b.start < a.end;
```

**Diagram**

```mermaid
flowchart TD
    N0["09:00–10:00 and 10:00–11:00"]
    N1["no overlap"]
    N0 --> N1
    N2["both may book"]
    N1 --> N2
```

#### P1 — Design a library management system.

**Answer.** Distinguish a title from a physical copy. A loan references one copy and one member. Enforce one active loan per copy and define return and renewal rules.

**Worked example**

```ts
type Loan = { copyId: string; memberId: string; dueAt: Date; returnedAt: Date | null };
```

**Diagram**

```mermaid
flowchart TD
    N0["Reserve title"]
    N1["claim available copy"]
    N0 --> N1
    N2["create active loan"]
    N1 --> N2
```

#### P1 — Design a movie ticket booking system.

**Answer.** Identify inventory by show and seat. Hold with a deadline, confirm conditionally and reconcile payments that finish after expiry. Test concurrent clicks on seat A7.

**Worked example**

```ts
type SeatKey = { showId: string; seat: string };
```

**Diagram**

```mermaid
flowchart TD
    N0["Claim A7 for show 8"]
    N1["temporary hold"]
    N0 --> N1
    N2["confirm only valid hold"]
    N1 --> N2
```

#### P0 — Design an extensible LLM provider interface.

**Answer.** Define a provider-neutral request, stream events, cancellation and usage reporting. Represent unsupported capabilities explicitly to avoid silently changing the request.

**Worked example**

```ts
interface ModelProvider { stream(prompt: string, signal: AbortSignal): AsyncIterable<string> }
```

**Diagram**

```mermaid
flowchart TD
    N0["Call provider interface"]
    N1["adapter translates events"]
    N0 --> N1
    N2["UI receives text deltas"]
    N1 --> N2
```

#### P1 — Design an AI tool execution framework.

**Answer.** Model each tool with a validated input schema, required permission and execution contract. Persist approval and execution identity for actions with external effects.

**Worked example**

```ts
type ToolRun = { runId: string; actorId: string; toolName: string; status: "pending" | "approved" | "completed" };
```

**Diagram**

```mermaid
flowchart TD
    N0["Validate request"]
    N1["verify scope and approval"]
    N0 --> N1
    N2["execute once logically and audit"]
    N1 --> N2
```

## 16. High-level system design

High-level design (HLD) explains how separately running components cooperate. Begin by tracing one successful operation, then interrupt it immediately before and after each durable write. These two interruption points often require different recovery behavior.

### System design fundamentals and production decisions

#### What is scalability?

**Answer.** Scalability is the ability to handle increased demand while meeting a stated performance objective. It depends on which resource limits the workload. Measure peak reads and writes separately.

**Worked example**

```text
Double API replicas → throughput rises until database saturates → measure next limit
```

**Diagram**

```mermaid
flowchart TD
    N0["Double API replicas"]
    N1["throughput rises until database saturates"]
    N0 --> N1
    N2["measure next limit"]
    N1 --> N2
```

#### What is horizontal versus vertical scaling?

**Answer.** Vertical scaling increases one machine's resources. Horizontal scaling adds machines but requires distributing work and coordinating state. A single hot inventory row can still serialize purchases.

**Worked example**

```text
Read traffic doubles → add stateless replicas; single slow query → inspect plan before scaling
```

**Diagram**

```mermaid
flowchart TD
    N0["Read traffic doubles"]
    N1["add stateless replicas; single slow query"]
    N0 --> N1
    N2["inspect plan before scaling"]
    N1 --> N2
```

#### What is availability?

**Answer.** Availability is the fraction of eligible operations that meet the service's success criteria over a window. Define the denominator and whether excessively slow responses count.

**Worked example**

```text
99950 successful checkouts out of 100000 eligible attempts → 99.95 percent observed success
```

**Diagram**

```mermaid
flowchart TD
    N0["99950 successful checkouts out of 100000 eligible attempts"]
    N1["99.95 percent observed success"]
    N0 --> N1
```

#### What is reliability?

**Answer.** Reliability means delivering the intended behavior consistently under stated conditions. Returning HTTP 200 while recording duplicate orders can look available and still violate reliability requirements.

**Worked example**

```text
Retry checkout after lost response → one order and correct total → invariant preserved
```

**Diagram**

```mermaid
flowchart TD
    N0["Retry checkout after lost response"]
    N1["one order and correct total"]
    N0 --> N1
    N2["invariant preserved"]
    N1 --> N2
```

#### What is fault tolerance?

**Answer.** Fault tolerance means continuing a specified function through a specified failure. Name the failure domain and test it while the system is under load.

**Worked example**

```text
Terminate one API replica → load balancer removes it → remaining replicas meet latency target
```

**Diagram**

```mermaid
flowchart TD
    N0["Terminate one API replica"]
    N1["load balancer removes it"]
    N0 --> N1
    N2["remaining replicas meet latency target"]
    N1 --> N2
```

#### What is latency versus throughput?

**Answer.** Latency measures elapsed time for a request. Throughput counts completions per unit time. Once a dependency saturates, adding concurrency can mostly increase queueing time.

**Worked example**

```text
Arrival rate exceeds worker completion rate → queue grows → p95 completion latency rises
```

**Diagram**

```mermaid
flowchart TD
    N0["Arrival rate exceeds worker completion rate"]
    N1["queue grows"]
    N0 --> N1
    N2["p95 completion latency rises"]
    N1 --> N2
```

#### What is a single point of failure?

**Answer.** A single point of failure is a component whose loss breaks the required service. Duplicate instances can still share a failure domain such as one power zone or credential.

**Worked example**

```text
Three APIs depend on one database → database outage → all checkout writes stop
```

**Diagram**

```mermaid
flowchart TD
    N0["Three APIs depend on one database"]
    N1["database outage"]
    N0 --> N1
    N2["all checkout writes stop"]
    N1 --> N2
```

#### What is load balancing?

**Answer.** Load balancing selects a healthy destination for traffic. Include health checks, draining and capacity headroom so moving load away from a failed replica does not overload the survivors.

**Worked example**

```text
Replica begins shutdown → stop new traffic → allow in-flight requests to drain
```

**Diagram**

```mermaid
flowchart TD
    N0["Replica begins shutdown"]
    N1["stop new traffic"]
    N0 --> N1
    N2["allow in-flight requests to drain"]
    N1 --> N2
```

#### What are common load-balancing algorithms?

**Answer.** Round robin rotates across replicas; weighted routing accounts for capacity; least connections considers active connections; hashing preserves affinity. Connection count can misrepresent CPU demand.

**Worked example**

```text
One server has long-lived idle sockets → least-connections may underuse it → compare actual utilization
```

**Diagram**

```mermaid
flowchart TD
    N0["One server has long-lived idle sockets"]
    N1["least-connections may underuse it"]
    N0 --> N1
    N2["compare actual utilization"]
    N1 --> N2
```

#### What is stateless versus stateful architecture?

**Answer.** A stateless handler can process the next request using the request and shared storage. A stateful component owns information that affects subsequent operations and needs recovery or routing rules.

**Worked example**

```text
Checkout retry reaches a different API → shared attempt record found → replay existing result
```

**Diagram**

```mermaid
flowchart TD
    N0["Checkout retry reaches a different API"]
    N1["shared attempt record found"]
    N0 --> N1
    N2["replay existing result"]
    N1 --> N2
```

#### What is database replication?

**Answer.** Replication maintains copies of the same data. It can help reads and recovery but introduces lag, promotion and consistency decisions. Replicas also replicate accidental deletions.

**Worked example**

```text
Primary commits order → follower applies log later → immediate history read may be stale
```

**Diagram**

```mermaid
flowchart TD
    N0["Primary commits order"]
    N1["follower applies log later"]
    N0 --> N1
    N2["immediate history read may be stale"]
    N1 --> N2
```

#### What is database sharding?

**Answer.** Sharding splits ownership of different records across nodes. Pick a shard key around frequent access patterns, skew and transactions that should remain local.

**Worked example**

```text
Tenant ID routes order to shard → tenant history stays local → global report merges results
```

**Diagram**

```mermaid
flowchart TD
    N0["Tenant ID routes order to shard"]
    N1["tenant history stays local"]
    N0 --> N1
    N2["global report merges results"]
    N1 --> N2
```

#### What is consistent hashing?

**Answer.** Consistent hashing maps keys and nodes onto a logical ring. Adding a node moves a subset of keys instead of remapping most of them. Virtual nodes can improve balance; a single hot key remains hot.

**Worked example**

```text
Add cache node → move neighboring key ranges → most keys keep their owner
```

**Diagram**

```mermaid
flowchart TD
    N0["Add cache node"]
    N1["move neighboring key ranges"]
    N0 --> N1
    N2["most keys keep their owner"]
    N1 --> N2
```

#### What is the CAP theorem?

**Answer.** CAP describes what happens during a network partition. A replicated system cannot guarantee both linearizable operations and a successful response to every request at every nonfailed node. This is a decision per operation.

**Worked example**

```text
Two disconnected regions see one mug → require one authority and reject some writes, or accept conflicts for later resolution
```

**Diagram**

```mermaid
flowchart TD
    N0["Two disconnected regions see one mug"]
    N1["require one authority and reject some writes, or accept conflicts for later resolution"]
    N0 --> N1
```

#### What is strong consistency?

**Answer.** In interviews, clarify whether strong consistency means linearizability. A read beginning after a completed write then observes that write or a later one for the same object. Concurrent operations need a valid ordering.

**Worked example**

```text
Purchase commits and returns → later stock read → observes zero or subsequent restock
```

**Diagram**

```mermaid
flowchart TD
    N0["Purchase commits and returns"]
    N1["later stock read"]
    N0 --> N1
    N2["observes zero or subsequent restock"]
    N1 --> N2
```

#### What is eventual consistency?

**Answer.** If updates stop and communication resumes, replicas eventually converge under the system's rules. This alone gives no bound on staleness or guarantee that a user sees their own last write.

**Worked example**

```text
New order exists → history projection briefly omits it → event applied and history converges
```

**Diagram**

```mermaid
flowchart TD
    N0["New order exists"]
    N1["history projection briefly omits it"]
    N0 --> N1
    N2["event applied and history converges"]
    N1 --> N2
```

#### What is the PACELC theorem?

**Answer.** PACELC extends the discussion to healthy operation. During a partition consider availability versus consistency; else consider latency versus consistency when coordination costs time.

**Worked example**

```text
Cross-region synchronous confirmation → fresher coordinated result → extra round-trip latency
```

**Diagram**

```mermaid
flowchart TD
    N0["Cross-region synchronous confirmation"]
    N1["fresher coordinated result"]
    N0 --> N1
    N2["extra round-trip latency"]
    N1 --> N2
```

#### What is a distributed system?

**Answer.** A distributed system contains independently running components communicating over a network. Each has its own failure and timing behavior, so a caller can lose the reply after a successful write.

**Worked example**

```text
Database commits → network reply lost → application must resolve ambiguous result
```

**Diagram**

```mermaid
flowchart TD
    N0["Database commits"]
    N1["network reply lost"]
    N0 --> N1
    N2["application must resolve ambiguous result"]
    N1 --> N2
```

#### What is a distributed transaction?

**Answer.** A distributed transaction coordinates a single outcome across participants. Two-phase commit asks participants to prepare and then commit or abort; prepared resources may wait during failures. A saga gives a different business guarantee.

**Worked example**

```text
Prepare debit and credit → coordinator records decision → participants commit or recover decision
```

**Diagram**

```mermaid
flowchart TD
    N0["Prepare debit and credit"]
    N1["coordinator records decision"]
    N0 --> N1
    N2["participants commit or recover decision"]
    N1 --> N2
```

#### What are distributed locks?

**Answer.** A distributed lock coordinates access across processes. Leases can expire while an old owner is paused. For critical writes, make the protected system reject stale fencing tokens.

**Worked example**

```text
A receives token 8 and pauses → B writes with 9 → storage rejects late write with 8
```

**Diagram**

```mermaid
flowchart TD
    N0["A receives token 8 and pauses"]
    N1["B writes with 9"]
    N0 --> N1
    N2["storage rejects late write with 8"]
    N1 --> N2
```

#### What is an API gateway?

**Answer.** An API gateway is a front door for routing, authentication checks, quotas and observability. Keep business authorization close to each protected resource and plan for gateway failure.

**Worked example**

```text
Mobile request → gateway checks credential and routes → orders service checks ownership
```

**Diagram**

```mermaid
flowchart TD
    N0["Mobile request"]
    N1["gateway checks credential and routes"]
    N0 --> N1
    N2["orders service checks ownership"]
    N1 --> N2
```

#### What is a CDN?

**Answer.** A CDN caches eligible content near clients. Correct cache keys and response policies matter because a shared edge can otherwise deliver the wrong representation.

**Worked example**

```text
Public product image → edge miss fills from origin → nearby shopper receives edge hit
```

**Diagram**

```mermaid
flowchart TD
    N0["Public product image"]
    N1["edge miss fills from origin"]
    N0 --> N1
    N2["nearby shopper receives edge hit"]
    N1 --> N2
```

#### What is object storage?

**Answer.** Object storage addresses byte objects by keys, with metadata and API-based access. Store ownership and business relationships separately and control access to object downloads.

**Worked example**

```text
Create private invoice object → record object key in order database → authorize short-lived download
```

**Diagram**

```mermaid
flowchart TD
    N0["Create private invoice object"]
    N1["record object key in order database"]
    N0 --> N1
    N2["authorize short-lived download"]
    N1 --> N2
```

#### What is data partitioning?

**Answer.** Partitioning divides a dataset by range, hash or list. It can aid pruning or maintenance within one database or distribute data across nodes. Choose keys based on actual queries.

**Worked example**

```text
Partition orders by month → January query scans January → archive old partition
```

**Diagram**

```mermaid
flowchart TD
    N0["Partition orders by month"]
    N1["January query scans January"]
    N0 --> N1
    N2["archive old partition"]
    N1 --> N2
```

#### What is a database read replica?

**Answer.** A read replica serves a copy of primary data. Route reads based on freshness needs, monitor lag and avoid treating stale data as authority for a purchase decision.

**Worked example**

```text
Analytics reads follower → checkout reads authoritative inventory → dashboard tolerates delay
```

**Diagram**

```mermaid
flowchart TD
    N0["Analytics reads follower"]
    N1["checkout reads authoritative inventory"]
    N0 --> N1
    N2["dashboard tolerates delay"]
    N1 --> N2
```

#### What is a read-heavy versus write-heavy system?

**Answer.** Classify workload by volume and cost, not only count. Read-heavy catalogs benefit from caching; write-heavy event ingestion depends on batching, partitioning and index maintenance.

**Worked example**

```text
10000 catalog reads per sale → cache descriptions; one expensive inventory write still governs oversell
```

**Diagram**

```mermaid
flowchart TD
    N0["10000 catalog reads per sale"]
    N1["cache descriptions; one expensive inventory write still governs oversell"]
    N0 --> N1
```

#### How do you choose between SQL and NoSQL?

**Answer.** Start with relationships, invariants, query shapes and transaction boundaries. Relational tables fit cross-row constraints; key-value or document models can fit predictable key-based access patterns.

**Worked example**

```text
Order and stock need atomic update → relational transaction; temporary view by ID → key-value cache
```

**Diagram**

```mermaid
flowchart TD
    N0["Order and stock need atomic update"]
    N1["relational transaction; temporary view by ID"]
    N0 --> N1
    N2["key-value cache"]
    N1 --> N2
```

#### How do you estimate storage requirements?

**Answer.** Estimate records per day × bytes per record × retention. Add indexes, replicas, logs, backups and headroom explicitly. Label decimal or binary units and vary uncertain assumptions.

**Worked example**

```text
100000 orders/day × 2 kB × 365 → 73 GB raw/year → three full copies about 219 GB before indexes
```

**Diagram**

```mermaid
flowchart TD
    N0["100000 orders/day × 2 kB × 365"]
    N1["73 GB raw/year"]
    N0 --> N1
    N2["three full copies about 219 GB before indexes"]
    N1 --> N2
```

#### How do you estimate requests per second?

**Answer.** Convert daily operations into average RPS and estimate peak separately using measured or stated assumptions. Distinguish browser requests from downstream fan-out.

**Worked example**

```text
8640000 reads/day divided by 86400 → 100 reads/s average → assumed 8× peak gives 800/s
```

**Diagram**

```mermaid
flowchart TD
    N0["8640000 reads/day divided by 86400"]
    N1["100 reads/s average"]
    N0 --> N1
    N2["assumed 8× peak gives 800/s"]
    N1 --> N2
```

#### How do you identify and eliminate system bottlenecks?

**Answer.** Trace a representative slow path and measure service time, queueing and saturation per component. Change one limiting factor and repeat at the same offered load.

**Worked example**

```text
Database span dominates → inspect plan and index → remeasure p95 plus write overhead
```

**Diagram**

```mermaid
flowchart TD
    N0["Database span dominates"]
    N1["inspect plan and index"]
    N0 --> N1
    N2["remeasure p95 plus write overhead"]
    N1 --> N2
```

#### What are SLI, SLO and SLA?

**Answer.** An SLI is a measurement, an SLO its target and an SLA a commitment with defined obligations. Define the window and exclusions before interpreting the numbers.

**Worked example**

```text
SLI eligible successful checkouts → SLO 99.9 percent monthly → SLA defines customer remedy
```

**Diagram**

```mermaid
flowchart TD
    N0["SLI eligible successful checkouts"]
    N1["SLO 99.9 percent monthly"]
    N0 --> N1
    N2["SLA defines customer remedy"]
    N1 --> N2
```

#### What is redundancy?

**Answer.** Redundancy gives a function multiple ways to continue. Copies need independent failure domains and a tested failover mechanism. Extra instances sharing one bottleneck may add little resilience.

**Worked example**

```text
Deploy across zones → simulate zone loss → verify surviving capacity
```

**Diagram**

```mermaid
flowchart TD
    N0["Deploy across zones"]
    N1["simulate zone loss"]
    N0 --> N1
    N2["verify surviving capacity"]
    N1 --> N2
```

#### What are RPO and RTO?

**Answer.** RPO is the maximum acceptable data loss measured in time. RTO is the target time to restore service. Track actual restore drills against both.

**Worked example**

```text
RPO 5 minutes and RTO 30 minutes → recover to 10:12 after 10:15 incident → serve traffic by 10:45
```

**Diagram**

```mermaid
flowchart TD
    N0["RPO 5 minutes and RTO 30 minutes"]
    N1["recover to 10:12 after 10:15 incident"]
    N0 --> N1
    N2["serve traffic by 10:45"]
    N1 --> N2
```

#### What is disaster recovery?

**Answer.** Disaster recovery restores service after major loss. Document backups, credentials, dependency order, traffic switching and data validation. A backup is useful only if restoration succeeds.

**Worked example**

```text
Restore clean database → replay logs → validate orders and reconcile payments → reopen checkout
```

**Diagram**

```mermaid
flowchart TD
    N0["Restore clean database"]
    N1["replay logs"]
    N0 --> N1
    N2["validate orders and reconcile payments"]
    N1 --> N2
    N3["reopen checkout"]
    N2 --> N3
```

#### What is geographical replication?

**Answer.** Geographical replication places copies in different regions. It improves locality and regional recovery while creating latency, data residency and stale-read questions.

**Worked example**

```text
Regional outage → promote according to recovery policy → verify acknowledged writes and routing
```

**Diagram**

```mermaid
flowchart TD
    N0["Regional outage"]
    N1["promote according to recovery policy"]
    N0 --> N1
    N2["verify acknowledged writes and routing"]
    N1 --> N2
```

#### What is leader-follower replication?

**Answer.** A leader orders writes and followers apply its log. On failover the system must choose a sufficiently current leader and prevent the former leader from accepting conflicting writes.

**Worked example**

```text
Leader fails → eligible follower promoted → fence old leader before accepting writes
```

**Diagram**

```mermaid
flowchart TD
    N0["Leader fails"]
    N1["eligible follower promoted"]
    N0 --> N1
    N2["fence old leader before accepting writes"]
    N1 --> N2
```

#### What is quorum-based consistency?

**Answer.** With a fixed replica set of N, read and write quorums overlap when R+W>N. Overlap alone does not establish linearizability: version selection, write protocol, concurrent writes and membership matter.

**Interviewer follow-up.** Three replicas A, B and C use two acknowledgements for a write and two responses for a read. A and B acknowledge version 8. Your read receives version 7 from C first. Can you return it?

Wait for the second response. For this single completed write with no concurrent writers, at least one responding replica has version 8. Compare versions using the store’s ordering rule. If only C is reachable, this read cannot meet its quorum. Returning a stale value would require an explicitly weaker read contract.

**Worked example**

```text
N=3, W=2, R=2 → read contacts at least one member of completed write quorum → protocol resolves versions
```

**Diagram**

```mermaid
flowchart TD
    N0["N=3, W=2, R=2"]
    N1["read contacts at least one member of completed write quorum"]
    N0 --> N1
    N2["protocol resolves versions"]
    N1 --> N2
```

#### What is a hot partition?

**Answer.** A hot partition receives disproportionate work even if total capacity looks healthy. Measure per-key or per-partition metrics. Splitting can increase fan-out or complicate ordering.

**Worked example**

```text
Celebrity product key dominates one shard → coalesce reads and cache → retain one authoritative inventory decision
```

**Diagram**

```mermaid
flowchart TD
    N0["Celebrity product key dominates one shard"]
    N1["coalesce reads and cache"]
    N0 --> N1
    N2["retain one authoritative inventory decision"]
    N1 --> N2
```

#### How do you implement distributed rate limiting?

**Answer.** Share an atomic quota decision or deliberately allocate bounded local budgets. Per-instance counters multiply the effective quota as replicas scale. Define behavior when the quota store fails.

**Worked example**

```text
Limit 100/min per tenant across 4 servers → one shared bucket → combined requests share limit
```

**Diagram**

```mermaid
flowchart TD
    N0["Limit 100/min per tenant across 4 servers"]
    N1["one shared bucket"]
    N0 --> N1
    N2["combined requests share limit"]
    N1 --> N2
```

#### What is a Snowflake-style ID generator?

**Answer.** A Snowflake-style ID combines time, worker identity and a per-tick sequence. Prevent worker-ID collisions and define clock rollback and sequence overflow behavior. Time order is approximate across machines.

**Worked example**

```text
Two workers generate in same millisecond → distinct worker bits → unique IDs if assignments are exclusive
```

**Diagram**

```mermaid
flowchart TD
    N0["Two workers generate in same millisecond"]
    N1["distinct worker bits"]
    N0 --> N1
    N2["unique IDs if assignments are exclusive"]
    N1 --> N2
```

#### How do you design an audit logging system?

**Answer.** Record actor, action, target, tenant, outcome and correlation ID in protected durable storage. For high-value writes coordinate the audit event with the committed change and separate reader permissions.

**Worked example**

```text
Refund commits plus audit outbox event → immutable retention store → investigator traces decision
```

**Diagram**

```mermaid
flowchart TD
    N0["Refund commits plus audit outbox event"]
    N1["immutable retention store"]
    N0 --> N1
    N2["investigator traces decision"]
    N1 --> N2
```

#### What is graceful degradation?

**Answer.** Preserve the most valuable safe operation when optional dependencies fail. Specify which stale values or omitted features are acceptable for each endpoint.

**Worked example**

```text
Recommendations fail → checkout remains available → inventory still verified before sale
```

**Diagram**

```mermaid
flowchart TD
    N0["Recommendations fail"]
    N1["checkout remains available"]
    N0 --> N1
    N2["inventory still verified before sale"]
    N1 --> N2
```

#### How do you handle cascading failures?

**Answer.** One slow dependency can hold connections and threads until unrelated endpoints fail. Bound waits, in-flight work and retries, and isolate critical resources.

**Worked example**

```text
Email provider slows → separate email worker pool saturates → checkout retains capacity
```

**Diagram**

```mermaid
flowchart TD
    N0["Email provider slows"]
    N1["separate email worker pool saturates"]
    N0 --> N1
    N2["checkout retains capacity"]
    N1 --> N2
```

#### How do you manage data consistency across services?

**Answer.** Assign each invariant an owner. Use local transactions for owned state and durable events plus explicit pending states for cross-service workflows. Reconcile long-lived discrepancies.

**Worked example**

```text
Inventory reserved → payment timed out → order pending until provider status known
```

**Diagram**

```mermaid
flowchart TD
    N0["Inventory reserved"]
    N1["payment timed out"]
    N0 --> N1
    N2["order pending until provider status known"]
    N1 --> N2
```

#### How do you design for traffic spikes?

**Answer.** Estimate burst magnitude and duration, prewarm capacity, cache eligible reads and bound queues. Shed optional traffic before admitting work that cannot finish within its deadline.

**Worked example**

```text
Sale demand triples → edge absorbs catalog reads → checkout limits writes to sustainable rate
```

**Diagram**

```mermaid
flowchart TD
    N0["Sale demand triples"]
    N1["edge absorbs catalog reads"]
    N0 --> N1
    N2["checkout limits writes to sustainable rate"]
    N1 --> N2
```

#### How do you design multi-tenant systems?

**Answer.** Carry verified tenant scope into every read, cache, object, job and metric. Enforce resource quotas and test two tenants with overlapping local IDs.

**Worked example**

```text
Tenant A asks for order 7 → tenant and order form lookup key → tenant B data never returned
```

**Diagram**

```mermaid
flowchart TD
    N0["Tenant A asks for order 7"]
    N1["tenant and order form lookup key"]
    N0 --> N1
    N2["tenant B data never returned"]
    N1 --> N2
```

#### How do you choose between synchronous and asynchronous communication?

**Answer.** Use synchronous communication when the caller needs an immediate decision to proceed. Use durable asynchronous work when a pending outcome is acceptable. Define how clients learn final status.

**Worked example**

```text
Checkout needs stock decision now → confirmation email queued → separate delivery status
```

**Diagram**

```mermaid
flowchart TD
    N0["Checkout needs stock decision now"]
    N1["confirmation email queued"]
    N0 --> N1
    N2["separate delivery status"]
    N1 --> N2
```

#### How do you design a resilient third-party integration?

**Answer.** Give the dependency a deadline, bounded concurrency and explicit error classes. Use stable request IDs for retryable effects, record uncertain results and reconcile rather than issuing a fresh charge.

**Worked example**

```text
Provider accepts charge then times out → retain pending attempt → status lookup confirms original charge
```

**Diagram**

```mermaid
flowchart TD
    N0["Provider accepts charge then times out"]
    N1["retain pending attempt"]
    N0 --> N1
    N2["status lookup confirms original charge"]
    N1 --> N2
```

### High-level design practice

#### Design a url shortener (P0)

**Answer.** Separate link creation from redirect lookup. Enforce unique short codes in durable storage and retry allocation on collision. Cache hot destinations, validate allowed schemes and define expiry, deletion and redirect-cache policy.

**Worked example**

```text
Create link → claim unique code → store destination; redirect request → cache or indexed lookup
```

**Diagram**

```mermaid
flowchart TD
    N0["Create link"]
    N1["claim unique code"]
    N0 --> N1
    N2["store destination; redirect request"]
    N1 --> N2
    N3["cache or indexed lookup"]
    N2 --> N3
```

#### Design a rate limiter (P0)

**Answer.** Choose identity, limit, window and burst allowance first. A token bucket gives bounded bursts with sustained refill. Atomic decisions reduce overshoot but a cross-region round trip adds latency; regional budgets trade precision for speed.

**Worked example**

```text
Tenant request → atomic refill and debit → allow or 429 with retry guidance
```

**Diagram**

```mermaid
flowchart TD
    N0["Tenant request"]
    N1["atomic refill and debit"]
    N0 --> N1
    N2["allow or 429 with retry guidance"]
    N1 --> N2
```

#### Design a notification service (P0)

**Answer.** Store preferences and durable delivery attempts. Fan out by channel, each with independent concurrency and retry policy. Recheck opt-outs before send and reconcile ambiguous provider responses.

**Worked example**

```text
Order event → preferences → channel queue → provider receipt or pending reconciliation
```

**Diagram**

```mermaid
flowchart TD
    N0["Order event"]
    N1["preferences"]
    N0 --> N1
    N2["channel queue"]
    N1 --> N2
    N3["provider receipt or pending reconciliation"]
    N2 --> N3
```

#### Design a e-commerce platform (P0)

**Answer.** Start with catalog reads and the checkout invariant. Cache product views, reserve inventory in an authoritative transaction and use idempotent payment attempts. Defer email and analytics through an outbox.

**Worked example**

```text
Browse cached mug → reserve last unit → payment confirmation → publish order event
```

**Diagram**

```mermaid
flowchart TD
    N0["Browse cached mug"]
    N1["reserve last unit"]
    N0 --> N1
    N2["payment confirmation"]
    N1 --> N2
    N3["publish order event"]
    N2 --> N3
```

#### Design a payment system (P0)

**Answer.** Model intent, attempt, provider reference and immutable ledger entries. Separate submitted, settled, failed and unknown states. Reconcile against provider reports and balance ledger entries per currency.

**Worked example**

```text
Create intent → charge with stable key → record provider outcome → reconcile settlement
```

**Diagram**

```mermaid
flowchart TD
    N0["Create intent"]
    N1["charge with stable key"]
    N0 --> N1
    N2["record provider outcome"]
    N1 --> N2
    N3["reconcile settlement"]
    N2 --> N3
```

#### Design a file upload service (P0)

**Answer.** Create an authorized upload session and scoped object key. Verify size, checksum and actual content before making the file readable. Expire incomplete uploads and never trust a client completion message alone.

**Worked example**

```text
Authorize → upload bytes directly → validate and process → mark ready
```

**Diagram**

```mermaid
flowchart TD
    N0["Authorize"]
    N1["upload bytes directly"]
    N0 --> N1
    N2["validate and process"]
    N1 --> N2
    N3["mark ready"]
    N2 --> N3
```

#### Design a real-time chat (P0)

**Answer.** Persist messages with conversation scope, stable client IDs and server ordering within the conversation. WebSockets deliver live updates; reconnect uses a cursor to fetch missed history. Check membership on reads and sends.

**Worked example**

```text
Send message → persist and deduplicate → fan out → reconnect from last sequence
```

**Diagram**

```mermaid
flowchart TD
    N0["Send message"]
    N1["persist and deduplicate"]
    N0 --> N1
    N2["fan out"]
    N1 --> N2
    N3["reconnect from last sequence"]
    N2 --> N3
```

#### Design a job scheduler (P1)

**Answer.** Persist due times and claim jobs using short leases. Define time zone and missed-run policy. A worker crash after an effect requires idempotent execution under a stable run ID.

**Worked example**

```text
Scheduler claims due occurrence → worker executes → ack or lease expiry and retry
```

**Diagram**

```mermaid
flowchart TD
    N0["Scheduler claims due occurrence"]
    N1["worker executes"]
    N0 --> N1
    N2["ack or lease expiry and retry"]
    N1 --> N2
```

#### Design a logging system (P1)

**Answer.** Buffer producers under backpressure, redact sensitive fields near ingestion and separate searchable recent data from cheaper archive storage. Set explicit retention and loss policy for each log class.

**Worked example**

```text
Structured records → buffered ingestion → index recent logs and archive by date
```

**Diagram**

```mermaid
flowchart TD
    N0["Structured records"]
    N1["buffered ingestion"]
    N0 --> N1
    N2["index recent logs and archive by date"]
    N1 --> N2
```

#### Design a search autocomplete (P1)

**Answer.** Use a prefix index for bounded candidate retrieval and rank by relevant signals. Cache common prefixes; update the index as names change. Handle language normalization and stale suggestions.

**Worked example**

```text
Prefix mu → candidate IDs → rank and limit → return permitted suggestions
```

**Diagram**

```mermaid
flowchart TD
    N0["Prefix mu"]
    N1["candidate IDs"]
    N0 --> N1
    N2["rank and limit"]
    N1 --> N2
    N3["return permitted suggestions"]
    N2 --> N3
```

#### Design a news feed (P1)

**Answer.** Choose push fan-out for ordinary authors and pull or hybrid fan-out for very large audiences. Use stable pagination and enforce visibility changes even on precomputed feeds.

**Worked example**

```text
Author posts → queue fan-out → merge ranked candidates on read → verify access
```

**Diagram**

```mermaid
flowchart TD
    N0["Author posts"]
    N1["queue fan-out"]
    N0 --> N1
    N2["merge ranked candidates on read"]
    N1 --> N2
    N3["verify access"]
    N2 --> N3
```

#### Design a video streaming (P2)

**Answer.** Upload an original to private object storage and transcode asynchronously into bitrate variants and segments. Publish a manifest when playable outputs exist. Use CDN caching and measure startup delay and rebuffering.

**Worked example**

```text
Upload → transcode ladder → publish manifest → player adapts bitrate
```

**Diagram**

```mermaid
flowchart TD
    N0["Upload"]
    N1["transcode ladder"]
    N0 --> N1
    N2["publish manifest"]
    N1 --> N2
    N3["player adapts bitrate"]
    N2 --> N3
```

#### Design a ride-booking platform (P2)

**Answer.** Index recent driver locations geographically; filter stale updates. Match candidates and atomically claim a driver for one ride, with expiry and retry when acceptance fails.

**Worked example**

```text
Ride request → nearby available candidates → exclusive offer → accept or release
```

**Diagram**

```mermaid
flowchart TD
    N0["Ride request"]
    N1["nearby available candidates"]
    N0 --> N1
    N2["exclusive offer"]
    N1 --> N2
    N3["accept or release"]
    N2 --> N3
```

#### Design a ai document assistant (P0)

**Answer.** Ingest authorized documents into versioned chunks, embed and index them, retrieve within tenant permissions, then generate a cited answer. Measure retrieval recall separately from grounded answer quality.

**Worked example**

```text
Question → authorized passage search → model with passages → answer with citations or abstention
```

**Diagram**

```mermaid
flowchart TD
    N0["Question"]
    N1["authorized passage search"]
    N0 --> N1
    N2["model with passages"]
    N1 --> N2
    N3["answer with citations or abstention"]
    N2 --> N3
```

#### Design a multi-tenant ai chatbot (P0)

**Answer.** Scope conversations, retrieval and usage accounting by verified tenant. Bound tokens and concurrency, support cancellation and isolate slow tenants. Include identity scope in any reusable answer cache.

**Worked example**

```text
Tenant session → scoped history and retrieval → metered model stream → tenant usage ledger
```

**Diagram**

```mermaid
flowchart TD
    N0["Tenant session"]
    N1["scoped history and retrieval"]
    N0 --> N1
    N2["metered model stream"]
    N1 --> N2
    N3["tenant usage ledger"]
    N2 --> N3
```

#### Design a ai agent platform (P1)

**Answer.** Persist workflow state, typed tool contracts, approval requirements and per-run budgets. Separate proposing an action from authorizing and executing it. Resume safely after interruption using operation IDs.

**Worked example**

```text
Model proposes tool → validate and authorize → human approval if required → execute and record outcome
```

**Diagram**

```mermaid
flowchart TD
    N0["Model proposes tool"]
    N1["validate and authorize"]
    N0 --> N1
    N2["human approval if required"]
    N1 --> N2
    N3["execute and record outcome"]
    N2 --> N3
```

#### Design a llm api gateway (P1)

**Answer.** Normalize requests and provider errors, route by required capabilities, track tenant quotas and observe latency and cost. A fallback after streaming has begun can duplicate or contradict already delivered output.

**Worked example**

```text
Authorized request → choose compatible model → stream and meter → record final usage
```

**Diagram**

```mermaid
flowchart TD
    N0["Authorized request"]
    N1["choose compatible model"]
    N0 --> N1
    N2["stream and meter"]
    N1 --> N2
    N3["record final usage"]
    N2 --> N3
```

### A worked interview opening — ticket sales

First ask whether two customers can ever receive the same seat and how long an unpaid hold should last. Suppose 6,000 users each request one seat over a minute: that is 100 requests per second on average, potentially concentrated on a few seats. The critical question is how many requests contend for *the same show and seat*. A global average conceals that conflict.

Expose a hold operation with a purchase-attempt ID. Keep the show, seat, holder, deadline and version in one authoritative record. An atomic conditional update grants the hold only if the seat is available or its previous hold has expired. Return the hold ID and deadline. A repeated request must be able to find its original outcome.

Draw the payment provider outside the database transaction. If payment succeeds after a hold expires, the service must verify the current holder before issuing a ticket. If the seat was reassigned, record the charge and initiate reconciliation or refund. Track oversold seats, expired holds, pending payments by age, and checkout latency. This connects the customer promise, API, data model, bottleneck, failure behavior and measurements in one explanation.

## 17. Microservices and backend architecture

Trace the last mug sale twice. With one application and database, reserving the mug and recording the order can share a transaction. Once separate services own stock and payment, each knows only its own committed facts. An order may need to say *awaiting payment confirmation* while the outcome is unknown. Much of microservice architecture is about making those intermediate states safe and understandable.

### Service boundaries, coordination and recovery

#### What is monolithic architecture?

**Answer.** A monolith deploys the application's capabilities together as one unit. It can have multiple replicas and clean internal boundaries. Its simpler local calls and transactions make it a practical starting point.

**Worked example**

```text
Checkout calls inventory module in process → commit one transaction → deploy application together
```

**Diagram**

```mermaid
flowchart TD
    N0["Checkout calls inventory module in process"]
    N1["commit one transaction"]
    N0 --> N1
    N2["deploy application together"]
    N1 --> N2
```

#### What is a modular monolith?

**Answer.** A modular monolith preserves a single deployment while enforcing module APIs and data ownership. Avoid direct cross-module table writes and test important boundaries.

**Worked example**

```text
Orders requests reservation through Inventory API → Inventory owns stock rules → one coordinated deployment
```

**Diagram**

```mermaid
flowchart TD
    N0["Orders requests reservation through Inventory API"]
    N1["Inventory owns stock rules"]
    N0 --> N1
    N2["one coordinated deployment"]
    N1 --> N2
```

#### What is microservices architecture?

**Answer.** Microservices deploy business capabilities independently and coordinate over network contracts. Independent ownership brings timeout, compatibility and observability costs at every remote boundary.

**Worked example**

```text
Orders API → Inventory service accepts reservation → Payment service starts attempt
```

**Diagram**

```mermaid
flowchart TD
    N0["Orders API"]
    N1["Inventory service accepts reservation"]
    N0 --> N1
    N2["Payment service starts attempt"]
    N1 --> N2
```

#### What is the difference between monolith and microservices?

**Answer.** A monolith coordinates change and deployment within one unit; microservices can evolve independently if their contracts and data ownership allow it. A split across processes alone does not achieve independence.

**Worked example**

```text
Add confirmation field → monolith deploys together; services roll out compatible producer and consumer changes
```

**Diagram**

```mermaid
flowchart TD
    N0["Add confirmation field"]
    N1["monolith deploys together; services roll out compatible producer and consumer changes"]
    N0 --> N1
```

#### When should you avoid microservices?

**Answer.** Avoid premature splitting when domain boundaries are unclear, the team is small or invariants need frequent cross-module transactions. Measure the deployment or scaling pain before paying distributed coordination costs.

**Worked example**

```text
Inventory and checkout rules change together weekly → keep cohesive module → revisit when ownership stabilizes
```

**Diagram**

```mermaid
flowchart TD
    N0["Inventory and checkout rules change together weekly"]
    N1["keep cohesive module"]
    N0 --> N1
    N2["revisit when ownership stabilizes"]
    N1 --> N2
```

#### How do you define service boundaries?

**Answer.** Group operations around business capabilities, invariants, data ownership and team responsibility. Frequent chatty calls and synchronized releases suggest a misplaced boundary.

**Worked example**

```text
Reserve and release stock share invariants → inventory owns both → orders consumes reservation result
```

**Diagram**

```mermaid
flowchart TD
    N0["Reserve and release stock share invariants"]
    N1["inventory owns both"]
    N0 --> N1
    N2["orders consumes reservation result"]
    N1 --> N2
```

#### What is a bounded context?

**Answer.** A bounded context defines where a domain term has a particular meaning and model. Translate concepts at boundaries to keep each model coherent.

**Worked example**

```text
Catalog product has marketing description → inventory SKU has available units → checkout maps SKU explicitly
```

**Diagram**

```mermaid
flowchart TD
    N0["Catalog product has marketing description"]
    N1["inventory SKU has available units"]
    N0 --> N1
    N2["checkout maps SKU explicitly"]
    N1 --> N2
```

#### What is an API gateway?

**Answer.** The gateway centralizes entrance policies and routing. Avoid embedding every domain decision in it; each service must still protect its resource when reached through other paths.

**Worked example**

```text
Gateway verifies caller → routes /orders/817 → Orders enforces tenant ownership
```

**Diagram**

```mermaid
flowchart TD
    N0["Gateway verifies caller"]
    N1["routes /orders/817"]
    N0 --> N1
    N2["Orders enforces tenant ownership"]
    N1 --> N2
```

#### What is service discovery?

**Answer.** Service discovery maps a logical service name to healthy instances as deployments change. DNS, platform routing or a registry can supply the mapping; stale entries need retry and drain policies.

**Worked example**

```text
Orders calls inventory service name → platform selects ready endpoint → rolling deployment replaces instance
```

**Diagram**

```mermaid
flowchart TD
    N0["Orders calls inventory service name"]
    N1["platform selects ready endpoint"]
    N0 --> N1
    N2["rolling deployment replaces instance"]
    N1 --> N2
```

#### How do microservices communicate?

**Answer.** Services exchange synchronous requests, durable commands or facts through events. Define schemas, ownership, deadlines and delivery semantics for each contract.

**Worked example**

```text
Order needs immediate reservation → request inventory; order confirmed → publish event to analytics
```

**Diagram**

```mermaid
flowchart TD
    N0["Order needs immediate reservation"]
    N1["request inventory; order confirmed"]
    N0 --> N1
    N2["publish event to analytics"]
    N1 --> N2
```

#### What is synchronous versus asynchronous communication?

**Answer.** Synchronous communication couples caller progress to a response. Asynchronous acceptance decouples completion but requires durable status, retry handling and a way to surface later failure.

**Worked example**

```text
Purchase request → synchronous stock decision → async receipt delivery
```

**Diagram**

```mermaid
flowchart TD
    N0["Purchase request"]
    N1["synchronous stock decision"]
    N0 --> N1
    N2["async receipt delivery"]
    N1 --> N2
```

#### What is REST versus gRPC?

**Answer.** REST is an architectural style often using HTTP resources; gRPC defines typed remote procedures, commonly using protobuf over HTTP/2. Select around consumers, streaming needs and contract evolution.

**Worked example**

```text
Public client reads /orders/7 → JSON representation; internal typed stream → gRPC method
```

**Diagram**

```mermaid
flowchart TD
    N0["Public client reads /orders/7"]
    N1["JSON representation; internal typed stream"]
    N0 --> N1
    N2["gRPC method"]
    N1 --> N2
```

#### Should microservices share a database?

**Answer.** One service should own writes to its domain data. Services can share physical infrastructure while separating schemas, roles and migration ownership. Cross-service table updates create hidden coupling.

**Worked example**

```text
Orders owns orders schema → reporting consumes projection → inventory cannot silently edit orders
```

**Diagram**

```mermaid
flowchart TD
    N0["Orders owns orders schema"]
    N1["reporting consumes projection"]
    N0 --> N1
    N2["inventory cannot silently edit orders"]
    N1 --> N2
```

#### How do you implement authentication across services?

**Answer.** Authenticate callers at entry and authenticate workload identities between services. Validate audience and scope and propagate user context through trusted mechanisms rather than blindly trusting headers.

**Worked example**

```text
Gateway verifies user → authenticated Orders workload calls Billing → Billing checks delegated scope
```

**Diagram**

```mermaid
flowchart TD
    N0["Gateway verifies user"]
    N1["authenticated Orders workload calls Billing"]
    N0 --> N1
    N2["Billing checks delegated scope"]
    N1 --> N2
```

#### What is a circuit breaker?

**Answer.** A circuit breaker monitors dependency failures, opens to reject calls quickly and later admits limited probes. It protects caller capacity while the dependency recovers.

**Worked example**

```text
Timeouts exceed threshold → breaker opens → successful half-open probe closes it
```

**Diagram**

```mermaid
flowchart TD
    N0["Timeouts exceed threshold"]
    N1["breaker opens"]
    N0 --> N1
    N2["successful half-open probe closes it"]
    N1 --> N2
```

#### What is a retry pattern?

**Answer.** Retry transient failures only when the operation is safe or protected by persistent idempotency. Use jitter, deadlines and a bounded attempt budget. A timeout can mean success with a lost reply.

**Worked example**

```text
Failed read → bounded retry; timed-out charge → reuse original key and reconcile
```

**Diagram**

```mermaid
flowchart TD
    N0["Failed read"]
    N1["bounded retry; timed-out charge"]
    N0 --> N1
    N2["reuse original key and reconcile"]
    N1 --> N2
```

#### What is the bulkhead pattern?

**Answer.** A bulkhead isolates resource pools so one dependency or tenant cannot consume all capacity. Choose limits based on consequences of saturation.

**Worked example**

```text
Separate receipt workers from checkout workers → email backlog fills its own pool → purchases continue
```

**Diagram**

```mermaid
flowchart TD
    N0["Separate receipt workers from checkout workers"]
    N1["email backlog fills its own pool"]
    N0 --> N1
    N2["purchases continue"]
    N1 --> N2
```

#### What is the timeout pattern?

**Answer.** A timeout bounds the caller's wait. Pass deadlines downstream and cancel cooperative work so abandoned requests do not keep consuming resources. Record ambiguous external outcomes.

**Worked example**

```text
Request budget 500 ms → upstream spent 300 ms → downstream gets less than remaining 200 ms
```

**Diagram**

```mermaid
flowchart TD
    N0["Request budget 500 ms"]
    N1["upstream spent 300 ms"]
    N0 --> N1
    N2["downstream gets less than remaining 200 ms"]
    N1 --> N2
```

#### What is the Saga pattern?

**Answer.** A saga coordinates local transactions and business compensations. Intermediate states are visible, and compensation can itself fail and require retries or review.

**Worked example**

```text
Reserve mug → payment definitively declines → release reservation → mark order cancelled
```

**Diagram**

```mermaid
flowchart TD
    N0["Reserve mug"]
    N1["payment definitively declines"]
    N0 --> N1
    N2["release reservation"]
    N1 --> N2
    N3["mark order cancelled"]
    N2 --> N3
```

#### What is choreography versus orchestration?

**Answer.** Choreography lets services react to each other's events. Orchestration uses a coordinator that records the workflow and directs next steps. Compare local independence with visibility of complex failure paths.

**Worked example**

```text
PaymentDeclined event triggers release; alternatively coordinator explicitly commands release and awaits result
```

**Diagram**

```mermaid
flowchart TD
    N0["PaymentDeclined event triggers release; alternatively coordinator explicitly commands release and awaits result"]
```

#### What is the transactional outbox pattern?

**Answer.** An outbox record commits beside a local business change. A relay publishes later. Duplicate publication remains possible across the publish/mark-sent boundary.

**Worked example**

```text
Order commits plus event → relay publishes twice after crash → consumer deduplicates event ID
```

**Diagram**

```mermaid
flowchart TD
    N0["Order commits plus event"]
    N1["relay publishes twice after crash"]
    N0 --> N1
    N2["consumer deduplicates event ID"]
    N1 --> N2
```

#### What is eventual consistency?

**Answer.** Different service views can temporarily disagree and later converge. Promise an explicit user-visible pending state and monitor age of divergence; convergence needs functioning delivery and repair.

**Worked example**

```text
Order confirmed → search index briefly stale → projection consumes event
```

**Diagram**

```mermaid
flowchart TD
    N0["Order confirmed"]
    N1["search index briefly stale"]
    N0 --> N1
    N2["projection consumes event"]
    N1 --> N2
```

#### How do you maintain idempotency?

**Answer.** Scope the key, bind it to request details and commit the outcome with the local effect. External effects require downstream idempotency or reconciliation. Reject reuse with changed payload.

**Worked example**

```text
Repeat checkout-a17 with same payload → replay recorded order; changed quantity → conflict
```

**Diagram**

```mermaid
flowchart TD
    N0["Repeat checkout-a17 with same payload"]
    N1["replay recorded order; changed quantity"]
    N0 --> N1
    N2["conflict"]
    N1 --> N2
```

#### How do you implement distributed tracing?

**Answer.** Propagate trace context over HTTP and messaging. Create spans for meaningful work and annotate outcome without exposing sensitive data. Link asynchronous jobs to their producing trace.

**Worked example**

```text
Checkout span → database span → event publish → linked notification job span
```

**Diagram**

```mermaid
flowchart TD
    N0["Checkout span"]
    N1["database span"]
    N0 --> N1
    N2["event publish"]
    N1 --> N2
    N3["linked notification job span"]
    N2 --> N3
```

#### How do you prevent cascading service failures?

**Answer.** Bound concurrency, retries, queues and wait time at each boundary. Separate critical resources and return degraded responses where valid. Load-test the failure of a dependency, not only healthy throughput.

**Worked example**

```text
Payment provider slows → isolate pending attempts → other APIs remain responsive
```

**Diagram**

```mermaid
flowchart TD
    N0["Payment provider slows"]
    N1["isolate pending attempts"]
    N0 --> N1
    N2["other APIs remain responsive"]
    N1 --> N2
```

#### What is Domain-Driven Design?

**Answer.** DDD models software around domain language and business behavior with domain experts. Identify bounded contexts and aggregates that enforce local invariants.

**Worked example**

```text
Warehouse and accounting define different meanings of reserved → model each context → translate published facts
```

**Diagram**

```mermaid
flowchart TD
    N0["Warehouse and accounting define different meanings of reserved"]
    N1["model each context"]
    N0 --> N1
    N2["translate published facts"]
    N1 --> N2
```

#### What is clean architecture?

**Answer.** Clean architecture directs source dependencies inward toward use cases and domain policies. External frameworks adapt to those contracts so core rules can run in isolation.

**Worked example**

```text
HTTP controller maps request → checkout use case → repository interface implemented by SQL adapter
```

**Diagram**

```mermaid
flowchart TD
    N0["HTTP controller maps request"]
    N1["checkout use case"]
    N0 --> N1
    N2["repository interface implemented by SQL adapter"]
    N1 --> N2
```

#### What is hexagonal architecture?

**Answer.** Hexagonal architecture describes a core accessed through ports and adapters. An inbound port invokes a use case and an outbound port expresses a dependency the core needs.

**Worked example**

```text
HTTP or CLI adapter → reserve-stock use case → inventory store port → PostgreSQL adapter
```

**Diagram**

```mermaid
flowchart TD
    N0["HTTP or CLI adapter"]
    N1["reserve-stock use case"]
    N0 --> N1
    N2["inventory store port"]
    N1 --> N2
    N3["PostgreSQL adapter"]
    N2 --> N3
```

#### What is CQRS?

**Answer.** CQRS separates command and query models when write rules differ from read access patterns. They can initially share storage. Separate projections introduce lag and rebuild concerns.

**Worked example**

```text
Command validates order transition → event updates denormalized dashboard → query reads dashboard
```

**Diagram**

```mermaid
flowchart TD
    N0["Command validates order transition"]
    N1["event updates denormalized dashboard"]
    N0 --> N1
    N2["query reads dashboard"]
    N1 --> N2
```

#### What is event sourcing?

**Answer.** Event sourcing stores an append-only sequence of domain events as authoritative history. Rebuild state by replay, enforce expected version on append and evolve historical schemas carefully.

**Worked example**

```text
OrderPlaced then OrderCancelled → replay yields cancelled state → projection builds refund report
```

**Diagram**

```mermaid
flowchart TD
    N0["OrderPlaced then OrderCancelled"]
    N1["replay yields cancelled state"]
    N0 --> N1
    N2["projection builds refund report"]
    N1 --> N2
```

#### What is the strangler-fig migration pattern?

**Answer.** Strangler-fig migration moves one capability at a time behind a routing boundary while old and new paths coexist. Decide data ownership and rollback before switching writes.

**Worked example**

```text
Catalog reads behind facade → shadow compare new implementation → route reads gradually
```

**Diagram**

```mermaid
flowchart TD
    N0["Catalog reads behind facade"]
    N1["shadow compare new implementation"]
    N0 --> N1
    N2["route reads gradually"]
    N1 --> N2
```

#### How do you migrate a monolith into microservices?

**Answer.** Choose a cohesive capability, expose a boundary inside the monolith, migrate data and compare outputs. Transfer write ownership once, with a recovery plan and observability.

**Worked example**

```text
Extract receipt delivery → outbox feeds new worker → monitor missing or duplicate deliveries → retire old worker
```

**Diagram**

```mermaid
flowchart TD
    N0["Extract receipt delivery"]
    N1["outbox feeds new worker"]
    N0 --> N1
    N2["monitor missing or duplicate deliveries"]
    N1 --> N2
    N3["retire old worker"]
    N2 --> N3
```

#### What is a backend-for-frontend architecture?

**Answer.** A backend for frontend shapes APIs for one client experience. It can aggregate calls and reduce overfetching but should delegate shared invariants to their owners.

**Worked example**

```text
Mobile order screen needs compact summary → mobile BFF assembles fields → orders still owns status
```

**Diagram**

```mermaid
flowchart TD
    N0["Mobile order screen needs compact summary"]
    N1["mobile BFF assembles fields"]
    N0 --> N1
    N2["orders still owns status"]
    N1 --> N2
```

#### How do you version APIs and events across services?

**Answer.** Prefer compatible additive changes and explicit defaults. Deploy tolerant readers first, retain old forms through migration and version changes that alter semantics. Include retained events in compatibility tests.

**Worked example**

```text
Add optional currency → consumers handle historical absence → later producers populate currency
```

**Diagram**

```mermaid
flowchart TD
    N0["Add optional currency"]
    N1["consumers handle historical absence"]
    N0 --> N1
    N2["later producers populate currency"]
    N1 --> N2
```

#### How do you perform contract testing?

**Answer.** Consumer contracts record assumptions about requests and responses. Verify provider behavior against them in CI and complement with integration tests for stateful workflows.

**Worked example**

```text
Consumer expects amount in minor units → provider test runs fixture → incompatible change blocks rollout
```

**Diagram**

```mermaid
flowchart TD
    N0["Consumer expects amount in minor units"]
    N1["provider test runs fixture"]
    N0 --> N1
    N2["incompatible change blocks rollout"]
    N1 --> N2
```

#### How do you handle distributed configuration?

**Answer.** Version configuration, validate it before activation and separate secrets from ordinary settings. Roll out gradually with a known previous configuration and track effective versions.

**Worked example**

```text
New provider timeout value → schema and bounds check → canary → monitor and roll back if needed
```

**Diagram**

```mermaid
flowchart TD
    N0["New provider timeout value"]
    N1["schema and bounds check"]
    N0 --> N1
    N2["canary"]
    N1 --> N2
    N3["monitor and roll back if needed"]
    N2 --> N3
```

#### How do you handle compensating transactions?

**Answer.** A compensation is a new business action that offsets an earlier effect. Give it a stable ID, track status and provide reconciliation when reversal is incomplete or impossible.

**Worked example**

```text
Charge succeeded but stock unavailable → issue refund once → track settlement and notify customer
```

**Diagram**

```mermaid
flowchart TD
    N0["Charge succeeded but stock unavailable"]
    N1["issue refund once"]
    N0 --> N1
    N2["track settlement and notify customer"]
    N1 --> N2
```

#### How do you deploy services independently?

**Answer.** Use backward-compatible contracts and expand-migrate-contract schema changes. Add health checks, staged rollout and rollback evidence so other services need no simultaneous release.

**Worked example**

```text
Provider accepts old and new shape → new consumer deploys → retire old field after usage falls
```

**Diagram**

```mermaid
flowchart TD
    N0["Provider accepts old and new shape"]
    N1["new consumer deploys"]
    N0 --> N1
    N2["retire old field after usage falls"]
    N1 --> N2
```

#### How do you manage shared business logic?

**Answer.** Give each changing rule an authoritative owner. Share stable technical utilities sparingly. Duplicating a mutable pricing rule across services can create conflicting totals.

**Worked example**

```text
Pricing service returns versioned quote → checkout stores accepted quote → billing uses agreed amount
```

**Diagram**

```mermaid
flowchart TD
    N0["Pricing service returns versioned quote"]
    N1["checkout stores accepted quote"]
    N0 --> N1
    N2["billing uses agreed amount"]
    N1 --> N2
```

#### How do you prevent retry storms?

**Answer.** Prevent retries multiplying across layers. Assign retry ownership, cap total attempts within one deadline, add jitter and respect overload signals. Idempotency protects effects but does not reduce traffic.

**Worked example**

```text
Three layers each try three times → up to 27 downstream calls → one bounded retry owner controls amplification
```

**Diagram**

```mermaid
flowchart TD
    N0["Three layers each try three times"]
    N1["up to 27 downstream calls"]
    N0 --> N1
    N2["one bounded retry owner controls amplification"]
    N1 --> N2
```
