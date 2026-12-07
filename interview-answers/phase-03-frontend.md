# Phase 3 — Frontend and full-stack development

Code excerpts assume surrounding component state, imports, and application-specific helpers where referenced.

## HTML, CSS and browser fundamentals

### 1. What is semantic HTML?

**P0/P1 — Important**

**Answer.** Use elements whose built-in meaning describes their purpose. Native semantics help screen readers, keyboards and browsers interpret an interface.

**Example.**

```html
<button type="submit">Place order</button>
```

**Diagram.**

```mermaid
flowchart TD
    N0["Submit button"]
    N1["keyboard activation"]
    N0 --> N1
    N2["form submission"]
    N1 --> N2
```

### 2. What is the difference between DOM and BOM?

**P0/P1 — Important**

**Answer.** The DOM models the document as nodes. BOM is an informal term for browser facilities exposed around the document, including location and history.

**Example.**

```js
console.log(document.title, window.location.pathname);
```

**Diagram.**

```mermaid
flowchart TD
    N0["Window"]
    N1["document"]
    N0 --> N1
    N2["DOM nodes"]
    N1 --> N2
```

### 3. How does the browser render a web page?

**P0/P1 — Important**

**Answer.** The browser parses HTML and CSS, computes styles, lays out boxes, paints drawing instructions and composites layers. Scripts and subsequent changes can repeat stages.

**Example.**

```text
Changing a heading's width can move its text onto a second line.
```

**Diagram.**

```mermaid
flowchart TD
    N0["Markup and styles"]
    N1["layout"]
    N0 --> N1
    N2["paint and composite"]
    N1 --> N2
```

### 4. Explain the critical rendering path.

**P0/P1 — Important**

**Answer.** The critical rendering path contains the dependencies needed to draw the initial viewport. A blocking stylesheet can delay first paint even if HTML arrived quickly.

**Example.**

```html
<link rel="stylesheet" href="/critical.css">
```

**Diagram.**

```mermaid
flowchart TD
    N0["HTML discovers stylesheet"]
    N1["fetch and compute styles"]
    N0 --> N1
    N2["first paint"]
    N1 --> N2
```

### 5. What is the difference between reflow and repaint?

**P0/P1 — Important**

**Answer.** Layout recalculates geometry. Paint redraws pixels. A geometry change can trigger both, while a color change usually needs paint without layout.

**Example.**

```css
.error { color: darkred; }
```

**Diagram.**

```mermaid
flowchart TD
    N0["Text color changes"]
    N1["paint invalidation"]
    N0 --> N1
    N2["repaint"]
    N1 --> N2
```

### 6. What is event bubbling and capturing?

**P0/P1 — Important**

**Answer.** A dispatched event travels down the ancestor chain in capture, reaches its target, and travels back up if it bubbles. Handlers can observe different phases.

**Example.**

```js
document.addEventListener("click", e => console.log(e.eventPhase), true);
```

**Diagram.**

```mermaid
flowchart TD
    N0["Ancestor capture"]
    N1["target"]
    N0 --> N1
    N2["ancestor bubble"]
    N1 --> N2
```

### 7. What is event delegation?

**P0/P1 — Important**

**Answer.** Attach a handler to a stable ancestor and identify the relevant descendant. Verify the matched element belongs to the intended container.

**Example.**

```js
list.addEventListener("click", e => { const b = e.target.closest?.("button"); if (b && list.contains(b)) select(b.dataset.id); });
```

**Diagram.**

```mermaid
flowchart TD
    N0["Click nested icon"]
    N1["bubble to list"]
    N0 --> N1
    N2["resolve enclosing button"]
    N1 --> N2
```

### 8. What is the difference between `preventDefault` and `stopPropagation`?

**P0/P1 — Important**

**Answer.** preventDefault cancels a cancelable default action in a non-passive listener. stopPropagation stops further propagation through the tree. Other listeners on the same target can still run.

**Example.**

```js
form.addEventListener("submit", event => { event.preventDefault(); saveDraft(); });
```

**Diagram.**

```mermaid
flowchart TD
    N0["Submit event"]
    N1["handler cancels default"]
    N0 --> N1
    N2["application saves draft"]
    N1 --> N2
```

### 9. Explain cookies, localStorage, sessionStorage and IndexedDB.

**P0/P1 — Important**

**Answer.** Cookies can accompany matching HTTP requests. localStorage is synchronous origin storage, sessionStorage is scoped further to a tab session, and IndexedDB supports asynchronous structured records and transactions.

**Example.**

```text
Session identifier in HttpOnly cookie; theme in localStorage; tab draft in sessionStorage; offline catalog in IndexedDB.
```

**Diagram.**

```mermaid
flowchart TD
    N0["Choose lifetime and access pattern"]
    N1["select store"]
    N0 --> N1
    N2["enforce size and privacy boundaries"]
    N1 --> N2
```

### 10. What is the CSS box model?

**P0/P1 — Important**

**Answer.** A CSS box has content, padding, border and outer margin. With border-box, a declared width includes padding and border.

**Example.**

```css
.card { box-sizing: border-box; width: 200px; padding: 16px; border: 1px solid; }
```

**Diagram.**

```mermaid
flowchart TD
    N0["200px outer border width"]
    N1["subtract 34px"]
    N0 --> N1
    N2["166px content"]
    N1 --> N2
```

### 11. Explain Flexbox and Grid.

**P0/P1 — Important**

**Answer.** Flexbox lays out a row or column along a main axis. Grid coordinates tracks in two dimensions. Use the structure of the content to choose.

**Example.**

```css
.cards { display: grid; grid-template-columns: repeat(auto-fit, minmax(min(16rem, 100%), 1fr)); }
```

**Diagram.**

```mermaid
flowchart TD
    N0["Available width"]
    N1["calculate tracks"]
    N0 --> N1
    N2["lay out cards"]
    N1 --> N2
```

### 12. What is CSS specificity?

**P0/P1 — Important**

**Answer.** Specificity breaks certain ties in the cascade after precedence such as origin, importance and layer. Compare IDs, then classes/attributes/pseudo-classes, then element selectors.

**Example.**

```css
.toolbar button { color: navy; } /* outranks button in the same layer and origin */
```

**Diagram.**

```mermaid
flowchart TD
    N0["Cascade precedence"]
    N1["specificity"]
    N0 --> N1
    N2["source order for remaining ties"]
    N1 --> N2
```

### 13. What are relative, absolute, fixed and sticky positioning?

**P0/P1 — Important**

**Answer.** Relative offsets its normal box. Absolute leaves normal flow and uses a containing block. Fixed usually uses the viewport. Sticky stays in flow and sticks within its scroll context subject to constraints.

**Example.**

```css
thead th { position: sticky; top: 0; background: white; }
```

**Diagram.**

```mermaid
flowchart TD
    N0["Scroll table"]
    N1["header reaches inset"]
    N0 --> N1
    N2["header sticks"]
    N1 --> N2
```

### 14. What is responsive design?

**P0/P1 — Important**

**Answer.** Use fluid sizing, adaptable layout, media or container queries and responsive images so content stays usable at different widths and zoom levels.

**Example.**

```css
.content { width: min(100% - 2rem, 72rem); margin-inline: auto; }
```

**Diagram.**

```mermaid
flowchart TD
    N0["Viewport changes"]
    N1["available space changes"]
    N0 --> N1
    N2["layout adapts"]
    N1 --> N2
```

### 15. How do you optimize frontend performance?

**P0/P1 — Important**

**Answer.** Measure real user experience, identify the limiting resource, and test a targeted change. Large hero images, render-blocking assets and long JS tasks affect different milestones.

**Example.**

```text
Trace shows hero image discovered only after JS loads. Include the image in initial HTML and compare LCP.
```

**Diagram.**

```mermaid
flowchart TD
    N0["Trace slow view"]
    N1["identify late fetch"]
    N0 --> N1
    N2["measure earlier paint"]
    N1 --> N2
```

### 16. What are Core Web Vitals?

**P0/P1 — Important**

**Answer.** LCP measures when the largest eligible visible content paints, INP measures interaction latency, and CLS measures unexpected visual instability. Assess field distributions separately by device class.

**Example.**

```text
A late image moves the Buy button. Reserving its aspect ratio addresses CLS; splitting a long click handler addresses INP.
```

**Diagram.**

```mermaid
flowchart TD
    N0["Observe symptom"]
    N1["map to metric"]
    N0 --> N1
    N2["verify field change"]
    N1 --> N2
```

### 17. What is accessibility? How do ARIA and keyboard navigation help?

**P0/P1 — Important**

