React app in `desktop/`. Solve and inspection requests go to `explorer`. The Windows app starts the bundled engine from Tauri before the client connects. Development runs the engine and Vite in two terminals. [[Build from source]]

## Source

| Behavior | Start here |
| --- | --- |
| Build fields, range paint, tree preview | `features/build/`, `state/studyDraft.ts`, `domain/betSizes.ts` |
| Solve commands and file dialogs | `commands/studyCommands.ts`, `commands/solutionFiles.ts`, `platform/` |
| Follow an action or board card | `features/study/`, `features/tree/`, `state/studyStore.ts` |
| Matrix, combo inspector, runout views | `features/matrix/`, `features/analysis/` |
| Locks and strategy edits | `features/locks/`, `features/strategy/` |
| Standalone equity calculator | `features/equity/`, `state/equityStore.ts` |
| HTTP requests and response types | `engine/client.ts`, `domain/types.ts` |

Paths in the table are under [desktop/src](https://github.com/matt-azar/poker-solver/tree/main/desktop/src).

## Draft and solution

Build edits `SpotDraft`. The published solution keeps its own configuration and strategy. The next solve uses the current draft. Study reads the published solution.

Navigation uses child IDs on the node payload. Status polls track the solve. The selected-node request supplies the matrix. EV and equity load when a decision opens. Cached results are keyed by solution, node, and `analysis_revision`. [[Explorer API]]

`/values` are root-centered. The EV display setting converts them to local EV in the client. Range transfer into Build or Equity uses reaching weights. Frequency aggregation uses blocker-adjusted marginals. [[Solver internals]]

## Assistant

OpenAI provider. Setup requests go through the draft transaction. Node reads use the open decision’s strategy, EV, and equity when loaded. [[Assistant implementation]]

## Tests

`npm test` for the client. `poker_http_tests` for the engine workflow. File dialogs, engine startup, and the installer: packaged Windows app. [Windows installer workflow](https://github.com/matt-azar/poker-solver/blob/main/.github/workflows/windows-installer.yml)
