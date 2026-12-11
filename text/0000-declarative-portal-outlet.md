- Start Date: 2026-12-11
- RFC PR:
- React Issue:

# Summary

Introduce declarative, SSR-first `<Portal>` and `<PortalOutlet>` primitives exported from `'react'` (`ReactClient` and `ReactServer`), allowing components (including Server Components and SSR-rendered UI libraries) to project UI into named outlet slots without imperative `document.body` lookups, `useEffect` hydration workarounds, or double-render layout flashes.

# Basic example

Declare an outlet slot in the application layout (including inside a Server Component) and render into it declaratively from anywhere in the tree:

```tsx
import {Portal, PortalOutlet} from 'react';

export function RootLayout({children}: {children: React.ReactNode}) {
  return (
    <html>
      <body>
        <main>{children}</main>
        <PortalOutlet name="overlays" />
      </body>
    </html>
  );
}

export function Modal({
  open,
  children,
}: {
  open: boolean;
  children: React.ReactNode;
}) {
  if (!open) {
    return null;
  }

  return (
    <Portal to="overlays">
      <div role="dialog" aria-modal="true" className="modal">
        {children}
      </div>
    </Portal>
  );
}
```

Unlike `react-dom`'s imperative `createPortal(children, document.body)`, this works out of the box during Server-Side Rendering (Fizz), streaming hydration, `<Activity mode="hidden">`, and non-DOM renderers without `useEffect(() => setMounted(true), [])` mount gating.

# Motivation

Today, `createPortal(children, container)` lives in `'react-dom'` and takes a concrete host `Element | DocumentFragment` at render time. That imperative design creates four long-standing constraints across the React ecosystem:

1. **Broken SSR and forced double-renders:** On the server, `document.body` (or target DOM nodes queried via refs/selectors) does not exist during render. Consequently, virtually every UI component library (dialogs, popovers, tooltips, toasts, menus) either skips SSR entirely via `useEffect(() => setMounted(true), [])`—causing delayed appearance, extra post-hydration commits, and Cumulative Layout Shift (CLS)—or avoids `createPortal` when SSR HTML is desired.
2. **No Fizz streaming support for out-of-tree slots:** Even when a logical child renders inside a component tree during SSR, there is no built-in way for React's Fizz HTML streamer to direct that subtree's HTML into an outlet declared higher or lower in the document without hydration mismatches.
3. **Renderer lock-in and portability:** `createPortal` is coupled to host-specific DOM references (`react-dom`), whereas `<Suspense>`, `<Activity>`, and `<ViewTransition>` are renderer-agnostic primitives in `'react'`. Non-DOM renderers such as React Native (Fabric) lack a standard, portable declarative slotting contract.
4. **Coordination with React 19 primitives (`<Activity>` and `<ViewTransition>`):** Imperative DOM containers decouple a portal target from host lifecycle coordination unless the reconciler owns both the source and the outlet slot.

React needs a declarative, symbolic slotting pair that separates **where UI lives logically** (for Context, synthetic events, error boundaries, and `<Activity>`) from **where host instances are physically inserted** (for SSR streaming, stacking contexts, and layout constraints).

# Detailed design

## Symbols & Exports

`REACT_PORTAL_TYPE` (`Symbol.for('react.portal')`) in `packages/shared/ReactSymbols.js` is already used as `$$typeof` on imperative `ReactPortal` objects created by `createPortal()`. To avoid breaking existing object-level checks (`element.$$typeof === REACT_PORTAL_TYPE`), `<Portal>` and `<PortalOutlet>` introduce two dedicated element type symbols in `packages/shared/ReactSymbols.js`:

```js
export const REACT_PORTAL_SOURCE_TYPE: symbol = Symbol.for(
  'react.portal_source',
);
export const REACT_PORTAL_OUTLET_TYPE: symbol = Symbol.for(
  'react.portal_outlet',
);
```

Both `Portal` and `PortalOutlet` are exported from:
- `packages/react/src/ReactClient.js`
- `packages/react/src/ReactServer.js`

Corresponding reconciler `WorkTag`s (`PortalSourceComponent` and `PortalOutletComponent`) allow Fiber, Fizz, Flight, and React DevTools to identify and pair sources with outlets natively without allocating class or function closures.

## Component API

```ts
export interface PortalOutletProps {
  name: string;
}

export interface PortalProps {
  to: string;
  children?: ReactNode;
}
```

