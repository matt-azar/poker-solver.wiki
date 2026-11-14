# Engine IPC

`solver-engine` speaks protocol 2 on stdin and stdout. One frame is a little-endian `u32` byte length plus a UTF-8 JSON object. Logs go to stderr. The process argument is `--launch-id`.

Source: `host/src/ipc.zig`, `host/src/dispatch.zig`, `host/src/main.zig`. The Study shell encodes the same frames in `desktop/src-tauri/src/solver_engine.rs` and `desktop/src-tauri/src/solver_ipc.rs`.

## Envelope

| Field | Meaning |
| --- | --- |
| `v` | Protocol version. Value `2`. |
| `kind` | `request`, `reply`, or `progress`. |
| `request_id` | Caller id. The matching reply uses the same id. |
| `job_id` | Job id, or `null`. |
| `op` | Operation name. |
| `ok` | `true` or `false` on a reply. |
| `error_code` | Set when `ok` is false. |
| `error_message` | Set when `ok` is false. |
| `body` | JSON value. |

A request with `kind` other than `request` returns `invalid_frame`. A bad payload returns `invalid_frame`. An unknown `op` returns `unknown_op`.

## Operations

| `op` | Body | When it runs |
| --- | --- | --- |
| `ready` | | Process is up. |
| `status` | | Phase, iteration, Accuracy, last error. |
| `get_config` | | Current `street-config 1` text. |
| `begin_config` | `config_text` | Compile a spot. Async. |
| `tree_preview` | `config_text` | Tree shape. The session stays idle. |
| `plan_memory` | `config_text` | Memory plan. The session stays idle. |
| `solve` | `iterations`, `accuracy`, `time_limit`, `eval_every`, `samples` | CFR+ on the current session. Async. |
| `resolve_locked` | Same train fields as `solve` | Train under the current locks. Async. |
| `pause` | | Pause the active begin or train. Needs `job_id` while one is active. |
| `cancel` | | Cancel that `job_id`. |
| `save` | `path` | Write a `.psol`. Async. |
| `open` | `path` | Read a `.psol`. Async. |
| `node` | `node_id` | One node. Async. |
| `values` | | Action values. Async. |
| `equity` | | Equity. Async. |
| `categories` | | Hand categories. Async. |
| `prioritize_analysis` | | Shift worker budget toward inspection. |
| `list_locks` | | Current locks. |
| `put_lock` | See below. | Add or replace a lock. |
| `delete_lock` | `node_id`, optional `hand_index` | Remove a lock. |
| `list_strategy_edits` | | Current edits. |
| `put_strategy_edit` | Node, kind, `probs` | Add or replace an edit. |
| `delete_strategy_edit` | `node_id`, optional `hand_index` | Remove an edit. |
| `start_equity_job` | | Start a standalone equity job. |
| `get_equity_job` | `job_id` | Job status. |
| `cancel_equity_job` | `job_id` | Cancel that equity job. |

`begin_config`, `solve`, `resolve_locked`, `node`, `values`, `equity`, `categories`, `save`, and `open` reply when the host accepts the work. Completion shows up on `status`.

`solve` in phase `idle` returns `invalid_session` and the message `call begin_config before solve`. A second train returns `busy`. A file with `has_training` false returns `cannot_continue`.

## Lock body

`put_lock` fields:

| Field | Meaning |
| --- | --- |
| `node_id` | Decision node. |
| `kind` | `full` or `selected`. Default `full`. |
| `scope` | `node` or `line`. Default `node`. |
| `probs` | One number per legal action. |
| `hand_indices` | Combo indexes. Required for `selected`. |

`probs` length must match the action count. A solve already running returns `busy`.

[[Solver internals]] · [[Study UI]]
