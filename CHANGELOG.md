# Changelog

All notable changes to this project are documented here.

## 1.3.2 — 2026-12

Loop-2026-12 review round 3 (finding ids CAL-V2-nn and CAL-V1-nn, from the checks
of 1.3.1 and 1.3.0; CAL-R3-01 was numbered by the fixer; CAL-V3-nn come from the
check of 1.3.2 itself). The twin repo carries the identical change.

Numbers change: only in what a new row starts with, after an entry that does not
change a setting.

- Volume, after a Default vol retyped unchanged (for example "100.0" when it is
  already 100). With the previous row at 10 µL, the new row is now 10 µL like it,
  where 1.3.1 gave 100 µL: 55 plaques at 10⁻⁶ in that row read 5.50×10⁹, not
  5.50×10⁸.
- Counting mode, after a press on the Plate or Spot chip already selected. The
  new row now takes the previous row's mode, where 1.3.1 gave it the selected one,
  so its exported mode and flag can differ. After a 5 µL Spot row, with Plate
  selected, a new row with 15 plaques is exported as spot with no flag, where
  1.3.1 gave plate, "low". The titer is 3.00×10⁸ in both.

No formula, statistic, window or default changes, no export column is added or
removed, and saved data loads as before.

### Fixed

- **Text typed into the next box is no longer overwritten (P2, introduced in
  1.3.1).** A key pressed before the held redraw had run could be wiped by it:
  typing 7 then 3 could store 3, with no message. (CAL-V2-01)
- **A key pressed while the mouse button is down no longer drops the press (P3,
  since 1.3.0; the 1.3.1 fix did not cover it).** The page redrew under the pointer, so "Add sample",
  a mode chip or the Excl box could move away. A key now ends the wait for the
  button only once the press is over a second old (a mouse-up that never came).
  (CAL-R3-01)
- **Undo survives a later message (P3).** If pressing Undo also committed a
  refused entry, the message replaced the button and the row could not be
  restored. The message now appears on its own line above Undo. While Undo is on
  offer the whole box takes the pointer, as before, so a press on the message
  cannot reach a control hidden under it. (CAL-V2-02, CAL-V3-01)
- **A faded Undo button can no longer be focused or pressed (P3).** (CAL-V1-05)
- **A setting that does not change no longer changes the next row (P3).** Pressing
  the mode already selected, or retyping the same Default vol, made the next new
  row take the default instead of inheriting the previous row. (CAL-V1-07)
- **The Summary row stays short at phone width (P3).** A long note stacked one word
  per line. The table still scrolls sideways inside its card. (CAL-V1-06)
- **An empty count box given `40e` is blanked (P3).** 1.3.1 did this only for a box
  that already held a count. (CAL-V1-03)

## 1.3.1 — 2026-12

Loop-2026-12 review round 2 (finding ids CAL-V1-nn, from the check of 1.3.0).
No computed value, default or export column changes. The twin repo carries the
identical change.

### Fixed

- **A press right after typing is no longer lost (P1).** Leaving a box redrew the
  page while the mouse button was still down, so whatever was under the pointer
  could move away (a flag appears, a column widens): at phone width the first
  press on "Add sample" did nothing, and at wider screens the same happened to
  delete buttons, mode chips, "+ Replicate" and the Excl box. The value is stored
  at once; the redraw now waits for the button to come up. (CAL-V1-01)
- **Enter on a delete button deletes one row (P2).** A second or held Enter deleted
  the row that moved up. Focus now goes to that row, where Enter does nothing and
  Tab carries on. (CAL-V1-02)
- **Boxes show what is stored (P2).** A dilution typed as `-6` or `1e-6`, a cleared
  sample name, or a filled count box left as `40e` stayed on screen after the box lost focus.
  (CAL-V1-03)
- **The "ambiguous dilution" message only suggests entries that are accepted (P2).**
  It could suggest `1e-100` or `1e-16` (factor 2), which were then refused. Which
  entries are accepted has not changed. (CAL-V1-04)

## 1.3.0 — 2026-12

Loop-2026-12 review round 1 (finding ids CAL-R1-nn; see `LOOP-2026-12.md`). The
twin repo carries the identical change.

### Numbers change

