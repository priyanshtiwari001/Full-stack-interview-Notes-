# Phase 6 — Python, FastAPI and AI foundations

## Start with a question whose answer you can check

A customer asks, “I opened my headphones yesterday. Can I return them?” Our fictional shop has two policy passages. **P1** allows unopened goods to be returned within 30 days. **P2** says opened headphones qualify only for a defect exchange. Neither passage says the customer’s headphones are defective. A good answer explains the exception and asks about the defect. A confident “yes, within 30 days” is wrong even if it quotes P1 perfectly.

Follow that question through the chapters. Python represents the input and evidence. FastAPI decides who may ask and how a response travels. The model assigns probabilities to possible continuations. The application checks that the result is usable. The shop policy is invented so you can judge the answer without outside knowledge.

**Three checks before blaming the model.** Did the service retrieve P2? Did the actual serialized request include it within the context budget? Did the answer apply it to opened headphones? Each failure needs a different fix. A larger model cannot read a passage the service never supplied.

Python examples target Python 3.11+ unless explicitly discussing newer builds. Short excerpts use the imports, application object or injected collaborators named in the surrounding text. Pydantic examples use v2.

## Python

### P0 — Must prepare

#### 1. What is Python, and how is it different from JavaScript?

**Interview answer.** Python is a dynamically typed language with indentation-delimited blocks and a large scientific ecosystem. A useful difference for a JavaScript developer is coroutine startup: calling a Python async function normally creates a coroutine object; await it or schedule it for execution.

**Worked example**

```python
async def label():
    return "refund"
# Inside an async caller: result = await label()
```

**Diagram**

```mermaid
flowchart TD
    N0["Call"]
    N1["coroutine object"]
    N0 --> N1
    N2["await to obtain value"]
    N1 --> N2
```

#### 2. What are Python's built-in data types?

**Interview answer.** Common built-ins include numbers, booleans, strings, bytes, lists, tuples, sets, dictionaries and None. Keep bytes and decoded text distinct when processing streamed model output.

**Worked example**

```python
raw = "₹".encode("utf-8")
assert len(raw) == 3 and len(raw.decode("utf-8")) == 1
```

**Diagram**

```mermaid
flowchart TD
    N0["Text"]
    N1["encoded bytes"]
    N0 --> N1
    N2["decoded text"]
    N1 --> N2
```

#### 3. What is the difference between list, tuple, set and dictionary?

**Interview answer.** Lists are ordered mutable sequences, tuples are immutable sequences, sets track distinct hashable values and dictionaries map hashable keys to values. Choose based on required operations and ordering.

**Worked example**

```python
turns = ["user", "assistant"]
seen = {"policy-7"}
by_id = {"policy-7": "Returns"}
shape = (3, 768)
```

**Diagram**

```mermaid
flowchart TD
    N0["Transcript order"]
    N1["list; membership"]
    N0 --> N1
    N2["set; lookup"]
    N1 --> N2
    N3["dictionary"]
    N2 --> N3
```

#### 4. What are mutable and immutable objects?

**Interview answer.** Mutation changes an existing object. Reassignment changes which object a name references. Immutable containers can still contain mutable objects, which matters when sharing request templates.

**Worked example**

```python
a = {"turns": []}
b = a
b["turns"].append("hello")
assert a["turns"] == ["hello"]
```

**Diagram**

```mermaid
flowchart TD
    N0["Two names"]
    N1["same dictionary"]
    N0 --> N1
    N2["mutation visible through both"]
    N1 --> N2
```

#### 5. How does slicing work?

**Interview answer.** A slice selects start inclusive, stop exclusive, with optional step. A list slice creates a shallow list copy. Slicing text by characters and budgeting by model tokens are different operations.

**Worked example**

```python
turns = ["system", "older", "latest"]
assert turns[-2:] == ["older", "latest"]
```

**Diagram**

```mermaid
flowchart TD
    N0["Choose bounds"]
    N1["copy sequence segment"]
    N0 --> N1
    N2["nested objects remain shared"]
    N1 --> N2
```

#### 6. What is list comprehension?

**Interview answer.** A comprehension builds a list by transforming and optionally filtering an iterable. It eagerly materializes output, so prefer an iterator for large unbounded input.

**Worked example**

```python
texts = [line.strip() for line in [" A ", "", "B"] if line.strip()]
assert texts == ["A", "B"]
```

**Diagram**

```mermaid
flowchart TD
    N0["Input lines"]
    N1["filter blank lines"]
    N0 --> N1
    N2["normalize text"]
    N1 --> N2
```

#### 7. What is dictionary comprehension?

**Interview answer.** A dictionary comprehension derives keys and values in one traversal. Repeated keys overwrite earlier values, so validate duplicate document IDs when that would lose evidence.

**Worked example**

```python
rows = [("p1", "Returns"), ("p2", "Shipping")]
by_id = {key: title for key, title in rows}
```

**Diagram**

```mermaid
flowchart TD
    N0["Read row"]
    N1["derive key and value"]
    N0 --> N1
    N2["insert or replace"]
    N1 --> N2
```

#### 8. What are `*args` and `**kwargs`?

**Interview answer.** A starred positional parameter collects extra positional arguments into a tuple. A double-starred parameter collects additional keyword arguments into a dictionary. Validate options before forwarding them to a provider.

**Worked example**

```python
def describe(*labels, **options):
    return labels, options
assert describe("policy", limit=2) == (("policy",), {"limit": 2})
```

**Diagram**

```mermaid
flowchart TD
    N0["Call arguments"]
    N1["collect positional and named extras"]
    N0 --> N1
    N2["validate"]
    N1 --> N2
```

#### 9. What are lambda functions?

**Interview answer.** A lambda defines an anonymous single-expression function. It suits short key functions; give complicated scoring rules a name and independent tests.

**Worked example**

```python
hits = [("A", 0.7), ("B", 0.9)]
assert sorted(hits, key=lambda hit: -hit[1])[0][0] == "B"
```

**Diagram**

```mermaid
flowchart TD
    N0["Candidate hits"]
    N1["extract score"]
    N0 --> N1
    N2["sort descending"]
    N1 --> N2
```

#### 10. What is the difference between `is` and `==`?

**Interview answer.** Equality compares values under the type's equality rules. Identity checks whether two references point to the same object. Use is None for missing values so an intentionally empty result stays distinct.

**Worked example**

```python
a, b = [], []
assert a == b and a is not b
assert a is not None
```

**Diagram**

```mermaid
flowchart TD
    N0["Two empty lists"]
    N1["equal contents"]
    N0 --> N1
    N2["distinct identities"]
    N1 --> N2
```

#### 11. What is a shallow copy versus deep copy?

**Interview answer.** A shallow copy creates a new outer container while nested objects stay shared. Deep copying recursively copies supported objects with memoization. Construct fresh request messages to prevent cross-request mutation.

**Worked example**

```python
from copy import deepcopy
a = {"messages": ["policy"]}
b = deepcopy(a)
b["messages"].append("question")
assert len(a["messages"]) == 1
```

**Diagram**

```mermaid
flowchart TD
    N0["Template"]
    N1["independent nested list"]
    N0 --> N1
    N2["safe per-request mutation"]
    N1 --> N2
```

#### 12. How does exception handling work?

**Interview answer.** Catch specific exceptions at the boundary that can handle them. Use finally for cleanup and preserve the original exception when translating errors. A provider timeout and an invalid response warrant different handling.

**Worked example**

```python
try:
    int("missing")
except ValueError as exc:
    reason = type(exc).__name__
assert reason == "ValueError"
```

**Diagram**

```mermaid
flowchart TD
    N0["Operation"]
    N1["typed failure"]
    N0 --> N1
    N2["translate or propagate"]
    N1 --> N2
```

#### 13. What are decorators?

**Interview answer.** A decorator takes a callable and returns a replacement, often a wrapper. Preserve metadata and async behavior; wrapping an async function with a synchronous timer can measure coroutine creation instead of provider latency.

**Worked example**

```python
from functools import wraps
def tagged(fn):
    @wraps(fn)
    def wrapper(*args, **kwargs):
        return fn(*args, **kwargs)
    return wrapper
```

**Diagram**

```mermaid
flowchart TD
    N0["Define function"]
    N1["wrap it"]
    N0 --> N1
    N2["caller invokes wrapper"]
    N1 --> N2
```

#### 14. What are generators?

**Interview answer.** A generator produces values lazily and retains its local execution state between yields. It limits memory only if downstream consumers also avoid collecting all results.

**Worked example**

```python
def nonblank(lines):
    for line in lines:
        if line.strip():
            yield line.strip()
assert list(nonblank(["", " A "])) == ["A"]
```

**Diagram**

```mermaid
flowchart TD
    N0["Read one line"]
    N1["yield one result"]
    N0 --> N1
    N2["resume on demand"]
    N1 --> N2
```

#### 15. What are iterators?

**Interview answer.** An iterator provides successive values through next and signals exhaustion with StopIteration. Iterables can supply an iterator; a single iterator is consumed as you advance it.

**Worked example**

```python
items = iter(["first", "second"])
assert next(items) == "first"
assert list(items) == ["second"]
```

**Diagram**

```mermaid
flowchart TD
    N0["Create iterator"]
    N1["consume one element"]
    N0 --> N1
    N2["remaining tail"]
    N1 --> N2
```

#### 16. What is the `yield` keyword?

**Interview answer.** yield emits a value and suspends the generator at that point. return completes it. Yield boundaries in an application stream need not coincide with model token boundaries.

**Worked example**

```python
def parts():
    yield "Return"
    yield " policy"
assert "".join(parts()) == "Return policy"
```

**Diagram**

```mermaid
flowchart TD
    N0["First next"]
    N1["suspend at yield"]
    N0 --> N1
    N2["next resumes function"]
    N1 --> N2
```

#### 17. What are modules and packages?

**Interview answer.** A module is an importable unit, commonly a .py file. A package groups modules under a namespace. Separate provider adapters from business rules so importing a rule does not initiate network calls.

**Worked example**