**Answer.** Accessibility means people can perceive, understand and operate the interface across abilities and input devices. Choose semantic controls, visible focus and accessible names. ARIA communicates semantics while authors implement custom behavior.

**Example.**

```html
<button aria-label="Close dialog">×</button>
```

**Diagram.**

```mermaid
flowchart TD
    N0["Focus button"]
    N1["assistive technology announces name"]
    N0 --> N1
    N2["Enter activates"]
    N1 --> N2
```

### 18. What is lazy loading?

**P0/P1 — Important**

**Answer.** Load a resource when it is likely to be needed. It reduces initial work but can add wait time on first use.

**Example.**

```html
<img src="/related.jpg" loading="lazy" width="320" height="180" alt="Related product">
```

**Diagram.**

```mermaid
flowchart TD
    N0["Offscreen image"]
    N1["user approaches viewport"]
    N0 --> N1
    N2["browser loads image"]
    N1 --> N2
```

### 19. What is the difference between `async` and `defer` scripts?

**P0/P1 — Important**

**Answer.** Classic external async scripts execute when ready with no document ordering guarantee. Deferred classic scripts execute after parsing in document order before DOMContentLoaded.

**Example.**

```html
<script defer src="/app.js"></script>
```

**Diagram.**

```mermaid
flowchart TD
    N0["Download alongside parsing"]
    N1["parser finishes"]
    N0 --> N1
    N2["execute deferred script"]
    N1 --> N2
```

### 20. How does browser caching work?

**P0/P1 — Important**

**Answer.** Fresh responses can be reused according to cache directives. A stale response can be revalidated with a validator such as ETag, allowing a 304 response when unchanged.

**Example.**

```text
Cache-Control: private, max-age=60 followed by ETag revalidation after expiry.
```

**Diagram.**

```mermaid
flowchart TD
    N0["Store response"]
    N1["check freshness"]
    N0 --> N1
    N2["reuse or validate"]
    N1 --> N2
```

### 21. Responsive dashboard.

**Practical assignments**

**Answer.** Build card tracks that fit the available width. Let content wrap and allow wide data tables to scroll inside their own region.

**Example.**

```css
.dashboard { display:grid; gap:1rem; grid-template-columns:repeat(auto-fit,minmax(min(16rem,100%),1fr)); }
```

**Diagram.**

```mermaid
flowchart TD
    N0["Container narrows"]
    N1["fewer columns fit"]
    N0 --> N1
    N2["cards reflow"]
    N1 --> N2
```

### 22. Accessible modal.

**Practical assignments**

**Answer.** Use a named native dialog, showModal for modal behavior, a close control and sensible focus on open and return. Test Escape and keyboard traversal.

**Example.**

```html
<dialog id="details" aria-labelledby="title"><h2 id="title">Order details</h2><form method="dialog"><button>Close</button></form></dialog>
```

**Diagram.**

```mermaid
flowchart TD
    N0["Opener calls showModal"]
    N1["focus enters dialog"]
    N0 --> N1
    N2["close returns to opener"]
    N1 --> N2
```

### 23. Dropdown with keyboard navigation.

**Practical assignments**

**Answer.** For a simple choice, use a labeled native select to inherit keyboard and accessibility behavior. A custom listbox needs explicit focus and selection management.

**Example.**

```html
<label>Status <select><option>Open</option><option>Closed</option></select></label>
```

**Diagram.**

```mermaid
flowchart TD
    N0["Focus select"]
    N1["navigate options"]
    N0 --> N1
    N2["confirm selection"]
    N1 --> N2
```

### 24. Virtualized table.

**Practical assignments**

**Answer.** Render visible rows plus overscan and preserve total scroll height. For fixed heights compute the first index from scrollTop. Keep focused rows accessible and handle variable heights separately.

**Example.**

```js
const first = Math.max(0, Math.floor(scrollTop / rowHeight) - overscan);
```

**Diagram.**

```mermaid
flowchart TD
    N0["Scroll offset"]
    N1["calculate visible range"]
    N0 --> N1
    N2["render subset at logical offset"]
    N1 --> N2
```

### 25. Responsive AI chat interface.

**Practical assignments**

**Answer.** Keep the transcript scrollable and the composer reachable when the keyboard opens. Preserve scroll position when users read older turns and expose completed status updates accessibly.

**Example.**

```css
.chat { height:100dvh; display:grid; grid-template-rows:minmax(0,1fr) auto; } .transcript { overflow:auto; }
```

**Diagram.**

```mermaid
flowchart TD
    N0["Viewport shrinks"]
    N1["transcript adapts"]
    N0 --> N1
    N2["composer stays reachable"]
    N1 --> N2
```

## React.js

### 1. What is React?

**P0 — Must prepare**

**Answer.** React describes UI as components whose output depends on props, state and context. React schedules rendering and commits the required host updates.

**Example.**

```jsx
function Greeting({ name }) { return <h1>Hello, {name}</h1>; }
```

**Diagram.**

```mermaid
flowchart TD
    N0["Input name"]
    N1["render component"]
    N0 --> N1
    N2["heading"]
    N1 --> N2
```

### 2. What is JSX?

**P0 — Must prepare**

**Answer.** JSX is syntax transformed into JavaScript that creates React element descriptions. Braces embed expressions and capitalized tags refer to components.

**Example.**

```jsx
const title = <h2>{orders.length} orders</h2>;
```

**Diagram.**

```mermaid
flowchart TD
    N0["JSX expression"]
    N1["element description"]
    N0 --> N1
    N2["renderer"]
    N1 --> N2
```

### 3. What is the virtual DOM?

**P0 — Must prepare**

**Answer.** Virtual DOM is shorthand for an in-memory description of desired UI. React compares rendered trees and commits necessary host changes.

**Example.**

```jsx
<button disabled={saving}>Save</button>
```

**Diagram.**

```mermaid
flowchart TD
    N0["State changes"]
    N1["new element description"]
    N0 --> N1
    N2["update DOM property"]
    N1 --> N2
```

### 4. How does reconciliation work?

**P0 — Must prepare**

**Answer.** React identifies a child by position, type and key within its parent. Compatible children can retain state while changing props. A changed key can intentionally reset state.

**Example.**

```jsx
<Editor key={documentId} documentId={documentId} />
```

**Diagram.**

```mermaid
flowchart TD
    N0["Document ID changes"]
    N1["key changes"]
    N0 --> N1
    N2["fresh editor state"]
    N1 --> N2
```

### 5. What is the difference between props and state?

**P0 — Must prepare**

**Answer.** Props are inputs from a parent. State is component-associated memory across renders. Updates to either can produce different output.

**Example.**

```jsx
const [expanded, setExpanded] = useState(false);
```

**Diagram.**

```mermaid
flowchart TD
    N0["Parent passes title"]
    N1["local state tracks disclosure"]
    N0 --> N1
    N2["render both"]
    N1 --> N2
```

### 6. What causes a React component to re-render?

**P0 — Must prepare**

**Answer.** Updates to state, consumed context, subscriptions or a parent render can trigger rendering. A render need not produce a DOM mutation.

**Example.**

```jsx
setCount(previous => previous + 1);
```

**Diagram.**

```mermaid
flowchart TD
    N0["State update"]
    N1["render"]
    N0 --> N1
    N2["commit changed text"]
    N1 --> N2
```

### 7. What is the importance of keys?

**P0 — Must prepare**

**Answer.** Keys identify sibling items across insertions, moves and deletions. Use stable domain IDs when rows can move to keep local state with the correct item.

**Example.**

```jsx
orders.map(order => <OrderRow key={order.id} order={order} />)
```

**Diagram.**

```mermaid
flowchart TD
    N0["Row moves"]
    N1["same key and type"]
    N0 --> N1
    N2["retain row state"]
    N1 --> N2
```

### 8. What are controlled and uncontrolled components?

**P0 — Must prepare**

**Answer.** A controlled input takes its current value from React and reports edits. An uncontrolled input keeps its current value in the DOM, often read on submit.

**Example.**

```jsx
<input value={name} onChange={e => setName(e.target.value)} />
```

**Diagram.**

```mermaid
flowchart TD
    N0["Input event"]
    N1["state update"]
    N0 --> N1
    N2["controlled value"]
    N1 --> N2
```

### 9. What are functional and class components?

**P0 — Must prepare**

**Answer.** Function components return elements and use hooks. Class components extend Component, implement render and use instance lifecycle methods. Both can represent stateful UI.

**Example.**

```jsx
function Badge({ label }) { return <span>{label}</span>; }
```

**Diagram.**

```mermaid
flowchart TD
    N0["Props"]
    N1["component render"]
    N0 --> N1
    N2["element tree"]
    N1 --> N2
```

