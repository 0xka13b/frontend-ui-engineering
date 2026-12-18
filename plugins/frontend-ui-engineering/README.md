# Frontend UI Engineering

A skill for building and reviewing web UI with React and CSS that renders
steadily, never jumps, works from a keyboard and a screen reader, and
behaves the same in every browser. It also says how to prove it: what to
record in the browser's DevTools before a change is called done.

## What it enforces

Thirteen rules that work as gates. A change that breaks one is not done:

1. Design-system components are dumb: props in, callbacks out.
2. The design system imports nothing from the app.
3. UI is built from the design system. Missing primitives go into it
   first; business components are composed in the app.
4. Motion is CSS. JavaScript animation is the last resort.
5. Works in current Chrome, Edge, Firefox and Safari.
6. Accessible to WCAG 2.2 AA.
7. Size and visibility come from ResizeObserver and IntersectionObserver,
   never from scroll or resize handlers that measure.
8. Components lay out with container queries.
9. Profiled before review: no forced reflows, no layout shifts, no wasted
   renders.
10. Design tokens only, in every theme.
11. Ready for right-to-left languages and translation.
12. Loading, empty and error states are designed.
13. Hot paths stay light: long lists are virtualized, and no WebGL or
    canvas where people spend their day.

## What's inside

- `SKILL.md`: the rules, working principles and a definition of done.
- `references/performance.md`: CSS over JavaScript, container queries,
  observers, layout thrashing, layout shifts, long lists, server rendering
  and hydration, and React re-render discipline.
- `references/profiling.md`: step-by-step checks in the Performance panel,
  the Rendering drawer and the React Profiler, and what to write down.
- `references/motion.md`: when not to animate, which tool and properties
  to use, curves, durations, springs and reduced motion.
- `references/accessibility.md`: WCAG 2.2 AA in practice and how to check
  it.
- `references/cross-browser.md`: which features to rely on, known Safari
  and Firefox traps, and how to verify.
- `references/i18n-rtl.md`: logical CSS, mixed-direction text, truncation,
  numbers, dates and plurals.
- `references/components.md`: the design-system boundary, where a
  component goes, building a primitive, and its public API.
- `references/review.md`: a scored P0 to P3 UI review.

Only `SKILL.md` loads when the skill is used; the reference files are read
when the work touches their area.

## Data and privacy

The plugin is Markdown only. It runs no code, makes no network requests,
and collects, stores or sends no data.

## License

MIT. See LICENSE and THIRD_PARTY_NOTICES.md.
