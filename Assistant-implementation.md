# Assistant implementation

Client-side Study assistant. Player page: [[Study assistant]]. UI map: [[Study UI]].

Documented against `main` at `1904b0b`. Product spec: `docs/STUDY_SETUP_ASSISTANT.md`. Pack index: `docs/ai-context/README.md`.

`StudyAssistantWindow` (`desktop/src/features/assistant/StudyAssistantWindow.tsx`) calls `createOpenAiUnifiedChatClient`. `createFakeAssistantProvider` serves tests. Solve requests stay on `explorer` through the solve commands.

## Turn routing

`classifyAssistantTurnIntent` in `desktop/src/domain/assistant/unifiedChat.ts` returns `setup`, `qa`, or `clarify`.

- A leading how, what, where, why, when, who, which, "can I", or "explain" is `qa`.
- "Can you" plus a mutation verb is `setup`.
- `set up`, `prepare`, `duplicate`, a board change, or a numeric assignment to pot, stack, or iterations is `setup`.
- A mutation verb with no clear target is `clarify`. The reply is: "Do you want me to change the Build draft, or explain how to do it in the app?"

`qa` uses `answer_user`. `setup` uses `emit_study_setup_proposal` once. Evidence tools may run first, for at most `ASSISTANT_EVIDENCE_TOOL_MAX_ROUNDS` (3). Request text is capped at `ASSISTANT_MAX_TEXT_LENGTH` (2000).

## OpenAI request

`OpenAiAssistantProvider` posts to `https://api.openai.com/v1/chat/completions`. `OPENAI_ASSISTANT_DEFAULT_MODEL` is `gpt-4.1-mini`. Temperature is 0. The setup-only provider forces `tool_choice` onto `emit_study_setup_proposal`. The unified client also offers `answer_user` and the evidence tools.

The user JSON carries the text, the setup summary, the preference summary, capabilities, `draftRevision`, and profile metadata: id, display name, classification, seats, stack, open size, format, stakes label, pot type, `legacyPreset`. That metadata omits full range weights.

System text is assembled in `desktop/src/domain/assistant/contextPacks.ts` from the generated packs, imported as Vite `?raw` strings.

## Tools

| Tool | Role |
| --- | --- |
| `answer_user` | Help text. Leaves Build unchanged. |
| `emit_study_setup_proposal` | Proposal kinds: `prepare_study`, `update_study`, `duplicate_study`, `clarify`, `unsupported`, `unrelated`. |
| `query_node_strategy` | Action mix for IP or OOP on the current Study node. |
| `list_bluff_candidates` | Value / Bluffs join on the current node. Default equity threshold 0.30, minimum bet frequency 0.01, minimum reach 0.005, limit 15, cap 25, sort `betFreq`. `equityMode` is `node`. |
| `query_selected_hand_analysis` | Selected hand: strategy, mixed EV, per-action EV, equity. |

`STUDY_EVIDENCE_DEFERRED_TOOLS` lists `compare_runouts` and `compare_baseline_scenario`. Those names have no executor.

`StudyEvidenceHost.navigateTo` is present for tests. The evidence functions in this pass leave it unused. `fetchNode` can peek one node and leave the Study selection as it is. `ensureNodeAnalysis` waits on the Study scheduler for up to 12,000 ms, polling every 120 ms.

## From proposal to Build

`createAssistantSession` in `workflow.ts` interprets, then `resolveAssistantProposal` in `resolve.ts` builds a `SetupDraftResult`. The session applies nothing itself. A new send cancels the run in flight.

The revision is frozen when the message is sent. `isStaleProposal` rejects the write if `draftRevision` has moved. The window shows "Setup changed while the assistant ran — regenerate the proposal". `commitAssistantSetup` keeps the frozen revision. The stale path returns that failure. `force` belongs to **Apply anyway**.

Create resolution:

1. Seat-by-action composition via `composeSpotFromSeatActions`, when the pot type and both positions are set and the player has not selected a non-synthetic profile. Provenance `seat_action_composed`.
2. `generatedRanges` after `validateGeneratedRanges`. 8,000 characters per side. Minimum combo mass 0.5. Provenance `model_generated`.
3. `interpolateFromIds` with two ids. `interpolateProfilesByStack` in `desktop/src/domain/profiles/interpolate.ts` uses `linear_stack_blend`. `t = (target - low) / (high - low)` on `startingStackBb`. Seats, pot type, stakes label, and format must match. `t` outside 0 to 1 throws. Provenance `interpolated`.
4. Exact catalogue match. `legacyPreset` rows are excluded from exact match.

