Run `explorer --port 8765`. It listens on `127.0.0.1`. Start a solve with JSON and poll status until the server publishes a solution ID.

```sh
curl -sS http://127.0.0.1:8765/api/solve \
  -H 'Content-Type: application/json' \
  -d '{"board":["Ah","Kd","7c","4s","2h"],"pot":100,"stack":100,"oop_range":"AcAd,5c5d","ip_range":"KsKc","oop_bets":[1],"ip_bets":[],"max_raises":0,"allow_all_in":0,"frozen":1,"iterations":40}'

curl -sS http://127.0.0.1:8765/api/status
```

Use `solution_id` and `root_node_id` from the finished status to request the root. Follow the child IDs returned by the node endpoint. A job ID identifies a run. A solution ID identifies the published state you can browse or continue.

## Setup and training

| Request | Result |
| --- | --- |
| `POST /api/config` | Parse a config in `{"text":"…"}` for the client. |
| `POST /api/plan-memory` | Estimate a job’s engine memory and report whether it fits. |
| `POST /api/tree-preview` | Return the preview tree and its memory plan. |
| `POST /api/solve` | Start a fresh solve. Returns 202 and a job ID on acceptance. |
| `GET /api/status` | Read progress, evaluated EV and gap, and published IDs. |
| `POST /api/pause`, `POST /api/stop` | Request an interruption. Pass `{"job_id":"jN"}` to target a particular run. |
| `POST /api/solutions/{id}/continue` | Train more iterations on a published solution. Body includes `iterations`. |

The job’s `accuracy` is a target in fractions of the starting pot. Status reports the measured `accuracy_chips` and `nash_gap` separately.

## Browse and analyze

Use `/api/solutions/{id}/nodes/{node_id}` as the prefix for these requests.

| Method and suffix | Result |
| --- | --- |
| `GET` with no suffix | Board, line, actions, children, and any strategy rows at the node. |
| `GET /values` | Decision action EVs and mixed EVs in root-centered chips. |
| `GET /equity` | Showdown equity for the reaching ranges. |
| `GET /categories` | Made-hand or draw composition on the current board. |
| `GET /runouts` | At a deal node, EVs and probability by next card. |
| `POST /analysis` | Queue selected-node analysis. Send `{"metrics":["values","equity"]}` for both. |
| `GET /analysis` | Look up the selected node’s analysis without queuing work. |

The individual values, equity, and runout routes can return 202 while work is pending. Read the result on a later request. Key cached analysis by solution ID, `analysis_revision`, node ID, and metric. A continuation can change the revision while keeping the solution ID.

## Revisions and files

| Request | Result |
| --- | --- |
| `GET /api/solutions/{id}/config` | Read the configuration used to build the solution. |
| `GET /api/solutions/{id}/export` | Export the solution report. |
| `GET`, `PUT`, `DELETE /api/solutions/{id}/locks` | List, apply, or remove training constraints. |
| `GET`, `PUT`, `DELETE /api/solutions/{id}/strategy-edits` | Manage session edits to the strategy used for inspection. |
| `POST /api/solutions/{id}/resolve-locked` | Solve with the locks and retain the previous revision for comparison. |
| `GET /api/compare?baseline=sA&scenario=sB&node_id=…` | Read root EV and gap for both revisions and action deltas at one decision. |
| `POST /api/solutions/{id}/save`, `POST /api/open` | Write or load a `.psol`. The body supplies `path` on the engine’s filesystem. |
| `GET /api/recent-solutions` | List recent checkpoint paths. |

The file endpoints operate on local paths. Keep the explorer bound to loopback.

## Presets and standalone equity

Read presets from `GET /api/templates` and `GET /api/ranges`. Append an ID to read its text.

Start a standalone calculation with `POST /api/equity/jobs`. Use `GET /api/equity/jobs/{id}` for progress, append `/result` for the result, or send `POST /api/equity/jobs/{id}/cancel` to stop it.

See the [HTTP implementation](https://github.com/matt-azar/poker-solver/blob/main/src/explorer/server_http.cpp) and [workflow test](https://github.com/matt-azar/poker-solver/blob/main/tests/unit/test_explorer_workflow.cpp) for request validation and lifecycle cases.
