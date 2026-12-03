# 003 - Python interface for the schematic editor - Eval

## Setup

Fork build from eda#001, `kicad.exe` running with a copy of a `demos/` project.
`python -m venv` in a folder outside the repository, `pip install -e
mspice-eda/python`. Tests: `python -m pytest mspice-eda/python/tests`.

## Checks

| # | Req | Kind | Step | Pass when |
|---|---|---|---|---|
| C1 | R1 | positive | `python -c "import mspice_eda_sch as m; print(m.connect().sheets())"` | exit 0, root sheet listed |
| C2 | R1 | negative | same command with KiCad closed | exit not 0, `ConnectionError: KiCad is not running or its API is disabled` |
| C3 | R2 | positive | read `symbols()` and `nets()` of a demo | counts equal the editor's BOM and netlist export |
| C4 | R2 | negative | call `symbols(sheet="/nope/")` | `SchematicApiError`, status `AS_BAD_REQUEST`, message from KiCad |
| C5 | R3 | positive | `with s.begin_commit(): s.add_symbol("Device:R", 50.8, 50.8)`; then Ctrl+Z in editor | symbol appears after the block, one undo removes it |
| C6 | R3 | negative | inside `with`, raise `RuntimeError` after `add_symbol` | `RuntimeError` propagates; no symbol in the editor; undo stack unchanged |
| C7 | R4 | positive | run the README example on Python 3.10 | exit 0, output as written in README |
| C8 | R4 | negative | install on Python 3.9 | `pip` refuses: `requires a different Python` (python_requires) |
| C9 | R5 | positive | `add_symbol("Nope:Nothing", 0, 0)` | `SchematicApiError` with status `AS_BAD_REQUEST` and KiCad's text |
| C10 | R5 | negative | check that the exception text equals KiCad's text byte for byte (recorded session) | no text added or removed |
| C11 | R6 | positive | `connect()` against the fork | returns a `Schematic` |
| C12 | R6 | negative | `connect()` against a recorded session with an unsupported API version | `VersionMismatch`, message names both versions |
| C13 | R6 | negative | `connect()` against unmodified KiCad 10.0.8 | `SchematicApiError` `AS_UNHANDLED`, text `this KiCad has no schematic API; use mspice-eda` |

## Required tests

- `python -m pytest mspice-eda/python/tests`, plus all fast tests.

## Done when

- All checks and required tests pass.
