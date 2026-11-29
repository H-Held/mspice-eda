# Testing

Rules and time classes: [WORKFLOW.md](WORKFLOW.md#tests).

**Build and tests have not been run yet.** Ticket eda#001 does this first and
replaces this section with tested commands. Until then no code merges. A
docs-only ticket still needs all required tests, see WORKFLOW. Planned:

- **Build:** MSVC, Ninja and vcpkg as in
  [KiCad's guide](https://dev-docs.kicad.org/en/build/windows-msvc/), section
  "Building the 10.0 stable branch". KiCad calls MSYS2 the legacy build system
  for Windows. Plan for about 60 GB of free disk space.
- **Tests:** `ctest` in the build folder, with `KICAD_BUILD_QA_TESTS=ON`.
- **Fast:** `ctest --test-dir <build folder> -LE "medium|slow" --output-on-failure`.
  KiCad tests have no class yet. So all of them count as fast.

## Set a time class

- **CTest:** `set_tests_properties(<name> PROPERTIES LABELS medium)` or `slow`.
  This changes KiCad files: add a row to [PATCHES.md](../PATCHES.md).
- Measure first: release build, median of 3 runs. A wrong class is test
  manipulation.