On create, a missing stack becomes 100bb and a missing stakes label becomes cEV (`DEFAULT_RAKE_ENVIRONMENT`). `stakesLabel` selects catalogue ranges. Solve rake changes through `fieldEdits.rakeRate` and `fieldEdits.rakeCap`.

`fieldEdits` accepts `pot`, `stack`, `iterations`, `accuracy`, `timeLimit`, `threads`, `memoryMib`, `algorithm` (`cfr_plus`, `cfr`, `dcfr`), `samples`, `maxRaises`, `mergeThresholdPct`, `potCap`, `rakeRate`, `rakeCap`, `noThreeBet`, `donkFlop`, `donkTurn`, `donkRiver`, `incentives`, `edgeTags`. Negative pot, stack, or memory is rejected, as are zero threads and a fractional iteration count. Street sizes travel on `treeEdits` and `intent.treePreset` (`oopFlop`, `ipFlop`, and the turn and river bet, raise, and donk fields).

`derivePostflopPotAndStacks` turns a 100bb start and a 2.5bb open, with the BB calling, into pot 5.5bb and stack 97.5bb.

`commitAssistantSetup` calls `studyStore.applySetupDraft` and builds an `ApplicationReceipt`: before, after, changed fields, range provenance, conflicts, `canSolve`. The chat line after a write comes from `chatContentFromReceipt`.

The window commits when `commitPending` succeeds, then switches the workspace to Build. **Apply to Build** appears when that commit fails and the result still contains a patch. **Apply anyway** passes `{ force: true }` and is shown when `conflicts.length > 0`.

`undoSetupTransactionGuarded` restores a key only while the current value still equals the value after the apply. Keys that differ are named in the message.

## Context snapshot

`ASSISTANT_CONTEXT_SNAPSHOT_VERSION` is 2 in `contextSnapshot.ts`.

`build` holds the draft revision, board, pot, stack, solve rake, range-source label, and range previews. `publishedSolution` holds the solution id, its own board, pot, stack, Nash gap, iterations, and phase. The node block carries the path, seat, actions, and strategy when strategy is loaded. The selected-hand block and the readiness flags ride along. `formatContextIndicator` joins `indicatorParts` for the window title.

## Credentials

`desktop/src/platform/credentials.ts`. Service name `openai_assistant`.

Inside Tauri the lookup is `assistant_secret_get`, then the browser key if the native store is empty. Outside Tauri the lookup is the browser key only.

`desktop/src-tauri/src/lib.rs` stores the map in `assistant_secrets.json` under the app config directory and sets Unix mode `0o600` after the replace. This tree has no OS keychain store and no authenticated backend proxy.

## Context packs

Edit the fragments in `docs/ai-context/source/`: `surface.md`, `setup-rules.md`, `help-body.md`, `unified-extra.md`. Regenerate with:

```sh
cd desktop && npm run sync:ai-context
cd desktop && npm run check:ai-context
```

`check:ai-context` diffs the committed packs against a fresh assembly, rejects stale UI phrases, and checks that the Build labels named in the packs still exist in `BuildWorkspace.tsx`.

## Tests

`npm test` uses the fake provider. The live harness is `desktop/scripts/run-assistant-live-eval.mjs`, with cases in `liveEvalCases.ts`.

```sh
cd desktop
HOLDEM_STUDY_OPENAI_KEY=... npm run test:assistant-live
```

`OPENAI_API_KEY` is accepted as well. With an empty key the script exits 0 and prints `skipped`. Ordinary CI skips the live harness.

## Files

| Piece | Path |
| --- | --- |
| Router | `desktop/src/domain/assistant/unifiedChat.ts` |
| OpenAI adapter | `desktop/src/domain/assistant/openaiProvider.ts` |
| Session | `desktop/src/domain/assistant/workflow.ts` |
| Resolve | `desktop/src/domain/assistant/resolve.ts` |
| Evidence | `desktop/src/domain/assistant/studyEvidence.ts` |
| Snapshot | `desktop/src/domain/assistant/contextSnapshot.ts` |
| Generated-range guard | `desktop/src/domain/assistant/generatedRanges.ts` |
| Receipt | `desktop/src/domain/assistant/applicationReceipt.ts` |
| Commit | `desktop/src/domain/assistant/commitAssistantSetup.ts` |
| Window | `desktop/src/features/assistant/StudyAssistantWindow.tsx` |
| Layout | `desktop/src/state/assistantWindowStore.ts` |
| Credentials | `desktop/src/platform/credentials.ts` |
| Stack blend | `desktop/src/domain/profiles/interpolate.ts` |
| Pot and stack derivation | `desktop/src/domain/setup/derive.ts` |
