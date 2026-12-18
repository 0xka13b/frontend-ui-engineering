# Accessibility

The target is WCAG 2.2 AA, in every theme and both text directions.

## Semantics

- Native elements for what they are: `button` for actions, `a href` for
  navigation, `label`, lists, headings in order, `main` and `nav`
  landmarks, `table` for tabular data.
- Composite widgets (menu, listbox, combobox, tabs, dialog, tree) come from
  an accessible primitive library (Base UI, Radix, React Aria, or the
  design system built on one), which carries the roles, states and keyboard
  model. Don't hand-roll them.
- Never a `div` or `span` with a click handler.

## Names

- Every control has an accessible name in the interface language. An
  icon-only button takes an `aria-label` from the i18n layer.
- Icons are decorative (`aria-hidden`) unless they are the only label.
- Images that carry meaning have `alt`; decorative ones have `alt=""`.
- The visible label is part of the accessible name (2.5.3), so voice
  control users can say what they see.

## Keyboard

- Every action works from the keyboard, in a sensible tab order that
  follows the visual order.
- Arrow keys move inside composite widgets, Tab moves between them.
- Escape closes overlays. Focus is trapped only inside a modal, and never
  anywhere else.
- A single-key shortcut never fires while the person types in a field, and
  can be turned off or remapped (2.1.4).
- Anything done by dragging also has a single-pointer alternative, such as
  buttons or a menu (2.5.7).

## Focus

- A visible focus ring on every interactive element, on `:focus-visible`.
  Never `outline: none` without a replacement. Prefer an `outline` ring to
  a `box-shadow` ring: Windows forced-colors (high contrast) mode drops
  shadows, so a shadow-only ring disappears there (Tailwind v4's
  `outline-hidden` keeps the outline in that mode).
- The focused element is not hidden behind a sticky header, footer or
  cookie banner (2.4.11). Give the scroll container `scroll-padding` equal
  to the sticky parts.
- Focus moves into an overlay when it opens and back to its trigger when it
  closes. Good primitive libraries do this, so don't fight them with a
  manual `focus()`.
- After a delete, focus lands on a neighbour, not on `body`.
- Content that appears on hover also appears on focus, can be dismissed
  with Escape without moving the pointer, can itself be hovered, and stays
  until dismissed (1.4.13). It is reachable on touch too.

## Contrast

- Text: 4.5:1. Large text (24 px and up, or about 18.7 px bold): 3:1.
- Icons that carry meaning, control borders and focus rings: 3:1 against
  what they sit on (1.4.11).
- Check light and dark. Faded text (`opacity-*`, `text-foreground/50`)
  that carries meaning must still pass; placeholder text is not a label.
- Never use color alone to carry meaning. Add an icon, text or pattern.

## State

- `aria-expanded`, `aria-selected`, `aria-current`, `aria-pressed`,
  `aria-checked`, `aria-busy`, `aria-disabled` where they apply. Primitive
  libraries set most of them.
- Results of an async action are announced. A toaster is usually a live
  region already; otherwise use `role="status"` (polite) or `role="alert"`
  (urgent) on an element that exists before the message arrives.
- Don't put a live region on text that changes per token while streaming.
  Announce the finished state.

## Forms

- Every field has a visible label tied to it (`label for`, or the design
  system's field component).
- Its error is tied to it (`aria-invalid`, `aria-describedby`) and says how
  to fix it.
- Show errors after the person leaves the field or submits, not while they
  type their first character. Disable an action that is impossible only
  because a required field is empty, rather than letting it fail.
- Use `autocomplete` tokens (`email`, `name`, `one-time-code`, …), don't
  ask for the same information twice in one flow (3.3.7), and allow paste
  and password managers in sign-in (3.3.8).

## Targets

- Hit areas are at least 24 × 24 CSS px (2.5.8), and 44 × 44 px on touch
  (`@media (pointer: coarse)`, or an invisible hit area with a pseudo
  element), with room between neighbours.

## Zoom and reflow

- The surface works at 200 % zoom and with a larger default font size. No
  fixed heights on boxes that hold text.
- No horizontal scroll at 320 CSS px width (1.4.10), except for content
  that needs two dimensions, such as tables, maps and code.
- Text survives increased letter, word and line spacing (1.4.12).
- Never `user-scalable=no` or `maximum-scale=1` in the viewport meta tag.

## Motion

Honour `prefers-reduced-motion` ([motion.md](motion.md) section 7). Nothing
flashes more than three times a second.

## Check it

1. Run the linter's accessibility rules (the JSX accessibility rule set in
   ESLint, or the a11y group in Biome) and treat them as errors in the lines
   you touched.
2. Walk the changed flow with the keyboard only: Tab, Shift+Tab, arrows,
   Enter, Space, Escape.
3. Run an axe scan of the page (in DevTools, through Lighthouse, or from
   your end-to-end tests) and add no new violations.
4. Give a new composite widget a screen reader pass: VoiceOver on macOS or
   iOS, NVDA on Windows, TalkBack on Android.
5. Zoom to 200 % and resize to 320 px wide.
6. Check contrast in both themes with the DevTools color picker or an
   equivalent tool.

In component tests, query by role and accessible name
(`getByRole("button", { name: "Save" })`). A test that can't find the
control that way has found an accessibility bug.
