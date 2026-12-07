# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

A single self-contained page, `index.html`: a client-facing communication and marketing strategy for **Logic Nearshore** (Latin American IT talent for Spanish companies, contracted through a Spanish company). All copy is in Spanish (Spain) and written as a proposal for the client.

There is no build step, package manager, linter or test suite, and no git repo. To preview, open the file in a browser (`start index.html` on Windows). The only external resource is Google Fonts (Plus Jakarta Sans + Inter).

The file appears to have been exported from a Claude Artifact: line 1 is a generic wrapper `<head>`/reset, and the real page starts at `<title>` with the `claude:viewport-fit-sides` meta. The design brief (voice, colours, type, layout) is the comment at the top of the main `<style>` block. Read it before making visual changes.

## Architecture

The prose (headings, leads, static lists, footer sources) is plain HTML. Every interactive or repeated block is **rendered from a data array** in the single `<script>` at the bottom and injected into an empty container by id. To change that content, edit the array, not the markup:

| Array | Section / container | Notes |
|---|---|---|
| `PH`, `M` | Hero roadmap: `#phases`, `#detail`, `#miles` | 6 phases × 2 weeks = 12 weeks. Milestone `w` is a 0-based week offset, placed at `w/12*100%`; milestones with `w>8` flip to right-aligned (`.mile.r`). Week labels come from `start = new Date(2027,0,11)`. |
| `P`, `O` | Posicionamiento: `#pillars`, `#obj` | Pillars grid is 5 columns; changing the count means changing `.pillars` CSS. |
| `T` | Tarifas comparison: `#prof`, `#months` → `#cmpH`, `#cmp`, `#oMonth`, `#oTotal` | Every entry needs `es` (approx. Spain monthly cost: annual gross salary × 1,31 employer contributions ÷ 12) and `src` (where that salary comes from; shown in `#cmpSrc`). Programmers use Manfred, Técnico IT senior uses Payscale (senior sysadmin), Técnico IT mid uses Indeed. The técnico senior price is flagged for review in the "Preguntas abiertas" list, not in the calculator. The client wants this section kept minimal: one source note under the outputs, no other disclaimers. |
| `PE` | Público: `#ptabs`, `#persona` | |
| `CH` | Canales table: `#cfilter`, `#ctable` | Priority values must be `Alta`/`Media`/`Baja`/`No`: they map to `.chip.c-<value>` classes and the filter buttons. |
| `MX` | Contenidos mix bar: `#mix`, `#legend` | Colours are hard-coded hex here; the text colour switch relies on a regex over those hex values. |
| `AD` | Publicidad priorities: `#prio` | |
| `K` | KPIs table: `#kper`, `#ktable` | **Commented out** (section, nav link and script block) until the client has data to set targets; the HTML comment says how to restore it. While hidden, `#pasos` is `band alt` to keep the background alternation. Columns 2 and 3 are the "Meses 1-3" and "Meses 4-6" targets. |
| `S` | Próximos pasos checklist: `#steps` | Checked state is saved in `localStorage['ln-steps']` as **indices**, so reordering or inserting steps scrambles users' saved progress. |

Patterns shared across the script:
- Toggle groups (`.seg` buttons, `.ph` phases) use `aria-pressed` for state and styling, with one delegated click listener on the container and a `show*()` function that re-renders.
- Use `fmt()` for euro amounts. It adds `.` thousands separators by hand because `es-ES` `toLocaleString` doesn't group 4-digit numbers (`1600` would not become `1.600`). `eur()` is unused.
- Tables with class `.stack` collapse into label/value cards under 640px using each `<td>`'s `data-l` attribute, so new cells need `data-l`.
- Nav links (`#nav a`) must match `header[id]`/`section[id]`; an IntersectionObserver highlights the active one.

## Styling conventions

- Theme tokens live on `:root` using `light-dark()`. `[data-theme=light|dark]` forces a theme. A few dark-mode overrides are duplicated for `prefers-color-scheme` and `[data-theme=dark]`; keep both in sync.
- Brand colours: navy `#0B1E39` (dominant), yellow `#F6A821` (accent). Use `--or-ink` for yellow text on light backgrounds (contrast).
- Breakpoints: 900px (pillars), 820px (hero/sim/persona to a single column), 640px (roadmap goes vertical, weeks/milestones hidden, tables stack).

## Content consistency

The same facts appear in several places (prose, data arrays, and the `aria-label` on `#mix`). When one changes, update every occurrence:
- 72 h to present candidates, 15-day trial, 4-24 month contracts, "desde 1.600 €/mes".
- Ad launch weeks: Google Ads week 3, LinkedIn Ads week 5, ChatGPT Ads week 7. These appear in `PH`, `M`, `CH`, `S` and the Publicidad section.
- Content mix percentages (40/25/20/15) in `MX` and the `#mix` `aria-label`.

Don't mention that the talent is Colombian (in copy, ad keywords or website recommendations). The client decided the country of origin isn't a selling point.

Use Spanish (Spain) number formatting in copy: `1.600 €`, `25 %` (space before `%` and `€`).
