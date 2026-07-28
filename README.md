# The Triangle Web

A single drop-in stylesheet (`vercel.css`) that makes raw semantic HTML look like a Vercel/Geist interface by default — same spirit as [the-monospace-web](https://owickstrom.github.io/the-monospace-web/), but vercelified: headings, tables, forms, buttons, and code already look right without adding a single class.

## Usage

```html
<link rel="stylesheet" href="vercel.css">
```

That's it. No JS, no build step, no bundled fonts. `h1`–`h6`, `p`, `a`, `ul`/`ol`, `table`, `button`, `input`, `code`/`pre`, `blockquote`, `details` — all styled from the Geist token set (colors, typography scale, spacing, radius, shadows, motion).

Open `index.html` for the full manifesto page (the-monospace-web-style sections, written up), or `demo.html` for a bare component kitchen sink.

## What it covers (v1)

- Full Geist light-theme color palette as `--vc-color-*` custom properties (neutrals, alphas, and the 7 accent scales).
- Typography, spacing, radius, elevation, and motion tokens as CSS variables.
- Every content-bearing HTML element with a visible default look:
  - **Text**: `h1`–`h6`, `p`, `blockquote`, `pre`/`code`, `hr`, `ul`/`ol`/`li`, `dl`/`dt`/`dd`, `address`.
  - **Inline semantics**: `a`, `strong`/`b`, `em`/`i`, `small`, `abbr`, `cite`, `dfn`, `var`, `kbd`, `mark`, `samp`, `q`, `s`/`del`, `ins`/`u`, `sub`/`sup`, `time`/`data`.
  - **Tables**: `table`, `caption`, `thead`/`tbody`/`tfoot`, `th`/`td`.
  - **Forms**: `input` (text, email, radio, checkbox, range, color, file), `textarea`, `select`, `button`, `label`, `fieldset`/`legend`, `progress`, `meter`, `output`.
  - **Interactive**: `details`/`summary`, `dialog` (+ `::backdrop`) — light-dismiss via `closedby="any"`, zero JS.
  - **Media**: `img`, `video`, `audio`, `figure`/`figcaption`, `iframe`/`embed`/`object`.
- `button[type="submit"]` auto-promotes to the primary (solid) variant — the one important action per view, no class needed.
- Focus-visible ring, selection color, disabled state, `prefers-reduced-motion` support (also turns off `scroll-behavior: smooth`).
- Smooth scrolling on anchor navigation (`html { scroll-behavior: smooth }`) — no JS.
- **Dark mode**, automatic (`prefers-color-scheme: dark`) or forced (`data-theme="dark"` / `data-theme="light"` on `<html>`). See below.
- **Syntax colors** (`--vc-syntax-*` + `.token-comment/keyword/entity/tag/property`) for hand-marking code samples, since there's no bundled tokenizer.
- A handful of optional utility classes for cases raw HTML can't express: `.container`, `.grid`, `.button-primary/secondary/tertiary/error`, `.material-*`, `.rounded-*`, `.vc-grid-bg`/`.vc-grid-frame`.

Elements with no visual rendering to speak of — `script`, `template`, `slot`, `meta`, `base`, `head` — are intentionally left alone, same call the-monospace-web makes.

## Dark mode

Every `--vc-color-*` (plus focus-glow, primary-button-hover, and dialog backdrop) has a `-dark` companion variable, read the same way as everything else: live computed styles on `vercel.com/geist` with its own theme switcher set to dark. Two activation paths, both swapping the same companions:

- **Automatic**: `@media (prefers-color-scheme: dark)` picks it up with zero markup.
- **Manual override**: set `data-theme="dark"` or `data-theme="light"` on `<html>` to force a side regardless of OS preference — see the toggle button in `index.html`'s footer for the two-line JS this takes.

Notable dark-theme-only findings: the 1px border ring flips from a black to a white hairline automatically (it's the same `gray-alpha-*` variable, just redefined), but shadow alpha on the two lightest surface tiers (`material-base`/`material-small`) roughly doubles — black shadows read weaker against a near-black page, confirmed on `/geist/materials` in both themes back to back.

## Verified against the live site

Component sizing, the border-as-box-shadow technique, focus-ring recipes, and the material/elevation naming were cross-checked against `vercel.com/geist` (button, input, materials, colors, typography pages) via devtools computed styles — not just the published token spec. Notably:

- Buttons/inputs run on a 32/36/40px (small/medium/large) scale, not the 32/40/48px implied by the raw component tokens.
- Borders are a `box-shadow: 0 0 0 1px ...` ring, not `border` — real Geist technique, verified on `/geist/input`.
- Focus rings differ by element: buttons/links get a blue accent ring (1px border + 2px gap + 4px blue, verified on `/geist/button`); text inputs get a neutral dark ring instead (verified on `/geist/input`) — no blue.
- Hover transitions use a plain `cubic-bezier(0.4, 0, 0.2, 1)`, not the bouncy overshoot curve from the token spec (that one's reserved for reveal motion).

## What's missing (possible v2)

- **Real Geist fonts.** Currently falls back to system font stacks (`-apple-system`, `ui-monospace`, etc.) so the file has zero network requests. Add an `@font-face` block above `:root` in `vercel.css` to load actual Geist Sans/Mono.
- **The grid aesthetic** (`.vc-grid-bg` / `.vc-grid-frame`) is a CSS approximation of Vercel's animated React grid component — hairlines and static corner crosses, no motion.
- Display-P3 wide-gamut accent variants (the `-p3` oklch values in the source spec) — dropped as a niche progressive enhancement for v1.
- The syntax palette covers 5 token types (comment, keyword, entity, tag, property) — enough for the JSX-ish snippets Geist itself demos, not a full TextMate grammar.
