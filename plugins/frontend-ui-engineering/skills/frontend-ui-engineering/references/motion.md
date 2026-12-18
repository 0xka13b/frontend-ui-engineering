# Motion

Motion is a decision before it is code. Most requests end in "no animation"
or "use the transition the component already has". The rest get one CSS
implementation, on the compositor, with values from the tables below.

JavaScript decides what happens; CSS decides how it moves.

## 1. Should this animate at all?

| How often the person sees it | Decision |
| --- | --- |
| 100+ times a day: scrolling, typing, tab and segment switches, settings toggles, keyboard shortcuts | **No animation.** Stop here. |
| Tens of times a day: press feedback, opening an item, row selection, a new message landing | Barely perceptible only: under 150 ms, or nothing |
| Occasional: sheets, menus, dialogs, toasts, confirmations, onboarding steps | Standard animation |
| Rare or first-time: a success state, an empty-state moment, first-run onboarding | The delight budget lives here |

**Tab and segment switches never slide.** Peers are not a hierarchy;
sliding implies depth that isn't there, and the person pays for it dozens of
times a session.

If the request fails the gate, say so and don't write it.

## 2. Name the purpose

One word, before any code: **feedback**, **spatial consistency**, **state
indication**, **preventing a jarring change**, **explanation**, or
**delight** (rare tier only). If you can't name it, don't build it.

## 3. Pick the tool, cheapest first

1. **No animation.** Often the right answer.
2. **A CSS transition on a state attribute**: `data-*`, `aria-*`, `:hover`,
   `:focus-visible`, `[open]`. In Tailwind, `transition-*` with
   `duration-*` and an easing.
3. **The enter and exit the component library already carries** (for
   example Base UI's `data-starting-style` and `data-ending-style`, Radix's
   `data-state`, or Tailwind animation utility classes). Don't animate a
   primitive again at the call site.
4. **A CSS `@keyframes` animation** for something that mounts or unmounts
   outside a primitive, or for constant motion (a progress bar, a spinner).
5. **Newer CSS as progressive enhancement**: `@starting-style` with
   `transition-behavior: allow-discrete` for entry animations on `display`,
   popovers and dialogs; same-document View Transitions for moving between
   two states. Both degrade to an instant change, which is acceptable.
   Check their Baseline status before relying on them for anything more
   than polish.
6. **JavaScript, as the last resort**, only for what CSS cannot express:
   motion that follows a finger or pointer and hands its velocity to a
   spring, an interruptible spring, or items reordering in a list. Then:
   - use the one animation library the app already has, never a second one,
     and never inside the design system;
   - animate only `transform` and `opacity`;
   - leave a one-line comment saying why CSS could not do it.

Never drive a style with a `requestAnimationFrame` loop or a `setState` per
frame.

## 4. Pick the properties

- **`transform`, `translate`, `scale`, `rotate` and `opacity` run on the
  compositor.** `width`, `height`, `top`, `left`, `inset`, `margin`,
  `padding` and `gap` lay the page out again on every frame, for the element
  and its siblings.
- **The exception** is the layout itself having to move (a side panel whose
  width must push the page) or an absolutely positioned element with no
  children (a tab indicator, a progress fill), where animating `width`
  keeps the corner radius that `scaleX` would smear. Even then, one
  element, never every row of a list.
- **Name the transitioned properties** (`transition-property: opacity,
  transform`, or `transition-[opacity,transform]`, `transition-colors`)
  instead of `transition: all`, which animates layout properties too.
- **Never enter from `scale(0)`.** Enter from `scale(0.95)` with opacity 0,
  or from a few pixels of offset.
- **Percentages in `translate` are relative to the element itself**:
  `translateY(100%)` moves a panel by its own height, whatever its content.
- **Don't animate `filter: blur()`, `backdrop-filter` or box shadows** on
  large areas. Fade a pre-blurred or pre-shadowed layer's opacity instead.
- **Text scales with the person's settings.** Never animate to a hardcoded
  height. Use `grid-template-rows: 0fr → 1fr`, or `interpolate-size:
  allow-keywords` where supported, for expand and collapse.

## 5. Timing