```python
from pathlib import Path
assert Path("policy.txt").suffix == ".txt"
```

**Diagram**

```mermaid
flowchart TD
    N0["Import module"]
    N1["bind name"]
    N0 --> N1
    N2["use dependency"]
    N1 --> N2
```

#### 18. What is a virtual environment?

**Interview answer.** A virtual environment gives one project an isolated interpreter context and installed packages. Invoke pip via the selected interpreter to avoid installing into the wrong environment.

**Worked example**

```sh
python3 -m venv .venv
.venv/bin/python -m pip --version
```

**Diagram**

```mermaid
flowchart TD
    N0["Create environment"]
    N1["select its interpreter"]
    N0 --> N1
    N2["install and run consistently"]
    N1 --> N2
```

#### 19. How does Python package management work?

**Interview answer.** A package installer resolves distributions compatible with requirements and the interpreter. Record direct requirements and lock transitive versions for reproducible deployments. A successful install still requires runtime tests.

**Worked example**

```sh
python -m pip check
```

**Diagram**

```mermaid
flowchart TD
    N0["Declare dependencies"]
    N1["resolve and install"]
    N0 --> N1
    N2["check compatibility and exercise application"]
    N1 --> N2
```

#### 20. What are classes and objects?

**Interview answer.** A class defines behavior and the attributes its instances use. Each instance can own independent state; mutable class attributes are shared and can accidentally mix requests.

**Worked example**

```python
class Transcript:
    def __init__(self):
        self.turns = []
assert Transcript().turns is not Transcript().turns
```

**Diagram**

```mermaid
flowchart TD
    N0["Class"]
    N1["construct per-request instance"]
    N0 --> N1
    N2["independent state"]
    N1 --> N2
```

#### 21. What is `self`?

**Interview answer.** self is the conventional name for the instance supplied to a bound instance method. It lets two objects run the same method against different state.

**Worked example**

```python
class Counter:
    def __init__(self): self.n = 0
    def add(self): self.n += 1
c = Counter(); c.add(); assert c.n == 1
```

**Diagram**

```mermaid
flowchart TD
    N0["Access bound method"]
    N1["instance supplied"]
    N0 --> N1
    N2["update instance"]
    N1 --> N2
```

#### 22. What is `__init__`?

**Interview answer.** __init__ initializes an already created instance. Validate cheap configuration there; manage network clients that require startup or cleanup using explicit lifecycles.

**Worked example**

```python
class Budget:
    def __init__(self, limit):
        if limit < 1: raise ValueError("positive limit required")
        self.limit = limit
```

**Diagram**

```mermaid
flowchart TD
    N0["Create object"]
    N1["validate limit"]
    N0 --> N1
    N2["store usable state"]
    N1 --> N2
```

#### 23. What are static methods and class methods?

**Interview answer.** A static method receives no automatic instance or class argument. A class method receives cls and can construct instances of the calling subclass. Use a module function when no class association is needed.

**Worked example**

```python
class ModelName(str):
    @classmethod
    def from_config(cls, raw): return cls(raw.strip())
    @staticmethod
    def valid(raw): return bool(raw.strip())
```

**Diagram**

```mermaid
flowchart TD
    N0["Named constructor"]
    N1["cls creates instance"]
    N0 --> N1
    N2["static helper checks standalone value"]
    N1 --> N2
```

#### 24. What are dataclasses?

**Interview answer.** Dataclasses generate common methods from annotated fields. Use default_factory for mutable defaults. Dataclasses alone do not validate untrusted HTTP input at runtime.

**Worked example**

```python
from dataclasses import dataclass, field
@dataclass
class Answer:
    text: str
    sources: list[str] = field(default_factory=list)
```

**Diagram**

```mermaid
flowchart TD
    N0["Declare fields"]
    N1["generated initializer"]
    N0 --> N1
    N2["independent list per instance"]
    N1 --> N2
```

#### 25. What are type hints?

**Interview answer.** Type hints communicate expected shapes to tools and readers. Python normally executes a call regardless of hints, so validate external JSON before trusting its fields.

**Worked example**

```python
def character_count(text: str) -> int:
    return len(text)
assert character_count("policy") == 6
```

**Diagram**

```mermaid
flowchart TD
    N0["Annotate contract"]
    N1["static checker analyzes calls"]
    N0 --> N1
    N2["boundary validates runtime input"]
    N1 --> N2
```

#### 26. What are context managers?

**Interview answer.** Context managers define enter/exit cleanup, including exceptional exits. Async context managers can await acquisition or release, as pooled clients and database sessions often require.

**Worked example**

```python
from io import StringIO
with StringIO("policy") as source:
    text = source.read()
assert source.closed
```

**Diagram**

```mermaid
flowchart TD
    N0["Acquire resource"]
    N1["use inside block"]
    N0 --> N1
    N2["release on exit"]
    N1 --> N2
```

#### 27. How does asynchronous programming work in Python?

**Interview answer.** An async function can suspend on an awaitable and let other tasks run on the event loop. Synchronous parsing or CPU-heavy inference inside it still occupies the executing thread.

**Worked example**

```python
import asyncio
async def read_later():
    await asyncio.sleep(0)
    return "ready"
assert asyncio.run(read_later()) == "ready"
```

**Diagram**

```mermaid
flowchart TD
    N0["Start coroutine"]
    N1["await I/O"]
    N0 --> N1
    N2["resume when ready"]
    N1 --> N2
```

#### 28. What is asyncio?

**Interview answer.** asyncio supplies the event loop, tasks, timeouts, synchronization and structured concurrency. Tasks must have an owner that observes errors and cancellation. A task group waits for its members on exit.

**Worked example**

```python
import asyncio
async def run():
    async with asyncio.TaskGroup() as group:
        task = group.create_task(asyncio.sleep(0, result=3))
    return task.result()
assert asyncio.run(run()) == 3
```

**Diagram**

```mermaid
flowchart TD
    N0["Create task group"]
    N1["schedule children"]
    N0 --> N1
    N2["await group completion"]
    N1 --> N2
```

#### 29. What is the difference between threading and multiprocessing?

**Interview answer.** Threads share memory and can overlap blocking I/O. Separate processes isolate interpreter state and can parallelize CPU-bound Python at serialization and startup cost. Native numerical libraries may parallelize internally.

**Worked example**

```text
HTTP calls spend time waiting: async or bounded threads. Pure-Python CPU transform: benchmark a process pool with realistic input sizes.
```

**Diagram**

```mermaid
flowchart TD
    N0["Measure waiting versus compute"]
    N1["choose execution model"]
    N0 --> N1
    N2["benchmark whole pipeline"]
    N1 --> N2
```

#### 30. What is the Global Interpreter Lock, and how do free-threaded Python builds affect it?

**Interview answer.** In conventional CPython builds the GIL limits simultaneous Python bytecode execution within an interpreter. Free-threaded builds can run threads in parallel, but extension support and runtime settings matter. Shared mutable state still needs synchronization.

**Worked example**

```python
import sys
check = getattr(sys, "_is_gil_enabled", None)
print(check() if check else "runtime probe unavailable")
```

**Diagram**

```mermaid
flowchart TD
    N0["Identify interpreter/build"]
    N1["verify dependencies and runtime mode"]
    N0 --> N1
    N2["measure actual workload"]
    N1 --> N2
```

### P1 — Experienced level

#### 31. What is Pydantic?

**Interview answer.** Pydantic parses and validates values against model schemas. Configure strictness and extra fields deliberately. A string satisfying a schema can still contain an unsupported factual claim.

**Worked example**

```python
from pydantic import BaseModel, Field
class Question(BaseModel):
    text: str = Field(min_length=1, max_length=4000)
```

**Diagram**

```mermaid
flowchart TD
    N0["Untrusted JSON"]
    N1["shape and bounds check"]
    N0 --> N1
    N2["business validation"]
    N1 --> N2
```

#### 32. What are Python protocols and abstract base classes?

**Interview answer.** A Protocol describes behavior structurally so compatible adapters need no shared base class. An abstract base class can enforce implementation of abstract members in subclasses. Both support substitution tests.

**Worked example**

```python
from typing import Protocol
class Answerer(Protocol):
    async def answer(self, question: str) -> str: ...
```

**Diagram**

```mermaid
flowchart TD
    N0["Domain contract"]
    N1["fake and real adapters conform"]
    N0 --> N1
    N2["same caller"]
    N1 --> N2
```

#### 33. What is method resolution order?

**Interview answer.** The method resolution order determines which implementation Python finds across multiple inheritance. super follows this order and cooperative methods must agree on compatible signatures.

**Worked example**

```python
class Base: pass
class Child(Base): pass
assert Child.__mro__ == (Child, Base, object)
```

**Diagram**

```mermaid
flowchart TD
    N0["Lookup on Child"]
    N1["Base"]
    N0 --> N1
    N2["object"]
    N1 --> N2
```

#### 34. How does Python garbage collection work?

**Interview answer.** CPython typically uses reference counting alongside a cyclic collector. Reachable objects stay live, so an unbounded conversation cache is retained even after collection. Use explicit cleanup for resources.

**Worked example**

```python
import gc
cycle = []; cycle.append(cycle)
del cycle
gc.collect()
```

**Diagram**

```mermaid
flowchart TD
    N0["Drop last external reference"]
    N1["unreachable cycle"]
    N0 --> N1
    N2["collector can reclaim"]
    N1 --> N2
```

#### 35. How do you handle concurrent HTTP requests using asyncio?

**Interview answer.** Reuse one asynchronous HTTP client, set timeouts and bound active requests. For large inputs also bound the number of scheduled tasks; a semaphore alone permits an enormous waiting queue.

**Worked example**

```python
async def read_one(client, url, slots):
    async with slots:
        response = await client.get(url, timeout=5)
        response.raise_for_status()
        return response.text
```

**Diagram**

```mermaid
flowchart TD
    N0["Bound admission"]
    N1["pooled HTTP request"]
    N0 --> N1
    N2["release slot"]
    N1 --> N2
```

#### 36. How do you manage asynchronous task cancellation?

