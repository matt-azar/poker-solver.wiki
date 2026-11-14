# Solver internals

Flop, turn, and river share one public betting tree. Board length is 3, 4, or 5. Chance deals the remaining board cards from the joint range. Player 0 is out of position. Player 1 is in position.

The shipped trainer is CFR+. `trainDealByDeal` in `engine/src/solve/algorithms/cfr_plus.zig` does this for each iteration:

1. Freeze the current strategy.
2. Update player 0 on every deal.
3. Floor that player's regrets and freeze.
4. Update player 1 on every deal.
5. Floor that player's regrets and freeze.
6. Add 1 to `trained`.
7. Publish the average strategy.

`TrainConfig.iterations` is the number of those passes. `linear_weighting` defaults to true. The average weight is `max(trained, 0)` at the start of the pass. With the flag false, the weight is 1.

`trainFrozenCfrPlus` in `engine/src/solve/frozen_walk.zig` is the session trainer. `Session.trainGated` in `app/src/session.zig` is what `solve` calls. Arguments are the iteration count, an Accuracy target, the eval interval, and a time limit.

Study Settings lists CFR+, Vanilla CFR, and DCFR. The host calls `trainFrozenCfrPlus` for each label.

## Gap and Accuracy

The Nash gap is the sum of the two unilateral best-response gains. Accuracy is half the Nash gap. Both are filled in `engine/src/analysis/evaluation.zig`.

On a `solve` request, `accuracy` is the stop target. The default unit is a fraction of the pot. A non-positive target leaves the stop on the iteration cap and the time limit. `eval_every` is the iteration gap between checks. `samples` sets that gap when `eval_every` is omitted, and the host caps the gap at 10 iterations.

## Tables, locks, files

Training tables are `engine/src/solve/training_state.zig`.

Locks are `engine/src/solve/node_lock.zig`. Kind `full` writes one action row onto every combo. Kind `selected` writes that row onto the listed combo indexes. Scope `line` applies on every runout of that betting line. Scope `node` keeps the selected cards. An empty probability row is unlocked. A stored 0 is a locked frequency of 0.

Strategy edits are `engine/src/solve/strategy_edit.zig`.

A `.psol` file is version 4 (`formats/src/psol_v4.zig`). Magic is `PSOL`. The header is 32 bytes. Algorithm byte `1` is CFR+. Flag bits mark training state, overlays, and metrics. `OpenError` names are `LegacyCheckpointRejected`, `Kind2RiverRejected`, `UnsupportedFormat`, `InvalidPsol`, and `OutOfMemory`.

Equity for a node is `checkdownEquity` in `engine/src/analysis/equity.zig`. Terminal chips go through `engine/src/kernel/terminal.zig` in this order: chip payoff, rake, ICM, path incentives.

[[Engine IPC]] · [[Config]]