- `<PortalOutlet name="overlays" />`:
  - Marks a physical insertion slot in the host tree without wrapping children in an extra DOM node (in HTML/DOM, it renders a comment/anchor boundary pair similar to `Suspense` / `Activity` boundaries, preserving CSS selectors, flex/grid layouts, and accessibility trees).
- `<Portal to="overlays">{children}</Portal>`:
  - Evaluates `children` in `<Portal>`'s **logical** React tree (inheriting all React Contexts, Error Boundaries, and Transition lanes from `<Portal>`'s ancestors).
  - Physically renders and commits host nodes into the resolved `<PortalOutlet name="overlays" />`.

## Fizz Streaming SSR & Hydration

A key benefit of declarative outlets is zero-flicker streaming SSR in both relative document positions:

### Case A: `<Portal to="overlays">` streams **before** `<PortalOutlet name="overlays" />`
1. Because `<PortalOutlet>` appears later in the HTML document (the common layout pattern where `<PortalOutlet name="overlays" />` sits near the bottom of `<body>`), Fizz buffers the rendered HTML segment(s) associated with `"overlays"` keyed by portal instance ID.
2. When Fizz reaches `<PortalOutlet name="overlays" />`, it flushes the buffered HTML inline directly between the outlet boundary markers (`<!--$portal-outlet:overlays-->...<!--/$-->`).
3. **Result:** Complete HTML arrives inside the outlet in the first pass with **zero extra `<template>` wrappers or relocation `<script>` tags**.

### Case B: `<PortalOutlet name="overlays" />` has already flushed **before** `<Portal to="overlays">`
*(For example, a header outlet flushed immediately while a `<Suspense>` boundary below resolves later and streams a `<Portal to="header-actions">` chunk.)*
1. When Fizz finishes the suspended `<Portal>`, it emits the portal content in a hidden `<template>` element paired with a lightweight inline placement instruction using Fizz's existing out-of-order streaming runtime, moving the nodes into the target `<!--$portal-outlet:header-actions-->` anchor as the chunk arrives.
2. **Result:** Streaming SSR stays unblocked and progressive, and the host DOM matches React's logical insertion before hydration reaches the subtree.

### Hydration Semantics
- During client hydration, `<PortalOutlet>` reconciles its boundary markers cleanly and `<Portal>` adopts the server-rendered host children already placed inside the outlet—eliminating hydration mismatches and removing any need for `useEffect` mount gating.

## Client Fiber Semantics

1. **Context, Events, Errors, and DevTools:**
   - Identical to `createPortal`, `<Portal>` preserves the **logical** Fiber parent chain. React Context lookups, synthetic event bubbling, `<ErrorBoundary>` capture, and React DevTools tree inspection follow `<Portal>`'s React parent rather than `<PortalOutlet>`'s host parent.
2. **Outlet Resolution & Scoping:**
   - `<Portal to={name}>` resolves to the matching `<PortalOutlet name={name}>` registered within the current React root (or enclosing scope boundary; see Unresolved Questions for subtree scoping).
   - **Duplicate outlets:** In DEV, mounting multiple active `<PortalOutlet>` instances with the same `name` in the same scope logs a clear warning and attaches deterministically (e.g., to the first/most recent active outlet without crashing).
   - **Missing or delayed outlets:** If a `<Portal to="foo">` mounts while no `<PortalOutlet name="foo">` is currently committed (for instance, while the outlet is inside a sibling `<Suspense>` fallback), `<Portal>` suspends host insertion cleanly or detaches until the outlet commits, rather than throwing a runtime `null` container error like `createPortal(children, null)`. In DEV, if a `<Portal>` commits with no matching `<PortalOutlet>` in the tree after commit completes, React emits a helpful warning.
3. **Deterministic Ordering:**
   - Multiple `<Portal to="overlays">` targeting the same `<PortalOutlet>` must maintain predictable visual and DOM stacking order across re-renders (see Unresolved Questions: logical pre-order Fiber traversal vs. mount order).

## Integration with `<Activity>` and `<ViewTransition>`

- **`<Activity mode="hidden">`:** When an `<Activity>` wraps a `<Portal to="overlays">`, setting `mode="hidden"` hides the portaled host instances via the host config alongside the rest of the `<Activity>` subtree—so dialogs, popovers, or banners declared inside background tabs/routes automatically hide when their owning `<Activity>` becomes hidden and reappear cleanly when revealed.
- **`<ViewTransition>`:** Because `<Portal>` and `<PortalOutlet>` are reconciler-managed boundaries, `<ViewTransition>` elements rendered inside a `<Portal>` participate cleanly in committed transitions and shared-element matching when moving content into or out of overlays.