### 10. What are hooks?

**P0 — Must prepare**

**Answer.** Hooks let function components use features such as state, effects and refs. Custom hooks combine other hooks into reusable behavior.

**Example.**

```jsx
const inputRef = useRef(null);
```

**Diagram.**

```mermaid
flowchart TD
    N0["Component renders"]
    N1["hook supplies persistent ref"]
    N0 --> N1
    N2["attach to input"]
    N1 --> N2
```

### 11. What are the rules of hooks?

**P0 — Must prepare**

**Answer.** Call ordinary hooks at the top level of a component or custom hook, before conditional returns. React uses stable call order to associate hook state with the component.

**Example.**

```jsx
const [open, setOpen] = useState(false); // Declare before conditional returns.
```

**Diagram.**

```mermaid
flowchart TD
    N0["Same component"]
    N1["same hook order"]
    N0 --> N1
    N2["matching state slots"]
    N1 --> N2
```

### 12. How does `useState` work?

**P0 — Must prepare**

**Answer.** useState returns the current render's snapshot and a setter. Functional updaters calculate from pending state and compose when queued together.

**Example.**

```jsx
setCount(n => n + 1); setCount(n => n + 1);
```

**Diagram.**

```mermaid
flowchart TD
    N0["Start at 0"]
    N1["apply two updaters"]
    N0 --> N1
    N2["next snapshot 2"]
    N1 --> N2
```

### 13. Why are state updates scheduled and batched?

**P0 — Must prepare**

**Answer.** Scheduling lets React coordinate priorities and batch compatible updates to avoid redundant work. Reading a variable inside the current handler still sees that render's snapshot.

**Example.**

```jsx
setSaving(false); setMessage("Saved");
```

**Diagram.**

```mermaid
flowchart TD
    N0["One completion"]
    N1["queue two updates"]
    N0 --> N1
    N2["consistent next screen"]
    N1 --> N2
```

### 14. How does `useEffect` work?

**P0 — Must prepare**

**Answer.** Use effects to synchronize committed UI with an external system. Declare reactive dependencies and release subscriptions or resources on cleanup.

**Example.**

```jsx
useEffect(() => { const room = connect(roomId); return () => room.close(); }, [roomId]);
```

**Diagram.**

```mermaid
flowchart TD
    N0["Commit room"]
    N1["connect"]
    N0 --> N1
    N2["clean up on room change"]
    N1 --> N2
```

### 15. How does the dependency array work?

**P0 — Must prepare**

**Answer.** React compares dependencies with Object.is. Omitting the array runs the effect after every applicable commit. An empty array has no reactive dependencies; remounts can still run setup.

**Example.**

```jsx
useEffect(() => { document.title = title; }, [title]);
```

**Diagram.**

```mermaid
flowchart TD
    N0["Title changes"]
    N1["dependency differs"]
    N0 --> N1
    N2["synchronize document"]
    N1 --> N2
```

### 16. What is an effect cleanup function?

**P0 — Must prepare**

**Answer.** Cleanup undoes setup before the next changed-dependency setup and when the component unmounts. It should handle development setup/cleanup checks.

**Example.**

```jsx
useEffect(() => { window.addEventListener("resize", resize); return () => window.removeEventListener("resize", resize); }, [resize]);
```

**Diagram.**

```mermaid
flowchart TD
    N0["Subscribe"]
    N1["dependency changes"]
    N0 --> N1
    N2["unsubscribe old listener"]
    N1 --> N2
```

### 17. What is a stale closure?

**P0 — Must prepare**

**Answer.** Callbacks close over a particular render's bindings. A delayed callback can read outdated state. Use functional updates, correct dependencies or an appropriate ref.

**Example.**

```jsx
setTimeout(() => setCount(current => current + 1), 100);
```

**Diagram.**

```mermaid
flowchart TD
    N0["Schedule callback"]
    N1["state may change"]
    N0 --> N1
    N2["functional updater uses pending value"]
    N1 --> N2
```

### 18. What is `useRef`?

**P0 — Must prepare**

**Answer.** A ref is a stable mutable container across renders. Updating current does not schedule rendering. Typical uses include DOM access and timer handles.

**Example.**

```jsx
const field = useRef(null); // Attach ref={field}; focus in a handler.
```

**Diagram.**

```mermaid
flowchart TD
    N0["Mount input"]
    N1["ref points at DOM node"]
    N0 --> N1
    N2["handler focuses it"]
    N1 --> N2
```

### 19. What is the difference between `useRef` and `useState`?

**P0 — Must prepare**

**Answer.** Use state for values that determine displayed output. Use refs for mutable bookkeeping and imperative handles.

**Example.**

```jsx
const timer = useRef(null); const [remaining, setRemaining] = useState(10);
```

**Diagram.**

```mermaid
flowchart TD
    N0["Timer ID in ref"]
    N1["timer callback updates state"]
    N0 --> N1
    N2["countdown renders"]
    N1 --> N2
```

### 20. What is `useMemo`?

**P0 — Must prepare**

**Answer.** useMemo caches a calculation across renders while dependencies compare equal. It is a performance optimization and the calculation must be pure.

**Example.**

```jsx
const visible = useMemo(() => rows.filter(matches), [rows, matches]);
```

**Diagram.**

```mermaid
flowchart TD
    N0["Dependencies stable"]
    N1["reuse result"]
    N0 --> N1
    N2["skip filtering"]
    N1 --> N2
```

### 21. What is `useCallback`?

**P0 — Must prepare**

**Answer.** useCallback preserves a function identity while its dependencies stay equal. It helps when a consumer observes identity, such as a memoized child.

**Example.**

```jsx
const select = useCallback(id => onSelect(teamId, id), [teamId, onSelect]);
```

**Diagram.**

```mermaid
flowchart TD
    N0["Same dependencies"]
    N1["stable callback"]
    N0 --> N1
    N2["child props can compare equal"]
    N1 --> N2
```

### 22. What is `React.memo`?

**P0 — Must prepare**

**Answer.** memo lets React skip a component render when props compare equal, normally per prop with Object.is. Own state or consumed context can still cause rendering.

**Example.**

```jsx
const OrderRow = memo(function OrderRow({ name }) { return <li>{name}</li>; });
```

**Diagram.**

```mermaid
flowchart TD
    N0["Parent renders"]
    N1["compare row props"]
    N0 --> N1
    N2["reuse eligible work"]
    N1 --> N2
```

### 23. What is the difference between these three memoization techniques?

**P0 — Must prepare**

**Answer.** useMemo caches a value, useCallback caches a function identity, and memo wraps a component to skip eligible renders. Choose according to the measured source of work.

**Example.**

```text
Slow filter → useMemo; unstable callback passed to memoized row → useCallback; expensive unchanged row → memo.
```

**Diagram.**

```mermaid
flowchart TD
    N0["Profile"]
    N1["identify calculation or child render"]
    N0 --> N1
    N2["select optimization"]
    N1 --> N2
```

### 24. What is prop drilling?

**P0 — Must prepare**

**Answer.** Prop drilling passes values through intermediate components solely to reach descendants. Composition or focused context can shorten that path.

**Example.**

```jsx
<Layout toolbar={<Toolbar user={user} />} />
```

**Diagram.**

```mermaid
flowchart TD
    N0["Parent builds toolbar"]
    N1["layout places element"]
    N0 --> N1
    N2["toolbar receives user"]
    N1 --> N2
```

### 25. How does Context API work?

**P0 — Must prepare**

**Answer.** A provider supplies a value to descendants. useContext reads the nearest matching provider and updates consumers when its value changes.

**Example.**

```jsx
const theme = useContext(ThemeContext);
```

**Diagram.**

```mermaid
flowchart TD
    N0["Provider value changes"]
    N1["subscribed consumer renders"]
    N0 --> N1
    N2["new theme applied"]
    N1 --> N2
```

### 26. What is `useReducer`?

**P0 — Must prepare**

**Answer.** useReducer centralizes state transitions in a pure function receiving previous state and an action. It suits coordinated updates with explicit events.

**Example.**

```jsx
const [count, dispatch] = useReducer((n, action) => action === "increment" ? n + 1 : n, 0);
```

**Diagram.**

```mermaid
flowchart TD
    N0["Dispatch event"]
    N1["reducer computes state"]
    N0 --> N1
    N2["rerender"]
    N1 --> N2
```

### 27. What are custom hooks?

**P0 — Must prepare**

**Answer.** Custom hooks share stateful logic. Each call gets independent hook state unless it subscribes to a shared external source.

**Example.**