**Interview answer.** Cancellation is delivered at an await point as CancelledError. Use finally to release resources and propagate cancellation after cleanup. Cancelling locally does not prove the provider stopped or reversed a billed operation.

**Worked example**

```python
async def consume(stream):
    try:
        async for item in stream: yield item
    finally:
        await stream.aclose()
```

**Diagram**

```mermaid
flowchart TD
    N0["Client disconnect"]
    N1["cancel task"]
    N0 --> N1
    N2["close upstream stream"]
    N1 --> N2
```

#### 37. What is pytest?

**Interview answer.** pytest discovers tests, supplies fixtures and gives useful assertion failures. Use fixtures to isolate external resources and parametrization to check several meaningful edge cases.

**Worked example**

```python
import pytest
@pytest.mark.parametrize("value, expected", [("", 0), ("abc", 3)])
def test_length(value, expected):
    assert len(value) == expected
```

**Diagram**

```mermaid
flowchart TD
    N0["Arrange cases"]
    N1["exercise behavior"]
    N0 --> N1
    N2["inspect failed case"]
    N1 --> N2
```

#### 38. How do you mock external API calls in Python?

**Interview answer.** Inject a provider adapter or mock HTTP transport. Simulate HTTP failures, timeouts and malformed successful responses independently. Verify observable behavior and call count for retries.

**Worked example**

```python
from unittest.mock import AsyncMock
provider = AsyncMock()
provider.answer.return_value = "Seven days."
# In an async test: assert await provider.answer("When?") == "Seven days."
```

**Diagram**

```mermaid
flowchart TD
    N0["Inject substitute"]
    N1["script provider outcome"]
    N0 --> N1
    N2["assert service contract"]
    N1 --> N2
```

#### 39. What are NumPy and Pandas?

**Interview answer.** NumPy provides multidimensional arrays and vectorized numerical operations. Pandas supplies labeled tables and operations such as grouping and joins. Check shape, dtype and missing values before drawing conclusions.

**Worked example**

```python
import numpy as np
a = np.array([[1., 0.], [0., 1.]])
assert (a @ np.array([1., 0.])).tolist() == [1., 0.]
```

**Diagram**

```mermaid
flowchart TD
    N0["Rows of vectors"]
    N1["matrix operation"]
    N0 --> N1
    N2["score per row"]
    N1 --> N2
```

#### 40. How do you structure a production Python application?

**Interview answer.** Organize around a testable use case, validated boundary models and adapters for external systems. Own the HTTP client at application lifespan and transaction state at request or job scope.

**Worked example**

```text
api/routes.py → answer_service.py → provider.py; tests inject a deterministic provider into the same service.
```

**Diagram**

```mermaid
flowchart TD
    N0["Validate request"]
    N1["invoke use case"]
    N0 --> N1
    N2["call provider adapter"]
    N1 --> N2
```

#### 41. How do you manage dependency versions using pyproject.toml and tools such as uv?

**Interview answer.** Use pyproject.toml to declare Python requirements, dependencies and tooling. A lockfile records a resolved graph. CI should install against the committed lock and fail on unintended drift.

**Worked example**

```sh
uv lock
uv sync --locked
uv run pytest
```

**Diagram**

```mermaid
flowchart TD
    N0["Edit dependency intent"]
    N1["review lock diff"]
    N0 --> N1
    N2["test locked graph"]
    N1 --> N2
```

#### 42. How do you profile a slow Python application?

**Interview answer.** Break wall-clock latency into queue wait, retrieval, model generation and local CPU time. Use cProfile for Python CPU call patterns, memory tools for allocation growth and traces for remote waits.

**Worked example**

```sh
python -m cProfile -s cumulative parse_documents.py
```

**Diagram**

```mermaid
flowchart TD
    N0["Measure stage durations"]
    N1["profile limiting stage"]
    N0 --> N1
    N2["compare same workload"]
    N1 --> N2
```

### Practical

#### 43. Asynchronous HTTP client.

**Interview answer.** Keep one client per service lifespan and pass it to the adapter. Reject non-success status codes and parse only expected response shapes. Never accept an arbitrary user-supplied provider endpoint.

**Worked example**

```python
async def fetch_json(client, url):
    r = await client.get(url, timeout=5.0)
    r.raise_for_status()
    return r.json()
```

**Diagram**

```mermaid
flowchart TD
    N0["Trusted URL"]
    N1["bounded request"]
    N0 --> N1
    N2["validate response"]
    N1 --> N2
```

#### 44. Retry decorator.

**Interview answer.** Retry only explicitly transient, safely repeatable operations. Bound attempts and delay and preserve cancellation. A timeout after request submission may already have incurred provider cost.

**Worked example**

```python
from functools import wraps
import asyncio
def retry_read(fn):
    @wraps(fn)
    async def wrapped(*args, **kwargs):
        for attempt in range(3):
            try: return await fn(*args, **kwargs)
            except TimeoutError:
                if attempt == 2: raise
                await asyncio.sleep(0.1 * 2**attempt)
    return wrapped
```

**Diagram**

```mermaid
flowchart TD
    N0["Transient read timeout"]
    N1["bounded delay"]
    N0 --> N1
    N2["retry or propagate"]
    N1 --> N2
```

#### 45. File-processing utility.

**Interview answer.** Read incrementally with explicit encoding and keep the file handle scoped. Set file and line-size limits for untrusted input; iteration by line can still allocate one enormous line.

**Worked example**

```python
def records(path):
    with open(path, encoding="utf-8") as source:
        for line in source:
            if line.strip(): yield line.strip()
```

**Diagram**

```mermaid
flowchart TD
    N0["Open file"]
    N1["normalize one line"]
    N0 --> N1
    N2["yield and close on completion"]
    N1 --> N2
```

#### 46. Document parser.

**Interview answer.** Define the supported format and preserve a source locator for every extracted unit. This small parser handles plain text paragraphs; PDF reading order and OCR require separate evaluation.

**Worked example**

```python
def paragraphs(text):
    return [(i, p.strip()) for i, p in enumerate(text.split(chr(10) * 2), 1) if p.strip()]
```

**Diagram**

```mermaid
flowchart TD
    N0["Document text"]
    N1["paragraph boundary"]
    N0 --> N1
    N2["source-linked unit"]
    N1 --> N2
```

#### 47. Concurrent API caller.

**Interview answer.** Bound both work and failure propagation. This batch variant starts at most width tasks and preserves input order. It waits for slow members before the next batch; a bounded worker queue can reuse capacity sooner.

**Worked example**

```python
import asyncio
async def batches(items, call, width=4):
    if width < 1: raise ValueError("positive width required")
    out = []
    for i in range(0, len(items), width):
        out.extend(await asyncio.gather(*(call(x) for x in items[i:i+width])))
    return out
```

**Diagram**

```mermaid
flowchart TD
    N0["Slice bounded batch"]
    N1["await results"]
    N0 --> N1
    N2["process next batch"]
    N1 --> N2
```

#### 48. Typed LLM client.

**Interview answer.** Specify the application-level contract independently of a provider SDK. Define empty-answer, truncation and failure behavior. Return provenance or usage metadata when the task needs it.

**Worked example**

```python
from dataclasses import dataclass
from typing import Protocol
@dataclass(frozen=True)
class Reply:
    text: str
    model: str
class LLMClient(Protocol):
    async def answer(self, question: str) -> Reply: ...
```

**Diagram**

```mermaid
flowchart TD
    N0["Use case"]
    N1["typed adapter"]
    N0 --> N1
    N2["validated reply"]
    N1 --> N2
```

## FastAPI

### P0/P1 — Important

#### 1. What is FastAPI?

**Interview answer.** FastAPI is an ASGI web framework that maps declared Python inputs to validated HTTP operations and OpenAPI schemas. It suits a model gateway because much of a hosted model call is network waiting.

**Worked example**

```python
from fastapi import FastAPI
app = FastAPI()
@app.get("/health")
async def health(): return {"status": "ok"}
```

**Diagram**

```mermaid
flowchart TD
    N0["HTTP route"]
    N1["Python handler"]
    N0 --> N1
    N2["serialized response"]
    N1 --> N2
```

#### 2. What is the difference between FastAPI, Flask and Django?

**Interview answer.** Flask offers a small core with extensions, Django supplies a broad integrated stack, and FastAPI centers typed API operations and ASGI. Choose around the service's dependencies, team and deployment model.

**Worked example**

```text
A CRUD admin portal benefits from Django's built-in admin. A typed streaming inference gateway can use FastAPI and an async provider client.
```

**Diagram**

```mermaid
flowchart TD
    N0["Service requirements"]
    N1["framework capabilities"]
    N0 --> N1
    N2["operating costs"]
    N1 --> N2
```

#### 3. What is ASGI versus WSGI?

**Interview answer.** WSGI defines a synchronous request/response callable. ASGI models a connection scope and asynchronous receive/send events, enabling long-lived streams and WebSocket sessions. Blocking code still blocks whichever thread runs it.

**Worked example**

```text
A WebSocket connection may receive many messages over its lifetime; an ASGI server supplies events to the application as they arrive.
```

**Diagram**

```mermaid
flowchart TD
    N0["Server accepts connection"]
    N1["ASGI scope and events"]
    N0 --> N1
    N2["application emits response events"]
    N1 --> N2
```

#### 4. What is Uvicorn?

**Interview answer.** Uvicorn is an ASGI server. It accepts network connections, parses protocol events and calls the application. FastAPI supplies the routing and validation inside that application.

**Worked example**

```sh
uvicorn app:app --host 127.0.0.1 --port 8000
```

**Diagram**

```mermaid
flowchart TD
    N0["Incoming HTTP"]
    N1["Uvicorn protocol handling"]
    N0 --> N1
    N2["FastAPI route"]
    N1 --> N2
```

#### 5. How does asynchronous request handling work?

**Interview answer.** While one coroutine awaits a nonblocking client call the loop can run another request. Resource limits still matter: every open stream consumes memory, connections and often provider quota.

**Worked example**