## Multi-Renderer HostConfig

Renderers opt in by implementing optional outlet host operations (building directly on existing `HostConfig` container mutation primitives):

- `createPortalOutlet(type, props, rootContainerInstance)` (or comment/marker boundary creation)
- `insertInPortalOutlet(outlet, child, beforeChild)` / `appendChildToPortalOutlet(outlet, child)`
- `removeChildFromPortalOutlet(outlet, child)`

React DOM implements this with lightweight comment boundary anchors (requiring no wrapper DOM element), while React Native (Fabric) and custom renderers can implement native overlay/layer host views under the exact same JSX API.

# Drawbacks

- **Fizz complexity & buffering memory:** Buffering `<Portal>` output when `<PortalOutlet>` appears later in the stream requires bounded memory tracking and careful flush ordering so suspended portals do not stall unrelated shell HTML.
- **Reconciler bookkeeping:** Tracking active outlets, delayed/missing outlet subscriptions, and deterministic multi-portal ordering adds state and edge-case complexity inside `react-reconciler`.
- **Two portal mechanisms:** Developers must learn when to choose declarative `<Portal>` + `<PortalOutlet>` vs. legacy `createPortal(children, domNode)` (targeting non-React DOM nodes outside the root).

# Alternatives

1. **Keep `createPortal` + `useEffect` mount gating:**
   - Forces every SSR-compatible UI library to ship double-render mount workarounds, delays first paint of SSR overlays, and fails inside React Native / non-DOM environments.
2. **Rely exclusively on HTML Top Layer / native `popover` / `<dialog>`:**
   - Solves z-index stacking for simple browser overlays, but does **not** solve arbitrary layout slotting (e.g., projecting route actions into a layout `<PortalOutlet name="header-actions" />`), does not address React Native or non-DOM renderers, and has different accessibility/positioning semantics than non-modal popovers or nested stacking contexts.
3. **Userland `PortalContext` (React state + `createPortal`):**
   - Already implemented across countless libraries, yet fundamentally cannot direct Fizz SSR HTML into the outlet slot on the server—requiring either a client-only second pass after `ref` assignment or imperative DOM reparenting that breaks React hydration.

# Adoption strategy

- **100% additive, non-breaking:** `react-dom`'s `createPortal` remains fully supported for rendering into external DOM containers outside React's root (such as third-party non-React widgets or iframes).
- **Ecosystem adoption:** Headless UI and component libraries (Radix UI, Ark UI, Base UI, MUI, Ant Design, Floating UI) can adopt `<Portal to="..."><>{children}</></Portal>` progressively with graceful fallback when no `<PortalOutlet>` is rendered, eliminating widespread `useEffect` SSR portal hacks.

# How we teach this

`<Portal>` and `<PortalOutlet>` are taught together as declarative "slot projection" in React:
- Use `<PortalOutlet name="..." />` to declare *where* rendered UI should physically appear.
- Use `<Portal to="...">` to render UI *from anywhere* in your React tree while preserving Context, events, and SSR.
- Reserve `createPortal(children, domNode)` from `'react-dom'` as an escape hatch when mounting into a concrete external DOM node not managed by React.

# Unresolved questions

1. **Ordering when multiple `<Portal>`s share one `<PortalOutlet>`:** Should host children inside a `<PortalOutlet>` follow logical React tree order (depth-first Fiber order, matching normal React composition even across updates) or chronological mount order (matching typical toast/modal stacking where the newest overlay sits last in DOM order)? Or should `<PortalOutlet>` / `<Portal>` accept an explicit ordering policy?
2. **Subtree scoping vs. root-global outlet names:** Should `<Portal to="header-actions">` resolve globally within the React root by default, or allow nested scoped overrides (for example, embedded preview panes or nested `<PortalOutlet>` scopes resolving the nearest enclosing outlet)?
3. **Empty / missing outlet behavior:** Should `<PortalOutlet>` remain strictly zero-wrapper (`name` only), and when a `<Portal>` renders with no matching `<PortalOutlet>` in production, should it skip host insertion silently or support an optional fallback policy?
