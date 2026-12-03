# 006 - Installer for the optional KiCad fork - Eval

## Setup

Windows 11 VM or a clean folder-based test (install into a temporary folder
with the installer's target option, verify). Fork build from eda#001. Stub
programs `mspice.exe` and `mspice-kicad.exe` that print a fixed
`--version --json` line, in a temporary folder put in front of `PATH`. Real
MSpice build for one run.

## Checks

| # | Req | Kind | Step | Pass when |
|---|---|---|---|---|
| C1 | R1 | positive | `installer.exe /S` into a temporary target | exit 0; `kicad.exe` in the target |
| C2 | R1, R2 | negative | list all files of the target after C1 | no file named `mspice*`, `mspice-studio*`, `mspice-emu*` |
| C3 | R2 | positive | run `installer/check_no_mspice.ps1` on the installer and the repository | exit 0 |
| C4 | R2 | negative | temporary copy: put a file `mspice.exe` into `installer/`, run the script again | exit not 0, names the file |
| C5 | R3 | positive | real MSpice in `PATH`, install | log line with result `compatible` for MSpice |
| C6 | R3 | negative | stub `mspice.exe` prints api `9.0`, install | exit 0; log and dialog text start with `incompatible versions: MSpice` and name both versions |
| C7 | R3 | negative | no `mspice` in `PATH`, install | exit 0; log line `not installed: MSpice`; no error dialog |
| C8 | R3 | negative | stub `mspice.exe` sleeps 60 s, install | install ends within 30 s after the check starts; log line `version check timed out: MSpice`; exit 0 |
| C9 | R4 | positive | `installer.exe /S` | exit 0 |
| C10 | R4 | negative | `installer.exe /S` into a read-only target folder | exit 1; nothing left in the target |
| C11 | R5 | positive | create a project in the user folder, install, uninstall | project file SHA-256 unchanged; installed files gone; stub `mspice.exe` still there |
| C12 | R5 | negative | put an extra file by hand in the install folder, uninstall | the extra file stays; no error |
| C13 | R6 | positive | GUI installer to the licence page | text equal, byte for byte, to `LICENSE.GPLv3` of the build |
| C14 | R6 | negative | temporary copy: build with a changed licence file | build script fails with `licence page differs from LICENSE.GPLv3` |

## Required tests

- all fast tests, plus the installer script tests.

## Done when

- All checks and required tests pass. No release is published.