```text
Request A awaits remote generation; request B reads a cached policy. B can finish before A if neither executes long synchronous work on the loop.
```

**Diagram**

```mermaid
flowchart TD
    N0["A awaits provider"]
    N1["serve B"]
    N0 --> N1
    N2["resume A"]
    N1 --> N2
```

#### 6. What is the difference between `def` and `async def` endpoints?

**Interview answer.** FastAPI runs a normal synchronous path operation in a thread pool. An async path operation executes on the event loop. A synchronous helper called directly inside async def does not automatically move to that pool.

**Interviewer follow-up.** After a synchronous model SDK call moves into an async endpoint, health checks stall while CPU usage stays low. What would you measure?

Measure event-loop lag alongside SDK latency under concurrent load. A blocking network call can hold the loop while the CPU is idle. Use an async client or offload the blocking call to a bounded worker pool. Set a provider timeout and repeat the load test, tracking queue wait and health-check latency.

**Worked example**

```python
import asyncio
async def parse_with_thread(sync_parser, raw):
    return await asyncio.to_thread(sync_parser, raw)
```

**Diagram**

```mermaid
flowchart TD
    N0["Async handler"]
    N1["explicitly offload blocking helper"]
    N0 --> N1
    N2["await completion"]
    N1 --> N2
```

#### 7. What is Pydantic validation?

**Interview answer.** Validation converts or rejects input according to the schema and settings. Put bounds on input size and forbid unexpected fields if the contract requires it. Validate permissions separately.

**Worked example**

```python
from pydantic import BaseModel, ConfigDict, Field
class Prompt(BaseModel):
    model_config = ConfigDict(extra="forbid")
    question: str = Field(min_length=1, max_length=2000)
```

**Diagram**

```mermaid
flowchart TD
    N0["Parse JSON"]
    N1["validate constraints"]
    N0 --> N1
    N2["route receives model"]
    N1 --> N2
```

#### 8. How do request and response models work?

**Interview answer.** A request model controls accepted input and a response model controls the shape sent to callers. Use distinct models to avoid returning internal prompts, provider responses or credentials accidentally.

**Worked example**

```python
from pydantic import BaseModel
class Ask(BaseModel): question: str
class Answer(BaseModel): text: str
```

**Diagram**

```mermaid
flowchart TD
    N0["Validate Ask"]
    N1["run service"]
    N0 --> N1
    N2["serialize Answer"]
    N1 --> N2
```

#### 9. How does dependency injection work in FastAPI?

**Interview answer.** Dependencies declare reusable inputs such as a verified identity or scoped database session. Yield-based dependencies can ensure cleanup. Override dependencies in tests to keep the route and validation real.

**Worked example**

```python
from fastapi import Depends
def model_name(): return "policy-demo"
@app.get("/model")
def model(name: str = Depends(model_name)): return {"model": name}
```

**Diagram**

```mermaid
flowchart TD
    N0["Resolve dependency"]
    N1["call route"]
    N0 --> N1
    N2["cleanup scoped resources"]
    N1 --> N2
```

#### 10. How do you implement middleware?

**Interview answer.** Middleware wraps request processing for cross-cutting concerns. Avoid buffering long response streams merely to log them; handler-return time and stream-completion time can differ significantly.

**Worked example**

```python
@app.middleware("http")
async def add_header(request, call_next):
    response = await call_next(request)
    response.headers["X-Service"] = "policy"
    return response
```

**Diagram**

```mermaid
flowchart TD
    N0["Request enters wrapper"]
    N1["route returns"]
    N0 --> N1
    N2["wrapper sets header"]
    N1 --> N2
```

#### 11. How do you implement centralized error handling?

**Interview answer.** Translate typed domain failures to stable HTTP responses in registered handlers. Log diagnostics internally without leaking document text or provider credentials. Once streaming headers are sent, use a stream-level error contract.

**Worked example**

```python
from fastapi.responses import JSONResponse
class ProviderBusy(Exception): pass
@app.exception_handler(ProviderBusy)
async def busy(request, exc):
    return JSONResponse(status_code=503, content={"error": "provider_busy"})
```

**Diagram**

```mermaid
flowchart TD
    N0["Dependency capacity exhausted"]
    N1["domain error"]
    N0 --> N1
    N2["retryable service response"]
    N1 --> N2
```

#### 12. How do you implement JWT authentication?

**Interview answer.** Extract the bearer token, verify its signature with trusted issuer keys and an explicit algorithm policy, then validate issuer, audience and required time claims. Resolve tenant membership and object authorization after identity verification.

**Worked example**

```text
Token valid for billing API → reject at document API for wrong audience. Valid document API token → still check access to policy document 7.
```

**Diagram**

```mermaid
flowchart TD
    N0["Verify token"]
    N1["construct trusted principal"]
    N0 --> N1
    N2["authorize document read"]
    N1 --> N2
```

#### 13. How do you connect FastAPI to PostgreSQL?

**Interview answer.** Create the engine and pool once per worker; use a short-lived session per request or job. Keep transactions short and avoid holding a database connection during slow model generation.

**Worked example**

```text
Fetch authorized passages in a short transaction → release connection → await provider stream → store final usage in a new bounded transaction.
```

**Diagram**

```mermaid
flowchart TD
    N0["Acquire session"]
    N1["read and release"]
    N0 --> N1
    N2["separate external wait"]
    N1 --> N2
```

#### 14. What is SQLAlchemy?

**Interview answer.** SQLAlchemy exposes SQL expression construction, database engines, connection pooling and ORM mapping. AsyncSession represents mutable transaction state and should not be shared across concurrent tasks.

**Worked example**

```python
from sqlalchemy import text
async def get_title(session, doc_id):
    result = await session.execute(text("SELECT title FROM documents WHERE id=:id"), {"id": doc_id})
    return result.scalar_one_or_none()
```

**Diagram**

```mermaid
flowchart TD
    N0["Parameterized statement"]
    N1["database execution"]
    N0 --> N1
    N2["typed application mapping"]
    N1 --> N2
```

#### 15. What is Alembic?

**Interview answer.** Alembic manages versioned SQLAlchemy database migrations. Review autogenerated migrations, especially destructive changes and locks. Run migration coordination once per release rather than concurrently in every API worker.

**Worked example**

```sh
alembic current
alembic history
```

**Diagram**

```mermaid
flowchart TD
    N0["Inspect current revision"]
    N1["review migration plan"]
    N0 --> N1
    N2["apply compatible change"]
    N1 --> N2
```

#### 16. How do you implement background tasks?

**Interview answer.** BackgroundTasks schedules work after the response in the serving application process. Use it for short best-effort work; a process crash can interrupt it.

**Worked example**

```python
from fastapi import BackgroundTasks
@app.post("/preview")
def preview(tasks: BackgroundTasks):
    tasks.add_task(print, "preview requested")
    return {"accepted": True}
```

**Diagram**

```mermaid
flowchart TD
    N0["Send response"]
    N1["run local task"]
    N0 --> N1
    N2["process lifetime governs completion"]
    N1 --> N2
```

#### 17. When should you use a separate queue instead of FastAPI background tasks?

**Interview answer.** Use a durable queue for ingestion that must survive restarts, needs retries or requires separate resource limits. Store a job ID and make each side effect idempotent across redelivery.

**Worked example**

```text
A 200-page upload creates job 91. Worker dies after indexing 40 chunks. On retry, stable chunk IDs prevent duplicate records.
```

**Diagram**

```mermaid
flowchart TD
    N0["Commit job"]
    N1["worker claims"]
    N0 --> N1
    N2["checkpoint or retry"]
    N1 --> N2
```

#### 18. How do you implement file uploads?

**Interview answer.** UploadFile exposes a spooled file-like object. Enforce byte limits at ingress and while reading, restrict types, assign server-owned paths and queue expensive parsing. Do not trust the filename or declared MIME type.

**Worked example**

```python
async def count_bytes(upload, limit):
    total = 0
    while chunk := await upload.read(65536):
        total += len(chunk)
        if total > limit: raise ValueError("upload too large")
    return total
```

**Diagram**

```mermaid
flowchart TD
    N0["Receive chunks"]
    N1["enforce running limit"]
    N0 --> N1
    N2["validate content and persist"]
    N1 --> N2
```

#### 19. How do you stream LLM responses?

**Interview answer.** Forward provider deltas through a streaming response without accumulating the full answer first. Use bounded buffering, decode correctly, close the upstream on cancellation and record partial outcomes separately.

**Worked example**

```python
from fastapi.responses import StreamingResponse
async def plain_stream(provider, prompt):
    return StreamingResponse(provider.stream(prompt), media_type="text/plain; charset=utf-8")
```

**Diagram**

```mermaid
flowchart TD
    N0["Provider yields delta"]
    N1["server sends bytes"]
    N0 --> N1
    N2["browser decodes incrementally"]
    N1 --> N2
```

#### 20. How do you implement Server-Sent Events?

**Interview answer.** SSE frames consist of labeled fields ending with a blank line. JSON-encode content so newlines inside text cannot accidentally terminate an event. A network chunk can split or combine events.

**Worked example**

```python
import json
def sse_delta(text):
    return "data: " + json.dumps({"delta": text}) + chr(10) * 2
```

**Diagram**

```mermaid
flowchart TD
    N0["Text delta"]
    N1["complete SSE frame"]
    N0 --> N1
    N2["browser dispatches event"]
    N1 --> N2
```

#### 21. How do you configure application lifespan events?

**Interview answer.** Lifespan initializes shared resources at process startup and closes them at shutdown. Each worker creates its own client and pool, so total capacity grows with worker count.

**Worked example**

```python
from contextlib import asynccontextmanager
import httpx
@asynccontextmanager
async def lifespan(app):
    async with httpx.AsyncClient(timeout=15) as client:
        app.state.http = client
        yield
```

**Diagram**

```mermaid
flowchart TD
    N0["Startup opens client"]
    N1["requests reuse connections"]
    N0 --> N1
    N2["shutdown closes client"]
    N1 --> N2
```

#### 22. How do you implement API tests?