```jsx
function useToggle() { const [on, set] = useState(false); return [on, () => set(v => !v)]; }
```

**Diagram.**

```mermaid
flowchart TD
    N0["Component calls hook"]
    N1["state allocated for caller"]
    N0 --> N1
    N2["toggle schedules render"]
    N1 --> N2
```

### 28. What is state lifting?

**P0 — Must prepare**

**Answer.** Move shared state to the nearest common owner so children receive a consistent value and update interface.

**Example.**

```jsx
<FilterBar value={filter} onChange={setFilter} />
```

**Diagram.**

```mermaid
flowchart TD
    N0["FilterBar updates parent"]
    N1["parent derives rows"]
    N0 --> N1
    N2["table shows same selection"]
    N1 --> N2
```

### 29. What is component composition?

**P0 — Must prepare**

**Answer.** Composition builds components from smaller elements and slots such as children. It allows a layout to accept content without knowing its data source.

**Example.**

```jsx
<Panel><OrderDetails order={order} /></Panel>
```

**Diagram.**

```mermaid
flowchart TD
    N0["Parent constructs content"]
    N1["panel lays it out"]
    N0 --> N1
    N2["child renders data"]
    N1 --> N2
```

### 30. What are error boundaries?

**P0 — Must prepare**

**Answer.** An error boundary renders fallback UI for errors in descendant rendering and related React work. Handle ordinary event-handler errors and independent async failures at their own boundaries.

**Example.**

```jsx
<ErrorBoundary fallback={<RetryPanel />}><Orders /></ErrorBoundary>
```

**Diagram.**

```mermaid
flowchart TD
    N0["Descendant render fails"]
    N1["boundary captures error"]
    N0 --> N1
    N2["fallback shown"]
    N1 --> N2
```

### 31. What is React Suspense?

**P0 — Must prepare**

**Answer.** Suspense shows a fallback when a supported child suspends, such as a lazy module or framework-integrated data read. Fetching in an effect alone does not activate Suspense.

**Example.**

```jsx
<Suspense fallback={<Spinner />}><LazyReport /></Suspense>
```

**Diagram.**

```mermaid
flowchart TD
    N0["Child suspends"]
    N1["fallback visible"]
    N0 --> N1
    N2["retry when ready"]
    N1 --> N2
```

### 32. What is code splitting?

**P0 — Must prepare**

**Answer.** Split a bundle into independently loadable chunks, often at route or feature boundaries. This reduces initial transfer while adding a first-use loading path.

**Example.**

```js
const exportReport = () => import("./exporter.js");
```

**Diagram.**

```mermaid
flowchart TD
    N0["Initial screen loads"]
    N1["user requests export"]
    N0 --> N1
    N2["fetch exporter chunk"]
    N1 --> N2
```

### 33. What is lazy loading in React?

**P0 — Must prepare**

**Answer.** Declare lazy at module scope with a loader returning a module with a default component export. Wrap its use in Suspense.

**Example.**

```jsx
const Report = lazy(() => import("./Report.jsx"));
```

**Diagram.**

```mermaid
flowchart TD
    N0["First render"]
    N1["module promise"]
    N0 --> N1
    N2["resolved component"]
    N1 --> N2
```

### 34. What is React Strict Mode?

**P0 — Must prepare**

**Answer.** StrictMode adds development checks, including additional renders and setup/cleanup cycles that expose impure render logic and missing cleanup.

**Example.**

```jsx
<StrictMode><App /></StrictMode>
```

**Diagram.**

```mermaid
flowchart TD
    N0["Development check"]
    N1["repeat setup or render"]
    N0 --> N1
    N2["expose unintended side effect"]
    N1 --> N2
```

### 35. What is the difference between client state and server state?

**P0 — Must prepare**

**Answer.** Client state belongs to a UI session, while server state is a remote snapshot with freshness, caching, invalidation and conflict concerns.

**Example.**

```text
Modal open flag → component state; order status → fetched cache invalidated after mutation.
```

**Diagram.**

```mermaid
flowchart TD
    N0["UI event or server change"]
    N1["update appropriate owner"]
    N0 --> N1
    N2["refresh view"]
    N1 --> N2
```

### 36. How does React Fiber work at a conceptual level?

**P1 — Experienced level**

**Answer.** Fiber is React's internal unit of component work. It tracks relationships and pending work so React can prioritize, pause or discard eligible rendering before commit.

**Example.**

```text
Typing arrives during a nonurgent results render. React can prioritize the input and redo stale rendering.
```

**Diagram.**

```mermaid
flowchart TD
    N0["Pending work"]
    N1["prioritize render"]
    N0 --> N1
    N2["commit finished tree"]
    N1 --> N2
```

### 37. How does automatic batching work?

**P1 — Experienced level**

**Answer.** Modern roots batch many updates from handlers, timers and promise callbacks. Updates across separate user interactions or scheduling boundaries can commit separately.

**Example.**

```jsx
save().then(() => { setBusy(false); setSaved(true); });
```

**Diagram.**

```mermaid
flowchart TD
    N0["Promise settles"]
    N1["enqueue both changes"]
    N0 --> N1
    N2["render together when eligible"]
    N1 --> N2
```

### 38. Explain render and commit phases.

**P1 — Experienced level**

**Answer.** Rendering computes the next tree and should be pure. Commit applies host changes and attaches refs. Layout effects run during commit before repaint; passive effects synchronize after commit.

**Example.**

```text
Filtering orders calculates rows in render; the commit changes list nodes.
```

**Diagram.**

```mermaid
flowchart TD
    N0["Render desired tree"]
    N1["commit DOM changes"]
    N0 --> N1
    N2["synchronize effects"]
    N1 --> N2
```

### 39. How do you identify unnecessary re-renders?

**P1 — Experienced level**

**Answer.** Use React Profiler to inspect commits during a repeatable interaction. Examine changing identities, context and state ownership before adding memoization.

**Example.**

```text
Click one checkbox → inspect table commit → all rows receive newly created handler props.
```

**Diagram.**

```mermaid
flowchart TD
    N0["Record"]
    N1["identify expensive renders"]
    N0 --> N1
    N2["compare after change"]
    N1 --> N2
```

### 40. When can memoization reduce performance?

**P1 — Experienced level**

**Answer.** Memoization adds comparisons, allocation and retained memory. Unstable dependencies defeat reuse and custom comparisons can cost more than rendering.

**Example.**

```text
A tiny label receives a new object every render. memo compares it, then renders anyway.
```

**Diagram.**

```mermaid
flowchart TD
    N0["New object"]
    N1["comparison misses"]
    N0 --> N1
    N2["overhead plus original render"]
    N1 --> N2
```

### 41. What causes an infinite `useEffect` loop?

**P1 — Experienced level**

**Answer.** An effect loops when it updates state that changes a dependency on each commit, including newly allocated objects. Move derived data into render or stabilize the actual synchronization inputs.

**Example.**

```jsx
const visible = rows.filter(matches); // Derive during render when no external synchronization is needed.
```

**Diagram.**

```mermaid
flowchart TD
    N0["Effect sets state"]
    N1["dependency changes"]
    N0 --> N1
    N2["effect runs again"]
    N1 --> N2
```

### 42. How do you handle race conditions in data fetching?

**P1 — Experienced level**

**Answer.** Associate each fetch with its query key and ignore stale completions or cancel superseded work. Loading and error state must also belong to that request.

**Example.**

```text
Search A starts → AB starts and finishes → ignore late A response.
```

**Diagram.**

```mermaid
flowchart TD
    N0["New query"]
    N1["retire prior request"]
    N0 --> N1
    N2["accept current result only"]
    N1 --> N2
```

### 43. How do you cancel requests when a component unmounts?

**P1 — Experienced level**

**Answer.** Create an AbortController for each effect, pass its signal to fetch, and abort during cleanup. Handle cancellation separately from a user-visible error.

**Example.**

```jsx
useEffect(() => { const c = new AbortController(); load(id, c.signal).catch(e => { if (!c.signal.aborted) report(e); }); return () => c.abort(); }, [id]);
```

**Diagram.**

```mermaid
flowchart TD
    N0["Mount or change ID"]
    N1["fetch with signal"]
    N0 --> N1
    N2["abort on cleanup"]
    N1 --> N2
```

### 44. What is Redux Toolkit?

**P1 — Experienced level**

**Answer.** Redux Toolkit supplies standard Redux store setup, slice reducers, action creators and utilities. Its Immer integration allows draft-style writes in reducers.

**Example.**

```js
const increment = state => { state.count += 1; }; // Case reducer inside createSlice.
```

**Diagram.**

