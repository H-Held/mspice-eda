# 006 - Common installer with separate MSpice package

- Status: blocked
- Difficulty: hard (Windows installer, several components, downloads with hash check, licence boundary)
- Task: none
- Requested by: Henry
- Locked by: none
- Base: mspice-eda/10.0-dev
- Branch: ticket/006-installer
- Merge into: mspice-eda/10.0-dev
- Needs: eda#001: fork builds with MSVC and its tests pass; eda#005: version info and compat.json; MSpice#020: `mspice --version --json`
- Related: MSpice#021, studio#007, emu#003
- Decision: none
- Version impact: Y

## Goal

One installer for the whole product. MSpice is **not** part of the
mspice-eda code or the installer's own files: it is a separate package that the
user selects by checkbox and the installer fetches. This keeps the GPLv3 tree
free of MSpice code (Apache-2.0 with Commons Clause).

Place: mspice-eda, folder `mspice-eda/installer/`. Reason: `docs/PRODUCT_PLAN.md`
names an installer but no repository, and says only that mspice-eda contains no
MSpice source, submodule or binaries. mspice-eda is the one repository that
already needs a Windows packaging of a desktop program, and the installer holds
no MSpice code, only a manifest with URL and SHA-256. (assumed; Henry may
move it)

## Requirements

- R1: Installer for Windows x64 built by a script in `mspice-eda/installer/`.
  Components with checkboxes: `mspice-eda` (fork, required), `MSpice` (engine and
  CLI), `mspice-studio`, `mspice-kicad`, `mspice-emu`. Default: only
  `mspice-eda` on. Which technology (NSIS or WiX or other): verify what the
  KiCad packaging uses, and record the choice in `PROGRESS.md`.
- R2: `mspice-eda/installer/manifest.json` lists per component: version, URL,
  SHA-256, licence name. The installer holds no binary of MSpice, Studio, emu or
  mspice-kicad. Only the manifest. A check script proves this.
- R3: Every downloaded package is hashed before it is installed. Hash differs:
  nothing is installed from it. The error text is: `checksum mismatch for
  <component> <version>: expected <sha256>, got <sha256>. Nothing was installed
  for this component.`
- R4: After install, the installer runs the version checks: `kicad-cli version
  --format json` (eda#005), `mspice --version --json` (MSpice#020), and the
  equivalents of Studio, `mspice-kicad` and emu once their tickets exist
  (`studio#007`, `emu#003`). It compares them with `compat.json`. Any
  mismatch shows the text from eda#005 `check_peer` and offers: keep, or remove
  the component.
- R5: Silent mode: `installer.exe /S /components=mspice-eda,MSpice`. Exit code 0
  on success, 10 on checksum error, 11 on version incompatibility, 12 on
  no network.
- R6: Uninstall removes only what the installer put there. User projects and
  settings stay.
- R7: Each selected component shows its licence on a page before install
  (text from its package, not rewritten).

## Edge cases and errors

- No network when MSpice is selected: `no network: cannot download MSpice
  <version>. mspice-eda alone can still be installed.` Offer to continue
  without it.
- Component not selected: it is not installed and not checked.
- Disk full: stop, remove partial files, report free and needed space.
- Release rights: shipping all parts together is a legal question (open in MSpice
  `docs/OPEN_QUESTIONS.md`, see PRODUCT_PLAN "Installer"). This ticket builds
  the installer. It does **not** publish it.

## Affected areas

- `mspice-eda/installer/` (new): scripts, manifest, licence pages.
- `mspice-eda/docs/TESTING.md`, `mspice-eda/CHANGELOG.md`.
- No KiCad file.

## Out of scope

- Publishing a release, tags, signing certificates (needs Henry).
- Linux and macOS installers.
- The packages themselves (their repositories).

## Decisions and assumptions

- 2026-12-03: manifest with test packages: until real releases exist, tests use
  small dummy packages and a local file server.
