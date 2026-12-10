# code-line-style

A Quarto extension that applies **named visual treatments** to regions of
code blocks — lines, columns, or regex tokens — optionally stepped through
reveal.js fragments. Diff is a built-in preset; custom styles are one
cell-option away.

## Install

```bash
quarto add EmilHvitfeldt/quarto-code-line-style
```

## Use

```yaml
---
format: revealjs
filters:
  - code-line-style
---
```

Works with any HTML-family format — `revealjs`, `html`, etc.

```` markdown
```{.r code-line-style="add:2-3, rem:5"}
df |>
  filter(cyl == 6) |>
  group_by(gear) |>
  summarise(m = mean(mpg)) |>
  arrange(desc(m))
```
````

## Examples

The [overview deck](index.html) links into focused example decks under
[`examples/`](examples/). Each demonstrates one concept end-to-end:

- **diff** — the 5 built-in styles (add / rem / chg / note / hi)
- **emphasis** — focus / dim / strong
- **custom-styles** — define your own styles inline
- **transitions** — timing, named modes, presence (enter / exit)
- **annotations** — margin labels on a leader line
- **follow** — drive the steps from other fragments on the slide
- **html-format** — non-revealjs output

For token / regex highlighting inside a line, use
[flourish](https://github.com/kbodwin/flourish) — code-line-style stays
line-oriented.

## Spec cheatsheet

**Compact attribute (static blocks):**

```
{.r code-line-style="add:2-3, rem:5"}                # static
{.r code-line-style="|hi:2|rem:3,add:4-7|hi:8"}      # progressive
{.r code-line-style="|hi:2|hi:3" code-line-style-follow="li.fragment"}  # follows bullets
```

**YAML cell option (executable cells):**

```yaml
#| code-line-style:
#|   preset: emphasis
#|   styles:
#|     warn: { bg: "#fff3bf", gutter: "#f08c00", marker: "!" }
#|   transition: { duration: 400, mode: slide }
#|   steps:
#|     - focus: 3
#|     - warn: { line: 4, label: "this one" }
```

## Following other fragments

By default a progressive block adds its own fragments, so reveal.js plays
all of its steps before or after the other fragments on the slide. To keep
the code in step with something else, such as bullets in the next column,
give `code-line-style-follow` a CSS selector. Step N is then shown when N of
the matching fragments on the same slide are visible, and the block adds no
fragments of its own.

```` markdown
:::: {.columns}
::: {.column}
```{.r code-line-style="|focus:2|focus:3" code-line-style-follow="li.fragment"}
df |>
  filter(cyl == 6) |>
  group_by(gear)
```
:::
::: {.column}
::: {.incremental}
- Keep the 6-cylinder cars
- Group them by gear
:::
:::
::::
````

- Start the spec with an empty step (`|focus:2|...`) so nothing is styled
  before the first fragment appears.
- Quarto drops the `.incremental` wrapper from its output, so select the
  list items themselves (`li.fragment`). If the slide has other fragments,
  give the ones to follow a class (`::: {.fragment .code-step}`) and select
  that instead.
- In the YAML cell option, use `follow: "li.fragment"`.
- Outside revealjs the attribute is ignored and `code-line-style-static`
  applies as usual.

## Works with fragment-toggle

[fragment-toggle](https://github.com/bergam0t/quarto-fragment-toggle) lets a
reader switch a deck's steps (fragments) off, so every slide shows complete.
While steps are off, a multi-step block shows **every step merged**, the same
as `code-line-style-static="merged"`. This includes blocks that use
`code-line-style-follow`. To show the last step instead, set
`code-line-style-static="last"` on the block.

Blocks that use presence styles (enter or exit, such as `add` and `rem`) show
their **last step** instead, because those styles describe changes over time:
merging them would hide lines that the slide ends up showing. To merge them
anyway, set `code-line-style-static="merged"`.

When steps are switched back on, the current slide stays complete, so its
blocks show their last step, and other slides step from the start again.
Reveal's own `?fragments=false` URL parameter gives the same view without
fragment-toggle installed.

## Concepts

- **Style** — name → CSS class (preset) or inline primitives (`bg`, `fg`,
  `gutter`, `opacity`, `weight`, `marker`, `duration`, `easing`).
- **Region** — `at: 2-3`, `at: { line, match }`, `at: { line, cols }`,
  or short keys: `add: 2-3`.
- **Step** — top-level list = reveal.js fragments. Single object = static.

## Accessibility

- All transitions wrap `@media (prefers-reduced-motion: reduce)`.
- Every style ships a gutter `marker` character so colorblind / monochrome
  viewers can still read the decoration.
- Step labels are announced via an `aria-live` region.

## Debugging

Append `?cls-debug=1` to any rendered URL to surface inline error banners
above blocks with malformed specs, unknown style names, or out-of-range
line numbers.
