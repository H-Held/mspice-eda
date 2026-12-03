# 002 - Schematic IPC commands in eeschema

- Status: blocked
- Difficulty: expert (large patch of KiCad core, undo and commit system, must match upstream, high regression risk)
- Task: INT-10
- Requested by: Henry
- Locked by: none
- Base: mspice-eda/10.0-dev
- Branch: ticket/002-sch-ipc-commands
- Merge into: mspice-eda/10.0-dev
- Needs: eda#001: fork builds with MSVC and its tests pass
- Related: eda#003, eda#004, MSpice#028
- Decision: none
- Version impact: Y

## Goal

AI and scripts can read and edit the live, unsaved schematic through the KiCad
IPC API. Today they cannot: `eeschema/api/api_handler_sch.cpp` registers only
`GetOpenDocuments`, and `api/proto/schematic/schematic_commands.proto` has no
commands (checked 2026-12-03). Plan: cherry-pick the schematic commands from
KiCad's development branch, see section 2 of
`docs/integration/KICAD_FORK.md` in MSpice. They vanish again at the KiCad 11
move because they are upstream code.

## Requirements

- R1: `GetSchematicHierarchy` returns the sheet tree of the open schematic: sheet
  name, path, page number. (name from the upstream dev branch, verify)
- R2: `GetSchematicNetlist` returns nets with their pins from the live
  schematic, also when it has unsaved changes. (verify name)
- R3: `GetItems`, `CreateItems`, `UpdateItems`, `DeleteItems` work for symbols,
  wires, labels and junctions of the open schematic. Which item types
  upstream supports: verify.
- R4: Edits between `BeginCommit` and `EndCommit` give exactly one undo entry
  per commit. Ctrl+Z in the editor undoes the whole commit.
- R5: `PlaceSymbolFromLibrary` places a symbol by `lib_id` at a position.
  (verify name)
- R6: `SaveDocumentToString` works for a schematic.
- R7: All other requests keep their old answer. The new code is only reachable
  through the IPC socket.
- R8: Every changed KiCad file has a row in `mspice-eda/PATCHES.md`, with the
  upstream commit ID and status "cherry-pick".

## Edge cases and errors

- No schematic open: `AS_BAD_REQUEST`, text `the requested document <name> is not
  open` (same text as the board handler, verify for the schematic).
- Unknown `lib_id`: `AS_BAD_REQUEST`, text names the `lib_id`. Exact text is
  written into `SUMMARY.md` at merge. Schematic stays unchanged.
- `EndCommit` without `BeginCommit`: `AS_BAD_REQUEST`, text `the client <name>
  does not has a commit in progress` (existing text of the board handler, sic).
- Editor busy with a dialog: `AS_BUSY`, text `KiCad is busy and cannot respond
  to API requests right now`.

## Affected areas

- `eeschema/api/`, `api/proto/schematic/`, `api/CMakeLists.txt`: cherry-picked
  code.
- `mspice-eda/PATCHES.md`, `mspice-eda/CHANGELOG.md`.

## Out of scope

- Python (eda#003), events (eda#004), PCB commands, new own commands that
  upstream does not have.

## Decisions and assumptions

- 2026-12-03: cherry-pick, not own design. Smaller diff, fewer conflicts at the
  KiCad 11 move. (assumed: the upstream commits apply to 10.0.8 with limited
  changes; verify first and write the result to `PROGRESS.md`)
- 2026-12-03: fetch the upstream development branch read-only (verify that the
  `upstream` remote has it). Never push to `upstream`.
