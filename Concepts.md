# Concepts

Terms in the hold'em solver. Kuhn and Leduc use `CfrTrainer` with their own betting rules (`docs/auxiliary/reference/LEDUC.md`).

## Cards and ranges

**Heads-up.** Two players.

**OOP, player 0.** Acts first on every street. CLI and range files say OOP. `player0_expected_utility` is this seat.

**IP, player 1.** Acts second on each street.

**Card id.** `rank * 4 + suit`. Deuce is 0, ace is 48, step 4. Suits add 0 clubs, 1 diamond, 2 hearts, 3 spades. `Ah` is 50. `Ah`, `td`, and `10h` parse. Case-insensitive (`docs/HOLDEM.md`, `include/poker/card.hpp`).

**Combo.** One unordered private hand. `C(52, 2) = 1326`. For card ids `a < b`, index `a * (103 - a) / 2 + (b - a - 1)`. `combo_text` prints the higher rank first (`AhKd`).

**Range.** Nonnegative weight on each of the 1,326 combos. `Range::parse` (`include/poker/range.hpp`) takes comma-separated tokens: `AA` (6), `AKs` (4), `AKo` (12), `AK` (16), `QQ+`, `22-77`, `A2s-A5s`, `ATs+`, `AhKd`, `random` or `*` (1,326). Optional `:weight`. Last assignment wins. `remove_blockers` zeros combos that use a dead card.

**Blocker.** A board card or hero card, so the opponent cannot hold it. A hand can be structurally legal and still have zero reach under the average strategy.

**Joint distribution.** Ordered pairs `(h0, h1)`. Mass is `w0(h0) * w1(h1)` when the two hands and the board share no cards. Deals follow a fixed order. Zero mass rejects the game.

**Board.** 0, 3, 4, or 5 cards in the card layer. A street solve needs 3, 4, or 5. Length 3 deals turn and river. Length 4 deals the river. Length 5 deals no further card.

**Hand category.** High card, pair, two pair, trips, straight, flush, full house, quads, straight flush. The wheel `A-2-3-4-5` ranks as a five-high straight and loses to a six-high straight. Suits matter only for a flush or straight flush (`include/poker/hand_eval.hpp`).

**Category report.** On five cards, `category_composition` is strategy-weighted mass in those made-hand categories. On a flop or turn, the Study category query reports draw tags: flush draw, open-ender, gutshot, and on the flop, backdoors. A hand can carry more than one draw tag.

## Tree

**Public tree.** Betting lines stored once by `StreetBatchSolver`. The same actions exist on every turn card and every river card. `src/solver/postflop/tree.cpp`.

**Chance node.** A deal. The root chance deals both private hands. Later chance nodes deal the turn, the river, or both. No RNG.

**Infoset.** Acting player's hand, dealt cards, and public line. Opponent hole cards are omitted. Two IP hands that share the OOP hand share that OOP infoset.

**Slot.** Stored row for one public node, one legal runout, and one supported hand. One-action decisions have no slot. Probability is 1.

**Action.** Local index at a decision: check, bet, fold, call, raise, all-in. Maximum 8 actions.

**Terminal.** Fold or showdown. Payoff is net chips, then optional rake, ICM, and incentives.

**Pot and stack.** Chips. Stored as tenths. The pot was posted in equal shares before the solve. The stack is the amount behind at the start. `StreetConfig` has one stack for both players.

**Max raises.** Cap on facing raises per street. The opening bet does not count. `0` allows bets and forbids raises. A check-only node uses an empty bet list or `-`.

**All-in switch.** `allow_all_in`. Off: a listed size that does not fit the stack is dropped. Token `a` still adds all-in.

**Donk.** OOP bet size used when IP was the aggressor on the previous street and OOP acts first. A checked-through street uses the normal bet sizes.

**Geometric size (`e`).** Pot fraction that splits the stack still behind into equal bets over the streets left, including this street. With `S` streets left, pot `P`, and stack left `E`: `((1 + 2E/P) ^ (1/S) - 1) / 2`. `2e` and `3e` request that many bets. Computed at the decision.

**Pot cap.** `--pot-cap 1` cuts a larger bet or raise increment down to the pot, after calling when facing a bet. `0` leaves the size.

**Tree edit.** `TreeEditSet` line applied before training: `force`, `remove`, or `add-size`. Build Preview writes these into the solve draft.

**Abstraction.** Listed bet sizes. Hands are not bucketed. `street_solver` prints `abstraction: fixed bet sizes, not every legal chip amount`.

**Reference enumerator.** `StreetGame` walked by `CfrTrainer` under `--reference`. Same rules as the batch solver. Rejects trees above 200,000 terminals.

**Extensive game.** Interface required by `CfrTrainer`: `root`, chance and terminal tests, `p1_utility`, chance probabilities, `infoset`, `acting_player`, `action_count`, and child functions. `ExtensiveGame` checks this at compile time (`docs/ARCHITECTURE.md`).

## CFR

**Counterfactual regret.** At an infoset, for each action, the gain of that action over the strategy played, times opponent reach and chance reach. The acting player's own reach is not in this weight.

**Regret matching.** Current strategy. Probability is positive cumulative regret divided by the sum of positive regrets. If every regret is ≤ 0, the strategy is uniform (`src/solver/regret_matching.cpp`).