**If a pointer or finger was involved, use a spring and hand it the
gesture's velocity.** Springs carry velocity through an interruption;
timing curves restart. Everything else uses a timing curve.

| Situation | Curve |
| --- | --- |
| Entering or exiting, and the default | `cubic-bezier(0.23, 1, 0.32, 1)` (a strong ease-out) |
| Moving or morphing something already on screen | `cubic-bezier(0.77, 0, 0.175, 1)` (ease-in-out) |
| Constant motion (progress, marquee, spinner) | `linear` |

**Never ease-in on UI.** It delays the exact moment the person is watching.
The built-in `ease` and `ease-in-out` keywords are weak; define the curves
above as tokens and use them.

| Element | Duration |
| --- | --- |
| Press feedback | 100–150 ms |
| Toggle, chip, small state change | 150–200 ms |
| Menu, popover, tooltip | 150–200 ms |
| Dialog, sheet, drawer | 200–300 ms, or a spring of about 300 ms perceived |
| A row leaving a list, neighbours closing the gap | about 120 ms exit, about 220 ms reflow |

UI motion stays at 300 ms or less. Only rare, delight-tier moments (a
marketing reveal, a first-run moment) may go longer. **Exits run about 20 %
faster than entrances**: the arrival deserves the time, the departure does
not. Elements that move together share one duration and one curve.

Springs: settle without overshoot by default (damping ratio 1, or `bounce:
0`). Allow a slight overshoot (damping ratio around 0.8) only when the
gesture carried momentum: on a card that was flicked it feels right, on a
menu that faded in it feels wrong. A dismiss threshold is velocity **or**
distance, so a flick is enough. A boundary the finger is dragging against
gets rubber-band resistance, not a hard stop.

For non-interactive motion, CSS `linear()` can approximate a spring curve.

## 6. Interaction details

- **Feedback on press, commit on release.** Show the pressed state on
  `pointerdown` (`:active`), act on `click`. A subtle `translate-y-px` or
  `scale(0.97)` on `:active` is enough for buttons.
- **Hover is for hover-capable pointers.** Guard hover effects with
  `@media (hover: hover)` (Tailwind v4's `hover:` already does). Nothing a
  touch user needs lives in hover alone.
- **Turn transitions off during direct manipulation**
  (`:not(:has([data-dragging]))`), so a drag follows the pointer exactly.
- **Animate only where the platform does.** A desktop-app shell that opens
  panels instantly should not suddenly slide them on the web.

## 7. Reduced motion

- Put movement inside `@media (prefers-reduced-motion: no-preference)`
  (Tailwind `motion-safe:`), or turn it off under `reduce`
  (`motion-reduce:`).
- JavaScript animation libraries usually have a global switch (for example
  `MotionConfig reducedMotion="user"` in Motion for React). Turn it on.
- Reduced motion means fewer and gentler, not zero. An opacity fade that
  explains a state change has no movement in it and can stay. Press
  feedback that lands instantly is still feedback.

## 8. Check it

- DevTools → Performance with Paint flashing on: an animation's frames show
  Composite only, never Layout or Recalculate Style on each frame
  ([profiling.md](profiling.md)).
- Interrupt it mid-flight, reverse it, and turn on reduced motion.
- Try it with the CPU throttled and on a real mid-range phone.
- A PR that claims a motion change shows it in a video, before and after,
  not in screenshots.

## Never ship

| Never | Instead |
| --- | --- |
| Motion on something seen 100+ times a day, or a sliding tab switch | No animation |
| A JavaScript animation CSS could do | A CSS transition or keyframes |
| `setState` or a `requestAnimationFrame` loop per frame | CSS, or a library that writes styles directly |
| Animating `height`, `width`, `top`, `margin` on list rows | `transform` and `opacity` |
| `transition: all` | Named properties |
| Ease-in, or the weak built-in curves | The strong ease-out, or ease-in-out for on-screen movement |
| A `scale(0)` entrance | `scale(0.95)` with opacity 0 |
| A distance-only dismiss threshold | Velocity or distance |
| Motion that ignores reduced motion | `motion-safe:` or a `prefers-reduced-motion` block |
| Animation code inside the design system beyond CSS | CSS transitions and keyframes |
