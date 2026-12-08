- Start Date: 2026-12-09
- RFC PR: (leave this empty)
- React Issue: (leave this empty)

# Summary

Add a third `'paused'` mode to `<Activity>` (`mode?: 'visible' | 'hidden' | 'paused'`).

Like `mode="hidden"`, `mode="paused"` visually hides the subtree (e.g. `display: none !important`), disconnects Effects (`useEffect`, `useLayoutEffect`, ref cleanups), and preserves both React Fiber state and host DOM nodes. Unlike `mode="hidden"`, `mode="paused"` **does not schedule background `OffscreenLane` pre-renders** when parent state, Context, or internal updates occur while hidden. Instead, dirty lanes are folded in `O(1)` time into the boundary's `OffscreenState.baseLanes` bitmask and reconciled atomically only when the boundary transitions back to `mode="hidden"` (speculative warm-up) or `mode="visible"` (reveal).

# Basic example

A multi-tab workspace or router stack can combine all three modes into a **hot / warm / cold** cache hierarchy without unmounting tabs or paying idle CPU/battery costs for every background tab:

```tsx
function WorkspaceTabs({
  tabs,
  activeTabId,
  hoveredTabId,
}: {
  tabs: Tab[];
  activeTabId: string;
  hoveredTabId: string | null;
}) {
  return (
    <>
      {tabs.map((tab) => {
        const mode =
          tab.id === activeTabId
            ? 'visible' // Active: visible, Effects connected, normal priority
            : tab.id === hoveredTabId
              ? 'hidden' // Warm: hidden, pre-rendered in background at OffscreenLane
              : 'paused'; // Cold: state + DOM retained, zero background rendering

        return (
          <Activity key={tab.id} mode={mode}>
            <TabView tab={tab} />
          </Activity>
        );
      })}
    </>
  );
}
```

When a user switches from `tab-1` to `tab-2`, `tab-1` keeps its scroll position, draft form values, uncontrolled inputs, `<canvas>` state, and React state—without re-rendering in the background whenever global Context (theme, auth, workspace selection, live WebSocket store updates) changes while `tab-1` sits unused. Hovering `tab-1` (`mode="hidden"`) warms it up at `OffscreenLane` priority; selecting `tab-1` (`mode="visible"`) catches up any remaining `baseLanes` and reconnects Effects.

# Motivation

Today, `<Activity mode="hidden">` conflates two distinct product needs:

1. **Speculative pre-rendering ("warm" offscreen):** Rendering a subtree at low (`OffscreenLane`) priority while hidden so switching to it is instantaneous (e.g. an adjacent route, next carousel slide, or hovered tab).
2. **Cold state & DOM preservation ("parked" offscreen):** Keeping a previously visited view's Fiber state and DOM alive across navigation without executing React renders while the user is elsewhere (e.g. 5–15 open tabs in an IDE/CRM/spreadsheet app, mobile bottom-tab stacks, back-stack history entries, or background drawers).

In React's current reconciler (`packages/react-reconciler/src/ReactFiberBeginWork.js`, `updateOffscreenComponent`), whenever a render visits a hidden `<Activity>` boundary at a non-`OffscreenLane` priority, React:

1. Merges `renderLanes` into `OffscreenState.baseLanes`.
2. Propagates parent Context changes to dirty consumers inside the hidden tree via `propagateParentContextChangesToDeferredTree`.
3. **Unconditionally schedules `workInProgress.lanes = laneToLanes(OffscreenLane)`** and includes `OffscreenLane` in `remainingChildLanes`.

Consequently, if an application preserves 10 inactive tabs with `<Activity mode="hidden">`, every parent re-render, shared Context change (e.g. theme, locale, selection, router location, notification count), or background store tick wakes up React's idle loop to re-render **all 10 hidden subtrees** at `OffscreenLane`—repeating on every frame/tick even though the user has not interacted with 9 of those tabs.

Userland cannot solve this cleanly:

- **Conditional unmounting (`{isActive && <Tab />}`):** Destroys all React state, scroll offset, focus history, `<input>` selection/drafts, `<video>`/`<canvas>` elements, and third-party DOM widgets.
- **`React.memo` / React Compiler:** Stops prop-driven re-renders when props are stable, **but cannot stop** Context updates (`useContext` bypasses `React.memo`), cannot stop updates triggered inside the hidden subtree before or during inactivity, and does not disconnect Effects unless using `<Activity>`.
- **Raw CSS (`display: none`):** Keeps `useEffect` timers, subscriptions, and observers running continuously in invisible trees and still renders synchronously at parent priority.

Giving `<Activity>` a `mode="paused"` option decouples **state/DOM preservation** from **speculative background rendering**, letting React avoid wasted CPU cycles, GC pressure, and mobile battery drain at scale while preserving full reconciler consistency guarantees on reveal.

# Detailed design

## Mode Semantics Summary

