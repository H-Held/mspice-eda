# Rules for AI agents working in mspice-eda

mspice-eda is an optional fork of KiCad 10.0.8. It is not an official KiCad
release. Binding for every AI tool. Read before changing anything:

1. [mspice-eda/docs/WORKFLOW.md](mspice-eda/docs/WORKFLOW.md): branches, locks, progress, merge, tests, decisions
2. [mspice-eda/docs/PRODUCT_PLAN.md](mspice-eda/docs/PRODUCT_PLAN.md): parts, order, boundaries
3. [mspice-eda/tickets/README.md](mspice-eda/tickets/README.md), and
   [mspice-eda/tickets/BOARD.md](mspice-eda/tickets/BOARD.md) **on `mspice-eda/10.0-dev`**
4. [mspice-eda/docs/TESTING.md](mspice-eda/docs/TESTING.md)
5. [mspice-eda/PATCHES.md](mspice-eda/PATCHES.md), KiCad's [CONTRIBUTING.md](CONTRIBUTING.md)

## Mapping for WORKFLOW.md

| WORKFLOW.md | Here |
|---|---|
| `main` | `mspice-eda/10.0` |
| `dev` | `mspice-eda/10.0-dev` |
| `tickets/`, `decisions/`, `docs/`, `CHANGELOG.md`, `THIRD_PARTY.md` | same path under `mspice-eda/` |
| `AGENTS.md`, `CLAUDE.md` | repository root |
| Tag `vX.Y.Z` | `mspice-eda-vX.Y.Z` on `mspice-eda/10.0` |

Protected here: `AGENTS.md`, `CLAUDE.md`, `mspice-eda/docs/WORKFLOW.md`,
`mspice-eda/docs/PRODUCT_PLAN.md`, all `LICENSE*` files, `.github/`,
`.gitlab-ci.yml`, `.gitlab/`. Rust and Cargo rules apply only to Rust code.
This fork has none.

## Most important rules

Details and exceptions: WORKFLOW.md.

- **Caveman style** for chat **and** files: short, most important first, no
  filler. Never shorten facts, numbers, units, negations. Commands, paths and
  error messages verbatim. Not for legal texts, program output, expected test
  output, quotes, protocol fields. Full sentences for warnings, procedures,
  questions.
- **Lock first, then work.** Lock = `mspice-eda/tickets/NNN-slug/LOCK.md` on
  `mspice-eda/10.0-dev`. Only the holder releases it. Only Henry overrides.
- **Branch** `ticket/NNN-slug` from `mspice-eda/10.0-dev`, merge back yourself
  with `--no-ff`. Ticket fields `Base`, `Branch`, `Merge into` win.
- **`mspice-eda/10.0` and tags:** only Henry, or his AI on his explicit order.
  Never force-push or delete permanent branches.
- **Upstream:** never push to the `upstream` remote. Upstream branches stay
  untouched. Moving to another KiCad version needs a ticket ordered by Henry.
- **Progress:** `PROGRESS.md` on the ticket branch. Push at least every 30
  minutes of active work. Short `SUMMARY.md` at merge.
- **Cleanup ticket every 5 merged tickets:** review, refactor, clean up code
  and tests, no behaviour change. Whoever merges the 5th ticket creates it from
  `mspice-eda/tickets/_template/cleanup/`. Details: WORKFLOW.md, "Cleanup ticket".
- **Assume, record, continue.** Ask Henry only for important decisions, in
  `mspice-eda/decisions/open/` on `mspice-eda/10.0-dev`.
- **No secrets, private data, e-mail addresses or local user paths** in files.

## Every change

- Positive and negative tests for every feature or fix. Exact expected result,
  exact error. Never manipulate tests.
- Own code: GPLv3, under `mspice-eda/`. Language C++, KiCad core stays C++.
- Every change to KiCad code: row in `mspice-eda/PATCHES.md`. Keep it small.
- No change to KiCad file formats.
- Never include or link MSpice or Studio code, not even as a DLL. No MSpice
  source code, submodule or binaries in this repository. mspice-eda must run
  without MSpice.
- Only panel, menu entries and missing IPC calls belong here. Other logic
  belongs to `mspice-kicad` (Rust, own process). Studio is started as a separate
  program.
- KiCad code: KiCad style rules. English everywhere.
- Commits: `area: summary` (areas: fork, ipc, panel, docs, ci, repo, tickets),
  signed off with `git commit -s`.
- Add an entry with version impact to `mspice-eda/CHANGELOG.md`.
