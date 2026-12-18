---
name: frontend-ui-engineering
description: Use before building, changing or reviewing web UI (React and CSS) such as a page, panel, menu, dialog, form, list or component. Holds the non-negotiable rules and how to check them. Design-system components stay dumb, missing primitives go into the design system first, motion is CSS before JavaScript, ResizeObserver and IntersectionObserver replace scroll and resize handlers, components lay out with container queries, and every UI change is profiled for forced reflows, layout shifts and wasted renders before the PR. Also covers accessibility (WCAG 2.2 AA), cross-browser support, RTL and i18n, SSR hydration, React re-render discipline, long lists, and loading, empty and error states.
license: MIT. See LICENSE and THIRD_PARTY_NOTICES.md in the repository.
---

# Frontend UI engineering

How to build web UI that renders steadily and cheaply, never jumps, works
from a keyboard and a screen reader, and behaves the same in every browser.
It is written for React and CSS (Tailwind in examples where it helps), and
most of it holds for any framework.

The rules are gates: a diff that breaks one is not done, whatever else it
does. The reference files say how to meet them.

## How to use this skill

1. **Before writing UI**, read the rules below and
   [references/components.md](references/components.md) to decide where
   each part of the screen lives.
2. **While writing**, open the reference for what you touch:

   | You are touching | Read |
   | --- | --- |
   | Layout, measuring, scroll, observers, lists, hydration, hooks | [references/performance.md](references/performance.md) |
   | Animation, transitions, gestures, press feedback | [references/motion.md](references/motion.md) |
   | Anything a person interacts with | [references/accessibility.md](references/accessibility.md) |
   | Viewport units, scrolling, focus, text input, newer CSS or DOM features | [references/cross-browser.md](references/cross-browser.md) |
   | Copy, numbers, dates, plurals, user-written text, right-to-left locales | [references/i18n-rtl.md](references/i18n-rtl.md) |
   | A new component, or a change to the design system | [references/components.md](references/components.md) |

3. **Before the PR**, profile the change
   ([references/profiling.md](references/profiling.md)) and go through
   "Before you call it done" at the end of this file.
4. **Reviewing UI** someone else wrote: run
   [references/review.md](references/review.md), a scored P0 to P3 report.

Adapt to the project. When the repository has its own design system,
tokens, i18n library, browser support list or profiling setup, use those.
These rules say how to build, not which library to use. When a project rule
is stricter than this skill, the project rule wins.

## The rules

1. **Design-system components are dumb.** Props in, callbacks out, local UI
   state only. No fetching, persistence, routing, feature flags, analytics,
   permissions or translations inside them.
2. **The design system imports nothing from the app** or from other internal
   packages: only its own files and its declared dependencies.
3. **UI is built from the design system.** A missing basic part is added to
   the design system first, in its own commit. A complex part, or one with
   business logic, lives in the app and is composed of the design system's
   small parts.
4. **Motion is CSS.** JavaScript animation is the last resort, never inside
   the design system, and always explained in a comment.
5. **It works in every supported browser**: current Chrome, Edge, Firefox
   and Safari, on desktop and mobile. Safari is usually the strictest.
6. **It is accessible**: WCAG 2.2 AA, which covers keyboard, screen reader,
   focus, contrast, target size and zoom.
7. **Size and visibility come from `ResizeObserver` and
   `IntersectionObserver`**, never from `scroll` or `resize` handlers that
   measure.
8. **Components lay out with container queries.** Viewport breakpoints are
   for page-level layout only.
9. **It is profiled before the PR**: no forced reflows, no layout shifts, no
   renders without a visible change, no long tasks caused by the change.
10. **Tokens only, in every theme.** No raw hex, `oklch()`, palette class or
    arbitrary size where a token exists. Every surface reads in light and
    dark.
11. **RTL and i18n ready.** Logical CSS properties, every string through the
    i18n layer, numbers, dates and plurals through `Intl`.
12. **Every state is designed.** Loading, empty and error come with the
    surface, not after it.
13. **Hot paths stay light.** Long lists are virtualized. No WebGL, canvas
    or video on surfaces people look at all day.

## Working principles

1. **Conform, then refine.** Match the design system first. Express a
   screen's identity through its tokens and motifs, not a new font or
   palette.
2. **CSS draws, JavaScript decides.** When JavaScript must hold state (a
   hover-intent delay, a drag, a keyboard mode), it holds one value and
   writes one attribute (`data-floating`, `data-dragging`). CSS draws
   everything else from that attribute.
3. **Reuse before building.** Look in the design system before writing
   markup. A new look on an existing part is a variant of that part, not a
   pile of classes at the call site and not an override in app CSS.
4. **Replacing a surface? Match the surface, not just the system.** A
   control can use only legal tokens and still look nothing like what it
   replaced. Compare row geometry, heading size and weight, and the gaps
   against the outgoing version, side by side.
5. **Prevent the error rather than paint it red.** When an action is
   impossible only because a required input is empty, disable the action.
   Red (`destructive`) is for destructive actions and for failures the
   person can only learn about afterwards. An unfinished form is not an
   error state.
6. **Reserve the space before the content arrives.** A loading state has
   the final size of what replaces it. Nothing the person is looking at
   moves unless they moved it.
7. **Feel is checked on a slow device.** Throttle the CPU in DevTools and
   try the real thing on the oldest phone you support. A fast laptop hides
   exactly the problems you are looking for.

## States and feedback

- **Loading** a data area is a skeleton in the final shape of what replaces
  it: same rows, same heights. A pending action shows a spinner inside its
  own control.
- **Empty** says what the area is for and offers the next action.
- **Error** says what happened and what to do next, in the person's
  language, with a retry where one makes sense.
- **Feedback** for an action (saved, copied, sent, failed) is a toast, which
  is also a live region for screen readers. Avoid inline status strings
  next to the control, such as "Sent 2s ago".
- **Long content** truncates, clamps or wraps on purpose. Test every text
  slot with a very long string, a long translation and an emoji.

## Before you call it done

- [ ] Built from design-system parts. A missing primitive went into the
      design system first, in its own commit. Business components live in
      the app and are composed of those parts.
- [ ] Nothing in the design system fetches, persists, translates, routes or
      imports the app or another internal package.
- [ ] No app CSS overrides a design-system part from outside.
- [ ] Tokens only. Every surface checked in light and dark.
- [ ] Motion is CSS, animates only `transform` and `opacity`, honours
      reduced motion and stops during a drag. Any JavaScript animation is
      justified in a comment.
- [ ] Sizes and visibility come from observers. No layout reads in render,
      in `pointermove` or in `scroll` handlers.
- [ ] Component layout uses container queries, not viewport breakpoints or
      a measured width.
- [ ] Long lists are virtualized. No WebGL, canvas or video on hot paths.
- [ ] Nothing shifts on load or when data arrives. Space is reserved.
- [ ] Server render and first client render match. No hydration warnings
      after a hard reload.
- [ ] Every new hook checked against the React section of
      [references/performance.md](references/performance.md).
- [ ] Profiled ([references/profiling.md](references/profiling.md)), and
      the PR says what was recorded and what it showed.
- [ ] Keyboard-only walk passes. Every control has a name, focus is visible
      and returns to its trigger, axe reports nothing new, contrast passes
      in both themes, touch targets are 44 px.
- [ ] Walked in WebKit and Firefox when layout, scrolling, focus or text
      input changed.
- [ ] Strings through i18n, logical properties for RTL, plurals through
      `Intl.PluralRules`.
- [ ] Loading, empty and error states exist. Action feedback is a toast.
- [ ] Checked in the browser at desktop width and at 390 × 844.
