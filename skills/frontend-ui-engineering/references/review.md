# Reviewing UI

A scored review of a surface or a UI diff against this skill. It is a
read-only assessment: propose fixes, don't restructure. It complements a
correctness review; logic bugs belong there, not here.

## Dimensions

Check each. Record `file:line`, severity and the fix.

1. **Design-system boundary.** For any diff inside the design system: no
   business logic (fetching, product types, flags, analytics, routing,
   i18n, persistence), no import outside its own files and declared
   dependencies, no global listeners, copy and app state as props, a
   behaviour test, a showcase entry and docs for a new component, every
   consumer updated for a breaking change. Business logic or a forbidden
   import is **P1**; a missing test, showcase entry or docs row is **P2**.
2. **Component reuse.** Uses design-system parts instead of re-implementing
   a button, input, dialog or menu. A basic part built in the app, a copied
   design-system component, or a design-system part restyled from app CSS
   or through a class-overriding wrapper is **P1**. The fix is a variant or
   a new primitive in the design system.
3. **Tokens.** No raw hex, `oklch()`, palette class or arbitrary size where
   a token exists. Every surface reads in light and dark. A hardcoded color
   is **P1**; unreadable in one theme is **P0**.
4. **Accessibility** ([accessibility.md](accessibility.md)). A control with
   no accessible name, or one that can't be reached or used from the
   keyboard, is **P0**. A clickable `div`, a missing focus ring, focus not
   returned after an overlay closes, or failing contrast is **P1**. A
   missing state attribute or a small touch target is **P2**.
5. **Performance** ([performance.md](performance.md)). Layout reads in
   render or per-frame handlers, or a `scroll`/`resize` listener that
   measures, is **P1**. A visible layout shift is **P1**. A long list that
   isn't virtualized, or WebGL or canvas on a hot path, is **P1**. Component
   layout by viewport breakpoints, an `isMobile` hook or a measured width is
   **P2**. Hooks that render too often are **P2**.
6. **Profiling evidence** ([profiling.md](profiling.md)). A diff that should
   have been profiled and whose PR records no profile is **P2**.
7. **Motion** ([motion.md](motion.md)), gate first. A JavaScript animation,
   `requestAnimationFrame` loop or per-frame `setState` for something CSS
   can do is **P1**, and so is any animation code in the design system
   beyond CSS. Motion that fails the frequency gate, animating layout
   properties on list rows, `transition: all`, or ignored reduced motion is
   **P2**. A curve or duration slightly off the tables is **P3**. Feel
   can't be scored from code; say which findings need a real device.
8. **Cross-browser** ([cross-browser.md](cross-browser.md)). Something that
   breaks in Safari or Firefox is **P0**. A feature past "widely available"
   without a working fallback, `100vh`, scrollbar styling that is
   WebKit-only, or a hover-only affordance is **P2**. Layout, scroll, focus
   or input changes the PR says were not walked in WebKit and Firefox are
   **P2**.
9. **RTL** ([i18n-rtl.md](i18n-rtl.md)). Physical properties where logical
   ones belong, a region pinned to `dir="ltr"`, `rtl:` counter-hacks,
   direction glyphs that don't mirror. A string that reverses, loses its
   letter joining, or truncates at its start is **P0**.
10. **i18n.** A hardcoded user-facing string, or a sentence glued from
    fragments, is **P0** in a localized product. A plural chosen with
    `=== 1`, or a date or number formatted without explicit options, is
    **P2**.
11. **States.** Loading, empty and error present; overflow handled; feedback
    through a toast. A spinner where a skeleton would reserve the space is
    **P2**. A red validation state on an action that could simply have been
    disabled is **P2**.
12. **Hydration.** Browser-only values read in render, or a server and
    client first render that differ, is **P1**.
13. **Replacement fidelity.** When the diff replaces an existing surface,
    compare it with what it replaces: row geometry (padding, radius,
    borders, whether rows join or sit apart), heading size and weight, and
    the gaps between heading, body and actions. An unexplained divergence
    is **P2**, and **P1** when one control renders two ways depending on
    its variant.

### Why replacement fidelity is its own dimension

Every value can be a legal design-system value and the surface can still be
wrong. A component copied from a public kit ships its own density, such as
roomy rounded cards with a large semibold heading. All of it is on-grid and
on-scale, none of it is flagged by the token checks, and none of it matches
the joined, compact list it just replaced. Two habits catch it:

- **Retuning a vendored component is two passes: tokens and density.**
  After the color pass, ask the same question of padding, radius, gap and
  border joining.
- **Read the before and after screenshots as a comparison, side by side**,
  not as proof that the change was made.

## Severity

- **P0**: broken, inaccessible, or wrong in a supported mode: unreadable in
  a theme, broken under RTL or in a supported browser, an untranslated
  string, no keyboard path, no accessible name.
- **P1**: a clear rule violation: business logic in the design system, a
  design-system part restyled from outside, a hardcoded color, a
  re-implemented component, a JavaScript animation CSS could do, a
  measuring scroll or resize listener, a visible layout shift.
- **P2**: an inconsistency or a missing non-critical piece: an empty state
  absent, spacing off the grid, a missing profile in the PR.
- **P3**: a nit or refinement.

## Output

A scored report: overall pass or fail, the count by severity, then a ranked
list of findings as `file:line — severity — issue — fix`. Lead with P0 and
P1. If the surface is clean, say so in one line.
