# 004 - Event channel - Eval

## Setup

Fork build from eda#001 with eda#005 merged. A listener script
`evidence/listen.py` (not in KiCad folders) connects as in R1 and prints each
event line. Use a copy of a `demos/` project. Never edit the originals.

## Checks

| # | Req | Kind | Step | Pass when |
|---|---|---|---|---|
| C1 | R1 | positive | send `SubscribeEvents` over the IPC socket | `AS_OK`; answer has endpoint and token; endpoint is a local socket path |
| C2 | R1 | negative | `netstat -ano` while listening | no new TCP or UDP listening port from `kicad.exe` |
| C3 | R2 | positive | connect with the token | `hello` arrives |
| C4 | R2 | negative | connect with a wrong token; then with no token | connection closed in both cases, 0 events received, KiCad keeps running |
| C5 | R2 | negative | send a write request (any bytes) over the event connection | no change in the design; connection closed |
| C6 | R3 | positive | connect with a compatible client version | `hello` has `compatible: true`, mspice_eda, protocol and KiCad versions |
| C7 | R3 | negative | connect with an unsupported client version | `hello` has `compatible: false` with the eda#005 error text; then closed |
| C8 | R4 | positive | move symbol R5 by mouse in the schematic editor | one `move` event with `ref` `R5`, `from`, `to`, `by` `user`, all fields of R4 present |
| C9 | R4 | negative | check every event line against the field list of R4 | no missing field, no unknown field name; `t` is UTC with ms |
| C10 | R5 | positive | create a track with an IPC client named `test-ai` | `add` event, `by` `api`, `client` `test-ai`; 3 items in 1 commit share one `commit_id` |
| C11 | R5 | positive | press Ctrl+Z after C10 in the PCB editor | `undo` event with the `commit_id` of C10 |
| C12 | R5 | negative | create an item with an API commit that is rolled back (`EndCommit` with drop) | no event |
| C13 | R6 | positive | click part R5 | one `select` event with `refs` `["R5"]` |
| C14 | R6 | negative | pan and zoom for 5 s with the mouse, hold a drag for 5 s | no `move` event during the drag; no event for pan or zoom; one `move` at drag end |
| C15 | R7 | positive | 100 API commits in a loop, timestamp each at the client | median latency at most 50 ms, no event lost |
| C16 | R7 | negative | same, listener sleeps 1 s per event | KiCad stays responsive (a click in the GUI is handled within 200 ms); see C19 |
| C17 | R8 | positive | start KiCad; no `SubscribeEvents` | no endpoint file or socket exists; status bar has no `Events:` text |
| C18 | R8 | negative | subscribe, then disconnect | status bar text `Events: 1 listener` while connected and gone after disconnect |
| C19 | R9 | positive | after C16, resume reading | `dropped` event with `count` greater than 0 |
| C20 | R9 | negative | connect 5 listeners | the fifth `SubscribeEvents` gets `AS_BUSY`, text `too many event listeners (maximum 4)` |
| C21 | R10 | positive | `git diff --name-status 10.0.8 HEAD` | every `M` file is in `PATCHES.md` |
| C22 | R10 | negative | run the same check with one row removed in a temporary copy | the check fails and names the file |

## Required tests

- all
- New QA tests for the hooks in `qa/`. No existing test changes.

## Done when

- All checks and required tests pass.