```mermaid
flowchart TD
    N0["Dispatch action"]
    N1["slice reducer updates draft"]
    N0 --> N1
    N2["store publishes next state"]
    N1 --> N2
```

### 45. When should you use Redux, Zustand or Context?

**P1 — Experienced level**

**Answer.** Context fits scoped, infrequently changing dependencies. Zustand offers a small external store with selectors. Redux Toolkit supports explicit transitions, tooling and shared conventions for larger workflows.

**Example.**

```text
Theme → Context; shared editor selection → selector store; audited order workflow → Redux Toolkit.
```

**Diagram.**

```mermaid
flowchart TD
    N0["Identify state ownership"]
    N1["inspect update frequency"]
    N0 --> N1
    N2["choose subscription model"]
    N1 --> N2
```

### 46. What is TanStack Query (React Query)?

**P1 — Experienced level**

**Answer.** TanStack Query manages asynchronous server state keyed by query identifiers. It coordinates caching, deduplication, freshness, background refetching and invalidation.

**Example.**

```jsx
useQuery({ queryKey: ["order", id], queryFn: () => getOrder(id) });
```

**Diagram.**

```mermaid
flowchart TD
    N0["Query key"]
    N1["cached snapshot or fetch"]
    N0 --> N1
    N2["subscribers update"]
    N1 --> N2
```

### 47. How do optimistic updates work?

**P1 — Experienced level**

**Answer.** Show the expected result before confirmation. Track the pending mutation and reconcile with server truth. Rollback must account for concurrent edits.

**Example.**

```text
Mark one todo complete → show pending version → confirm canonical row or undo only this mutation.
```

**Diagram.**

```mermaid
flowchart TD
    N0["Local optimistic value"]
    N1["server mutation"]
    N0 --> N1
    N2["reconcile"]
    N1 --> N2
```

### 48. How do you design reusable component libraries?

**P1 — Experienced level**

**Answer.** Define accessible primitives, composable APIs and shared tokens. Test focus, keyboard behavior and controlled/uncontrolled contracts, then version public interfaces.

**Example.**

```jsx
<Dialog open={open} onOpenChange={setOpen}><DialogTitle>Order details</DialogTitle></Dialog>
```

**Diagram.**

```mermaid
flowchart TD
    N0["Shared contract"]
    N1["accessible behavioral primitive"]
    N0 --> N1
    N2["product-specific composition"]
    N1 --> N2
```

### 49. What is list virtualization?

**P1 — Experienced level**

**Answer.** Virtualization mounts visible rows plus a buffer and positions them within the logical scroll range. It reduces DOM cost while complicating dynamic sizing and focus.

**Example.**

```text
100000 records with 30 visible rows → render visible rows plus overscan.
```

**Diagram.**

```mermaid
flowchart TD
    N0["Scroll offset"]
    N1["visible indexes"]
    N0 --> N1
    N2["small mounted subset"]
    N1 --> N2
```

### 50. What are `useTransition` and `useDeferredValue`?

**P1 — Experienced level**

**Answer.** Transitions mark nonurgent updates. useDeferredValue lets a derived view lag behind an urgent input. Neither changes the priority of network traffic or bypasses synchronous CPU work outside rendering.

**Example.**

```jsx
const deferredQuery = useDeferredValue(query);
```

**Diagram.**

```mermaid
flowchart TD
    N0["Immediate input update"]
    N1["deferred results rendering"]
    N0 --> N1
    N2["catch up when ready"]
    N1 --> N2
```

### 51. What are React portals?

**P1 — Experienced level**

**Answer.** A portal renders children into a different DOM container while preserving React context and React event ancestry.

**Example.**

```jsx
createPortal(<Tooltip />, document.body)
```

**Diagram.**

```mermaid
flowchart TD
    N0["Logical tree owns tooltip"]
    N1["portal chooses DOM location"]
    N0 --> N1
    N2["React events follow logical tree"]
    N1 --> N2
```

### 52. How do you test custom hooks and components?

**P1 — Experienced level**

**Answer.** Test behavior through a small component or hook test harness. Simulate user actions, await visible outcomes and isolate external I/O at the boundary.

**Example.**

```text
Render search → type a query → await matching row → clear query and check empty state.
```

**Diagram.**

```mermaid
flowchart TD
    N0["Arrange user-visible state"]
    N1["interact"]
    N0 --> N1
    N2["assert result"]
    N1 --> N2
```

### 53. How do you implement authentication in React?

**P1 — Experienced level**

**Answer.** Represent session status centrally, handle expiry and verify permissions on the server. Client-side guards control presentation. A cookie-based session needs appropriate CSRF protections.

**Example.**

```text
Visit /account → load session → render profile or sign-in; API independently authorizes request.
```

**Diagram.**

```mermaid
flowchart TD
    N0["Session lookup"]
    N1["UI state"]
    N0 --> N1
    N2["protected API enforces access"]
    N1 --> N2
```

### 54. How would you design a large-scale React application?

**P1 — Experienced level**

**Answer.** Group by domain and route, colocate local state, define shared primitives and separate remote data from drafts. Split bundles and introduce error/loading boundaries at meaningful features.

**Example.**

```text
Orders route owns filters and query keys; shared design system owns Button.
```

**Diagram.**

```mermaid
flowchart TD
    N0["Route boundary"]
    N1["feature UI"]
    N0 --> N1
    N2["data access layer"]
    N1 --> N2
```

### 55. How would you handle streamed AI responses efficiently?

**P1 — Experienced level**

**Answer.** Decode streamed bytes incrementally, parse message framing across chunks and batch UI updates. Track message IDs, support cancellation and keep previous messages stable.

**Example.**

```js
const decoder = new TextDecoder(); const piece = decoder.decode(bytes, { stream: true });
```

**Diagram.**

```mermaid
flowchart TD
    N0["Bytes"]
    N1["decode and parse complete events"]
    N0 --> N1
    N2["batch text into active message"]
    N1 --> N2
```

### 56. How do React Actions and optimistic state APIs help with mutations?

**P1 — Experienced level**

**Answer.** Actions coordinate pending mutation states. Optimistic state provides a temporary view while an action runs; reconcile the base data on completion and surface validation failures.

**Example.**

```jsx
const [optimisticItems, addOptimistic] = useOptimistic(items, (rows, row) => [...rows, row]);
```

**Diagram.**

```mermaid
flowchart TD
    N0["Submit action"]
    N1["display provisional row"]
    N0 --> N1
    N2["replace with authoritative result"]
    N1 --> N2
```

### 57. P0 — Search with debouncing.

**Machine coding**

**Answer.** Keep input immediate and debounce the request key. Cancel timers and obsolete responses.

**Example.**

```jsx
useEffect(() => { const t = setTimeout(() => setQuery(input), 250); return () => clearTimeout(t); }, [input]);
```

**Diagram.**

```mermaid
flowchart TD
    N0["Type"]
    N1["reset delay"]
    N0 --> N1
    N2["fetch latest query"]
    N1 --> N2
```

### 58. P0 — Pagination.

**Machine coding**

**Answer.** Store page or cursor with filters. Reset pagination when filters change and disable Next when the server supplies no next cursor.

**Example.**

```jsx
<button disabled={!nextCursor} onClick={() => setCursor(nextCursor)}>Next</button>
```

**Diagram.**

```mermaid
flowchart TD
    N0["Next click"]
    N1["update query key"]
    N0 --> N1
    N2["render next page"]
    N1 --> N2
```

### 59. P0 — Infinite scrolling.

**Machine coding**

**Answer.** Observe a sentinel, guard against concurrent duplicate loads and stop at the final cursor. Offer a manual Load more control.

**Example.**

```js
if (entry.isIntersecting && hasNextPage && !isFetchingNextPage) fetchNextPage();
```

**Diagram.**

```mermaid
flowchart TD
    N0["Sentinel visible"]
    N1["request next cursor"]
    N0 --> N1
    N2["append unique rows"]
    N1 --> N2
```

### 60. P0 — Todo application with filtering.

**Machine coding**

**Answer.** Keep one source list and derive visible items from filter state. Use stable IDs and immutable updates.

**Example.**

```jsx
const visible = todos.filter(t => filter === "all" || t.done === (filter === "done"));
```

**Diagram.**

```mermaid
flowchart TD
    N0["Toggle item"]
    N1["update canonical list"]
    N0 --> N1
    N2["recompute filtered view"]
    N1 --> N2
```

### 61. P0 — Reusable modal.

**Machine coding**

**Answer.** Render a named dialog with controlled open state, Escape handling and focus restoration. Centralize dismissal so all exit paths synchronize state.

**Example.**

