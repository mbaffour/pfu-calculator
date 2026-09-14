# Changelog

All notable changes to this project are documented here.

## 1.2.0 — 2026-09

Implements the remaining fixes authorised from the 2026-09 audit (see
`AUDIT-2026-09.md`): accessibility, and a stale cross-repo comment.

### Fixed

- **PFU-7 (P2):** every input now has an associated label. Session-level
  settings (experiment name/date, dilution factor, count windows, default
  volume) get a real `<label for>`; the Plate/Spot and Quick-table/Replicates
  toggles are grouped with `role="group"` and expose `aria-pressed`; the
  per-row inputs in the Quick table and Replicates table (plaques, dilution
  exponent, volume, TNTC/Excl checkboxes) get a descriptive `aria-label`
  naming the field and the sample/replicate it belongs to, since a visible
  `<label>` isn't practical in a dense table row. All three data tables
  (Quick table, Replicates table, Summary table) now have a `<thead>` with
  `scope="col"` on every header cell. Icon-only action buttons ("✕" to
  delete a sample/replicate) get an `aria-label` matching their `title`. The
  toast and the summary panel are marked `aria-live="polite"` so async
  updates are announced.
- **PFU-8 (P3):** the comment above `pfuOf()` claimed it was
  "character-identical" to `titerFromPlaques()` in Dilution Designer. That
  tool takes one pooled dilution factor and a volume in **mL**, not a
  factor+step pair and **µL** — never code-identical, only equivalent in
  the underlying arithmetic. The comment now says so, and calls out that a
  fix landing in only one tool can leave the interfaces out of sync even
  when the math agrees. The claim of identity with `cfuOf()` in the CFU
  Calculator (same function body, `colonies` instead of `plaques`) is
  accurate and kept.

### Also changed

- Bumped `<meta name="app-version">` from 1.1.0 to 1.2.0.

## 1.1.0 — 2026-09

Implements audit findings PFU-1, PFU-2, PFU-3, PFU-4, PFU-5, PFU-9, PFU-10,
PFU-11 (see `AUDIT-2026-09.md`).

### Fixed

- **PFU-1 (P1):** a genuine zero-plaque replicate is no longer dropped from
  the mean. `pfuStats`/`sampleCalc` now keep zero-count replicates in the
  denominator; a sample is only reported as a detection limit when *every*
  usable replicate is zero, not when some are.
- **PFU-2 (P2):** an SD of exactly 0 (e.g. two replicates with identical
  counts) is now tested with `isFinite()` instead of `>0`, so it renders and
  exports as `0` rather than a blank/"—" cell.
- **PFU-3 (P2):** the countable window is no longer a hardcoded, uncited
  30–300 (the colony-count convention) silently applied to plaques. It now
  defaults to 20–200 for a full plate and 3–30 for a spot — the plaque-count
  convention — is editable in the settings bar, and is labelled "conventional
  range (adjust as needed)."
- **PFU-4 (P2):** the countable window is now looked up per replicate, by
  that replicate's own mode (plate or spot), instead of one session-wide
  mode. Each replicate carries its own mode, settable per row in both the
  Quick table and the Replicates view, so a sheet mixing full plates and
  spot assays flags every row against the right window.
- **PFU-5 (P2):** the dilution column header now renders from the actual
  configured factor instead of hardcoding "10^-k". Dilution entry accepts
  `-6`, `1e-6`, `10^-6`, and `1000000` as equivalent ways to specify the
  same exponent, validated against the configured factor; invalid values are
  rejected with a message instead of being silently clamped to 0 ("neat").
- **PFU-9 (P3):** a non-numeric or comma-decimal plaque count ("abc", "1,5")
  is now rejected with a message instead of silently coercing to 0, which
  used to fabricate a false detection-limit result.
- **PFU-10 (P3):** removed the dead, unreachable `defSample()`.
- **PFU-11 (P3):** the hand-rolled ZIP writer now encodes a real DOS
  date/time in local file headers and the central directory, instead of
  writing zeros (which decoded to the invalid date 1980-00-00).

### Also added

- `LICENSE` (MIT) — PFU-6.
- `tests/lib.mjs` + `tests/run.mjs`: a node test harness that loads the real
  code out of `index.html` (via `vm`) and checks it against hand-worked
  values, per the audit's own examples plus new vectors for each fix above.
- Saved-session migration: sessions from before this change get `S.window`
  defaulted, and replicates without a `mode` inherit the old session-wide
  mode.

### Deferred / won't-fix

See `AUDIT-2026-09.md` for the full disposition of every finding, including
the ones marked deferred with reasons.
