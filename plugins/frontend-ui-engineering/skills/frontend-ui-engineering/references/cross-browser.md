# Cross-browser

Unless the project says otherwise, the UI runs in current Chrome, Edge,
Firefox and Safari on macOS, Windows, iPadOS, iOS and Android. Safari is
usually the strictest. Code that only ever runs in one engine (an Electron
shell, an in-app webview) may use what that engine ships, but scope it
there, for example under a `html[data-desktop]` marker, so it never leaks
into the web build.

## Features

- Use what MDN and web.dev mark **Baseline "widely available"**.
- A newer feature gets a fallback that still works: an `@supports` block in
  CSS, or a feature check in JavaScript (`"anchorName" in
  document.documentElement.style`, `typeof Intl.Segmenter === "function"`).
  If there is no working fallback, don't use it.
- Some features are safe as progressive enhancement because their absence
  only removes polish: `content-visibility`, `scrollbar-gutter`,
  `@starting-style`, View Transitions, `interpolate-size`. Make sure the
  page is correct without them.
- Check before you reach for things like CSS anchor positioning,
  scroll-driven animations (`animation-timeline`), `field-sizing`,
  `text-box`, `overflow-anchor` or the Popover API's newer modes.

## Known traps

- **Viewport height** is `dvh`, `svh` or `lvh`, never `100vh`, which is
  wrong under mobile browser bars.
- **iOS Safari zooms the page** when a text field under 16 px gets focus.
  Use 16 px text in fields on small screens (`text-base md:text-sm`).
- **Scrollbars** use the standard `scrollbar-width` and `scrollbar-color`.
  `::-webkit-scrollbar` is an addition, never the only styling.
- **Hover exists only on fine pointers.** Guard hover styles with
  `@media (hover: hover)`. Nothing a touch user needs lives in hover alone.
- **Native form controls** (date, time, select, range, file) look and behave
  differently per engine. Use the design system's components, or style
  them knowingly.
- **Smooth scrolling, `scrollIntoView` options and focus on click** behave
  differently in Safari (a clicked button does not take focus on macOS
  Safari). Don't build logic on them.
- **Safe areas** on notched devices: `env(safe-area-inset-*)` with
  `viewport-fit=cover` on fixed headers, footers and bottom sheets.
- **The virtual keyboard** resizes the visual viewport, not the layout
  viewport, on iOS. A bottom-pinned composer needs `visualViewport` or
  `interactive-widget=resizes-content` where supported.
- **`position: sticky`** breaks inside an ancestor with `overflow: hidden`.
  Use `overflow: clip` on the ancestor instead.
- **Date parsing**: `new Date("2026-01-02 10:00")` is not portable. Parse
  ISO 8601 with a `T` and an offset, or use a date library.
- **Locale-dependent output** (`toLocaleString`, `Intl` defaults) differs by
  engine and OS. Pass explicit options ([i18n-rtl.md](i18n-rtl.md)).

## Verify

A change to layout, scrolling, focus or text input, or one that uses a CSS
or DOM feature newer than "widely available", is walked in WebKit and
Firefox too:

- Safari on a Mac, or Playwright's `webkit` and `firefox` projects;
- at desktop width and at a phone size such as 390 × 844;
- on a real iPhone for anything involving the virtual keyboard, safe areas
  or touch gestures, because the simulator and Playwright's WebKit miss
  some of that.

The PR says which engines were checked.