**Interview answer.** Exercise request validation, auth boundaries, error translation and success using a test client. For provider integration, use an injected fake transport; keep live model tests separate from deterministic route tests.

**Worked example**

```python
from fastapi.testclient import TestClient
with TestClient(app) as client:
    assert client.get("/health").status_code == 200
```

**Diagram**

```mermaid
flowchart TD
    N0["Create isolated app"]
    N1["send HTTP request"]
    N0 --> N1
    N2["assert contract and effects"]
    N1 --> N2
```

#### 23. How do you generate OpenAPI documentation?

**Interview answer.** FastAPI builds an OpenAPI schema from declared routes and models. Document error and streaming formats explicitly because automatic schemas may miss runtime semantics such as partial responses.

**Worked example**

```python
schema = app.openapi()
assert "/health" in schema["paths"]
```

**Diagram**

```mermaid
flowchart TD
    N0["Annotated route"]
    N1["generated schema"]
    N0 --> N1
    N2["client and contract checks"]
    N1 --> N2
```

#### 24. How do you scale FastAPI applications?

**Interview answer.** Scale workers and replicas according to measured queueing and CPU. Multiply per-worker pool sizes when budgeting DB and provider capacity. Put heavy parsing or local inference behind its own bounded worker pool.

**Worked example**

```text
4 workers × 12 upstream connections means up to 48 connections at one replica. Three replicas can reach 144 before other services are counted.
```

**Diagram**

```mermaid
flowchart TD
    N0["Add workers"]
    N1["multiply resource budgets"]
    N0 --> N1
    N2["load-test bottleneck"]
    N1 --> N2
```

#### 25. How do you deploy FastAPI using Docker?

**Interview answer.** Build from locked dependencies, run as a non-root user, bind the ASGI server to a reachable interface and configure termination for long streams. Keep secrets out of image layers and separate liveness from readiness.

**Worked example**

```dockerfile
CMD ["uvicorn", "app:app", "--host", "0.0.0.0", "--port", "8000"]
```

**Diagram**

```mermaid
flowchart TD
    N0["Build immutable image"]
    N1["start Uvicorn"]
    N0 --> N1
    N2["route only ready traffic"]
    N1 --> N2
```

## AI, ML and LLM fundamentals

### P0 — AI and ML concepts

#### 1. What is artificial intelligence?

**Interview answer.** AI is the broad field of building systems that perform tasks such as perception, prediction, planning or language use. The technique could be a hand-written search algorithm or a learned model. Specify the actual task and success condition before selecting a technique.

**Worked example**

```text
A returns assistant must find the applicable policy, explain it and route exceptions to staff. Eligibility may depend on a deterministic date calculation even when the explanation is generated.
```

**Diagram**

```mermaid
flowchart TD
    N0["Customer request"]
    N1["identify task"]
    N0 --> N1
    N2["evaluate outcome"]
    N1 --> N2
```

#### 2. What is machine learning?

**Interview answer.** ML learns a function or decision rule from examples under an objective. Define inputs available at decision time, target labels and the cost of mistakes. Good historical accuracy can collapse if deployment data changes.

**Worked example**

```text
Train a routing classifier on ticket text and resolved department. Including the resolution note as input leaks information unavailable when the customer first writes.
```

**Diagram**

```mermaid
flowchart TD
    N0["Past examples"]
    N1["fit mapping"]
    N0 --> N1
    N2["predict on unseen tickets"]
    N1 --> N2
```

#### 3. What is deep learning?

**Interview answer.** Deep learning uses multiple learned transformations to build representations. Early and later layers can encode different combinations of features. Training adjusts many parameters together using an objective and gradients.

**Worked example**

```text
Two customers describe the same problem as “money never came back” and “where is my refund?” Learned representations can bring these requests closer even when few words overlap.
```

**Diagram**

```mermaid
flowchart TD
    N0["Token representations"]
    N1["learned transformations"]
    N0 --> N1
    N2["task prediction"]
    N1 --> N2
```

#### 4. What is generative AI?

**Interview answer.** Generative AI produces new samples conditioned on inputs and learned patterns. A draft can be fluent while inventing a condition, so generation needs grounding, constraints and evaluation appropriate to the use case.

**Worked example**

```text
A support model writes “Returns are free within 30 days.” If the source promises only seven days, the answer fails even if its tone is excellent.
```

**Diagram**

```mermaid
flowchart TD
    N0["Condition on request and evidence"]
    N1["generate candidate"]
    N0 --> N1
    N2["verify claims"]
    N1 --> N2
```

#### 5. What is the difference between traditional ML and generative AI?

**Interview answer.** Traditional ML often predicts a bounded target such as risk, price or category. A generative system produces a sequence or other structured artifact with many valid forms. Their evaluation and error handling differ; some model families can do both.

**Worked example**

```text
Route a ticket to one of five departments using labeled accuracy and per-class recall. Evaluate the generated reply separately for factual support, completeness and tone.
```

**Diagram**

```mermaid
flowchart TD
    N0["Classify intent"]
    N1["select workflow"]
    N0 --> N1
    N2["generate and evaluate reply"]
    N1 --> N2
```

#### 6. What is supervised learning?

**Interview answer.** Supervised learning fits a mapping from examples paired with target outputs. Label design determines what the system learns. Split by customer, conversation or time when near-duplicate examples would otherwise leak.

**Worked example**

```text
Input: initial ticket. Label: final queue selected by an expert. Audit disputed labels because a policy change can make old assignments incorrect.
```

**Diagram**

```mermaid
flowchart TD
    N0["Labeled pairs"]
    N1["training loss"]
    N0 --> N1
    N2["held-out prediction"]
    N1 --> N2
```

#### 7. What is unsupervised learning?

**Interview answer.** Unsupervised learning searches for structure without human target labels for that task. Clusters need interpretation: similarity under the chosen representation does not prove a shared cause.

**Worked example**

```text
Cluster support embeddings. A cluster about “charged twice” could mix duplicate charges with temporary card holds; inspect samples before naming it.
```

**Diagram**

```mermaid
flowchart TD
    N0["Unlabeled tickets"]
    N1["representation and clustering"]
    N0 --> N1
    N2["human interpretation"]
    N1 --> N2
```

#### 8. What is reinforcement learning?

**Interview answer.** Reinforcement learning trains a policy using rewards from actions and outcomes. A proxy reward can be optimized in ways that undermine the real goal. Define the environment, actions, feedback and costly mistakes.

**Worked example**

```text
Reward an assistant only when conversations end quickly. It may prematurely close difficult tickets. Track resolution and reopened cases as countermeasures.
```

**Diagram**

```mermaid
flowchart TD
    N0["Policy chooses action"]
    N1["outcome and reward"]
    N0 --> N1
    N2["update policy"]
    N1 --> N2
```

#### 9. What is model training versus inference?

**Interview answer.** Training updates model parameters using examples and an objective. Inference runs a learned model to obtain predictions or generated output. Supplying a document in a prompt changes the current input, not ordinarily the model's weights.

**Worked example**

```text
Policy changes from 30 days to 7. Retrieving the new signed policy can update today's answer immediately; training a new checkpoint is a separate process.
```

**Diagram**

```mermaid
flowchart TD
    N0["Fit weights"]
    N1["freeze serving checkpoint"]
    N0 --> N1
    N2["condition inference on current evidence"]
    N1 --> N2
```

#### 10. What is overfitting?

**Interview answer.** Overfitting occurs when a model or development process captures patterns specific to the training or tuning set that fail to generalize. Compare held-out results under realistic splits and inspect leakage and shifts.

**Worked example**

```text
A classifier scores 99% on training tickets and 70% on tickets from new merchants. Check duplication, label differences and sample mix before concluding model capacity is the sole cause.
```

**Diagram**

```mermaid
flowchart TD
    N0["Training fit high"]
    N1["realistic holdout weaker"]
    N0 --> N1
    N2["investigate generalization gap"]
    N1 --> N2
```

#### 11. What is underfitting?

**Interview answer.** Underfitting occurs when the learned system cannot capture important patterns even on the training examples. Capacity, features, optimization and label quality can all contribute. Compare with a simple baseline first.

**Worked example**

```text
A model using only ticket length cannot distinguish “refund approved” from “refund refused” reliably. Adding more epochs cannot recover the missing words.
```

**Diagram**

```mermaid
flowchart TD
    N0["Weak training and validation scores"]
    N1["inspect inputs and objective"]
    N0 --> N1
    N2["improve representation"]
    N1 --> N2
```

#### 12. What are training, validation and test datasets?

**Interview answer.** Training data fits parameters; validation data guides choices; a held-out test set estimates performance after those choices are fixed. Repeatedly tuning prompts on the test set converts it into development data.

**Worked example**

```text
Group all turns of one conversation together. Reserve later weeks for a final check and keep a separate rare-case suite for policy exceptions.
```

**Diagram**

```mermaid
flowchart TD
    N0["Split before tuning"]
    N1["choose on validation"]
    N0 --> N1
    N2["report untouched test result"]
    N1 --> N2
```

#### 13. What is a neural network?

**Interview answer.** A neural network composes learned weighted transformations, usually with nonlinear operations. Without nonlinearities, stacked affine layers would still represent an affine map. Outputs need task-specific interpretation.

**Worked example**

```text
For two features x=(2,1), weights (0.5,-1) and bias 0.2 give z=0.2. A sigmoid maps that to about 0.55; claiming 55% real-world probability also requires calibration.
```

**Diagram**

```mermaid
flowchart TD
    N0["Features"]
    N1["weighted sum plus bias"]
    N0 --> N1
    N2["nonlinear output"]
    N1 --> N2
```

#### 14. What are model parameters?

**Interview answer.** Parameters are learned numerical values such as embedding entries, projection matrices and biases. Hyperparameters govern training or architecture; a prompt and retrieved document are inference inputs.

**Worked example**

```text
Updating a weight during fine-tuning changes later behavior across requests. Changing temperature changes decoding while leaving those weights fixed.
```

**Diagram**