| Capability | `mode="visible"` | `mode="hidden"` | `mode="paused"` |
|---|---|---|---|
| Host DOM visibility | Visible | Hidden (`display: none`) | Hidden (`display: none`) |
| Effects (`useEffect`, `useLayoutEffect`, ref cleanups) | Connected | Disconnected | Disconnected |
| Fiber state & DOM nodes | Active | Preserved | Preserved |
| Background `OffscreenLane` pre-rendering | N/A | **Scheduled on idle** | **Skipped (paused)** |
| Accumulated pending lanes (`baseLanes`) | Flushed immediately | Flushed on `OffscreenLane` or reveal | Folded in `O(1)`; flushed on `'hidden'` / `'visible'` |
| Initial mount when started in this mode | Renders normally | Pre-renders at `OffscreenLane` | Mounts boundary shell only; children deferred |
| Hydration / SSR | Hydrates normally | Client-rendered at `OffscreenLane` | Client-rendered only on `'hidden'` / `'visible'` |

## Reconciler Behavior

### 1. Extending `OffscreenMode`

In `packages/react-reconciler/src/ReactFiberOffscreenComponent.js`:

```js
type OffscreenMode =
  | 'hidden'
  | 'paused'
  | 'unstable-defer-without-hiding'
  | 'visible';
```

No new fields are required on `OffscreenState`. The existing `OffscreenState` shape:

```js
export type OffscreenState = {
  baseLanes: Lanes,
  cachePool: SpawnedCachePool | null,
  deferredAction: Thenable<void> | null,
};
```

already stores the exact bitmask of lanes that have been skipped while hidden (`baseLanes`), the deferred cache pool (`cachePool`), and any in-flight transition action (`deferredAction`).

### 2. Deferring Work Without Scheduling `OffscreenLane`

In `packages/react-reconciler/src/ReactFiberBeginWork.js` (`updateOffscreenComponent`):

- Treat `nextProps.mode === 'paused'` as visually hidden (`OffscreenInstance._visibility` excludes `OffscreenVisible`, Effects are unmounted cleanly just as with `'hidden'`).
- On `hidden`/`paused` renders:
  - When `nextProps.mode === 'paused'`, **never schedule `OffscreenLane`**, even if the current render is already running at `OffscreenLane` for another sibling `'hidden'` boundary.
  - Reuse `deferHiddenOffscreenComponent(...)` to compute `nextBaseLanes = mergeLanes(prevState.baseLanes, renderLanes)`, capture `cachePool` and `deferredAction`, and call `propagateParentContextChangesToDeferredTree(...)` so Context dependencies inside the paused tree are still marked with the skipped lanes.
  - Set `workInProgress.lanes = NoLanes` and `workInProgress.childLanes = removeLanes(getPendingLanesOfHiddenChildren(current), nextBaseLanes)` **without** setting `OffscreenLane` on `workInProgress.lanes` or `remainingChildLanes`.
- When an update originates **inside** a paused subtree (for example, a still-pending async promise calls `setState` after the boundary became paused):
  - As the update bubbles and the root renders that lane, `updateOffscreenComponent` sees `mode === 'paused'`, folds that lane into `OffscreenState.baseLanes`, clears `workInProgress.lanes = NoLanes`, and bails out without rendering the paused children or scheduling `OffscreenLane`.

### 3. Initial Mount and Hydration

- If `<Activity mode="paused">` mounts for the first time (client render or SSR hydration via `updateActivityComponent` + `updateOffscreenComponent`), React mounts the `<Activity>` / `OffscreenComponent` boundary with `OffscreenState { baseLanes: NoLanes, cachePool: null, deferredAction: null }` and returns `null` without mounting the children or scheduling `OffscreenLane`.
- SSR HTML emission matches `mode="hidden"`: paused boundaries are not emitted during SSR, and on hydration their client children remain unmounted with zero `OffscreenLane` pre-render work until transitioned to `'hidden'` or `'visible'`.

### 4. Mode Transitions

- **`visible` -> `paused`**:
  - Hides host elements (`display: none`) and disconnects Effects cleanly in the commit phase (identical to `visible` -> `hidden`).
  - Initializes `OffscreenState` with `baseLanes: NoLanes` (no background `OffscreenLane` render is scheduled).
- **`hidden` -> `paused`**:
  - Preserves all existing Fiber state, DOM nodes, `prevState.baseLanes`, `cachePool`, and `deferredAction`.
  - Clears any pending `OffscreenLane` flag on the boundary so idle pre-rendering stops immediately.
- **`paused` -> `hidden`** (warm-up):
  - Preserves accumulated `prevState.baseLanes` and sets `workInProgress.lanes = laneToLanes(OffscreenLane)`. React now pre-renders the boundary with all accumulated updates on idle, smoothly supporting hover-to-warm patterns.
- **`paused` -> `visible`** (reveal):
  - Enters the existing `prevState !== null` reveal branch in `updateOffscreenComponent`.
  - Calls `pushHiddenContext(workInProgress, hiddenContext)` to replay every bit accumulated in `baseLanes`, respects `deferredAction` if revealed mid-transition, mounts/reconnects Effects (`useLayoutEffect` / `useEffect`), and integrates natively with `startTransition`, `<Suspense>`, and `<ViewTransition>`.

