# 007 - Live results panel in the PCB editor (layout checks and Monte Carlo while placing)

- Status: blocked
- Difficulty: hard (thin wxWidgets panel inside the fork; reads a local stream; licence boundary to Studio and MSpice)
- Task: none
- Requested by: Henry
- Locked by: none
- Base: mspice-eda/10.0-dev
- Branch: ticket/007-live-results-panel
- Merge into: mspice-eda/10.0-dev
- Needs: eda#004 (event channel on `mspice-eda/10.0-dev`), MSpice#113 (`mspice live` stream on MSpice `dev`)
- Related: studio#022 (same data in Studio), MSpice#112
- Decision: none
- Version impact: Y

## Goal

While placing parts in KiCad, Henry shall see the live results of MSpice
(decoupling, crossings, Kelvin, Monte Carlo yield) next to the board,
without switching to Studio.

## Requirements

- R1: Dockable panel "MSpice live" in pcbnew, off by default; menu entry
  starts `mspice live <board> --live tcp:127.0.0.1:<port>` as a separate
  process (no MSpice or Studio code linked, licence boundary) and reads the
  stream.
- R2: Shows per check a one-line summary and the worst items; Monte Carlo
  yield and the histogram of one chosen measurement (simple bar drawing).
- R3: Click on an item selects and zooms to the footprint on the board.
- R4: Panel never blocks the editor: stream reading on a worker thread;
  stuck stream does not freeze pcbnew.
- R5: Every changed KiCad file has a row in `mspice-eda/PATCHES.md`.

## Edge cases and errors

- `mspice` not found: panel text `MSpice not found; set the path in Preferences > MSpice`.
- Stream ends: panel text `live stream ended: <reason>`, last state visible.

## Affected areas

- pcbnew panel code (new files), preferences page, `mspice-eda/PATCHES.md`, `mspice-eda/CHANGELOG.md`.

## Out of scope

- Studio view (studio#022). Running checks inside KiCad.

## Decisions and assumptions

- 2026-12-11: Separate process plus local stream keeps GPL (fork) and Commons Clause (MSpice) apart, as in the product plan.
