Hold’em Study is the React app in `desktop/`. It sends solve and inspection requests to `explorer`. In the Windows app, Tauri starts the bundled engine before the client connects. In development, run the engine and Vite in separate terminals. [[Build from source]]

## Where to make a change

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

## Keep the draft and the solve separate

Build edits the `SpotDraft`. The engine keeps the configuration and strategy of the published solution. Changing a Build range or size changes the next solve. Study reads the current solution’s configuration and node data.

Use the node payload’s child IDs to navigate. The status poll tracks the solve, and the selected-node request supplies the matrix. Study requests EV and equity when a decision opens. Keep those results tied to the solution, node, and analysis revision so a late result for the previous selection stays off the current matrix. [[Explorer API]]

Action values arrive in the root-centered basis. The EV display setting converts them to the local basis in the client. The reaching weights and the blocker-adjusted marginals serve different purposes. Use the former when transferring ranges into Build or Equity and the latter when aggregating strategy frequencies. [[Solver internals]]

## Assistant

The Assistant window uses the OpenAI provider configured in the app. Setup requests go through the draft transaction path. Study questions can use the current decision’s strategy and, once available, its EV and equity. See the [assistant implementation notes](https://github.com/matt-azar/poker-solver/blob/main/docs/STUDY_SETUP_ASSISTANT.md).

## Test the path you changed

Run `npm test` for the client and `poker_http_tests` for the engine workflow. For file dialogs, engine startup, or an installer change, run the packaged Windows app. The installer workflow builds the UI and bundles the engine that belongs to that build. [Windows installer workflow](https://github.com/matt-azar/poker-solver/blob/main/.github/workflows/windows-installer.yml)
