# 002 - Schematic IPC commands - Eval

## Setup

Build as in `mspice-eda/docs/TESTING.md` (after eda#001). Start `kicad.exe`
with a copy of `demos/` (never the original). IPC client: a small script
that sends the protobuf envelope to the socket path of that KiCad instance. Put
the script and its output under the ticket's `evidence/` folder, not in KiCad
folders.

## Checks

| # | Req | Kind | Step | Pass when |
|---|---|---|---|---|
| C1 | R1 | positive | open a hierarchical demo schematic; call `GetSchematicHierarchy` | sheet names, paths and page numbers equal the editor's hierarchy navigator |
| C2 | R1 | negative | close all schematics; call `GetSchematicHierarchy` | `AS_BAD_REQUEST`, text `the requested document <name> is not open`; no crash |
| C3 | R2 | positive | add a wire with `CreateItems` (no save); call `GetSchematicNetlist` | the new connection shows in the nets; file on disk unchanged (SHA-256) |
| C4 | R2 | negative | call `GetSchematicNetlist` with a sheet path that does not exist | `AS_BAD_REQUEST`; error text names the path; no state change |
| C5 | R3 | positive | `CreateItems` label, `UpdateItems` its text, `DeleteItems` it | each call `AS_OK`; `GetItems` shows the label after create, new text after update, none after delete |
| C6 | R3 | negative | `DeleteItems` with an item ID that is not in the document | `AS_BAD_REQUEST`, text `the requested item ID is not present in the given document`; schematic unchanged |
| C7 | R4 | positive | `BeginCommit`, create 3 items, `EndCommit`; press Ctrl+Z once in the editor | all 3 items gone after one undo |
| C8 | R4 | negative | `EndCommit` without `BeginCommit` | `AS_BAD_REQUEST`, text `the client <name> does not has a commit in progress`; undo stack unchanged |
| C9 | R5 | positive | `PlaceSymbolFromLibrary` with `Device:R` at (50.8, 50.8) mm | symbol exists at that position; `GetItems` returns it |
| C10 | R5 | negative | `PlaceSymbolFromLibrary` with `Nope:Nothing` | `AS_BAD_REQUEST`, text names `Nope:Nothing`; no symbol added |
| C11 | R6 | positive | `SaveDocumentToString` on a schematic | returned text parses as `.kicad_sch`; `kicad-cli sch export svg` accepts it |
| C12 | R6 | negative | `SaveDocumentToString` while no schematic is open | `AS_BAD_REQUEST`, no text returned |
| C13 | R7 | positive | send a request type that is not registered | `AS_UNHANDLED`, as on the unmodified fork |
| C14 | R7 | negative | start `kicad-cli sch erc` on a demo; compare with the base build | same output as the base build; no IPC code runs |
| C15 | R8 | positive | `git diff --name-status 10.0.8 HEAD` | every `M` file is listed in `PATCHES.md` |
| C16 | R8 | negative | remove one row from `PATCHES.md` in a temporary copy and run the same comparison | the comparison names the unlisted file and fails |

## Required tests

- all
- New QA tests for the new handlers in `qa/`, same style as the existing API
  tests. No existing test is changed.

## Done when

- All checks and required tests pass.
