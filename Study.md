# Study

React UI in `desktop/` over the explorer HTTP API. The player guide is [[Players]]. Engine behavior is in [[How the solver works]]. Endpoints are in [[Explorer API]]. Packaging and the full capability table are in `docs/DESKTOP_UI.md`.

Documented against `main` `48ea498`.

## Run

```sh
./build/explorer --port 8765
cd desktop && npm install && npm run dev
```

Open `http://127.0.0.1:5173`. Vite proxies `/api` to `127.0.0.1:8765`.

After `npm run build`, explorer serves `desktop/dist` at `http://127.0.0.1:8765`. If `desktop/dist` is absent, explorer serves `legacy/ui/`.

The Windows installer starts `holdem-explorer.exe` on `127.0.0.1:8765` before the UI connects. See [[Getting started]].

Stack: React 19, TypeScript, Vite, Zustand. Desktop shell is Tauri 2. The UI talks to the engine only through HTTP (`desktop/src/engine/client.ts`).

## Screens

| Surface | What it uses |
| --- | --- |
| Build | Spot fields, range catalogue, collapsed tree preview. Solve posts the same draft the preview used. |
| Matrix | One decision. 13×13 frequencies, action buttons, combo inspector. |
| Board picker | Next card at a chance node. Turn and river edits keep the line when the rewrite is legal. Flop edits after a later card is dealt are unsupported. |
| Equity tab | Range equity, ten buckets on `[0, 1]`, band filter, hand rows. |
| Categories | Made-hand fractions on five cards. Draw tags on flop and turn. |
| Value / Bluffs | Hands that bet, joined from strategy, equity, and action values. Default equity threshold 30%. Bet frequency at least 1%. Reach at least 0.005. **At this node** and **After call**. |
| Node locking | `Tree → Node locking…`. Paint grid and frequency sliders. Hands panel is read-only. |
| Strategy editor | Separate from locks. Session overlay on the average. |
| Compare | Two solution ids at one decision node. |
| Library | Recent `.psol` files (cap 10) and range folders. |
| Assistant | Menu bar **Assistant**. Needs an OpenAI credential in the product UI. |

Equity labels in the matrix, Hands panel, and Value / Bluffs round to the nearest tenth of a percent. `0.555` displays as `55.5` (`desktop/src/domain/matrixDisplay.ts`).

## Solve controls

| Control | Request |
| --- | --- |
| Solve | `POST /api/solve`. 409 if a solve is already running. |
| Pause | `POST /api/pause`. Publishes a browsable solution with `paused` true after an iteration finishes. |
| Stop | `POST /api/stop`. Before any finished iteration, nothing is published. After one iteration, the finished work is published with `cancelled` true. |
| Continue | `POST /api/solutions/{id}/continue`. Same solution id. More iterations from the stored regrets. |

Status polls show the iteration every iteration. EV and Nash gap refresh at least every 10 iterations. `samples` (default 5, range 1–20) is how many of those eval points the UI asks for.

Action values default to local chips. Fold displays as 0. A Global toggle shows the root-centered chip value from `/values`.

## Build

Tree preview starts collapsed. The flop donk field and the betting-tree hint text are not on the form. The Spot heading and the header solve button were removed in `#195`.

Preview is one `POST /api/tree-preview`. The response has public actions and a nested memory `plan`. Force, remove, and add-size in that tree become `tree_edits` on Solve.

**Create Build spot from here** is on a street-start OOP turn or river decision. The draft uses reaching ranges, the node pot, and the effective stack. Donk sizes are copied into the opening bets when IP bet the previous street. Root actions are checked with tree-preview before Build opens. A decision facing a bet is not supported. Uneven stacks use the minimum.

Blank bet boxes are check-only. A blank raise box uses that street's bet sizes. `-` removes raises. `e`, `2e`, `3e`, `a`, `75%`, `20c`, and `2.5x` are stored as tokens and expanded at the node.

Range catalogue import is Build → **Range catalogue** → Import JSON. Pack files live in `configs/range-profiles/`. The client imports them directly.

## Locks and edits

A lock is sent with `PUT /api/solutions/{id}/locks`. `kind` is `full` or `selected`. Probabilities are nonnegative and sum to 1. An all-zero row is rejected. Probability 0 on one action is a stored lock. Delete unlocks.

**Resolve locked** posts `/resolve-locked`. The current solution stays as a baseline. The default rebuilds from zero regrets under the locks and publishes a new solution id. `warm_start` keeps regrets and strategy sums.

Strategy edits use `/strategy-edits`. They change the average used for browsing and EV. Continue and resolve-locked drop them. They are not written into `.psol`.

## Files

Save and Open use `.psol`. Payload version 2 stores locks. Version 3 also stores DCFR parameters and the PCFR+ vector `m`. Recent files come from `GET /api/recent-solutions` (cap 10).

Templates: `GET /api/templates`. Ranges: `GET /api/ranges`, including nested folders such as `open/utg-open`.

## Assistant

The assistant is a client-side chat. It can answer help questions and propose a setup (`SpotDraft`) from the range catalogue, generated ranges, or interpolation. Context packs are `docs/ai-context/`, generated from `docs/ai-context/source/`. CI runs `check:ai-context`.

A pot type is required. If rake is omitted, the draft uses chip EV. If the stack is omitted, the draft uses 100bb. Credentials go in Tauri secret storage in the packaged app. The browser prototype may use `holdem-study-openai-key` in `localStorage`. Do not commit keys. Tests use a fake provider. `HOLDEM_STUDY_OPENAI_KEY=... npm run test:assistant-live` is outside ordinary CI.