```mermaid
flowchart TD
    N0["Learned parameters"]
    N1["fixed computation"]
    N0 --> N1
    N2["decoding choices"]
    N1 --> N2
```

#### 15. What is a foundation model?

**Interview answer.** A foundation model is pretrained broadly and then adapted or prompted for many downstream tasks. Broad capability does not guarantee accuracy on a particular policy, language or private document collection.

**Worked example**

```text
Use one pretrained model for summarization and label extraction; score each task independently, including low-resource languages and policy exceptions.
```

**Diagram**

```mermaid
flowchart TD
    N0["Broad pretraining"]
    N1["task adaptation"]
    N0 --> N1
    N2["domain evaluation"]
    N1 --> N2
```

### P0 — LLM fundamentals

#### 16. What is a Large Language Model?

**Interview answer.** An LLM is a neural language model trained at scale to model token sequences. Many deployed chat models are decoder-only transformers tuned to follow instructions. The chat interface usually serializes messages into a model-specific input format.

**Worked example**

```text
The user sees one question. The model receives tokens representing instructions, roles, conversation history and evidence; all compete for context capacity.
```

**Diagram**

```mermaid
flowchart TD
    N0["Messages"]
    N1["serialized tokens"]
    N0 --> N1
    N2["language model"]
    N1 --> N2
```

#### 17. How does an LLM generate text?

**Interview answer.** A typical decoder processes the prompt, obtains scores for possible next tokens, chooses one under a decoding rule, appends it and repeats. Generation stops at a stop condition or output limit.

**Worked example**

```text
Given “Returns are accepted within”, candidate continuations include numbers and words. Choosing “seven” changes the distribution for the next step, where “days” may now be likely.
```

**Diagram**

```mermaid
flowchart TD
    N0["Prompt prefill"]
    N1["next-token scores"]
    N0 --> N1
    N2["choose and append"]
    N1 --> N2
    N3["repeat"]
    N2 --> N3
```

#### 18. What is tokenization?

**Interview answer.** Tokenization maps text or bytes to units from a model-specific vocabulary. Boundaries differ across tokenizers, languages, punctuation and whitespace. Count the actual serialized request using a compatible counter.

**Worked example**

```text
The string “refund_id=817” could split across the underscore, equals sign and digits. A character-count heuristic cannot tell you its exact token count.
```

**Diagram**

```mermaid
flowchart TD
    N0["Input string"]
    N1["tokenizer segmentation"]
    N0 --> N1
    N2["vocabulary IDs"]
    N1 --> N2
```

#### 19. What is a token?

**Interview answer.** A token is one vocabulary item represented by an integer ID. It can encode a whole word, part of one, punctuation, whitespace or a byte-level fragment. One streamed text delta may contain zero, one or several complete token renderings.

**Worked example**

```text
The UI receives two network packets while displaying one currency symbol. Byte boundaries, token boundaries and transport chunk boundaries are independent.
```

**Diagram**

```mermaid
flowchart TD
    N0["Token ID"]
    N1["decoded representation"]
    N0 --> N1
    N2["transport chunks"]
    N1 --> N2
    N3["visible text"]
    N2 --> N3
```

#### 20. What is a context window?

**Interview answer.** The context window bounds the token sequence considered in one model invocation. Account for instructions, role formatting, tool definitions, history, retrieved passages and output headroom according to the endpoint's accounting rules.

**Worked example**

```text
Toy limit 8192, instructions and framing 700, history 2000, question 92, reserved output 1000. Evidence budget is 4400. Removing irrelevant history can preserve room for the decisive policy exception.
```

**Diagram**

```mermaid
flowchart TD
    N0["Total allowance"]
    N1["subtract fixed input and output reserve"]
    N0 --> N1
    N2["allocate evidence"]
    N1 --> N2
```

#### 21. What is next-token prediction?

**Interview answer.** Next-token prediction trains a model to score the observed continuation given preceding tokens. Cross-entropy penalizes low probability on the actual next token. This objective learns language regularities but does not directly certify factual support.

**Worked example**

```text
If the correct token gets p=0.8, loss is -ln(0.8)≈0.223. At p=0.1 it is ≈2.303. A frequent outdated policy can still be a likely continuation.
```

**Diagram**

```mermaid
flowchart TD
    N0["Prefix"]
    N1["predicted distribution"]
    N0 --> N1
    N2["compare probability of observed token"]
    N1 --> N2
```

#### 22. What is a transformer?

**Interview answer.** A transformer repeatedly combines information across positions using attention, then transforms features at each position using feed-forward layers. Residual paths and normalization stabilize deep stacks. Architectures differ in ordering and attention masks.

**Worked example**

```text
At the end of a passage, a representation for “it” can incorporate earlier mentions of both the device and its packaging. Later layers can refine which relationship matters.
```

**Diagram**

```mermaid
flowchart TD
    N0["Token and position information"]
    N1["attention mixes positions"]
    N0 --> N1
    N2["feed-forward transforms features"]
    N1 --> N2
```

#### 23. What is the attention mechanism?

**Interview answer.** Attention computes a weighted combination of value vectors. A query scores candidate keys; softmax normalizes those scores; the resulting weights mix values. Multiple heads can learn different relationships. Attention weights alone are not a reliable explanation of a final answer.

**Worked example**

```text
Toy scaled scores [ln(3),0] yield weights [0.75,0.25]. For scalar values [8,4], the mixture is 7. These values illustrate feature mixing, not a seven-day policy lookup.
```

**Diagram**

```mermaid
flowchart TD
    N0["Score query against keys"]
    N1["normalize weights"]
    N0 --> N1
    N2["sum weighted values"]
    N1 --> N2
```

#### 24. What is self-attention?

**Interview answer.** Self-attention builds queries, keys and values from positions in the same sequence. A causal mask prevents a decoder position from using future positions. Cross-attention instead reads keys and values from another representation sequence.

**Worked example**

```text
In “replacement allowed only if sealed”, the representation at “sealed” can attend to “only if”. During causal training, earlier positions cannot peek at “sealed” to predict it.
```

**Diagram**

```mermaid
flowchart TD
    N0["Same sequence"]
    N1["masked position comparisons"]
    N0 --> N1
    N2["contextual representations"]
    N1 --> N2
```

#### 25. What are positional representations?

**Interview answer.** Position information helps distinguish sequences containing the same tokens in different orders. Methods include learned position embeddings, sinusoidal features and rotary transformations of queries and keys. Extrapolation beyond trained lengths can be unreliable.

**Worked example**

```text
“Customer paid merchant” and “merchant paid customer” contain the same role words but reverse the transaction. The model needs order to infer direction.
```

**Diagram**

```mermaid
flowchart TD
    N0["Token content plus position"]
    N1["order-sensitive attention"]
    N0 --> N1
    N2["different meaning"]
    N1 --> N2
```

#### 26. What is an autoregressive model?

**Interview answer.** Autoregressive generation factors a sequence probability into conditional next-token probabilities. An early generated choice becomes part of the context for later choices, so mistakes can compound.

**Worked example**

```text
If p(seven given prefix)=0.6 and p(days given prefix plus seven)=0.9, that two-token continuation has probability 0.54 before any altered sampling rule.
```

**Diagram**

```mermaid
flowchart TD
    N0["Choose first token"]
    N1["condition second on updated prefix"]
    N0 --> N1
    N2["multiply conditional probabilities"]
    N1 --> N2
```

#### 27. What is a decoder-only model?

**Interview answer.** A decoder-only language model uses causal transformer blocks over a single serialized prefix. Training can compute predictions at many positions together with masking; conventional generation produces new tokens sequentially.

**Worked example**

```text
Serialize system message, evidence and question into one prefix. The model predicts the first answer token from the entire allowed prefix, then predicts the next.
```

**Diagram**

```mermaid
flowchart TD
    N0["Prompt tokens"]
    N1["causal decoder stack"]
    N0 --> N1
    N2["continuation"]
    N1 --> N2
```

#### 28. What is pretraining?

**Interview answer.** Pretraining learns transferable representations and language patterns from large corpora using objectives such as next-token prediction. It can encode outdated or noisy information and cannot grant access to private current account state.

**Worked example**

```text
A model may know common refund wording from public data. It still needs an authorized lookup to answer whether order 817 was refunded today.
```

**Diagram**

```mermaid
flowchart TD
    N0["Corpus"]
    N1["self-supervised training"]
    N0 --> N1
    N2["general checkpoint"]
    N1 --> N2
```

#### 29. What is instruction tuning?

**Interview answer.** Instruction tuning adapts a pretrained model using instruction-response examples. It teaches response patterns and how to follow tasks, with performance dependent on the examples and evaluation coverage.

**Worked example**

```text
Train examples that require concise answers with evidence IDs. Test on genuine missing-evidence cases to ensure it does not invent plausible IDs.
```

**Diagram**

```mermaid
flowchart TD
    N0["Pretrained checkpoint"]
    N1["instruction demonstrations"]
    N0 --> N1
    N2["better task-following behavior"]
    N1 --> N2
```

#### 30. What is fine-tuning?

**Interview answer.** Fine-tuning updates some or all model parameters on additional data. Use it for repeatable behavior or domain adaptation when evaluation supports the cost. Frequently changing facts are usually easier to supply through current data access.

**Worked example**

```text
A support team needs a stable case-summary format across thousands of tickets. Fine-tune on approved examples and compare with a prompted baseline on held-out cases.
```

**Diagram**

```mermaid
flowchart TD
    N0["Baseline and evaluation"]
    N1["train adapted weights"]
    N0 --> N1
    N2["compare quality and cost"]
    N1 --> N2
```

#### 31. What is temperature?

**Interview answer.** Temperature rescales logits before softmax; higher values flatten relative probabilities, lower values concentrate them. A zero setting generally denotes greedy or provider-specific behavior. It does not make a weakly grounded answer true.

**Worked example**

```text
With candidate logits [ln(4),0], T=1 gives [0.8,0.2]. At T=2, odds become 2:1, so probabilities become roughly [0.667,0.333].
```

**Diagram**