- **Numbers change: the raw export's titer cell for a replicate that scored zero
  is now 0 (was blank).** Example: 50 / 0 / 60 colonies at 10⁻⁶, 100 µL exports
  5.0e8, 0, 6.0e8 (was 5.0e8, blank, 6.0e8), so `AVERAGE` of the raw column is
  3.667e8 like the Summary mean (was 5.5e8, +50 %). Nothing on screen changes.
  (CAL-R1-02)
- **Numbers change: dilution entries that were accepted and gave a titer from an
  implausible exponent are now refused.** An exponent above 20 (e.g. `100` gave
  5.50×10¹⁰² for 55 colonies; with factor 5, `625` gave k=625), and the two-/
  three-digit integers that are a whole power of the factor (`10`, `100` at
  factor 10; `25`, `625` at factor 5), which were read as exponents 10, 100, 25,
  625 although they are also valid folds. Exponents 13–20 are accepted with a
  warning. Every plausible entry that parsed before gives the same exponent as
  before (`6`, `-6`, `1e-6`, `10^-6`, `1000000`, and `11`/`12`). (CAL-R1-04)
- **Numbers change: volume, dilution factor and count are no longer silently
  changed.** A volume of 0.5 µL now computes as 0.5 µL (was stored as 1 µL, so
  the titer was half the true value: 12 colonies at 10⁻³ gives 2.40×10⁷, was
  1.20×10⁷); 0, a negative or non-numeric volume is refused (was 1 µL). A
  dilution factor of 3.16 is used as typed (was rounded to 3: 40 colonies at
  k=2, 100 µL gives 3994.24, was 3600) and 1.5 is used as 1.5 (was 2); 0, 1,
  empty or non-numeric is refused (was 10 or 2). A count of 12.7 is refused
  (was rounded to 13). (CAL-R1-07)

### Fixed

- **Focus and clicks survive an edit (P1).** Every edit rebuilt the page, so Tab
  after typing a count landed on the page body and a click on a button right
  after an edit was swallowed. The page is now patched in place. (CAL-R1-01;
  a press could still be lost where the redraw moved things, fixed in 1.3.1.)
- **Default vol and New replicate mode reach the rows (P1).** They update empty
  rows still on the old default and the next row you add; a row with a count is
  never changed. (CAL-R1-03)
- **Phone width (P2).** The page no longer scrolls sideways at 390 px, and the
  quick table and Replicates tables stack so the titer sits beside the count.
  (CAL-R1-05, CAL-R1-06)
- **Excel export.** A control character in a sample name no longer makes the
  .xlsx unreadable. (CAL-R1-08)
- **Statistics are defined where shown (P2).** Summary table prints what n, SD
  and CV% are; a sample with replicates at different dilutions gets a note; the
  Summary export gains `window_plate_min/max`, `window_spot_min/max`, `sd_type`
  and `app_version` columns at the end. (CAL-R1-10)
- **Spot row at a plate volume** shows a "spot at N µL?" flag. (CAL-R1-11)
- **Saved data that cannot be read** (a sample without replicates, non-numeric
  fields) no longer blanks the page. (CAL-R1-13)
- **Undo** for delete sample / replicate. (CAL-R1-15)
- **Display.** `sci()` no longer prints `10.0×10⁸` (999600000 shows 1.00×10⁹; 9996
  shows 1.00×10⁴, was 10000); CSV downloads carry a UTF-8 BOM. (CAL-R1-16)
- **Count window** min above max is refused; dark-mode primary buttons and
  muted text meet WCAG AA contrast. (CAL-R1-17)

### Tests

- `tests/run.mjs` 23 → 57 tests; `tests/twin-check.mjs` now compares 51 items
  (exports, render, handlers, constants, CSS), takes `TWIN_DIR`, fails under
  `CI=1` when the sibling is missing; new `tests/ui.mjs` (Playwright). (CAL-R1-12)
- Two existing tests were changed on purpose: `parseCount('12.6')` is now an
  error (was 13), and the spot-window test uses a 10 µL spot volume (a 100 µL
  spot row now carries the new flag).

### Deferred

- CAL-R1-14 (an optional pooled titer for dilution series) is the owner's call.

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
