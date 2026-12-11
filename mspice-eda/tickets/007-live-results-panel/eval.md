# 007 - Live results panel in the PCB editor - Eval

## Setup

Build of the fork per `mspice-eda/docs/TESTING.md`; MSpice with ticket 113
on PATH; a fake stream server for the GUI-free checks.

## Checks

| # | Req | Kind | Step | Pass when |
|---|---|---|---|---|
| C1 | R1 | positive | open panel on a test board | `mspice live` process started, panel shows summaries |
| C2 | R1 | negative | default settings, fresh profile | panel hidden, no process started |
| C3 | R1 | negative | `mspice` not on PATH and not configured | text `MSpice not found; set the path in Preferences > MSpice` |
| C4 | R2 | positive | fake stream with layout and `mc_stats` lines | summaries and yield equal the stream values |
| C5 | R2 | negative | stream without `mc_stats` | Monte Carlo area shows `no Monte Carlo running` |
| C6 | R3 | positive | click worst decoupling item C5 | C5 selected, view zoomed to it |
| C7 | R4 | positive | fake stream stops sending without closing | editor stays responsive (move a footprint in the test within 100 ms) |
| C8 | R4 | negative | fake stream closes | `live stream ended: ...`, last state visible |
| C9 | R5 | positive | compare changed files with `PATCHES.md` | every changed KiCad file listed |
| C10 | R5 | negative | temp copy of `PATCHES.md` without one row | patch check fails and names the file |
| C11 | R3 | negative | click an item whose footprint was deleted | status text `footprint <ref> not on the board`, no crash |

## Required tests

- `all`

## Done when

- All checks pass; `PATCHES.md` and CHANGELOG (Y).
