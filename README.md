# frontend-ui-engineering

An [Agent Skill](https://agentskills.io) that teaches coding agents how to
build web UI that renders steadily, never jumps, works from a keyboard and
a screen reader, and behaves the same in every browser. It also tells the
agent how to **prove** it: what to record in DevTools before opening a PR.

It is written for React and CSS (Tailwind in examples), and most of it holds
for any framework.

## What it enforces

13 rules the agent treats as gates. A diff that breaks one is not done:

1. Design-system components are dumb: props in, callbacks out.
2. The design system imports nothing from the app.
3. UI is built from the design system. Missing primitives go into it first;
   business components are composed in the app.
4. Motion is CSS. JavaScript animation is the last resort.
5. Works in current Chrome, Edge, Firefox and Safari.
6. Accessible: WCAG 2.2 AA.
7. Size and visibility come from `ResizeObserver` and
   `IntersectionObserver`, never from measuring `scroll`/`resize` handlers.
8. Components lay out with container queries.
9. Profiled before the PR: no forced reflows, no layout shifts, no wasted
   renders.
10. Design tokens only, in every theme.
11. RTL and i18n ready.
12. Loading, empty and error states are designed.
13. Hot paths stay light: virtualized lists, no WebGL or canvas where
    people spend their day.

## What's inside

```
skills/frontend-ui-engineering/
├── SKILL.md                    rules, working principles, definition of done
└── references/
    ├── performance.md          CSS over JS, container queries, observers, layout
    │                           thrashing, layout shifts, long lists, SSR hydration,
    │                           React re-render discipline
    ├── profiling.md            step-by-step DevTools, Rendering and React Profiler
    │                           checks, PerformanceObserver snippets, what to put in the PR
    ├── motion.md               frequency gate, tool ladder, properties, curves,
    │                           durations, springs, reduced motion
    ├── accessibility.md        WCAG 2.2 AA in practice, and how to check it
    ├── cross-browser.md        Baseline policy, known Safari/Firefox traps, verification
    ├── i18n-rtl.md             logical CSS, mixed-direction text, truncation,
    │                           Intl numbers, dates and plurals
    ├── components.md           design-system boundary, where a component goes,
    │                           building a primitive, public API
    └── review.md               scored P0–P3 UI review
```

The repository is also a plugin: `.claude-plugin/` holds the Claude Code
manifests, and the root `plugin.json` follows the open Agent Plugins format.

Only `SKILL.md` loads when the skill fires (about 2k tokens). The agent
opens a reference file when the work touches that area.

## Install

**Claude Code, as a plugin**

```
/plugin marketplace add 0xka13b/frontend-ui-engineering
/plugin install frontend-ui-engineering@0xka13b-skills
```

**Any agent that supports Agent Skills**, with the
[skills CLI](https://skills.sh):

```
npx skills add https://github.com/0xka13b/frontend-ui-engineering
```

**By hand**: copy `skills/frontend-ui-engineering/` into your agent's skills
folder, for example `~/.claude/skills/` (Claude Code, all projects),
`.claude/skills/` (Claude Code, one project) or `.agents/skills/` (agents
that read the shared folder).

## Use

The skill fires on its own when the agent builds, changes or reviews UI.
You can also ask for it directly: "use frontend-ui-engineering to review
this page", or "profile this change the way frontend-ui-engineering says".

## Make it yours

The rules are deliberately opinionated. Fork the repo and edit
`SKILL.md` to match your project: your browser support list, your design
system's name, your i18n library, your token names. Where the skill and a
project's own rules disagree, the skill tells the agent to follow the
project.

## Credits

The motion guidance draws on Emil Kowalski's animation skills (MIT), and
the review format on the impeccable skill family (Apache-2.0). See
[THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).

## License

[MIT](LICENSE). The skill collects no data: see [PRIVACY.md](PRIVACY.md).