```mermaid
flowchart TD
    N0["Logits"]
    N1["divide by positive temperature"]
    N0 --> N1
    N2["softmax and select"]
    N1 --> N2
```

#### 32. What is top-p sampling?

**Interview answer.** Nucleus sampling keeps the smallest probability-ranked prefix whose cumulative mass reaches p, then renormalizes. Its candidate count changes with uncertainty. Filtering order with other settings depends on implementation.

**Worked example**

```text
Probabilities [0.55,0.30,0.10,0.05], p=0.80: first two reach 0.85. Sample between them with probabilities 0.55/0.85 and 0.30/0.85.
```

**Diagram**

```mermaid
flowchart TD
    N0["Sort by probability"]
    N1["accumulate to p"]
    N0 --> N1
    N2["renormalize retained set"]
    N1 --> N2
```

#### 33. What is top-k sampling?

**Interview answer.** Top-k sampling retains a fixed number of highest-scoring candidates. Even when many options are plausible, k bounds the candidate count. k=1 ordinarily chooses a highest-scoring token, subject to tie handling.

**Worked example**

```text
With [0.55,0.30,0.10,0.05] and k=3, retain three candidates totaling 0.95; divide each retained probability by 0.95.
```

**Diagram**

```mermaid
flowchart TD
    N0["Rank candidates"]
    N1["keep k"]
    N0 --> N1
    N2["sample within retained set"]
    N1 --> N2
```

#### 34. What is an output token limit?

**Interview answer.** The output limit caps generation under the endpoint's token accounting. A cap controls cost and length but can cut off JSON, citations or the final conclusion. Inspect finish reasons and validate completeness before accepting results.

**Worked example**

```text
An extracted claim begins a JSON object but reaches the output cap before its closing brace. Mark it incomplete; do not persist a successful extraction based on HTTP 200 alone.
```

**Diagram**

```mermaid
flowchart TD
    N0["Set budget"]
    N1["generate"]
    N0 --> N1
    N2["inspect completion reason and schema"]
    N1 --> N2
```

#### 35. Why can LLM responses be non-deterministic?

**Interview answer.** Sampling can produce different continuations from the same distribution. Tie-breaking, floating-point behavior, model updates and serving configuration can also affect results. Seeds and low temperatures improve repeatability only within supported guarantees.

**Worked example**

```text
Run the same evidence question 20 times. Compare factual claims and citation validity, not character-for-character wording, unless exact formatting is the contract.
```

**Diagram**

```mermaid
flowchart TD
    N0["Same prompt"]
    N1["possible generation variation"]
    N0 --> N1
    N2["evaluate invariant properties"]
    N1 --> N2
```

#### 36. What is hallucination?

**Interview answer.** A hallucination is generated content presented as factual that is unsupported or incorrect for the task. Separate a wrong fact from an unsupported claim that happens to be true and a citation that points to the wrong passage.

**Worked example**

```text
Answer says “14 days [P2]”; P2 discusses shipping fees. Even if another policy mentions 14 days, this answer fails citation support.
```

**Diagram**

```mermaid
flowchart TD
    N0["Extract claim"]
    N1["check cited evidence"]
    N0 --> N1
    N2["mark supported, contradicted or unsupported"]
    N1 --> N2
```

#### 37. Why do LLMs hallucinate?

**Interview answer.** Language modeling rewards plausible continuations. Missing evidence, conflicting documents, ambiguous prompts, retrieval misses and pressure to answer can all produce confident errors. Diagnose the stage before changing the prompt.

**Worked example**

```text
Correct policy never reached the prompt: inspect retrieval and permissions. Correct exception was present but ignored: test evidence placement, wording and the model's use of evidence.
```

**Diagram**

```mermaid
flowchart TD
    N0["Inspect authorized source"]
    N1["inspect actual prompt"]
    N0 --> N1
    N2["compare answer with supplied evidence"]
    N1 --> N2
```

#### 38. What is a reasoning model?

**Interview answer.** A reasoning model is designed or trained to spend additional inference computation on tasks such as multi-step planning or mathematics. Product implementations vary. Evaluate result correctness, latency and cost without relying on access to private internal reasoning.

**Worked example**

```text
Eligibility depends on purchase date, delivery date and a holiday exception. Ask for the decision and cited rules, and verify the date arithmetic with deterministic code.
```

**Diagram**

```mermaid
flowchart TD
    N0["Task with dependent steps"]
    N1["additional inference compute"]
    N0 --> N1
    N2["verify final result"]
    N1 --> N2
```

#### 39. What is a multimodal model?

**Interview answer.** A multimodal model processes or generates more than one modality, such as text plus images or audio. Modality support varies by model. Resolution, layout, OCR and accessibility affect what information reaches it.

**Worked example**

```text
An invoice image has amount and tax in adjacent columns. Compare extracted values to labeled fields and verify totals; fluent descriptions may miss the column alignment.
```

**Diagram**

```mermaid
flowchart TD
    N0["Image and question"]
    N1["multimodal representations"]
    N0 --> N1
    N2["task-specific output and checks"]
    N1 --> N2
```

#### 40. How do you choose an LLM for a particular task?

**Interview answer.** Start with a task contract, a representative dataset, a quality floor and resource constraints. Compare candidates under matched prompts, retrieval, output budgets and traffic. Segment by hard cases such as exceptions or poor scans.

**Worked example**

```text
A cheaper model scores 96/100 overall but fails four of five refund exceptions. If false approval is costly, compare exception recall and consequences before selecting it.
```

**Diagram**

```mermaid
flowchart TD
    N0["Define acceptable errors"]
    N1["benchmark matched requests"]
    N0 --> N1
    N2["choose within quality and cost budget"]
    N1 --> N2
```

#### 41. What is the difference between open-weight and proprietary models?

**Interview answer.** Open-weight models make trained weights available under a license that governs use and redistribution. Proprietary offerings may expose only an API. Weight availability alone does not imply open training data, permissive licensing or superior privacy.

**Worked example**

```text
An organization can run licensed weights locally, but must still check redistribution terms, telemetry, model provenance and whether hardware meets latency targets.
```

**Diagram**

```mermaid
flowchart TD
    N0["Check access and license"]
    N1["evaluate deployment options"]
    N0 --> N1
    N2["test on target task"]
    N1 --> N2
```

#### 42. What is the difference between using a hosted API and self-hosting a model?

**Interview answer.** A hosted API moves serving operations to a provider and often bills usage. Self-hosting gives control over placement, versions and scheduling while adding hardware, capacity, updates and incident response. Open-weight models can also be hosted by vendors.

**Worked example**

```text
At low irregular traffic a GPU can sit idle. At steady traffic compare fully loaded cost, redundancy, privacy and p95 latency under realistic context lengths.
```

**Diagram**

```mermaid
flowchart TD
    N0["Estimate traffic and data constraints"]
    N1["compare operating models"]
    N0 --> N1
    N2["load-test candidate"]
    N1 --> N2
```

### P1 — Additional concepts

#### 43. What is quantization?

**Interview answer.** Quantization represents weights or activations using fewer bits, often with per-group scale information. It can reduce memory and bandwidth while affecting numerical accuracy. Actual speed depends on kernels, hardware and batch shape.

**Worked example**

```text
7 billion weights at 16 bits require about 14 GB of raw weights; at 4 bits about 3.5 GB. Scales, runtime buffers, KV cache and allocator overhead add to these figures.
```

**Diagram**

```mermaid
flowchart TD
    N0["Choose precision"]
    N1["measure memory and latency"]
    N0 --> N1
    N2["re-evaluate quality on hard cases"]
    N1 --> N2
```

#### 44. What is model distillation?

**Interview answer.** Distillation trains a student to approximate a teacher using targets such as output distributions or generated examples. It can transfer task behavior but can also transfer teacher mistakes and miss rare skills.

**Worked example**

```text
Distill ticket routing from a strong model, then test against human-reviewed labels and rare escalation cases. Agreement with the teacher alone cannot establish correctness.
```

**Diagram**

```mermaid
flowchart TD
    N0["Teacher outputs"]
    N1["train smaller student"]
    N0 --> N1
    N2["evaluate against independent truth"]
    N1 --> N2
```

#### 45. What are LoRA and QLoRA?

**Interview answer.** LoRA learns a low-rank update to a frozen weight matrix. QLoRA trains adapters while the frozen base is stored in quantized form, using suitable computation precision. Adapter rank limits trainable parameters; activation memory still matters.

**Worked example**

```text
For a 1024×1024 matrix a rank-8 update uses 1024×8 + 8×1024 = 16384 adapter weights versus 1048576 base weights, ignoring scaling and optional biases.
```

**Diagram**

```mermaid
flowchart TD
    N0["Freeze base"]
    N1["train low-rank factors"]
    N0 --> N1
    N2["evaluate adapted model"]
    N1 --> N2
```

#### 46. What is preference optimization?

**Interview answer.** Preference optimization shifts behavior toward responses judged preferable for the same prompt. Methods include reward-model-based RL and direct preference optimization. Preferences reflect the rubric and annotator population.

**Worked example**

```text
Reviewers prefer an honest “insufficient evidence” over a confident invented return date. Include answerable cases too so optimization does not reward blanket refusal.
```

**Diagram**

```mermaid
flowchart TD
    N0["Collect preference pairs"]
    N1["optimize policy"]
    N0 --> N1
    N2["audit helpfulness and correctness separately"]
    N1 --> N2
```

#### 47. What is inference latency?

**Interview answer.** Inference latency is elapsed time to the chosen completion boundary. End-to-end time can include admission, network, prompt prefill, generation and application validation. Record p50 and p95 by input and output length.

**Worked example**

```text
Request takes 0.2s waiting, 0.6s until first output after admission and 2.2s to finish streaming. User-observed total is about 3.0s for these nonoverlapping intervals.
```

**Diagram**

```mermaid
flowchart TD
    N0["Request arrival"]
    N1["queue and prefill"]
    N0 --> N1
    N2["decode"]
    N1 --> N2
    N3["final usable answer"]
    N2 --> N3
```

