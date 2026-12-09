# 001 - Build the unmodified fork with MSVC

- Status: ready
- Difficulty: hard (large toolchain, many dependencies, long runs)
- Task: none
- Requested by: Henry
- Locked by: none
- Base: mspice-eda/10.0-dev
- Branch: ticket/001-msvc-build
- Merge into: mspice-eda/10.0-dev
- Needs: none
- Related: none
- Decision: none
- Version impact: Z

## Goal

Prove that the unmodified KiCad 10.0.8 base builds, starts and passes its tests
on Windows. Others can repeat the build.

## Requirements

- R1: Before any installation, check tools and free disk space. The MSVC
  toolchain, Git and Python exist, and at least 60 GB are free. Otherwise stop
  without changing anything and report what is missing.
- R2: Clean release build (x64) with MSVC, Ninja and vcpkg, in a new build
  folder.
- R3: `kicad.exe` from this build starts, shows its main window and closes
  cleanly.
- R4: KiCad's tests run completely. Every failure is documented with its
  output. A failure blocks the merge. No test is changed or skipped.
- R5: A damaged project file gives a clear error message and no crash. The
  damaged file stays unchanged.
- R6: `mspice-eda/docs/TESTING.md` has the exact tested commands, versions
  (Visual Studio, Windows SDK, CMake, vcpkg commit), times and disk space.

## Edge cases and errors

- Build machine: any Windows x64 machine of the worker (Henry, 2026-12-09:
  Dennis may use his own). Visual Studio missing there: install it as R1
  allows. Do not install anything on Henry's PC without his explicit release.
- Build or test fails on the unmodified base: document the cause. A KiCad code
  change is a separate ticket.

## Affected areas

- `mspice-eda/docs/TESTING.md`, `mspice-eda/CHANGELOG.md`. Local, ignored:
  build folder, `CMakeUserPresets.json`.

## Out of scope

- Changes to KiCad files, new features, installer, names and logos, CI, MSYS2.

## Decisions and assumptions

- 2026-11-29: MSVC, because KiCad calls MSYS2 the legacy build system for
  Windows.
- 2026-11-29: 60 GB, from
  [KiCad's guide](https://dev-docs.kicad.org/en/build/windows-msvc/).
- 2026-12-09: Henry: eda#001 may run on Dennis's own Windows machine; R6
  documents it so others can repeat the build. A Windows installer is wanted
  later (fork: eda#006; main installer for MSpice and Studio: own ticket).
