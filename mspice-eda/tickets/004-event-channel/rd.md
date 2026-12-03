# 004 - Event channel: live events from both editors

- Status: blocked
- Difficulty: expert (touches KiCad commit, undo and selection core in two editors, threading, security)
- Task: INT-11
- Requested by: Henry
- Locked by: none
- Base: mspice-eda/10.0-dev
- Branch: ticket/004-event-channel
- Merge into: mspice-eda/10.0-dev
- Needs: eda#001: fork builds with MSVC and its tests pass; eda#005: version info and compatibility check
- Related: eda#002, MSpice#026, MSpice#021
- Decision: none
- Version impact: Y

## Goal

A local port one can listen on. It reports every change and selection in the
schematic and PCB editor automatically, for example "user selected R5, then
moved it from (102.1, 55.0) to (104.2, 55.0)". The human sees what the AI does
and the AI can see what the human does. KiCad's IPC API has no event
subscription (checked 2026-11-27, and no `Subscribe` in `common/api/` on
2026-12-03). The log, replay and undo logic is not here: MSpice#026 and
MSpice#027 (`mspice-kicad`).

## Requirements

- R1: New IPC request `SubscribeEvents` (own proto file under `api/proto/`,
  not edited upstream files where avoidable). The answer names a local event
  endpoint and a one-time session token. Event transport: local socket only
  (`ipc://` as the IPC socket, nng pub/sub; verify), never a TCP port that is
  open to the network.
- R2: Security (INT-15): the event endpoint accepts a connection only with the
  session token from R1. Wrong or missing token: connection closed, no event
  sent. The token is random per KiCad start and per subscription. The channel is
  read-only: it cannot change the design.
- R3: First message is `hello` with `mspice_eda` version, event protocol version
  and KiCad version. Version check as in eda#005: incompatible client version
  gives `hello` with `compatible: false` and the exact text from eda#005, then the
  connection closes.
- R4: Events as JSON lines (protocol field names are binding): `t` (UTC,
  ms), `editor` (`sch` or `pcb`), `kind` (`select`, `deselect`, `add`, `move`,
  `modify`, `delete`, `undo`, `redo`, `save`), `ref` or `refs`, `uuid`,
  `from`, `to` (mm), `by` (`user` or `api`), `client` (name of the API client
  when `by` is `api`), `commit_id`.
- R5: Changes come from KiCad's commit system (`COMMIT::Push`, undo and redo)
  in both editors. An API edit has `by: api` and the client name. A GUI edit has
  `by: user`. One commit gives one event per changed item, with the same
  `commit_id`.
- R6: Selection changes give `select` events. Mouse moves and pans give no
  event. While a drag is running, only one `move` event comes, at the end.
- R7: Latency: an event arrives at most 50 ms after the commit, measured on
  the build machine.
- R8: Off by default: the endpoint exists only after the first
  `SubscribeEvents`. With no subscriber the editors do no extra work and write
  no file. A visible indicator in the status bar shows that someone listens
  (text `Events: 1 listener`).
- R9: Slow or stuck listener never blocks the editor. Events for a stuck listener
  are dropped, and a `dropped` event with the count follows once it recovers.
- R10: Every changed KiCad file has a row in `mspice-eda/PATCHES.md`.

## Edge cases and errors

- KiCad closes while subscribed: listener sees end of stream. No crash in KiCad
  at exit.
- `SubscribeEvents` with a wrong `kicad_token`: `AS_TOKEN_MISMATCH` as for all
  requests.
- Second subscriber: allowed up to 4. The fifth gets `AS_BUSY`, text `too many
  event listeners (maximum 4)`.
- Undo of an AI step in the GUI: `undo` event with the same `commit_id`.

## Affected areas

- `common/api/`, `eeschema/`, `pcbnew/`, `include/commit.h` and
  `common/commit.cpp` or the editor frames (exact hooks: verify, minimal patch).
- `api/proto/` (new file). `mspice-eda/PATCHES.md`, `mspice-eda/docs/`: one
  page `EVENTS.md` with the protocol.

## Out of scope

- Log file, replay, undo of steps, follow view, narration: `mspice-kicad`.
- File watcher and polling fallbacks for unmodified KiCad: MSpice#026.
- Mouse-move events. Any edit function through the event channel.

## Decisions and assumptions

- 2026-12-03: separate event endpoint, not a stream on the REQ/REP IPC socket
  (assumed: nng REQ/REP cannot push; verify). Token guards the endpoint
  because `kicad_token` is only a mismatch check, not an access secret (it is
  returned in every response).
- 2026-12-03: `by` is derived from the API client name of the commit, not from
  the AI itself. `mspice-kicad` maps its client name to `ai`.