```jsx
<dialog ref={dialogRef} aria-labelledby="dialog-title" onClose={onClose}><h2 id="dialog-title">{title}</h2>{children}</dialog>
```

**Diagram.**

```mermaid
flowchart TD
    N0["Open via showModal"]
    N1["focus inside"]
    N0 --> N1
    N2["close and restore focus"]
    N1 --> N2
```

### 62. P0 — Autocomplete search.

**Machine coding**

**Answer.** Track input, results, active option and selected value. Implement combobox keyboard navigation and ignore stale requests.

**Example.**

```text
Type ca → Cat and Car appear → ArrowDown highlights Cat → Enter commits Cat.
```

**Diagram.**

```mermaid
flowchart TD
    N0["Text change"]
    N1["current results"]
    N0 --> N1
    N2["keyboard selection"]
    N1 --> N2
```

### 63. P0 — Shopping cart.

**Machine coding**

**Answer.** Store quantities by product ID. Derive totals in minor currency units and validate current prices and inventory at checkout.

**Example.**

```js
const cents = lines.reduce((sum, item) => sum + item.unitCents * item.quantity, 0);
```

**Diagram.**

```mermaid
flowchart TD
    N0["Quantity update"]
    N1["recalculate total"]
    N0 --> N1
    N2["server verifies checkout"]
    N1 --> N2
```

### 64. P0 — Custom `useFetch` hook.

**Machine coding**

**Answer.** Return data, status and error for a key. Abort stale fetches and check HTTP status before accepting JSON. Ensure completions belong to the active key.

**Example.**

```jsx
import { useEffect, useState } from "react";

function useFetch(url) {
  const [result, setResult] = useState(null);
  useEffect(() => {
    if (!url) return;
    const controller = new AbortController();
    let current = true;
    setResult({ url, status: "loading" });
    async function load() {
      try {
        const response = await fetch(url, { signal: controller.signal });
        if (!response.ok) throw new Error("HTTP " + response.status);
        const data = await response.json();
        if (current) setResult({ url, status: "ready", data });
      } catch (error) {
        if (current) setResult({ url, status: "error", error });
      }
    }
    void load();
    return () => { current = false; controller.abort(); };
  }, [url]);
  if (!url) return { status: "idle" };
  return result?.url === url ? result : { status: "loading" };
}
```

**Diagram.**

```mermaid
flowchart TD
    N0["Key changes"]
    N1["fetch with AbortSignal"]
    N0 --> N1
    N2["publish matching outcome"]
    N1 --> N2
```

**Interviewer follow-up.** Search A is slow; search B returns first. Resolve the mocked responses in reverse order and assert that B stays visible. Also switch to an empty URL and unmount during parsing. The request key protects rendering on a prop change; effect cleanup prevents an obsolete completion from updating state.

### 65. P0 — Custom `useDebounce` hook.

**Machine coding**

**Answer.** Keep a delayed state value and replace the pending timeout on each change. Cleanup prevents a stale timeout firing after unmount.

**Example.**

```jsx
function useDebounce(value, ms) { const [out, set] = useState(value); useEffect(() => { const t = setTimeout(() => set(value), ms); return () => clearTimeout(t); }, [value, ms]); return out; }
```

**Diagram.**

```mermaid
flowchart TD
    N0["Value changes"]
    N1["cleanup old timeout"]
    N0 --> N1
    N2["publish latest value"]
    N1 --> N2
```

### 66. P0 — Data table with sorting and filtering.

**Machine coding**

**Answer.** Apply filter and sort to the same source rows without mutating props. Use stable row IDs and expose sort direction on the active column header.

**Example.**

```js
const visible = rows.filter(matches).sort((a,b) => a.name.localeCompare(b.name));
```

**Diagram.**

```mermaid
flowchart TD
    N0["Filter rows"]
    N1["sort selected rows"]
    N0 --> N1
    N2["render keyed table"]
    N1 --> N2
```

### 67. P0 — Form validation.

**Machine coding**

**Answer.** Validate fields and cross-field rules, show associated messages and focus the first invalid field after submission. Validate again on the server.

**Example.**

```html
<label for="email">Email</label><input id="email" name="email" type="email" required>
```

**Diagram.**

```mermaid
flowchart TD
    N0["Submit"]
    N1["validate"]
    N0 --> N1
    N2["focus error or send request"]
    N1 --> N2
```

### 68. P1 — Nested comments.

**Machine coding**

**Answer.** Group comments by parent ID and render descendants recursively with stable IDs. Page long branches and bound depth when input is untrusted.

**Example.**

```jsx
children.map(child => <Comment key={child.id} node={child} />)
```

**Diagram.**

```mermaid
flowchart TD
    N0["Root comment"]
    N1["child list"]
    N0 --> N1
    N2["nested replies"]
    N1 --> N2
```

### 69. P1 — File explorer.

**Machine coding**

**Answer.** Track expanded folder IDs independently of selection. Load children on demand and support keyboard navigation and loading/error states.

**Example.**

```text
Expand src → fetch children once → retain selected file when sibling folder expands.
```

**Diagram.**

```mermaid
flowchart TD
    N0["Folder toggle"]
    N1["load missing children"]
    N0 --> N1
    N2["render expanded branch"]
    N1 --> N2
```

### 70. P1 — Kanban board.

**Machine coding**

**Answer.** Model cards by ID and ordered IDs by column. Treat dragging or keyboard movement as one move operation and reconcile persisted ordering.

**Example.**

```text
Move card 7 from Todo index 2 to Doing index 0 → remove once → insert once → persist.
```

**Diagram.**

```mermaid
flowchart TD
    N0["Move intent"]
    N1["update both columns atomically"]
    N0 --> N1
    N2["synchronize"]
    N1 --> N2
```

### 71. P1 — Multi-step form.

**Machine coding**

**Answer.** Keep the draft above step components, validate the current step before moving forward and revalidate the entire submission on the server.

**Example.**

```text
Back from Payment to Address → address values remain; invalid postcode blocks Next.
```

**Diagram.**

```mermaid
flowchart TD
    N0["Draft"]
    N1["validate step"]
    N0 --> N1
    N2["advance or show errors"]
    N1 --> N2
```

### 72. P1 — Toast notification system.

**Machine coding**

**Answer.** Keep a bounded list with unique IDs. Use a live region, dismiss by ID and pause timed dismissal when users interact with the notification.

**Example.**

```jsx
<div role="status" aria-live="polite">{message}</div>
```

**Diagram.**

```mermaid
flowchart TD
    N0["Publish notification"]
    N1["announce"]
    N0 --> N1
    N2["dismiss and clean timer"]
    N1 --> N2
```

### 73. P0 — Streaming AI chat interface.

**Machine coding**

**Answer.** Keep a request-scoped assistant message, decode and frame events incrementally, and flush partial state on completion. Support stop, retry and accessible status.

**Example.**

```text
Two stream chunks split one UTF-8 character → streaming decoder rebuilds text → append to the same assistant message.
```

**Diagram.**

```mermaid
flowchart TD
    N0["Submit turn"]
    N1["consume framed deltas"]
    N0 --> N1
    N2["finalize or show interruption"]
    N1 --> N2
```

## Next.js

### 1. What is Next.js, and how is it different from React?

**P0 — Must prepare**

**Answer.** Next.js provides routing, rendering, server integration and build conventions on top of React. React supplies the component and rendering model.

**Example.**

```jsx
export default function Page() { return <h1>Orders</h1>; } // app/orders/page.jsx
```

**Diagram.**

```mermaid
flowchart TD
    N0["Route file"]
    N1["framework renders React tree"]
    N0 --> N1
    N2["response"]
    N1 --> N2
```

### 2. What is client-side rendering?

**P0 — Must prepare**

**Answer.** CSR constructs or updates content using JavaScript in the browser. It suits interactive private views, but the initial content can wait for scripts and data.

**Example.**

```text
Load dashboard shell → execute JS → fetch authorized account data → render chart.
```

**Diagram.**

```mermaid
flowchart TD
    N0["HTML shell"]
    N1["client fetch"]
    N0 --> N1
    N2["populated screen"]
    N1 --> N2
```

### 3. What is server-side rendering?

**P0 — Must prepare**

**Answer.** SSR generates HTML on the server for a request. Interactive client components subsequently hydrate. Budget server latency and isolate user-specific data.

**Example.**

```text
Account page reads current session and renders this user's balance at request time.
```

**Diagram.**

```mermaid
flowchart TD
    N0["Request"]
    N1["authorized server read"]
    N0 --> N1
    N2["HTML response"]
    N1 --> N2
```

### 4. What is static site generation?

