# pq.compiler

Compilers that derive addressable URL spaces from a source page or plan.

Each compiler takes a source and produces outputs carried entirely in URLs, under fixed budgets: at most 200 characters per URL segment, and a conserved budget of 600 across the `he`, `bo` and `fo` segments. Nothing large is stored. The output is the result of a small calculation over the source — archetype, origin, scale — so any output can be regenerated from its parameters.

## Layout

- `Compilers/t/NNN/` — numbered, self-contained tests. Each test holds its source artefact and states what it derives.
- `LICENSE`, `OVERVIEW.md` — repository root.

## Tests

### t/001 — garage grid slices

Input: a 3D garage page.
Output: a 3×3 locating grid over the page. Each cell derives its own slice URL by geometry — transform origin at the cell centre, scale as the zoom (×1.5, ×2, ×3, ×4.5) — and a button loads the selected slice into a stage iframe: an iframe within an iframe. Every derived URL stays within the segment and total budgets, and each one fits inside a single QR code.
