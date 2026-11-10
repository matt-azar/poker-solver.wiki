# Explorer API

Local HTTP server. Binary `explorer`, source `src/cli/explorer_main.cpp` and `src/explorer/server_http.cpp`. Default `http://127.0.0.1:8765`. `--port` changes the port. The socket is `127.0.0.1` only.

Responses include `Access-Control-Allow-Origin: *`. `OPTIONS` returns 204. Static files prefer `desktop/dist`, then `legacy/ui/`, searched from the working directory and from the executable path.

Study's use of these routes is [[Study]]. The long spec is `docs/EXPLORER.md`.

## Solve

| Method | Path | Role |
| --- | --- | --- |
| `POST` | `/api/solve` | Start a solve. 409 if one is running. |
| `GET` | `/api/status` | Job, value, Nash gap, `running`, `paused`, `analysis_revision`. |
| `POST` | `/api/pause` | Optional `{"job_id":"jN"}`. |
| `POST` | `/api/stop` | Optional `job_id`. Results: `accepted`, `complete`, `stale`. |
| `POST` | `/api/solutions/{id}/continue` | `{"iterations":N}`. Optional `time_limit`. Same solution id. 409 if a solve is running. |
| `POST` | `/api/config` | Parse street or river text. Street responses echo `tree_edits`. |
| `POST` | `/api/plan-memory` | Dry-run byte plan. `dry_run: true`. Does not train. |
| `POST` | `/api/tree-preview` | Public tree plus a nested `plan` and applied `tree_edits`. |

A solve body is JSON for the spot, or `{"text":"street-config 1\n..."}`. `tree_edits` may be a string or an array of `TreeEditSet` lines.

`memory_mib` defaults to 1024. `threads` defaults to 1. Threads above 1 require `frozen`. DCFR requires `frozen`. The algorithm field accepts CFR+ (default), vanilla, and DCFR. DCFR parameters default to 1.5, 0, 2.

`accuracy` is a fraction of the pot unless the client sends chips. `time_limit` is seconds. Omit it to leave the limit off. `samples` defaults to 5 and is clamped to 1–20.

`rake_rate` is in `[0, 1]`. `rake_cap` is chips. `0` cap means uncapped. Both default to 0. Invalid rake is HTTP 400.

`icm_stacks` and `icm_payouts` default to empty, which keeps chip EV. Invalid ICM is HTTP 400.

`incentives` is an array of `{kind, player, key, delta}`. `kind` is `label` or `tag`. `edge_tags` is an array of `{player, action, tags}`. Both default to empty. Invalid values are HTTP 400. With incentives on, `nash_gap` is the modeled gap from `EvaluationResult`.

An absent `oop_bets` or `ip_bets` key defaults to `0.5, 1`. A present empty array stays empty. A one-element explicit-empty list is check-only. Absent `oop_raises` / `ip_raises` copy that seat's bets when raise multiples are also empty. A present empty raise array stays empty.

## Solutions

Published ids are `sN`, starting at 1. Job ids are `jN`. A truncated, signed, or overflowing id is HTTP 400. A well-formed id for another solution is HTTP 404. `s00` is solution 0.