### 5. Interaction with Nested Boundaries & External Stores

- **Nested `<Activity>` boundaries:** Because a `paused` ancestor bails out in `updateOffscreenComponent` without traversing children or scheduling `OffscreenLane`, any nested `<Activity mode="hidden">` descendants automatically remain paused too. Their own `baseLanes` remain intact and catch up once the outer ancestor transitions back to `'hidden'` or `'visible'`.
- **`useSyncExternalStore`:** In `packages/react-reconciler/src/ReactFiberHooks.js` (`mountSyncExternalStore`), store subscriptions are attached inside a passive Effect (`subscribeToStore`). Because `mode="paused"` disconnects passive Effects (just like `mode="hidden"`), external stores automatically unsubscribe while paused—freeing store listener overhead as well—and re-subscribe plus re-validate snapshots without tearing on reveal.
- **Bounded Memory Under Long Pauses:** `OffscreenState.baseLanes` is a fixed-width lane bitmask (`Lanes`), not an append-only queue of updates. Whether a subtree stays paused for 100ms or 1 hour across 10,000 parent/Context renders, React tracks pending work in `O(1)` memory and reconciles each dirty Fiber once on reveal.

### 6. Rollout Flag

Gate `'paused'` support behind a feature flag (e.g. `enableActivityPausedMode`) in `ReactFeatureFlags` during initial experimental/canary validation so `'visible'` and `'hidden'` incur zero overhead when unused.

# Drawbacks

- **Cold reveal latency tradeoff:** Unlike `mode="hidden"`, revealing a tree directly from `mode="paused"` to `mode="visible"` after parent/Context updates must reconcile the accumulated `baseLanes` on reveal instead of having already pre-rendered them. Apps can mitigate this by using `startTransition` or promoting likely next targets to `mode="hidden"` on hover/focus.
- **Retained memory:** Like `mode="hidden"`, `mode="paused"` saves CPU at the cost of retaining Fiber and DOM nodes in memory. Applications with dozens of tabs should still combine `mode="paused"` with an eviction policy (e.g. LRU unmounting beyond a cap).
- **Conceptual surface area:** Developers must distinguish between two offscreen modes (`'hidden'` vs `'paused'`) instead of one, though existing usage remains unchanged.

# Alternatives

1. **Separate boolean prop (`<Activity mode="hidden" prerender={false}>`)**:
   - **Why rejected:** Introduces invalid prop combinations such as `<Activity mode="visible" prerender={false}>` or changing `prerender` without changing `mode`. Keeping `'paused'` in the `mode` union avoids impossible states and aligns with the design comment already present in `ReactFiberOffscreenComponent.js` (`"since we might have multiple variants"`).
2. **Naming alternatives**:
   - `'frozen'` — implies deep immutability or stopped JS execution/animations rather than deferred React reconciliation.
   - `'inactive'` — overly similar to `mode="hidden"` without clarifying execution behavior.
   - `'suspended'` — collides semantically with `<Suspense>`.
   - `'paused'` accurately describes pausing React's background work while preserving state/DOM ready to resume.
3. **Automatic runtime throttling of `mode="hidden"` trees**:
   - **Why insufficient:** React cannot infer app-level intent—whether a hidden subtree is an adjacent carousel panel the user will swipe to in 200ms (`hidden`) or a background workspace tab untouched for 30 minutes (`paused`). Explicit `mode="paused"` lets routers, tab managers, and React Native navigators express that intent directly.

# Adoption strategy

- **Zero breaking changes:** `mode="paused"` is strictly additive; existing `mode="visible"` and `mode="hidden"` behavior is unchanged.
- **Gradual ecosystem adoption:** Framework routers (Next.js, React Router, Expo Router, React Navigation) and tab/workspace UI libraries can immediately replace custom `display: none` or `useMemo` hacks with a 3-tier `visible` / `hidden` / `paused` policy.

# How we teach this

Teach `<Activity>` with a clear three-tier mental model:

- **`visible`:** Active on screen. Visible DOM, Effects connected, normal rendering priority.
- **`hidden`:** Warm offscreen. Hidden DOM, Effects disconnected, state preserved, and **pre-rendered in the background** when idle so navigating back is instant.
- **`paused`:** Cold offscreen. Hidden DOM, Effects disconnected, state preserved, and **background re-rendering paused** until promoted to `'hidden'` or `'visible'`.

Rule of thumb: *"Use `hidden` for the views the user is likely to visit next; use `paused` for everything else you want to keep in memory."*

# Unresolved questions

1. **Final mode name:** Is `'paused'` preferred over `'frozen'` or `'detached'` in public documentation and TypeScript types?
2. **React DevTools integration:** Should React DevTools badge paused `<Activity>` boundaries separately from hidden ones and indicate whether unrendered `baseLanes` are waiting?
3. **Edge-case priority with `flushSync`:** If a `SyncLane` update somehow targets a paused subtree before it reveals, should it still defer cleanly into `baseLanes` until reveal (consistent with `'hidden'` deferral), or warn in `__DEV__`?