**Cumulative regret.** Sum of counterfactual regrets over iterations, per slot and action. CFR+ floors it at 0 after that player's pass. Vanilla, linear CFR, and DCFR leave the sign.

**Vanilla CFR.** One traversal updates both players. Regrets stay signed. The average weights each iterate by the acting player's reach.

**CFR+.** Default. Alternating passes. The strategy is frozen at the start of the pass. After the pass, that player's cumulative regret is floored at 0. The average also multiplies by the iteration index. `src/solver/postflop/algorithms/cfr_plus.hpp`.

**Frozen pass.** `--frozen`. Regret matching is written into the sigma workspace once and held for the pass. DCFR, PCFR+, and `--threads` above 1 require it on the public tree. Explorer calls it the frozen combo pass.

**Linear CFR.** Iteration `t` multiplies the new regret and the average contribution by `t`. `kuhn_solver` accepts `linear` and `linear_cfr`. Street schedules do not. Checkpoint tag `2` still names it.

**DCFR.** Discounted CFR. Default `(1.5, 0, 2)` (`include/solver/dcfr.hpp`). Alternating frozen passes, signed regrets, discount of the updating player's row after the pass, average weight `t^2`. Beta 0 makes the negative discount `1/2`. CLI: `--algorithm dcfr --frozen` on `street_solver`.

**PCFR+.** Regret matching uses cumulative regret plus `m`, the last pass's instantaneous counterfactual regret. Cold start sets `m` to 0. The CFR+ floor still runs after the pass. CLI: `--algorithm pcfr_plus --frozen` on `street_solver`. `.psol` version 3 can store `m`. Versions 1 and 2 load `m` as 0.

**Average strategy.** Reported strategy. Reach-weighted mix of the iterates. CFR+ also multiplies by the iteration index. The weight is the acting player's probability of reaching the infoset.

**Reach.** Product of strategy and chance probabilities on the path to a node. Opponent reach times chance reach weights counterfactual regret. The acting player's reach weights the average.

**Node lock.** Applied after regret matching while training uses that lock set. `FullNode` writes one probability row on every combo. `SelectedCombos` writes it on listed combo indexes. An all-zero row is rejected. Delete the lock to unlock. A lock may set an action to probability 0 (`include/solver/node_lock.hpp`).

**Strategy edit.** Session change to the stored average, for browse and EV. The next CFR update ignores it. Continue and resolve-locked drop it. Not stored in `.psol` (`include/solver/strategy_edit.hpp`).

**Resolve-locked.** Explorer keeps the current solution as a baseline and solves again under the locks. Default starts from zero regrets. `warm_start` keeps regrets and strategy sums and trains more. The new solve gets a new solution id.

## Evaluation

**Best response.** Strategy that maximizes one player's payoff against the opponent's frozen average. Exact on the solved tree. Ties take the lower action index. Computed from the deepest infoset up to the root.

**Nash gap, NashConv.** Sum of the two unilateral gains. Printed as `nash_gap`. With zero-sum chips this equals `u0(BR0) + u1(BR1)`. With rake, ICM, or incentives, use the sum of gains in `EvaluationResult`. Zero means neither seat gains by deviating on this tree.

**Accuracy.** NashConv / 2. `--accuracy` stops on this value. `accuracy_fraction_of_pot` divides Accuracy by the pot in chips. Nash gap divided by the pot is a different field.

**Chip EV.** Expected net chips of the average strategy, from the root, including chips already in the pot. `player0_expected_utility` is OOP chip EV when the payoff is chips.

**Action value.** For one hand at one decision, expected utility of forcing one legal action, then following the average. Probability 0 still has a value. Later decisions use the stored average. Study can show local chips (fold displays as 0) or the root-centered number.

**Equity.** Expected fraction of the pot won at showdown. A tie is worth one half. Units are a fraction in `[0, 1]`. `equity_calculator` enumerates boards. Study nodes call `StreetBatchSolver::checkdown_equity` and the cached rank tables.

**Pair-runout.** One legal hand pair times one board completion. Work unit of the equity enumerator. `kDefaultMaxPairRunouts` is 1,100,000. That allows a full-range river and rejects a full-range turn.

## Files

**`street-config 1`.** Line-oriented config. First line is the version. Each later line is one field (`board`, `pot`, `oop-range`, size lists). Unknown fields, repeated fields, and any version other than 1 are rejected. The parser does not build the tree. Format, parse, format returns the same text.

**`.psol`.** Checkpoint. Config text rebuilds the tree. Tables are regrets, strategy sums, and the completed iteration count. Kind 1 is the street engine. Kind 2 is the legacy river engine. Recent paths are in `~/.poker-solver/recent_psol.txt`, or `POKER_SOLVER_RECENT_FILE`. Cap 10.

**Solution id and job id.** Explorer publishes solutions as `sN` and jobs as `jN`. A new solve drops the previous solution id. Continue keeps the solution id and trains more iterations from the stored regrets.

**`memory_mib`.** Allocator budget in mebibytes (1,048,576 bytes). Default 1024. Counts bytes the engine requests.

**Sample.** Explorer progress chunk. `samples` (default 5, range 1–20) is how many eval points the UI requests across the iteration count. `street_solver --eval-every` sets how often Accuracy is measured when a threshold is set.
