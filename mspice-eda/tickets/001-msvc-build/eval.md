# 001 - Build with MSVC - Eval

## Setup

[KiCad's guide](https://dev-docs.kicad.org/en/build/windows-msvc/), section
"Building the 10.0 stable branch". Copy `CMakePresets.json.sample` to the
ignored `CMakeUserPresets.json` and adapt only local paths there. Write long
output to a log file outside the repository.

## Checks

| # | Req | Kind | Step | Pass when |
|---|---|---|---|---|
| C1 | R1 | positive | list tool versions and free disk space before the build | all tools exist, at least 60 GB free; values in `PROGRESS.md` |
| C2 | R1 | negative | run the same check script with a required size above the free space | exit not 0, message names required and free space; no new files |
| C3 | R2 | positive | configure and build the x64 release preset in a new folder | exit 0; `kicad.exe` and `kicad-cli.exe` exist; `kicad-cli version` shows 10.0.8 |
| C4 | R2 | negative | configure in another new folder with a vcpkg path that does not exist | exit not 0, error names the missing toolchain file; no program is built |
| C5 | R3 | positive | start `kicad.exe`, take a screenshot of the main window, close it normally; time limit 120 s | exit 0, no process left |
| C6 | R3 | negative | `kicad-cli.exe no-such-command`; time limit 60 s | exit not 0, message or usage text shown, no crash dialog, no process left |
| C7 | R4 | positive | `ctest --test-dir <build folder> --output-on-failure`, with a time limit per test | exit 0, `100% tests passed`, summary line in `SUMMARY.md` |
| C8 | R4 | negative | in a temporary copy, deliberately change one expected value in a test, build and run this test | the test fails and names the wrong value |
| C9 | R5 | positive | copy a project from `demos/` and open the copy in KiCad; time limit 120 s | project opens without an error |
| C10 | R5 | negative | truncate the `.kicad_pro` file of the copy in the middle of its JSON, note its SHA-256, open it; time limit 120 s | clear error message that names the problem, exact text in `SUMMARY.md`; no crash; SHA-256 unchanged after closing |
| C11 | R6 | positive | repeat configure and build in a third new folder with only the commands from `TESTING.md` | exit 0 |
| C12 | R6 | negative | `git diff --name-status 10.0.8 HEAD` | only added files (`A`); no existing KiCad file changed |

## Required tests

- all

## Done when

- All checks and required tests pass. Otherwise no merge: set the ticket to
  `blocked` or `failed` with the reason.
