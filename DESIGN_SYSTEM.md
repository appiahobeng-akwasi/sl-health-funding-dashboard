# Design system

The dashboard is a single self-contained `index.html` — all CSS, JavaScript, data and fonts are inlined so it runs from `file://`, a static host, or an artifact sandbox with no external requests. This document records the design decisions so future edits stay consistent.

## Intent

An editorial data-publication page, not a SaaS dashboard. It is meant to read like something Renaissance Philanthropy's own team would have produced: serif headlines over hairline rules, generous whitespace, a single warm accent, and numerals treated as the primary visual material. Every earlier iteration that read as "vibe-coded 2025" — soft-shadow cards, colored accent rails, pastel icon chips, rounded corners, punchy Tailwind colors — was deliberately removed.

## Typography

Two families, inlined as base64 `@font-face` (woff2) so no CDN is touched:

- **Newsreader** (serif) — display and all large numerals. Weights 400 / 500, plus 400 italic. Stand-in for Renaissance's proprietary Tobias.
- **Manrope** (sans) — UI, labels, body, table text. Weights 400 / 500 / 600 / 700. Stand-in for their proprietary Plain.

Rules:
- Headlines and stat values are Newsreader, weight 400, tight tracking.
- Section labels / eyebrows are Manrope, uppercase, letter-spaced, small.
- The `$` glyph is a known trap: Newsreader draws it as a stylized double-bar form that doesn't read as a dollar sign. A `dollarize()` pass wraps every `$` in `<span class="cur">` **only** where the computed font is Newsreader, restyling it to Manrope's clean single-bar `$`. Re-run it after any dynamic re-render. **If you swap the serif, re-check the `$` shape.**

## Color

Defined as CSS custom properties on `:root`. Light theme only — a deliberate single-world commitment, not an omission.

| Token | Value | Use |
|---|---|---|
| `--paper` | `#FFFFFF` | page ground |
| `--panel` | `#F7F7F7` | recessed panels |
| `--panel-2` | `#F0F0F0` | secondary fills |
| `--ink` | `#131318` | primary text, rules |
| `--ink-2` | `#4E4E58` | body text |
| `--ink-3` | `#84848F` | captions, sources |
| `--line` / `--line-2` | `#E4E4E7` / `#D6D6DB` | hairline borders |
| `--rule` | `#131318` | heavy section rules |
| `--orange` | `#F87248` | the accent — US-federal / hold / emphasis |
| `--orange-deep` | `#C2502A` | accent text on light |
| `--orange-soft` | `#FDEDE6` | accent tint (hold tier, flags) |
| `--orange-line` | `#F5C9B8` | accent hairline |
| `--grey-soft` / `--ink-soft` | `#EFEFF2` / `#E9E9EC` | neutral chips / tiers |

Coral `#F87248` is the only accent. Spend boldness there and keep everything else quiet: ink for private/mid categories, greys for ambiguous/excluded. There are **no** other hues — semantic states are carried by the orange/ink/grey scale plus weight, not by a rainbow.

## Layout

- Zero border-radius everywhere — sharp corners are part of the brand.
- No drop shadows. Separation is hairline borders and whitespace.
- Fact and people grids are fixed `repeat(3,1fr)` with box-shadow hairlines (not a background-color gap grid, which orphans a grey block when a row is incomplete), collapsing to 2 then 1 column under `900px` / `600px`.
- Six tab panels: **Sierra Leone** (country profile) · **Situation** · **Triage** · **US Exposure** · **Portfolio** · **The Fund**. The `ORDER` array in the script drives the prev/next pager and the "n / 6" counter — update it if tabs change.

## Build

The page is generated from a template, not hand-edited in place:

- `dash_template.html` (kept in the session scratchpad) holds the markup + CSS with `@@FONTFACE@@` and `@@DATA@@` placeholders.
- A splice step injects the base64 font CSS and the `const DATA = {…}` object, producing this `index.html`.
- The regeneration script asserts that withdrawn claims are **absent** from the output before writing (e.g. the pre-correction `~$27M/yr` hold banner, the "maternal-health gap" trigger). Add a new assertion every time a claim is retired — this is the guard against the recurring failure mode where prose gets corrected but a stale number is left behind.

## Data integrity notes

- The hold tier shows a three-step descent (envelope at risk → not restored by the compact → orphaned after the Global Fund commodity base), not a single figure, so the number and the narrative stay in step.
- Where sources conflict (maternal mortality, out-of-pocket share, the population denominator), the page shows the conflict rather than silently picking one figure. Do not "tidy" these into a single number.
