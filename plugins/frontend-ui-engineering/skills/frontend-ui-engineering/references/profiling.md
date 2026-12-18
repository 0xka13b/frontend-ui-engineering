# Profile before you push

A UI change that adds or changes motion, layout, a list, an observer, data
loading, or anything on the app shell or the main working surface is
profiled before its PR. Record, read, and fix until each check passes.
Reading the code is not enough: forced reflows and layout shifts hide in
code that looks fine.

## Setup

- A production build, or at least a dev build with the React Profiler
  enabled. Dev builds are slower, so judge absolute timings on a production
  build and use dev builds for "what rendered and why".
- Chrome or Edge DevTools, with the CPU throttled to 4× (or a "low-tier
  mobile" preset) in the Performance panel's settings.
- A clean profile (incognito or a fresh browser profile), so extensions
  don't add noise.
- The interaction you changed, written down as steps you can repeat.

## 1. Performance panel: reflows, long tasks, frames, responsiveness

Record the changed interaction, then record a cold load (reload with the
recording on).

- **No forced reflow in your code.** Look for the "Forced reflow" insight,
  or Layout events marked "Forced reflow is a likely performance
  bottleneck". Follow the stack to the line that read layout after a write
  ([performance.md](performance.md) section 4).
- **No long task over 50 ms caused by the change.** Long tasks show with a
  red corner on the Main track. Expand them to find the function.
- **Animations run on the compositor.** During an animation, frames show
  Composite only, with no Layout or Recalculate Style on each frame. Paint
  flashing (below) confirms it.
- **Interactions answer within 200 ms.** Check the Interactions track and
  the INP breakdown insight. Long input delay means the main thread was
  busy; long processing means your handler is slow; long presentation
  delay means rendering after the handler is slow.
- **React 19.2 and later** add Scheduler and Components tracks to this
  panel, which show which components rendered inside each interaction.

For scrolling and dragging, open the Performance monitor (Command menu →
"Show Performance monitor") and watch "Layouts / sec" and "Style recalcs /
sec" while you scroll or drag. They should stay near zero once motion is
steady.

## 2. Rendering drawer: layout shifts and paints

Open Command menu → "Show Rendering" and turn on:

- **Layout Shift Regions.** Nothing flashes blue that the person did not
  move, on a cold load and while data arrives. CLS caused by your own
  content is 0.
- **Paint flashing** for motion. A transform or opacity animation should
  not repaint the page on every frame.

Also step through the recording's screenshots frame by frame. The CLS
metric misses content swaps, and jumps inside scroll containers, and can
read 0 on a page that visibly jumps.

## 3. React DevTools Profiler: wasted renders

- Turn on "Highlight updates when components render" in React DevTools
  settings. Hover, drag, type and scroll through the surface. Anything that
  flashes with no visible change is a bug.
- Record a profile with "Record why each component rendered while
  profiling" on. For each unexpected render, the reason (props, state,
  context, hooks, parent) points at the fix in
  [performance.md](performance.md) section 8.

## 4. Optional: catch it in code

Drop these in a dev-only module to log problems as you click around. Both
entry types are Chromium-only today; use them as a dev aid, not as a gate
for other engines.

```ts
// Layout shifts that the person did not cause, with the nodes that moved.
new PerformanceObserver((list) => {
  for (const entry of list.getEntries() as any[]) {
    if (entry.hadRecentInput) continue;
    console.warn("layout shift", entry.value.toFixed(4), entry.sources?.map((s: any) => s.node));
  }
}).observe({ type: "layout-shift", buffered: true });

// Frames that took longer than 50 ms, with the scripts that ran in them.
new PerformanceObserver((list) => {
  for (const entry of list.getEntries() as any[]) {
    console.warn("long animation frame", Math.round(entry.duration), entry.scripts);
  }
}).observe({ type: "long-animation-frame", buffered: true });
```

For field data, collect LCP, INP and CLS from real sessions with a Core
Web Vitals reporting library. Good thresholds at the 75th percentile: LCP ≤ 2.5 s, INP ≤ 200 ms,
CLS ≤ 0.1. For your own content, aim for CLS 0, not 0.1.

Lighthouse (DevTools or CI) is a useful smoke test for a cold load, but it
does not exercise your interactions. It does not replace sections 1 to 3.

## 5. Other engines

When the change takes a path that differs per engine (scrolling, text
input, a newer CSS feature), profile it there too: the Firefox Profiler
(Performance panel in Firefox DevTools) and Safari's Web Inspector →
Timelines, which shows Layout & Rendering and frame times.

## 6. Write it down

The PR's verification says what was recorded and what it showed, one line
per check. For example:

```
Profiled with 4x CPU throttle, production build:
- Performance: opening the panel, no forced reflow, longest task 18 ms, frames Composite only
- Layout Shift Regions: cold load and data arrival, no shifts
- React Profiler: dragging the divider re-renders only <Divider>, not the list
```

A change made for performance gives the before and after numbers.
