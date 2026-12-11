- Start Date: 2026-12-11
- RFC PR:
- React Issue:

# Summary

Introduce a built-in declarative `<ErrorBoundary>` Fiber primitive exported from `'react'` (`ReactClient` and `ReactServer`), eliminating the last remaining requirement for legacy `class extends Component` boilerplate (`getDerivedStateFromError` / `componentDidCatch`) in React applications and enabling zero-`"use client"` error boundaries inside React Server Components (RSC).

# Basic example

Static fallback directly inside a React Server Component (no `"use client"` wrapper needed):

```tsx
import {ErrorBoundary, Suspense} from 'react';

export async function AccountPage({userId}: {userId: string}) {
  return (
    <ErrorBoundary fallback={<p>Unable to load profile.</p>}>
      <Suspense fallback={<ProfileSkeleton />}>
        <UserProfile userId={userId} />
      </Suspense>
    </ErrorBoundary>
  );
}
```

Interactive recovery in a Client Component with `resetKeys`, `startTransition`, and `onError`:

```tsx
'use client';

import {ErrorBoundary, startTransition} from 'react';

export function DashboardPanel({panelId}: {panelId: string}) {
  return (
    <ErrorBoundary
      resetKeys={[panelId]}
      onError={(error, info) => {
        reportClientError(error, info.componentStack);
      }}
      fallback={(error, reset) => (
        <div role="alert">
          <p>Panel failed to render.</p>
          <pre>{error instanceof Error ? error.message : String(error)}</pre>
          <button
            type="button"
            onClick={() => {
              startTransition(() => {
                reset();
              });
            }}>
            Retry
          </button>
        </div>
      )}>
      <PanelContent panelId={panelId} />
    </ErrorBoundary>
  );
}
```

# Motivation

React 19.x exposes `<Suspense>`, `<Activity>`, and `<ViewTransition>` as built-in declarative Fiber primitives. Error containment is the only core boundary concept in React that still relies on legacy class components implementing `static getDerivedStateFromError` and `componentDidCatch`.

Userland libraries such as `react-error-boundary` smooth over the ergonomics, but leave four architectural constraints that user space cannot solve cleanly:

1. **No direct React Server Components (RSC) support:** Because userland error boundaries are implemented as `class extends React.Component`, they must carry a `"use client"` directive and cannot be serialized directly by Flight as pure server boundaries when using a static serializable `fallback` ReactNode.
2. **Legacy class-instance and double-pass overhead:** Class boundaries allocate a class component instance, maintain legacy update queues, and trigger `getDerivedStateFromError` via a class state update rather than handling capture and recovery directly on a specialized Fiber `WorkTag`.
3. **Transition and `<Activity>` integration:** Userland boundaries store `didCatch`/`error` in class state, which complicates reset scheduling inside Transitions and error containment inside hidden `<Activity>` subtrees.
4. **Learning and ecosystem duality:** Modern React codebases otherwise free of `class` components still must retain or wrap class boilerplate solely for error boundaries.

Separating **what** needs to be solved from the implementation: React needs a lightweight, tree-scoped boundary primitive that captures descendant render/lifecycle/async failures, renders a fallback UI in place, works declaratively in both Server and Client environments, and integrates cleanly with concurrent Transitions, `<Suspense>`, and `<Activity>`.

# Detailed design

## Public API & Exports

`<ErrorBoundary>` is added as a first-class built-in component type symbol alongside `Suspense`, `Activity`, and `ViewTransition`:

- In `packages/shared/ReactSymbols.js`:
  ```js
  export const REACT_ERROR_BOUNDARY_TYPE: symbol = Symbol.for(
    'react.error_boundary',
  );
  ```
- Exported as `ErrorBoundary` from both `packages/react/src/ReactClient.js` and `packages/react/src/ReactServer.js`.
- Assigned a dedicated `WorkTag` in `packages/react-reconciler/src/ReactWorkTags.js` (e.g. `export const ErrorBoundaryComponent = 32;`, following `ActivityComponent = 31`).

## Props Contract

```ts
export interface ErrorInfo {
  componentStack?: string | null;
}

export interface ErrorResetDetails {
  reason: 'imperative' | 'keys';
  prev?: ReadonlyArray<unknown>;
  next?: ReadonlyArray<unknown>;
}

export interface ErrorBoundaryProps {
  children?: ReactNode;
  fallback: ReactNode | ((error: unknown, reset: () => void) => ReactNode);
  onError?: (error: unknown, errorInfo: ErrorInfo) => void;
  onReset?: (details: ErrorResetDetails) => void;
  resetKeys?: ReadonlyArray<unknown>;
}
```

