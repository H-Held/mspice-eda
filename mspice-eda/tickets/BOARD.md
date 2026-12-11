# Ticket board

Last updated: 2026-12-11. Rules: [README.md](README.md). Only the state on
`mspice-eda/10.0-dev` counts.

| # | Title | Status | Difficulty | Locked by | Target | Needs |
|---|---|---|---|---|---|---|
| 001 | [Build the unmodified fork with MSVC](001-msvc-build/rd.md) | ready | hard | - | mspice-eda/10.0-dev | none |
| 002 | [Schematic IPC commands in eeschema](002-sch-ipc-commands/rd.md) | blocked | expert | - | mspice-eda/10.0-dev | eda#001: fork builds with MSVC |
| 003 | [Python interface for the schematic editor](003-sch-python-interface/rd.md) | blocked | hard | - | mspice-eda/10.0-dev | eda#002: schematic IPC commands merged |
| 004 | [Event channel: live events from both editors](004-event-channel/rd.md) | blocked | expert | - | mspice-eda/10.0-dev | eda#001, eda#005 |
| 005 | [Version info and compatibility check](005-version-info/rd.md) | blocked | medium | - | mspice-eda/10.0-dev | eda#001 |
| 006 | [Installer for the optional KiCad fork](006-installer/rd.md) | blocked | hard | - | mspice-eda/10.0-dev | eda#001, eda#005 |
| 007 | [Live results panel in the PCB editor (layout checks and Monte Carlo while placing)](007-live-results-panel/rd.md) | blocked | hard | - | mspice-eda/10.0-dev | eda#004, MSpice#113 |

## Releases

Open release: **0.1.0** ([plan](https://github.com/H-Held/MSpice/blob/dev/docs/RELEASE_0.1.0.md), tag
`mspice-eda-v0.1.0`, no binary). Next: 0.2.0 ([plan](https://github.com/H-Held/MSpice/blob/dev/docs/RELEASE_0.2.0.md)).

- 0.1.0 Must: **001 → 005**.
- 0.2.0 Must: 006 (fork installer, optional part of the main installer).
- Later: 002, 003, 004.

## Can start now

- 001. Remote since 2026-12-03:
  [H-Held/MSpice-kicad-source-mirror](https://github.com/H-Held/MSpice-kicad-source-mirror),
  branch `mspice-eda/10.0-dev`. Large repository: `git clone --depth 1 --branch mspice-eda/10.0-dev <url>` is enough to work and to push locks.

## Waiting (and why)

- 007: needs eda#004 (event channel) and MSpice#113 (`mspice live`) (Henry, 2026-12-11).
- 002, 005: need eda#001.
- 003: needs eda#002 (and so eda#001).
- 004: needs eda#001 and eda#005.
- 006: needs eda#001 and eda#005. Fork installer only; main installer for MSpice and Studio is outside mspice-eda.

MSpice#002 is done (2026-12-02). New feature tickets need no
`Needs: MSpice#002`.

## Stale locks

None.

## Open decisions

None.

## Test changes

None. Entries stay after archiving.
