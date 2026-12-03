# 006 - Installer - Eval

## Setup

Windows 11 VM or a clean folder-based test (install into a temporary
folder with the installer's `/D=` option, verify). Fork build from eda#001.
Dummy packages for the other components: a zip with a `--version --json` stub,
served by a local file server on localhost. Real MSpice build for one run.

## Checks

| # | Req | Kind | Step | Pass when |
|---|---|---|---|---|
| C1 | R1 | positive | run the installer silent: `/S /components=mspice-eda` | exit 0; `kicad.exe` exists in the target; no other component present |
| C2 | R1 | negative | `/S /components=MSpice` (without the fork) | exit not 0, text `mspice-eda is required` ; nothing installed |
| C3 | R2 | positive | run `installer/check_no_mspice.ps1` on the installer and the repository | exit 0 |
| C4 | R2 | negative | put a file named `mspice.exe` into the installer folder in a temporary copy, run the same script | exit not 0, names the file |
| C5 | R3 | positive | install `MSpice` from the dummy server with the right hash | exit 0; MSpice files in the target |
| C6 | R3 | negative | change one byte in the dummy package, same command | exit 10, text `checksum mismatch for MSpice <version>: expected <sha256>, got <sha256>. Nothing was installed for this component.`; no MSpice file in the target |
| C7 | R4 | positive | install fork and real MSpice | the version check runs, result `compatible` in the install log |
| C8 | R4 | negative | edit the dummy MSpice stub to print api `9.0` | exit 11, text starts `incompatible versions: MSpice` and names both versions |
| C9 | R5 | positive | silent install with two components | exit 0, log lists both |
| C10 | R5 | negative | silent install with `/components=nope` | exit not 0, text `unknown component 'nope'` |
| C11 | R5 | negative | stop the file server, install MSpice | exit 12, text `no network: cannot download MSpice <version>. mspice-eda alone can still be installed.` |
| C12 | R6 | positive | create a project in the user folder, install, uninstall | project file SHA-256 unchanged; installed files gone |
| C13 | R6 | negative | put an extra file by hand in the install folder, uninstall | the extra file stays; no error |
| C14 | R7 | positive | start the GUI installer to the licence page of MSpice | licence text of the MSpice package shown, same bytes as in the package |
| C15 | R7 | negative | package without a licence file | installer refuses that component: `package for <component> has no licence file` |

## Required tests

- all fast tests, plus the installer script tests.

## Done when

- All checks and required tests pass. No release is published.
