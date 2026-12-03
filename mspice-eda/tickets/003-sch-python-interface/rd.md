# 003 - Python interface for the schematic editor

- Status: blocked
- Difficulty: hard (new package, depends on protobuf API of eda#002, KiCad has no schematic Python today)
- Task: INT-10
- Requested by: Henry
- Locked by: none
- Base: mspice-eda/10.0-dev
- Branch: ticket/003-sch-python-interface
- Merge into: mspice-eda/10.0-dev
- Needs: eda#002: schematic IPC commands merged
- Related: eda#001, MSpice#028
- Decision: none
- Version impact: Y

## Goal

A Python script can read and edit the open schematic, like `pcbnew` scripts
do for boards. KiCad's embedded Python (SWIG, `pcbnew` module, `scripting/`) covers the PCB
editor only (checked 2026-12-03: nothing for eeschema under `eeschema/` or
`scripting/`). The schematic interface goes through the IPC API, as an external
Python module. No Python interpreter inside eeschema.

## Requirements

- R1: Python package `mspice_eda_sch` in `mspice-eda/python/`. `connect()` finds
  the running KiCad instance and returns a `Schematic` object.
- R2: `Schematic.sheets()`, `.symbols()`, `.nets()` read the live schematic.
- R3: `Schematic.begin_commit()` as context manager: edits inside it are
  one undo step. `add_symbol(lib_id, x_mm, y_mm)`, `move`, `set_field`,
  `add_wire`, `add_label`, `delete`.
- R4: Python 3.10 or newer. Dependencies: only the protobuf runtime and, if its licence
  and API fit, the `kipy` package (verify: licence, schematic support). The module
  has a README with one runnable example.
- R5: Every error of KiCad becomes a Python exception `SchematicApiError` with
  the KiCad status code and message unchanged.
- R6: `connect()` checks the fork version and API version first (needs
  eda#005 once merged; until then it checks `GetVersion` only) and raises
  `VersionMismatch` with the exact text from eda#005.

## Edge cases and errors

- KiCad not running: `ConnectionError`, text `KiCad is not running or its API is
  disabled`.
- Unmodified KiCad without the schematic commands: `SchematicApiError` with
  status `AS_UNHANDLED`, text `this KiCad has no schematic API; use mspice-eda`.
- Exception inside the `with` block: commit is not ended, no half edit remains
  (KiCad commit is dropped).

## Affected areas

- `mspice-eda/python/` (new), `mspice-eda/docs/TESTING.md` (test command).
- No KiCad file.

## Out of scope

- Embedded Python console in eeschema. SWIG module for eeschema. Board API.
- Any MSpice code. The package must not import or call MSpice.

## Decisions and assumptions

- 2026-12-03: IPC instead of SWIG. (assumed) KiCad's direction is the IPC API;
  SWIG scripting is deprecated upstream (verify). No new C++ in eeschema.
