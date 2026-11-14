# Study UI

React 19 app in `desktop/`. Package version 0.1.6. Vite 8. Zustand 5. Tauri 2.5. The shell is Rust 1.83 in `desktop/src-tauri/`.

`npm run tauri dev` starts the shell. The shell starts `solver-engine` and the UI calls `solver_engine_request`. [[Build from source]] · [[Engine IPC]]

## Source

Paths are under [desktop/src](https://github.com/matt-azar/poker-solver/tree/main/desktop/src).

| Behavior | Start here |
| --- | --- |
| Build fields, range paint, tree preview | `features/build/`, `state/studyDraft.ts`, `domain/betSizes.ts` |
| Solve, continue, pause, stop, file dialogs | `commands/studyCommands.ts`, `commands/solutionFiles.ts`, `platform/` |
| Action and board navigation | `features/study/`, `features/tree/`, `state/studyStore.ts` |
| Matrix and runout views | `features/matrix/`, `features/analysis/` |
| Locks and strategy edits | `features/locks/`, `features/strategy/` |
| Equity calculator | `features/equity/`, `state/equityStore.ts` |
| Compare | `features/compare/` |
| Library | `features/library/` |
| IPC client | `engine/client.ts`, `engine/ipcProtocol.ts`, `domain/types.ts` |
| Shell bridge | `src-tauri/src/solver_engine.rs`, `src-tauri/src/solver_ipc.rs` |

## Draft and solution

Build edits `SpotDraft`. The published solution keeps its own configuration and strategy. The next solve sends the current draft as `begin_config`, then `solve`. Study reads the published solution.

Navigation uses child ids on the `node` payload. `status` tracks the solve. `values` and `equity` load for the open decision. `analysis_revision` on status is the cache key along with the solution and the node. Local EV for the matrix is `localEvBaseline` in `domain/browse.ts`.

## Assistant

The chat window is `features/assistant/StudyAssistantWindow.tsx`. Setup writes go through the draft transaction. Node reads use the open decision. [[Assistant implementation]]

## Tests

`cd desktop && npm test` runs Vitest. `zig build test` runs the engine, app, formats, and host tests. File dialogs, engine startup, and the installer are the packaged Windows app. [Windows installer workflow](https://github.com/matt-azar/poker-solver/blob/main/.github/workflows/windows-installer.yml).
