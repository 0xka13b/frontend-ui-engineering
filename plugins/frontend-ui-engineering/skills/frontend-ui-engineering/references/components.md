# Components and the design system

"Design system" here means the project's shared component library: a
package, a folder of primitives, or a published kit. The rules hold
whatever its size, and they are what lets it be reused by other apps or
published on its own later.

## 1. Design-system components are dumb

A design-system component renders what its props say and reports what the
person did. It knows nothing about the product.

- **Allowed:** props in, callbacks out; local UI state (open, hovered, the
  highlighted item) with both a controlled and an uncontrolled form
  (`open` / `defaultOpen` / `onOpenChange`); the behaviour its primitive
  library provides (focus, keyboard, positioning); `data-*` attributes for
  styling.
- **Forbidden:** business logic of any kind. No data fetching, query
  clients or API calls; no product types or domain rules (plans, roles,
  permissions, entities); no feature flags, analytics, routing, auth or
  tenant context; no `localStorage`, cookies or other persistence (report
  the change through a callback and let the app store it); no app hooks,
  providers or stores; no global event listeners.
- **Copy comes in as props.** Every label the component writes itself is a
  prop with an English default. No i18n inside.
- **Theme and direction come from the app** through props or providers the
  app renders. The component keeps no theme or router state.
- **If it needs product knowledge, it doesn't belong there.** Build it in
  the app from design-system parts, and add only the missing
  presentational piece to the design system.

## 2. The design system imports nothing from the app

- Its source imports only its own files and the packages in its
  `dependencies` and `peerDependencies`. Never another internal package,
  never an app, never an app's path alias.
- Something an app and the design system both need (a hook, a helper, a
  type) moves into the design system as a presentational helper, or stays
  in the app and comes in as a prop. It never comes in as an import.
- A new dependency ships to every consumer. Prefer what the primitive
  library, the CSS framework and existing dependencies already give. If one
  is unavoidable, it is small, tree-shakable and free of side effects, and
  the PR says why. Libraries the consumers already have (React, the
  primitive library, the toast library) are `peerDependencies`, so there is
  one copy.
- Enforce it with a lint rule (`no-restricted-imports`, an import boundary
  plugin) or a test that fails on any import outside the allowed list.

## 3. Where a component goes

Before writing a screen, list the parts it needs and look in the design
system. Each part then takes one of three paths.

1. **It exists:** use it. If it needs another look, add a variant or size
   to the design-system component (a `cva` variant, a prop), in its own
   commit. Don't pile classes on at the call site to change what it is.
2. **A basic, presentational part is missing** (it would make sense in any
   product: a field, a chip, a list row, a stepper): add it to the design
   system, in its own commit, before the screen that uses it. Make it dumb
   and self-contained (sections 1 and 2), then build the screen with it.
3. **It is complex, or it carries business logic** (it fetches, knows a
   product type, reads a flag, a permission, the router or i18n): it lives
   in the app, next to the route that uses it or in a shared app folder
   when several routes do. It is composed of design-system parts. Its own
   markup is layout glue (flex, grid, gap, container queries). A reusable
   visual piece it needs is a design-system part, made through path 2.

Never:

- build a primitive inside the app, or copy a design-system component into
  it;
- restyle a design-system component from app CSS (global rules on its
  `[data-slot]` or class names) or through a wrapper that overrides its
  classes. A look that is wrong is fixed in the design system as a variant;
- dress a legacy component up at the call site to look new. Move it over
  instead.

## 4. Building a design-system component

The usual shape in a React and Tailwind kit: an accessible primitive (Base
UI, Radix, React Aria) for behaviour, `cva` for variants, a `data-slot` on
every part, and `className` merged last so a caller's class wins.

```tsx
import { cva, type VariantProps } from "class-variance-authority";
import { cn } from "../lib/cn"; // clsx + tailwind-merge

const chipVariants = cva(
  // Tokens only. Focus ring on :focus-visible. Motion on transform/opacity, motion-safe only.
  "inline-flex items-center gap-1 rounded-md border text-sm transition-colors focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-ring",
  {
    variants: {
      variant: { default: "bg-secondary text-secondary-foreground", outline: "bg-transparent" },
      size: { sm: "h-6 px-2", md: "h-8 px-3" },
    },
    defaultVariants: { variant: "default", size: "md" },
  },
);

type ChipProps = React.ComponentProps<"button"> & VariantProps<typeof chipVariants>;

function Chip({ className, variant, size, ...props }: ChipProps) {
  return <button data-slot="chip" className={cn(chipVariants({ variant, size }), className)} {...props} />;
}

export { Chip, chipVariants };
```

While filling it in:

- **Dumb**: state the app owns comes in as props, in a controlled and an
  uncontrolled form (`value` / `defaultValue` / `onValueChange`). Results go
  out through callbacks.
- **Tokens, not literals.** A missing color becomes a token in every theme
  and both schemes, named for its role (`state-hover`), not its value
  (`gray-5`).
- **Copy as props** with English defaults.
- **RTL**: logical properties only. Direction glyphs can mirror.
- **Layout from the container**: internal responsive layout through
  container queries, never a viewport breakpoint or a measured width.
- **Motion is CSS**: the primitive's data attributes, or a transition on
  `transform` and `opacity` under reduced-motion guards. No animation
  library, no `requestAnimationFrame`.
- **No global listeners and no layout reads.** A size or visibility it
  truly needs comes from one `ResizeObserver` or `IntersectionObserver`,
  disconnected on cleanup.
- **Accessible**: keep the primitive's roles, states and keyboard model; a
  visible focus ring; a name on every icon-only control; AA contrast in
  both schemes; 24 px hit areas, 44 px on coarse pointers.
- **Multi-part components** give each part its own `data-slot` (header,
  body, footer).

In the same commit:

- a colocated test that checks behaviour through roles and names (renders,
  callbacks, keyboard path, accessible name);
- an entry in the showcase (Storybook, a design canvas page) in every
  variant and state, in light and dark;
- a row in the component docs.

## 5. The design system's public API

Treat every export as a published API, because apps import it in hundreds
of files.

- **One entry per module** (`kit/components/button`), no barrel file, no
  top-level side effects. Only CSS is listed in `sideEffects`, so unused
  components tree-shake away.
- **A breaking change** (a renamed or removed prop, export or slot, a
  changed default) updates every consumer in the same PR, or ships as a
  major version, and is listed in the PR description or changelog.
- **The source is the truth.** If styles or tokens are generated, change
  the source and regenerate; never edit generated output by hand.
