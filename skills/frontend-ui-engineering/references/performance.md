# Performance

UI renders steadily and cheaply. Read every UI diff against each section
before pushing, then prove it with [profiling.md](profiling.md).

## Contents

1. CSS, not JavaScript, for anything visual
2. Container queries for component layout
3. Observers, not event handlers
4. Layout thrashing
5. Layout shifts
6. Long lists and heavy content
7. Server rendering and hydration
8. React hooks that render too often

## 1. CSS, not JavaScript, for anything visual

None of these belong in JavaScript:

- **Hover, focus and pressed looks.** No `useState` with `onMouseEnter` to
  swap a class. Use `:hover`, `:focus-visible`, `:active`, `group-hover:`
  and `data-*` or `aria-*` variants.
- **Showing, hiding or sizing by viewport.** Use media queries or container
  queries, not `window.innerWidth` or `matchMedia` in render.
- **Showing or placing things by platform or environment.** A value that
  JavaScript learns after hydration renders one frame late and the layout
  jumps. Set a marker on `<html>` before first paint (an inline script, or
  a server-read cookie or header) and let CSS read it, for example
  `html[data-platform="mac"]`. Read the platform in JavaScript only inside
  an event handler.
- **Animation.** See [motion.md](motion.md).
- **Placing a popup.** Let the popover or menu primitive place it, or CSS
  anchor positioning where supported, instead of measuring by hand.
- **Sticking, snapping and scroll chaining.** `position: sticky`,
  `scroll-snap-*`, `overscroll-behavior`.

When JavaScript must hold the state (a hover-intent delay, a drag, a
keyboard mode), it holds one value and writes one attribute, and CSS draws
the rest. A floating panel, for example, keeps a single boolean in a hook,
the frame writes it as `data-floating`, and the position, corners, shadow
and slide are all CSS keyed off that attribute.

## 2. Container queries for component layout

- **A component sizes itself from its container, not the viewport.** The
  same card can sit in a narrow sidebar, a split pane and a full page. Mark
  the parent as a container (`container-type: inline-size`, or `@container`
  in Tailwind, named when nested: `@container/card`) and style children with
  `@container` rules (`@sm:` or `@md/card:` in Tailwind).
- **Viewport breakpoints are for page-level layout only**: the app shell,
  navigation rails, the phone layout.
- **Never measure a width in JavaScript to switch a layout**
  (`ResizeObserver` → state → class, or an `isMobile` hook for a component's
  own layout). Container queries do this with no extra render and no frame
  of the wrong layout.
- An inline-size container cannot take its width from its own children. Put
  the container on an element whose width comes from its parent.

## 3. Observers, not event handlers

- **Size:** `ResizeObserver`. **Visibility** (entering the viewport,
  infinite scroll, lazy rendering, a "scrolled" shadow, a stuck header):
  `IntersectionObserver` on the element or on a sentinel. Never a `scroll`,
  `resize` or `orientationchange` listener, or an `onScroll`, that measures
  or sets state on each event.
- **Before an observer, ask whether CSS does it.** A size-dependent layout
  is a container query (section 2). Sticking is `position: sticky`.
- **One observer for many elements.** A list's rows share one
  `IntersectionObserver`; don't create one per row.
- **Created in an effect, disconnected in its cleanup.** Read sizes from the
  entry (`borderBoxSize`, `contentBoxSize`, `intersectionRatio`,
  `isIntersecting`). Don't call `getBoundingClientRect` inside the callback.
- **A `ResizeObserver` callback never changes the observed element's size
  synchronously.** That loops and logs "ResizeObserver loop completed with
  undelivered notifications". Store the value in a ref, or in state only
  when render needs it.
- **A scroll handler that is truly needed** (restoring a position, syncing
  two scrollers) is `{ passive: true }`, reads only the target's
  `scrollTop` or `scrollLeft`, and writes at most once per frame.

```tsx
// A "scrolled" shadow without a scroll listener: watch a sentinel at the top.
function useScrolled(sentinel: React.RefObject<HTMLElement | null>) {
  const [scrolled, setScrolled] = useState(false);
  useEffect(() => {
    const el = sentinel.current;
    if (!el) return;
    const io = new IntersectionObserver(([entry]) => setScrolled(!entry.isIntersecting));
    io.observe(el);
    return () => io.disconnect();
  }, [sentinel]);
  return scrolled; // write it as data-scrolled and let CSS draw the shadow
}
```

## 4. Layout thrashing

Reading a layout value after a DOM or style write in the same frame makes
the browser lay the page out on the spot. In a loop, or on every
`pointermove`, that is many layouts per frame.

These reads force layout: `getBoundingClientRect`, `offsetTop` and the other
`offset*`, `client*` and `scroll*` properties, `getComputedStyle`,
`innerText`, `scrollIntoView`, and a `focus()` that scrolls.

- **No layout reads in render, or in a `pointermove` or `scroll` handler.**
  Read once when the gesture starts and derive the rest from the event's
  coordinates. A resize handle keeps the start width and the start
  `clientX`, then computes each width from the pointer's delta without
  measuring again.