| Method | Path | Role |
| --- | --- | --- |
| `GET` | `/api/solutions/{id}/nodes/{node}` | One node. Root id is `p00.t-1.r-1` when that is the root the engine reports. |
| `GET` | `/api/solutions/{id}/nodes/{node}/values` | Action values. Decision nodes only. |
| `GET` | `/api/solutions/{id}/nodes/{node}/equity` | Equity. `units` is `fraction of the pot`. |
| `GET` | `/api/solutions/{id}/nodes/{node}/runouts` | Legal next cards at a chance node. |
| `GET` | `/api/solutions/{id}/nodes/{node}/categories` | Made hands on five cards. Draw tags on flop and turn. |
| `GET` | `/api/solutions/{id}/categories` | Root category report. |
| `GET` | `/api/solutions/{id}/equity` | Root equity on a river. |
| `POST` | `/api/solutions/{id}/nodes/{node}/analysis` | Queue `values` and `equity` by default. |
| `GET` | same path | Lookup. Does not start work. |
| `GET` | `/api/solutions/{id}/config` | Stored config. |
| `GET` | `/api/solutions/{id}/locks` | Held locks. |
| `PUT` | `/api/solutions/{id}/locks` | `node_id`, `kind` `full` or `selected`, `hand_indices`, `probs`. |
| `DELETE` | `/api/solutions/{id}/locks` | `node_id` clears one node. Omit it to clear all. `hand_index` drops one combo from a selected lock. |
| `POST` | `/api/solutions/{id}/resolve-locked` | New solution id under the locks. Optional `warm_start`. |
| `GET` | `/api/solutions/{id}/strategy-edits` | Session overlays. `persisted` is false. |
| `PUT` | `/api/solutions/{id}/strategy-edits` | Same body shape as locks. Probs sum to 1. |
| `DELETE` | `/api/solutions/{id}/strategy-edits` | One node, one hand, or all. Rebuilds the average from strategy sums. |
| `POST` | `/api/solutions/{id}/save` | Write `.psol`. |
| `POST` | `/api/open` | Open a `.psol` path. |
| `GET` | `/api/compare?baseline=sA&scenario=sB&node_id=` | Root EV and gap for both, plus per-hand strategy deltas. |

`/values`, `/equity`, and `/runouts` return 202 with `pending: true` the first time that identity is requested, then 200. Cached pages key on solution id, `analysis_revision`, node, and kind. A chance or terminal `/values` request is 400.

`/values` uses `units: chips` and `utility_basis: root_centered`. `local_offset` is what the client adds so a fold displays as 0. `ev_defined` is per hand. Undefined numbers are JSON null.

Node `/equity` has `model: check-down` in the JSON. `oop_equity` and `ip_equity` are range averages. Histograms are ten buckets: `equity_distribution` and `ip_equity_distribution`, each `{lo, hi, weight}`. `oop_hands` and `ip_hands` are `{combo, equity, weight}`.

## Libraries and equity jobs

| Method | Path | Role |
| --- | --- | --- |
| `GET` | `/api/templates` | `[{id, name}]` from `configs/templates` or `POKER_SOLVER_TEMPLATES`. |
| `GET` | `/api/templates/{id}` | `{id, text}`. `..` is 404. |
| `GET` | `/api/ranges` | `{id, name, folder}`. `id` may contain `/`. |
| `GET` | `/api/ranges/{id}` | `{id, folder, text}`. |
| `GET` | `/api/recent-solutions` | Up to 10 `{path, name, mtime}`. Missing files are dropped. |
| `POST` | `/api/recent-solutions/clear` | Empty the list. |
| `POST` | `/api/equity/jobs` | Equity job with no loaded solution. |
| `GET` | `/api/equity/jobs/{id}` | Job status and result. |

The recent-file sidecar is `~/.poker-solver/recent_psol.txt`, or `POKER_SOLVER_RECENT_FILE`.

`--max-pair-runouts` and `POKER_EQUITY_MAX_PAIR_RUNOUTS` cap node equity work. The flag wins. The library default is `kDefaultMaxPairRunouts` (1,100,000). Packaged Study passes `kStudyExplorerMaxPairRunouts` (51,369,120) so a full-range turn is allowed. A request over the cap fails before showdown evaluation.

## Checkpoint

`.psol` kind 1 is a street tree on `StreetBatchSolver`. Kind 2 is a legacy river tree on `RiverBatchSolver`. Algorithm tags are `0` vanilla, `1` CFR+, `2` linear, `3` DCFR, `4` PCFR+. Payload version 2 adds `locks_text`. Version 3 adds DCFR parameters and the PCFR+ vector `m`. Save and Open share a 2 GiB ceiling. Strategy edits are not in the file.
