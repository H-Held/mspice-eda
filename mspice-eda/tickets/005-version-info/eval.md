# 005 - Version info and compatibility check - Eval

## Setup

Fork build from eda#001. Run in the build folder. Temporary copies of
`compat.json` go under `evidence/`, never into the install folder.

## Checks

| # | Req | Kind | Step | Pass when |
|---|---|---|---|---|
| C1 | R1 | positive | `kicad-cli version --format json` | exit 0; valid JSON with `name` `mspice-eda`, `version`, `kicad_version` `10.0.8`, `event_protocol`, `ipc_extensions` |
| C2 | R1 | negative | `kicad-cli version --format yaml` | exit not 0, output `Invalid format` |
| C3 | R2 | positive | send `GetMspiceEdaInfo` to the running fork | `AS_OK`, same values as C1 |
| C4 | R2 | negative | send `GetMspiceEdaInfo` to an unmodified KiCad 10.0.8 | `AS_UNHANDLED` |
| C5 | R3 | positive | read `compat.json` of the build | valid JSON; entries for `mspice-kicad`, `MSpice`, `mspice-studio`, `mspice-emu` |
| C6 | R3 | negative | start the check with a `compat.json` that is cut in the middle | exit not 0, text `cannot read compat.json: ` plus reason; no crash |
| C7 | R4 | positive | `check_peer("MSpice", "0.4.0", "0.1")` with a range that includes it | ok |
| C8 | R4 | negative | `check_peer("MSpice", "9.0.0", "9.0")` | error `incompatible versions: MSpice 9.0.0 (api 9.0) does not work with mspice-eda <version>; supported: MSpice <range>. Update MSpice or mspice-eda.` with real values |
| C9 | R4 | negative | `check_peer("MSpice", "abc", "0.1")` | error `invalid version 'abc'` |
| C10 | R5 | positive | change `mspice-eda/VERSION` in a temporary copy, rebuild | C1 shows the new version |
| C11 | R5 | negative | `git grep -n "0\.1\.0"` style check: version number appears in no other source file | only `VERSION` and the changelog contain it |
| C12 | R6 | positive | `check_peer("mspice-studio", "0.1.0", "0.1")` while the entry is `unknown` | ok with warning `no compatibility data for mspice-studio` |
| C13 | R6 | negative | same call but peer name `foo` | error `unknown peer 'foo'` |

## Required tests

- all
- New unit test for `check_peer` under `qa/`.

## Done when

- All checks and required tests pass.
