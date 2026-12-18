# i18n and right-to-left

Even a product that ships in one language today should be written so a
second language, including a right-to-left one such as Arabic or Hebrew,
is a translation job and not a rewrite.

## Strings

- **Every user-facing string goes through the i18n layer**, with keys in
  every locale file. No hardcoded copy, including `aria-label`, `alt`,
  `title` and placeholder text.
- **No sentences glued from fragments** (`t.a + name + t.b`). Other
  languages order the words differently. Use one key with a placeholder.
- **Assume translations are longer** (German, Finnish) or shorter and
  taller (Arabic, Thai). Layout must not depend on the English length.
- **Design-system components have no i18n of their own.** Every label they
  write themselves (a close button's name, an empty message) is a prop with
  an English default, and the app passes its translations.

## Direction

- **Logical CSS only**: `margin-inline-start`, `padding-inline-end`,
  `inset-inline-start`, `text-align: start`, `border-inline-start`. In
  Tailwind: `ms-*`, `me-*`, `ps-*`, `pe-*`, `start-*`, `end-*`,
  `text-start`, `border-s`. Open side popups on the inline-end side, not
  "right".
- **Never pin a region to `dir="ltr"`**, hardcode a physical side, or add
  `rtl:` counter-hacks to undo a physical class. A physical class is right
  only when it is symmetric (centering) or when a prop names a physical
  edge on purpose.
- **Read direction from context**, not from `document.dir`. Primitive
  libraries such as Base UI and Radix read it from their own direction
  provider, so set that provider from the same source as `<html dir>`.
- **Glyphs that point along the reading direction** (arrows, chevrons,
  back, reply, send) mirror in RTL. Glyphs that depict real objects (a
  clock, a play button, a check mark) don't.
- Tailwind can't see interpolated class names, so write each variant as a
  full literal.

## Mixed-direction text

- **Data that reads left to right is the one `dir="ltr"`.** A phone number,
  email, URL, code, file path or id reads left to right on an RTL page too;
  left to the RTL context, its digit groups and the `+`, `@` or `/` get
  reordered. Put `dir="ltr"` on the element holding that value, never on
  the row or panel around it.
- **Text your product didn't write takes its direction from itself.**
  Titles, messages and names from people or models sit in an element with
  `dir="auto"`. Free-text inputs get `dir="auto"` too, since people in an
  RTL interface often type English.
- **Inside a sentence of the interface's own**, wrap an inserted value in
  `<bdi>` (or, in a plain string, between U+2068 FIRST STRONG ISOLATE and
  U+2069 POP DIRECTIONAL ISOLATE), so a full stop or bracket at its edge
  stays on its side.
- **Truncation: `dir="auto"` goes on the truncating element itself.** The
  ellipsis sits at the end edge of the truncating box's own direction. An
  isolate inside it reorders the letters but cannot move that edge, so an
  English title inheriting RTL loses its start instead of its end. The
  `auto` algorithm also skips text inside `<bdi>` or any descendant with its
  own `dir`, so leave the children without one, or the box finds no text
  and falls back to LTR.

## Keep text whole

- **Arabic letters join only inside one run of inline text.** Never put
  letters in their own `inline-block` or flex boxes. A per-letter
  transform needs those boxes, so animate `opacity` or `filter` instead for
  Arabic.
- **No `letter-spacing` or `text-transform: uppercase` on Arabic** (and
  other connected scripts).
- **Split text by grapheme with `Intl.Segmenter`**, never `split("")`,
  which breaks emoji, flags and combining marks into broken characters.
- **Give scripts with marks vertical room.** Arabic, Thai and Devanagari
  need more line height than Latin; don't clamp them to a tight
  `line-height`.

## Numbers, dates and plurals

- **Format through `Intl`, with explicit options.** `Intl.NumberFormat`,
  `Intl.DateTimeFormat`, `Intl.RelativeTimeFormat`, `Intl.ListFormat`.
- **Pick digits deliberately.** Locale defaults differ by region: some
  Arabic locales use Arabic-Indic digits by default. Request Latin digits
  with the `-u-nu-latn` extension (`ar-u-nu-latn`) when that is the product
  decision.
- **Pick the calendar deliberately.** `Intl.DateTimeFormat("ar-SA")`
  defaults to the Islamic (Umm al-Qura) calendar. Pass `calendar:
  "gregory"` unless that is what you mean. Time zones come from the data
  or the person's setting, never implicitly from the server.
- **Plurals go through `Intl.PluralRules`.** `count === 1 ? one : many` is
  wrong in most languages. Arabic uses all six CLDR categories (zero, one,
  two, few, many, other), and Russian and Polish use one, few, many and
  other.
  Keep keys per category (`key_one`, `key_two`, `key_few`, `key_many`,
  `key_other`) and select with `new Intl.PluralRules(locale).select(n)`.

## Check it

- Switch the interface to an RTL locale and walk the surface: layout
  mirrors, icons that imply direction flip, popups open on the right side.
- Put an English string in the RTL interface and an RTL string in the
  English one, each long enough to truncate, plus an emoji. Each keeps its
  order, its letter joining and its start.
- Check counts at 0, 1, 2, 3, 11 and 100 in a language with rich plurals.
- Check a date in a locale whose default calendar or digits differ.