### `fallback`
- When `fallback` is a `ReactNode`, it is rendered directly when the boundary catches an error. In Server Components, this lets authors pass static JSX (or Client Components) without marking the parent boundary file as `"use client"`.
- When `fallback` is a function `(error, reset) => ReactNode`, it is invoked in Client Components during fallback rendering. Calling `reset()` clears the caught error state on the `ErrorBoundaryComponent` fiber and schedules a re-render of `children`.
- Passing a function `fallback` from a Server Component triggers Flight's standard serialization error (just like passing functions to other built-in/client boundaries).
- If rendering `fallback` itself throws (or triggers a commit-phase error inside the fallback subtree), `<ErrorBoundary>` does **not** catch its own fallback failure; the error bubbles to the nearest enclosing `<ErrorBoundary>`.

### `resetKeys` and `onReset`
- `resetKeys` accepts an array compared element-wise using `Object.is` (matching hook dependency comparison semantics).
- If the boundary is currently in an error state and `resetKeys` changes length or any element differs by `Object.is` on a subsequent update, the reconciler clears the boundary's error state before rendering `children` in that render pass (avoiding an extra post-commit cascading `setState` effect render) and invokes `onReset?.({reason: 'keys', prev, next})` during commit.
- Note: Comparing `resetKeys` directly during the boundary's `beginWork` avoids the stale-frame flash and extra commit pass inherent to `componentDidUpdate` implementations in userland.
- When `reset()` is invoked imperatively, `onReset?.({reason: 'imperative'})` fires before/with scheduling the recovery update; `reset()` obeys concurrent Transition priority when called inside `startTransition(...)`.

### `onError`
- Invoked during the commit phase (equivalent timing to `componentDidCatch`) with `(error, errorInfo)`, where `errorInfo.componentStack` uses React's owner/component stack formatting (integrating with `captureOwnerStack` in DEV).
- Integrating at the reconciler level ensures `onCaughtError` root callbacks and React DevTools receive consistent caught-error attribution and component stacks.

## Client Fiber Capture & Recovery Semantics

1. **What `<ErrorBoundary>` catches:**
   - Synchronous exceptions thrown while rendering descendant components (`FunctionComponent`, `ClassComponent`, `ForwardRef`, `Memo`, etc.).
   - Errors thrown inside commit-phase lifecycles (`useLayoutEffect`, `useInsertionEffect`, `useEffect` creation/cleanup, ref callbacks, `componentDidMount`/`componentDidUpdate`).
   - Rejected promises unwrapped by `use(...)` or thrown as Flight errors during client deserialization.
   - Unhandled errors from Actions (`startTransition` / `useActionState`) targeting the subtree, consistent with existing class ErrorBoundary propagation.
2. **What `<ErrorBoundary>` intentionally does NOT catch:**
   - Unhandled errors in arbitrary DOM event handlers, `setTimeout`, or detached promises (matching existing React error boundary guarantees).
   - Errors thrown by `<ErrorBoundary>` itself or inside its `fallback`.
3. **Concurrent & `<Activity>` interaction:**
   - Inside `<Activity mode="hidden">`, prerendered subtrees that throw do not corrupt visible sibling trees; errors are held at the boundary inside the hidden tree or captured when revealed, consistent with Fiber's `OffscreenComponent`/`ActivityComponent` commit discipline.
   - Calling `reset()` inside `startTransition` allows React to re-attempt rendering `children` interruptibly (and re-suspend on `<Suspense>` if needed) without tearing down or freezing unrelated UI.

## Fizz SSR and RSC (Flight) Semantics

React's streaming SSR error handling intentionally avoids committing error fallbacks permanently on the server when a failure may be transient or environment-specific, instead marking the enclosing `<Suspense>` segment as client-rendered (`SW` / template fallback marker) so the client can retry or cleanly activate the nearest `<ErrorBoundary>` (as established in RFC #215: *Server Rendering Errors in React 18*).

`<ErrorBoundary>` preserves this exact architecture rather than introducing divergent SSR semantics:

- **In RSC (Flight):**
  - `ReactServer` exports `ErrorBoundary` as `REACT_ERROR_BOUNDARY_TYPE`.
  - When a Server Component renders `<ErrorBoundary fallback={<StaticFallback />}><AsyncChild /></ErrorBoundary>`, Flight serializes the boundary element and its serializable `fallback` without requiring a `"use client"` wrapper module solely to import a class component.
  - Errors thrown while rendering `children` on the server propagate to Flight's boundary handling / Fizz error recovery or serialize as lazy error references resolved on the client at `<ErrorBoundary>` rather than failing the entire page.