- **All reads first, then all writes.** Never alternate them down a list.
- **During a drag**, turn off the transitions and hover effects it would set
  off (`:not(:has([data-dragging]))`, or `pointer-events: none` on
  neighbours).
- **A `useLayoutEffect` that measures and then sets state** costs a second
  render before paint. Prefer CSS. If you need one, say why in a comment.
- `requestAnimationFrame` is for scheduling one write after the reads of a
  frame, not for driving motion.

## 5. Layout shifts

Nothing the person is looking at moves unless they moved it.

- **Reserve the space before the content arrives.** A loading state has the
  final size of what replaces it: a skeleton with the same rows and heights,
  not a spinner where a list will be. Images, avatars, iframes and embeds
  get `width` and `height` attributes or an `aspect-ratio`. A component that
  renders only on the client gets a server fallback with the same block
  size.
- **Don't swap content after mount.** The first client paint shows what the
  server rendered (section 7). Data that arrives later fills reserved space
  in place.
- **Don't insert above what the person is reading.** Banners and late rows
  go in an overlay or below. A list that prepends keeps the scroll position:
  `overflow-anchor` where the engine supports it, otherwise restore it from
  an anchor row.
- **Scroll regions whose content can grow past their height** take
  `scrollbar-gutter: stable`, so a scrollbar that appears doesn't push the
  content sideways.
- **Fonts don't reflow the page.** Self-host and preload the faces the first
  paint uses, and use `font-display` plus metric overrides (`size-adjust`,
  `ascent-override`) on the fallback so the swap doesn't move text.

## 6. Long lists and heavy content

- **A list that can pass about a hundred rows is virtualized** (for example
  `@tanstack/react-virtual` or `react-window`), or pages in as it scrolls
  with the sentinel watched by an `IntersectionObserver`.
- **Long content that is not virtualized** and sits off screen takes
  `content-visibility: auto` with a `contain-intrinsic-size`, so the browser
  skips its layout and paint until it is near. It is a progressive
  enhancement: engines without it simply render everything.
- **Images** carry their size, `loading="lazy"` below the fold and
  `decoding="async"`. The largest image above the fold is not lazy and may
  take `fetchpriority="high"`.
- **No WebGL, canvas or video on hot paths**: the app shell, the main
  working surface, icons that appear everywhere. A one-off surface such as
  a login backdrop may use it if it is mounted only at sizes that show it,
  renders at 1× device pixel ratio, and has a static first frame painted by
  the server.
- **Heavy, rarely used features load with their route** or behind a lazy
  import, not in the shell's bundle.

## 7. Server rendering and hydration

When the same components render on the server and hydrate on the client,
or also ship as a client-only SPA (a desktop shell, an embedded build):

- **Render the same on the server and on the client's first pass.** No
  `window`, `document`, `localStorage`, `matchMedia`, `navigator`,
  `Date.now()`, random values or the browser's time zone in render, and no
  browser globals at a module's top level, which also runs on the server.
  Read them in an effect or an event handler. A mismatch makes React throw
  the server HTML away or patch it, and the page jumps.
- **State the first paint needs comes from what the server can read, or
  from a script that runs before paint.** The theme is a cookie, and an
  inline script in the document head sets its class before first paint.
  Environment markers work the same way. Both end up as an attribute on
  `<html>` that CSS reads (section 1), never a value React learns after
  mount.
- **What truly cannot render on the server** waits for a "hydrated" flag,
  inside space reserved for it (section 5).
- **Don't fix a client-only bug with server code, or the reverse.** A
  client-only branch never runs on the server, and hydration never runs in
  a pure SPA. Walk the change in each runtime you ship: the server-rendered
  page after a hard reload, with the console open for hydration warnings,
  and the SPA build.

## 8. React hooks that render too often

Without the React Compiler nothing is memoized for you. With it, most of
the memoization advice below is automatic, but the state-placement and
effect rules still apply. Before pushing, read every hook you added against
this list.

- **Derived values are computed in render.** `const empty = items.length === 0`,
  not state that an effect keeps in sync.
- **An effect that sets state right after mount renders twice.** Start from
  the right value: a lazy `useState` initializer, the server data, or a
  cookie the server already read.
- **Values nothing renders live in `useRef`**: timers, the latest props
  inside window listeners, drag progress.
- **Context values.** An object or function literal as the value
  re-renders every consumer whenever the provider renders. Memoize it or
  split the context. Keep fast-changing state, such as a width mid-drag or
  the hovered row, out of wide contexts.
- **State placement.** Keep hover, drag and open state in the lowest
  component that needs it. State set on `pointermove` near the root
  re-renders the whole app; CSS `:hover` renders nothing.
- **`useCallback` and `useMemo` pay off only** where the value is an effect
  dependency, a context value, or a prop of a `memo` child. Don't wrap
  everything.
- **Effect dependencies.** An object or function recreated on every render
  re-runs the effect on every render, and a missing dependency reads stale
  values. Fix the dependency instead of silencing the lint rule.
- **External stores** go through `useSyncExternalStore` or a selector (for
  example React Query's `select`), so a component re-renders only for the
  slice it reads.
- **List keys** are stable ids, never the index, for a list that reorders,
  filters or pages.