**P0 — Must prepare**

**Answer.** SSG precomputes content for reuse across requests, often during build. It suits public pages that change infrequently.

**Example.**

```text
Build 100 documentation pages → deploy HTML → serve repeated requests from cache.
```

**Diagram.**

```mermaid
flowchart TD
    N0["Build"]
    N1["static output"]
    N0 --> N1
    N2["many readers"]
    N1 --> N2
```

### 5. What is incremental static regeneration?

**P0 — Must prepare**

**Answer.** ISR serves cached generated output and refreshes it according to revalidation policy. Readers can temporarily observe older content.

**Example.**

```text
Catalog page expires → request can receive stale page → regeneration updates cached output.
```

**Diagram.**

```mermaid
flowchart TD
    N0["Cached page"]
    N1["revalidation"]
    N0 --> N1
    N2["refreshed page"]
    N1 --> N2
```

### 6. When should you choose CSR, SSR, SSG or ISR?

**P0 — Must prepare**

**Answer.** Choose based on freshness, personalization, interactivity and acceptable latency. Combine approaches within a product.

**Example.**

```text
Public docs use SSG; catalog uses ISR; personalized receipt uses SSR; rich local editor uses client rendering.
```

**Diagram.**

```mermaid
flowchart TD
    N0["Content requirements"]
    N1["select cache and render strategy"]
    N0 --> N1
    N2["verify freshness"]
    N1 --> N2
```

### 7. What is hydration?

**P0 — Must prepare**

**Answer.** Hydration connects React's client behavior to server-rendered markup for interactive components. The initial client render must agree with the server output.

**Example.**

```jsx
<button onClick={() => setCount(n => n + 1)}>{count}</button>
```

**Diagram.**

```mermaid
flowchart TD
    N0["Server HTML shows count"]
    N1["client hydrates"]
    N0 --> N1
    N2["clicks update state"]
    N1 --> N2
```

### 8. What causes hydration mismatch errors?

**P0 — Must prepare**

**Answer.** Time, randomness, browser-only state and invalid markup can produce a different first client tree. Supply a stable initial value, then read browser state after hydration.

**Example.**

```text
Server prints UTC and browser prints local time → pass the same initial text → localize after mount.
```

**Diagram.**

```mermaid
flowchart TD
    N0["Different first render"]
    N1["mismatch"]
    N0 --> N1
    N2["align initial snapshots"]
    N1 --> N2
```

### 9. What is the App Router?

**P0 — Must prepare**

**Answer.** App Router uses the app directory with nested layouts, Server Components and special files for pages, loading and error UI.

**Example.**

```text
app/orders/page.tsx → /orders; app/orders/loading.tsx → segment loading UI.
```

**Diagram.**

```mermaid
flowchart TD
    N0["URL segment"]
    N1["matching files"]
    N0 --> N1
    N2["composed route"]
    N1 --> N2
```

### 10. What is the difference between App Router and Pages Router?

**P0 — Must prepare**

**Answer.** App Router uses segment layouts and Server Components. Pages Router uses pages conventions including getServerSideProps and getStaticProps. Their data-loading APIs differ.

**Example.**

```text
pages/orders.tsx exports getServerSideProps; app/orders/page.tsx can await a server query directly.
```

**Diagram.**

```mermaid
flowchart TD
    N0["Router chosen"]
    N1["routing conventions"]
    N0 --> N1
    N2["rendering APIs"]
    N1 --> N2
```

### 11. How does file-based routing work?

**P0 — Must prepare**

**Answer.** Directory and file names define URL segments. In App Router a page or route file exposes a segment endpoint; ordinary colocated helpers do not.

**Example.**

```text
app/customers/[id]/page.tsx → /customers/42
```

**Diagram.**

```mermaid
flowchart TD
    N0["Request URL"]
    N1["match segments"]
    N0 --> N1
    N2["render page"]
    N1 --> N2
```

### 12. Explain layouts, pages and nested routes.

**P0 — Must prepare**

**Answer.** Layouts wrap child routes and can persist across navigation. A page supplies leaf content. Nested layouts refine the UI for a subtree.

**Example.**

```text
app/layout → app/orders/layout → app/orders/[id]/page
```

**Diagram.**

```mermaid
flowchart TD
    N0["Root shell"]
    N1["orders shell"]
    N0 --> N1
    N2["order detail"]
    N1 --> N2
```

### 13. What are dynamic routes?

**P0 — Must prepare**

**Answer.** Bracketed segments capture URL values. Validate captured identifiers and authorize access before reading data.

**Example.**

```text
/products/abc matches app/products/[sku]/page.tsx with sku abc.
```

**Diagram.**

```mermaid
flowchart TD
    N0["Match segment"]
    N1["validate sku"]
    N0 --> N1
    N2["query product"]
    N1 --> N2
```

### 14. What are React Server Components?

**P0 — Must prepare**

**Answer.** Server Components execute on the server and send a component payload. They can access server data sources directly and delegate interactivity to client boundaries.

**Example.**

```jsx
export default async function Catalog() { const rows = await listPublicProducts(); return <Products rows={rows} />; }
```

**Diagram.**

```mermaid
flowchart TD
    N0["Read on server"]
    N1["render server tree"]
    N0 --> N1
    N2["send payload"]
    N1 --> N2
```

### 15. What are Client Components?

**P0 — Must prepare**

**Answer.** Client Components support state, effects, handlers and browser access in appropriate lifecycle code. On an initial load they can still contribute server-rendered HTML.

**Example.**

```jsx
const [expanded, setExpanded] = useState(false); // Inside a Client Component.
```

**Diagram.**

```mermaid
flowchart TD
    N0["Initial HTML"]
    N1["hydrate client boundary"]
    N0 --> N1
    N2["handle interaction"]
    N1 --> N2
```

### 16. What does the `use client` directive mean?

**P0 — Must prepare**

**Answer.** The directive marks a client module entry point. Its imported dependency graph must be client-compatible, and props passed across the server boundary must be serializable by React.

**Example.**

```js
"use client"; // Place before imports in the interactive component module.
```

**Diagram.**

```mermaid
flowchart TD
    N0["Server tree"]
    N1["serialized props"]
    N0 --> N1
    N2["client entry"]
    N1 --> N2
```

### 17. What are Server Functions and Server Actions?

**P0 — Must prepare**

**Answer.** A Server Function is invoked through a framework-managed server call. Used as an action, it can handle mutations and forms. Validate arguments, authenticate and authorize each invocation.

**Example.**

```text
Submit rename form → Server Action verifies owner and input → write and revalidate affected view.
```

**Diagram.**

```mermaid
flowchart TD
    N0["Form action"]
    N1["server checks"]
    N0 --> N1
    N2["committed mutation"]
    N1 --> N2
```

### 18. What are Route Handlers?

**P0 — Must prepare**

**Answer.** Route Handlers export HTTP method functions from route files and return Web Response objects. They suit APIs, callbacks and streaming endpoints.

**Example.**

```js
export function GET() { return Response.json({ healthy: true }); }
```

**Diagram.**

```mermaid
flowchart TD
    N0["GET /api/health"]
    N1["route.ts GET"]
    N0 --> N1
    N2["JSON response"]
    N1 --> N2
```

### 19. How does data fetching work in Server Components?

**P0 — Must prepare**

**Answer.** Await server-side reads within async Server Components. Start unrelated work concurrently and pass only necessary data to client children.

**Example.**

```js
const [products, categories] = await Promise.all([getProducts(), getCategories()]);
```

**Diagram.**

```mermaid
flowchart TD
    N0["Start both reads"]
    N1["await results"]
    N0 --> N1
    N2["render"]
    N1 --> N2
```

### 20. How does caching work in Next.js?

**P0 — Must prepare**

**Answer.** Distinguish request-scoped deduplication, persistent data caches, rendered output and client navigation caches. Behavior depends on framework version and configuration. Set freshness explicitly for important reads.

**Example.**

```js
await fetch(url, { cache: "no-store" });
```

**Diagram.**

```mermaid
flowchart TD
    N0["Read freshness requirement"]
    N1["choose cache scope"]
    N0 --> N1
    N2["verify repeated requests"]
    N1 --> N2
```

### 21. How do revalidation and cache invalidation work?

**P0 — Must prepare**

**Answer.** Revalidation marks or refreshes cached data by time, path or tag under the chosen API. Coordinate invalidation with successful writes and expected read-after-write behavior.

**Example.**

```js
revalidatePath("/catalog"); // From a supported server mutation context after commit.
```

**Diagram.**