- **In Fizz (Streaming HTML SSR):**
  - `<ErrorBoundary>` delegates recoverable server render failures to the enclosing `<Suspense>` client-retry boundary when present, keeping Fizz's client-retry guarantee intact.
  - If an error escapes above any `<Suspense>` boundary or is rendered on the client when deserializing an errored RSC subtree, the client `<ErrorBoundary>` displays `fallback` seamlessly during hydration/mount without mismatch warnings.

## Corner Cases

- **Error inside `resetKeys` change:** If `resetKeys` changes and clears the error state, but re-rendering `children` throws again immediately, `<ErrorBoundary>` catches the new error cleanly in the same commit without looping.
- **`reset()` called during render or when not errored:** Calling `reset()` when the boundary is not in an error state is a safe no-op; calling `reset()` during an active fallback render is ignored or deferred safely without corrupting the work loop.
- **Nested `<ErrorBoundary>` + `<Suspense>`:** Ordering preserves standard React tree propagation (`<ErrorBoundary><Suspense>...</Suspense></ErrorBoundary>` catches errors from suspended async data once rejected; `<Suspense><ErrorBoundary>...</ErrorBoundary></Suspense>` catches synchronous child errors before suspending siblings).

# Drawbacks

- **Reconciler & DevTools surface area:** Adds a new `WorkTag`, symbol (`REACT_ERROR_BOUNDARY_TYPE`), Flight serialization support, and DevTools backend recognition.
- **SSR nuance:** Because Fizz delegates recoverable server render errors to `<Suspense>` for client retry, developers must still understand why server-only errors inside `<Suspense>` retry on the client rather than immediately streaming `<ErrorBoundary>`'s `fallback` HTML unless the error originated in RSC Flight data or client rendering.
- **Subset of class features:** `getDerivedStateFromError` static typing patterns on custom classes won't vanish immediately for libraries relying on bespoke imperative methods, though practically all declarative usages are covered.

# Alternatives

1. **Error-catching Hook (e.g., `useErrorBoundary` / `useCatch`):**
   - Previously explored in closed RFC #84 and #126. Catching errors inside the same component that throws breaks hook execution order invariants (hooks after the throw never run, making subsequent fallback renders unstable) and cannot catch errors inside Server Components. A JSX boundary element cleanly isolates the throwing subtree from its parent.
2. **Keep status quo (`class extends Component` + userland `react-error-boundary`):**
   - Forces every RSC codebase to keep `"use client"` boundary wrappers and class components indefinitely, prevents Flight/Fizz from recognizing boundaries natively without client module overhead, and keeps the odd asymmetry where `<Suspense>`, `<Activity>`, and `<ViewTransition>` are first-class JSX primitives while error boundaries are not.
3. **Add `errorFallback` / `onError` props to `<Suspense>`:**
   - Couples loading orchestration and failure containment into a single component, forcing developers to pick either loading+error together or nest dummy `<Suspense>` boundaries everywhere even for purely synchronous render errors. Separate `<Suspense>` and `<ErrorBoundary>` preserve orthogonality.

# Adoption strategy

- **100% additive, zero breaking changes:** Existing `class` components with `getDerivedStateFromError` / `componentDidCatch` and `react-error-boundary` continue working unchanged.
- **Incremental migration & codemod:** Libraries like `react-error-boundary` can become thin wrappers (or re-export `<ErrorBoundary>` with compatibility helpers such as `ErrorBoundaryContext` / `useErrorBoundary()`), and a mechanical codemod can rewrite `<ErrorBoundary FallbackComponent={...}>` or simple single-purpose class boundaries to `<ErrorBoundary fallback={...}>` from `'react'`.

# How we teach this

Modern React documentation teaches four composable boundary primitives from `'react'`:
- `<Suspense>` for loading/async states
- `<ErrorBoundary>` for failure recovery
- `<Activity>` for visibility/background state preservation
- `<ViewTransition>` for visual transitions

For new React developers, **class components no longer need to be taught at all** as a prerequisite for production error handling. Existing developers already familiar with `react-error-boundary` immediately recognize `fallback`, `onError`, `onReset`, and `resetKeys`, with the added benefit that static `fallback` works directly in Server Components.

# Unresolved questions

1. Should the render-prop form `fallback={(error, reset) => ...}` receive a third `errorInfo` argument, or should `componentStack` stay exclusively in `onError(error, info)` to avoid capturing expensive owner stacks unless `onError` is provided?
2. Should `resetKeys` and `onReset` be included in the initial built-in API (matching widespread ecosystem expectations), or should v1 ship minimally with only `fallback` + `onError` and imperative `reset`?
3. How should `onError` behave if `<ErrorBoundary>` is rendered in a Server Component with a serializable `fallback` — should passing `onError` without `"use client"` be a compile/Flight error (since callbacks cannot cross the server-client boundary), and can React DevTools surface server-caught diagnostics automatically?