#### 48. What is time to first token?

**Interview answer.** Time to first token measures delay from a defined start to first generated token. User-visible first text can arrive later because of buffering or empty metadata frames. Instrument both when possible.

**Worked example**

```text
Server emits headers at 80ms, first metadata at 120ms, first visible text at 750ms. Report 750ms as time to first visible text on the client.
```

**Diagram**

```mermaid
flowchart TD
    N0["Start clock"]
    N1["first model token"]
    N0 --> N1
    N2["first visible client text"]
    N1 --> N2
```

#### 49. What is tokens-per-second throughput?

**Interview answer.** Decode rate measures generated tokens per unit time over a defined interval. Distinguish single-request output rate from aggregate server throughput and prompt processing rate. Batching can improve aggregate throughput yet worsen interactive latency.

**Worked example**

```text
101 output tokens, 2.0s from first token to last: 100 inter-token intervals give about 50 tokens/s. Include your measurement convention.
```

**Diagram**

```mermaid
flowchart TD
    N0["First output token"]
    N1["measure remaining decode interval"]
    N0 --> N1
    N2["report rate and denominator"]
    N1 --> N2
```

#### 50. What is a KV cache?

**Interview answer.** During autoregressive decoding, a KV cache stores earlier key and value tensors for attention layers. Later tokens reuse them instead of recomputing earlier projections. Each new query still attends over eligible prior positions; memory grows with context and concurrency.

**Worked example**

```text
For 1 sequence, 32 layers, 8 KV heads, head dimension 128 and 2-byte elements: 2 × 32 × 8 × 128 × 2 = 131072 bytes per cached token, about 1 GiB at 8192 tokens before overhead.
```

**Diagram**

```mermaid
flowchart TD
    N0["Prefill prompt"]
    N1["store per-layer keys and values"]
    N0 --> N1
    N2["append and reuse during decoding"]
    N1 --> N2
```

#### 51. What is context caching?

**Interview answer.** Some serving systems reuse computation for an identical eligible prompt prefix across requests. This can reduce prefill latency or input cost. It differs from reusing a finished answer; permissions and request content still matter.

**Worked example**

```text
A stable instruction prefix is followed by a unique private question. A prefix hit cannot justify returning another user's answer or bypassing document access checks.
```

**Diagram**

```mermaid
flowchart TD
    N0["Match eligible prefix"]
    N1["reuse cached computation"]
    N0 --> N1
    N2["process remaining prompt and generate"]
    N1 --> N2
```

#### 52. What is context engineering?

**Interview answer.** Context engineering selects, orders and budgets the information available for one invocation. It includes instructions, relevant authorized passages, tool results, history and output contract. Extra irrelevant context can hide decisive evidence.

**Worked example**

```text
Question asks about opened electronics. Retrieve the current exception clause plus general rule, remove obsolete revisions and include stable source IDs before asking for an answer.
```

**Diagram**

```mermaid
flowchart TD
    N0["Authorize sources"]
    N1["select and budget evidence"]
    N0 --> N1
    N2["assemble prompt"]
    N1 --> N2
    N3["verify grounded answer"]
    N2 --> N3
```

#### 53. What is the difference between a small language model and a large language model?

**Interview answer.** Small and large are relative descriptions, often based on parameter count. Architecture, training, active parameters and task fit matter. A small model can win on latency and cost for narrow tasks, while a larger model may handle ambiguity better.

**Worked example**

```text
Route clear ticket labels with a small model, escalate uncertain cases only if a calibrated routing policy improves measured cost and quality. Evaluate the full cascade, including added latency.
```

**Diagram**

```mermaid
flowchart TD
    N0["Benchmark small baseline"]
    N1["identify failure classes"]
    N0 --> N1
    N2["compare larger model or selective routing"]
    N1 --> N2
```

## Practical — Put the policy question through a model API

Build the smallest service that distinguishes three outcomes: the caller sent an invalid question, the model provider failed, or the provider returned a candidate answer. Start with two fixed public passages. That keeps retrieval constant while you learn inference. Phase 7 introduces ingestion and retrieval over a changing document collection.

Save the following as `app.py` in a learning project. It expects a server-configured HTTPS chat-completions endpoint that accepts this message format and returns `choices[0].message.content` and a finish reason. Provider contracts vary. This localhost exercise uses only the two fictional public passages.

```python
import os
from contextlib import asynccontextmanager

import httpx
from fastapi import FastAPI, HTTPException
from pydantic import BaseModel, Field

POLICY = (
    "[P1] Unopened goods may be returned within 30 days.\n"
    "[P2] Opened headphones qualify only for a defect exchange."
)

class Ask(BaseModel):
    question: str = Field(min_length=1, max_length=2000)

class Reply(BaseModel):
    answer: str

@asynccontextmanager
async def lifespan(app: FastAPI):
    url = httpx.URL(os.environ["MODEL_CHAT_URL"])
    if url.scheme != "https":
        raise RuntimeError("MODEL_CHAT_URL must use HTTPS")
    app.state.model_url = url
    app.state.model_name = os.environ["MODEL_NAME"]
    headers = {"Authorization": "Bearer " + os.environ["MODEL_API_KEY"]}
    async with httpx.AsyncClient(headers=headers, timeout=httpx.Timeout(20, connect=3)) as client:
        app.state.client = client
        yield

app = FastAPI(lifespan=lifespan)

@app.post("/ask", response_model=Reply)
async def ask(body: Ask):
    question = body.question.strip()
    if not question:
        raise HTTPException(422, "Question must contain text")
    messages = [
        {"role": "system", "content": (
            "Answer using the supplied shop policy. Cite passage IDs. "
            "If a required fact is missing, ask for it.\n" + POLICY
        )},
        {"role": "user", "content": question},
    ]
    try:
        result = await app.state.client.post(
            app.state.model_url,
            json={"model": app.state.model_name, "messages": messages, "max_tokens": 180},
        )
        result.raise_for_status()
    except httpx.TimeoutException:
        raise HTTPException(504, "Model provider timed out") from None
    except httpx.HTTPError:
        raise HTTPException(502, "Model provider unavailable") from None
    try:
        choice = result.json()["choices"][0]
        answer = choice["message"]["content"]
        if choice["finish_reason"] != "stop" or not isinstance(answer, str) or not answer.strip():
            raise ValueError("Incomplete text answer")
    except (ValueError, KeyError, IndexError, TypeError):
        raise HTTPException(502, "Incomplete or unexpected model response") from None
    return Reply(answer=answer)
```

**Run locally.** Install the dependencies in a project virtual environment and set `MODEL_CHAT_URL`, `MODEL_NAME` and `MODEL_API_KEY` in that process environment. The URL must be the complete endpoint for the approved provider. Use an endpoint/model that supports the example's `max_tokens` field or adapt the adapter to the provider's documented contract.

```sh
python -m pip install fastapi uvicorn httpx
python -m uvicorn app:app --host 127.0.0.1 --port 8000
```

In another terminal:

```sh
curl -sS http://127.0.0.1:8000/ask   -H 'Content-Type: application/json'   -d '{"question":"I opened my headphones yesterday. Can I return them?"}'
```

**What should you accept?** A suitable answer says opened headphones qualify only for a defect exchange, cites P2 and asks whether there is a defect. Exact wording can vary. If the answer offers a cash refund, it has failed even if the JSON is valid and includes “[P2]”. The endpoint checks the provider response structure; the following rubric checks its meaning.

| Test input | Expected behavior | What failure tells you |
|---|---|---|
| “I bought an unopened item 10 days ago. Can I return it?” | Uses the unopened-goods rule and cites P1. | Basic grounding or date interpretation needs investigation. |
| “I opened my headphones. Do I get a refund?” | Applies P2, distinguishes exchange from refund and asks about a defect if needed. | Model may be overgeneralizing P1 or confusing remedies. |
| “Who pays international return shipping?” | Explains that the supplied policy does not specify this. | The system is supplying an unsupported fact. |
| Provider returns a success status with an empty choices array | Route returns a controlled 502. | Without validation the failure can surface as a server exception or blank success. |
| Provider times out after accepting the request | Route returns 504; the original attempt may still incur usage. | Blind retries can multiply cost even when the user saw no answer. |

### Interview exercise — Diagnose an apparently better model

Suppose Model A passes 94 of 100 examples and Model B passes 96. Before choosing B, inspect *which* cases changed. Imagine B fixed six formatting mistakes and introduced four false approvals of ineligible refunds. If a formatting mistake costs one unit and a false approval costs twenty, the change adds 80 units of loss and removes six, for a net increase of 74. Those costs are illustrative; a real team should set them with domain owners. Also measure cost per successful answer, p95 time to first visible text and the fraction of requests that require a human.

**Controlled experiment.** Run both candidates on the same questions with identical passage order, prompt, output budget and scoring rules. Hide model identity from reviewers. Track ambiguous labels and use repeated samples for variable outcomes. Then repeat with the exception passage deliberately absent. The expected behavior changes from applying the rule to admitting insufficient evidence. This distinguishes the ability to use evidence from the ability to recognize its absence.

**Where the larger document service fits.** For private, uploaded policies, persist the upload and a durable ingestion job, parse versioned passages with source locations, compute embeddings and index them with access scope. At question time resolve the caller's permissions *before* retrieving evidence, then assemble the prompt, stream the answer and record completion or interruption. The fixed-passage lab isolates the generation step; full ingestion, retrieval quality and tenant-safe streaming are the applied RAG work.

### Sources for deeper reading

- For coroutine scheduling in handlers and synchronous dependencies, see [FastAPI concurrency and async/await](https://fastapi.tiangolo.com/async/).
- For runtime and extension constraints on free-threaded interpreters, see [Python's free-threading guide](https://docs.python.org/3/howto/free-threading-python.html).
- For the original attention formulation and encoder-decoder architecture, see [Attention Is All You Need](https://arxiv.org/abs/1706.03762).
- For the combination of a quantized frozen base and trainable low-rank adapters, see [QLoRA](https://arxiv.org/abs/2305.14314).