```mermaid
flowchart TD
    N0["Commit change"]
    N1["invalidate affected path"]
    N0 --> N1
    N2["render fresh result"]
    N1 --> N2
```

### 22. How do loading and error boundaries work?

**P0 — Must prepare**

**Answer.** loading files supply Suspense fallbacks for segments. Error boundaries catch eligible descendant failures and can offer retry. Keep fallbacks scoped so useful surrounding UI stays visible.

**Example.**

```text
Slow orders segment → loading skeleton; failing child render → segment error UI.
```

**Diagram.**

```mermaid
flowchart TD
    N0["Start render"]
    N1["pending fallback or error boundary"]
    N0 --> N1
    N2["resolved content or recovery"]
    N1 --> N2
```

### 23. How does streaming work?

**P0 — Must prepare**

**Answer.** Streaming sends an initial shell and later ready segments so one slow read need not delay all visible HTML. Place Suspense around independently slow work.

**Example.**

```jsx
<Suspense fallback={<ReviewsSkeleton />}><Reviews /></Suspense>
```

**Diagram.**

```mermaid
flowchart TD
    N0["Flush shell"]
    N1["reviews resolve"]
    N0 --> N1
    N2["reveal reviews"]
    N1 --> N2
```

### 24. How do you implement authentication and authorization?

**P0 — Must prepare**

**Answer.** Read verified session context on the server and enforce resource-level authorization close to the data. Protect Route Handlers and Actions independently.

**Example.**

```text
Session identifies customer 7 → order query filters owner 7 → return permitted fields.
```

**Diagram.**

```mermaid
flowchart TD
    N0["Verify session"]
    N1["authorize target"]
    N0 --> N1
    N2["fetch"]
    N1 --> N2
```

### 25. How do you manage environment variables?

**P0 — Must prepare**

**Answer.** Keep secrets in server environment configuration. Validate required settings at startup. Public browser values can be exposed at build time and should be treated as public.

**Example.**

```js
const databaseUrl = process.env.DATABASE_URL; // Server module only.
```

**Diagram.**

```mermaid
flowchart TD
    N0["Deploy configuration"]
    N1["server reads secret"]
    N0 --> N1
    N2["client receives only permitted fields"]
    N1 --> N2
```

### 26. How do you prevent exposing server secrets to the client?

**P1 — Experienced level**

**Answer.** Keep privileged modules outside the client graph, restrict returned props and inspect serialized output. A Server Component can still leak a secret if it passes it to the client.

**Example.**

```js
import "server-only"; // At the top of a database-access module.
```

**Diagram.**

```mermaid
flowchart TD
    N0["Secret read on server"]
    N1["select public fields"]
    N0 --> N1
    N2["serialize minimal DTO"]
    N1 --> N2
```

### 27. What are middleware/proxy request-handling conventions?

**P1 — Experienced level**

**Answer.** Request interception can rewrite, redirect or adjust headers before routing. Filename and runtime conventions depend on the Next.js version. Keep definitive authorization at the resource boundary.

**Example.**

```text
Request /old-docs → redirect to /docs → destination still checks user authorization.
```

**Diagram.**

```mermaid
flowchart TD
    N0["Incoming request"]
    N1["interception policy"]
    N0 --> N1
    N2["selected route"]
    N1 --> N2
```

### 28. How does Next.js optimize images and fonts?

**P1 — Experienced level**

**Answer.** Image components can provide responsive candidates and reserve geometry. Font integration can self-host selected fonts and reduce layout shifts. Supply appropriate sizes and dimensions.

**Example.**

```jsx
<Image src="/hero.jpg" alt="Completed order" width={960} height={540} sizes="(max-width: 600px) 100vw, 600px" />
```

**Diagram.**

```mermaid
flowchart TD
    N0["Viewport"]
    N1["choose image candidate"]
    N0 --> N1
    N2["reserved space avoids shift"]
    N1 --> N2
```

### 29. How do metadata and SEO work?

**P1 — Experienced level**

**Answer.** Use static metadata or dynamic metadata generation for titles, descriptions and canonical links. Ensure indexable public pages return useful content and appropriate status codes.

**Example.**

```js
export const metadata = { title: "Order management guide", description: "How to track and fulfill orders." };
```

**Diagram.**

```mermaid
flowchart TD
    N0["Route renders"]
    N1["metadata included"]
    N0 --> N1
    N2["crawler reads page information"]
    N1 --> N2
```

### 30. How do you prevent request waterfalls?

**P1 — Experienced level**

**Answer.** Start independent data reads together, preload when appropriate and use Suspense boundaries. Sequence only genuine dependencies and size concurrency around backend capacity.

**Example.**

```js
const customer = getCustomer(id); const pricing = getPricing(); const values = await Promise.all([customer, pricing]);
```

**Diagram.**

```mermaid
flowchart TD
    N0["Launch independent requests"]
    N1["overlap waits"]
    N0 --> N1
    N2["combine results"]
    N1 --> N2
```

### 31. How do you handle dynamic and static rendering together?

**P1 — Experienced level**

**Answer.** Separate reusable public data from request-specific data and choose rendering and cache scopes deliberately. Exact static-shell behavior depends on enabled framework features.

**Example.**

```text
Cache public product description; read signed-in customer's discount per request and keep it private.
```

**Diagram.**

```mermaid
flowchart TD
    N0["Public content reused"]
    N1["private data read"]
    N0 --> N1
    N2["compose response"]
    N1 --> N2
```

### 32. How do you deploy a Next.js application?

**P1 — Experienced level**

**Answer.** Build for the target runtime, supply environment variables, run migrations deliberately and verify routes, streaming and cache invalidation. Static export supports routes compatible with static hosting.

**Example.**

```sh
npm run build
```

**Diagram.**

```mermaid
flowchart TD
    N0["Build artifact"]
    N1["deploy matching runtime"]
    N0 --> N1
    N2["smoke-test routes"]
    N1 --> N2
```

### 33. What is the difference between Edge and Node.js runtimes?

**P1 — Experienced level**

**Answer.** Node runtime supports Node APIs and compatible native packages. Edge environments expose a narrower Web API surface with platform-specific limits. Choose by dependencies, placement and latency.

**Example.**

```text
Native database driver required → choose compatible Node runtime; lightweight routing near users → evaluate edge deployment.
```

**Diagram.**

```mermaid
flowchart TD
    N0["Dependency requirements"]
    N1["runtime choice"]
    N0 --> N1
    N2["deployment test"]
    N1 --> N2
```

### 34. When should you use a separate Express backend instead of Next.js Route Handlers?

**P1 — Experienced level**

**Answer.** Use a separate backend when several clients share a long-lived domain API or workers, persistent connections and scaling require independent deployment. Route Handlers fit application-specific HTTP endpoints.

**Example.**

```text
Web and mobile share fulfillment API → independent Express service; web-only session helper → Route Handler.
```

**Diagram.**

```mermaid
flowchart TD
    N0["Consumer and lifecycle requirements"]
    N1["service boundary"]
    N0 --> N1
    N2["deploy ownership"]
    N1 --> N2
```

### 35. How would you implement streaming AI chat in Next.js?

**P1 — Experienced level**

**Answer.** Accept a validated authorized request in a Route Handler, stream framed model events, propagate cancellation and keep the provider key on the server. Apply limits and handle partial completion.

**Example.**

```text
Browser posts turn → server opens provider stream → client decodes events → Stop aborts upstream.
```

**Diagram.**

```mermaid
flowchart TD
    N0["Authorized turn"]
    N1["server stream"]
    N0 --> N1
    N2["incremental client display"]
    N1 --> N2
```

### 36. How would you design a multi-tenant Next.js application?

**P1 — Experienced level**

**Answer.** Resolve tenant membership on the server and scope queries, cache keys, object paths and jobs. A hostname or path selects a candidate tenant and needs membership verification.

**Example.**

```text
User requests tenant A order 12 → verify membership → query by tenant A and order 12.
```

**Diagram.**

```mermaid
flowchart TD
    N0["Identify tenant"]
    N1["enforce scope"]
    N0 --> N1
    N2["return tenant-specific data"]
    N1 --> N2
```

### 37. How do you handle authentication across Server Components and Route Handlers?

**P1 — Experienced level**

**Answer.** Share server-only session verification and authorization helpers across entry points. A page may redirect an anonymous visitor while an API returns 401. Both must enforce ownership.

**Example.**

```text
Page and GET /api/orders/7 call the same scoped order reader → unauthorized caller receives no order data.
```

**Diagram.**

```mermaid
flowchart TD
    N0["Entry point"]
    N1["verified identity"]
    N0 --> N1
    N2["shared resource check"]
    N1 --> N2
```
