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

### MRD/001 — the doorway

A mobile repair shop entrance, compiled as a single page. The visitor stands in the doorway looking towards the till desk, the workshop behind it. A Tesla-like host, Geani, stands by the desk with a "Hi 🎙️" button in his chest. Pressing it speaks his greeting; when the phrase finishes, the page requests microphone access and reports whether the visitor's microphone works. Once the microphone is enabled, Geani asks his first question — "Do you need to fix or an upgrade?" — and the exchange runs ASK → LISTEN → ANSWER → RESPOND, with recognition behind a single seam so a simulated recogniser can later be swapped for a real one without changing the states. A "fix" answer starts a quest: device (Android, iPhone, other) → fault → a two-speed quote (£40 in 2 days, or £60 right away) → booked in. The quest closes with the first cross-sell: a map and a prebooked-taxi button, its booking behind the same kind of seam. Motion controls follow one rule: left–right movement is normal, up–down movement is throttled and capped.
