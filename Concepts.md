# Concepts

Words this repository uses, in the sense the code uses them. The hold'em solver is the subject. Kuhn and Leduc reuse the trainer and a few of the same words with their own betting rules (`docs/auxiliary/reference/LEDUC.md`).

## Cards, ranges, and seats

**Heads-up.** Two players. The street and river trees have no third seat.

**Out of position (OOP), player 0.** Acts first on every street of a flop, turn, or river solve. CLI flags and range files call this seat OOP. `player0_expected_utility` is this seat's expected value.

**In position (IP), player 1.** Acts second on each street.

**Card id.** `rank * 4 + suit`. Ranks run from deuce (0) through ace (48) in steps of 4. Suits add 0 clubs, 1 diamond, 2 hearts, 3 spades. `Ah` is id 50. Text forms `Ah`, `td`, and `10h` all parse. Parsing is case-insensitive (`docs/HOLDEM.md`, `include/poker/card.hpp`).

**Combo.** One unordered private hand. There are `C(52, 2) = 1326` of them. For card ids `a < b` the index is `a * (103 - a) / 2 + (b - a - 1)`. `combo_text` prints the higher rank first (`AhKd`).

**Range.** A nonnegative weight on each of the 1,326 combos. `Range::parse` (`include/poker/range.hpp`) accepts comma-separated tokens: `AA` (6 hands), `AKs` (4), `AKo` (12), `AK` (16), `QQ+`, `22-77`, `A2s-A5s`, `ATs+`, a specific `AhKd`, and `random` or `*` for all 1,326. An optional `:weight` is a nonnegative number. The last assignment wins. `remove_blockers` zeros combos that use a dead card.

**Blocker.** A card that cannot be in the opponent's hand because it is on the board or in the hero hand. Structural support (the hand can exist) is separate from strategic reach (the average strategy arrives there with positive probability).

**Joint distribution.** Ordered pairs `(h0, h1)`. Unnormalized mass is `w0(h0) * w1(h1)` when the two hands and the board share no cards. The solver deals those pairs in a fixed order. If the mass is zero, the distribution is empty and the game is rejected.

**Board.** 0, 3, 4, or 5 distinct cards at the poker layer. A street solve requires 3, 4, or 5. Length 3 includes the turn and the river as chance nodes. Length 4 includes the river. Length 5 is the river only.

**Hand category.** The evaluator's total order: high card, pair, two pair, three of a kind, straight, flush, full house, four of a kind, straight flush. The wheel `A-2-3-4-5` uses the five as its straight rank and loses to a six-high straight. Suits break a tie only by making a flush or a straight flush (`include/poker/hand_eval.hpp`).

**Made-hand composition.** On a five-card board, `category_composition` reports each player's strategy-weighted mass in those categories. On a flop or turn, Study's category query is a different model: multi-label draws (flush draw, open-ended straight draw, gutshot, and, on the flop, backdoors).

## The tree

**Public tree.** The betting structure stored once by `StreetBatchSolver`. The same actions exist on every turn card and every river card. Implementation: `src/solver/postflop/tree.cpp`.

**Chance node.** A point where the game deals cards instead of a player acting. The root chance deals the two private hands. Later chance nodes deal the turn, the river, or both. Probabilities do not depend on an RNG.

**Information set (infoset).** What the acting player knows: their own hand, the cards already dealt, and the public line. The opponent's hole cards are not part of it. Two IP hands that share the OOP hand share the OOP player's information set on that line.

**Slot.** The stored row for one (public node, legal runout, supported hand). One-action decisions have no slot; their probability is 1.

**Action.** A local index at a decision: check, bet a listed size, fold, call, raise a listed size, all-in. At most 8 actions are legal at one decision.

**Terminal.** Fold or showdown. The payoff is net chips, then optional rake, ICM, and incentives.

**Pot and stack.** Chip amounts. Internally, tenths of a chip. The pot is dead money already posted in equal shares. The stack is the chips each player still has behind at the start of the solve. Both players share one stack figure in `StreetConfig`.

**Max raises.** Cap on facing raises on a street. The opening bet does not count. `0` means bets are allowed and raises are not. Check-only trees use an empty or explicit-empty bet list, not this cap.

**All-in switch.** `allow_all_in`. When it is off, a listed size that does not fit the remaining stack is dropped. The token `a` still adds all-in.

**Donk.** An OOP bet size used only when IP was the aggressor on the previous street and OOP is first to act. A checked-through street leaves the normal bet sizes.

**Geometric size (`e`).** The pot fraction that splits the chips still behind into equal bets over the streets that remain, including the current street. With `S` streets left, pot `P`, and stack left `E`, the fraction is `((1 + 2E/P) ^ (1/S) - 1) / 2`. `2e` and `3e` ask for that many equal bets. Computed at the decision, from the pot and stack there.

**Pot cap.** `--pot-cap 1` cuts a larger bet or raise increment down to the pot, after calling when facing a bet. This is how the config expresses pot-limit on top of the no-limit action list. Zero leaves the size unchanged.

**Tree edit.** A `TreeEditSet` line that changes one public path before training: `force`, `remove`, or `add-size`. Study's Build Preview tree writes these into the solve draft.

**Abstraction.** The sense printed by `street_solver`: the tree uses the sizes you listed, not every legal chip amount. Hands are not grouped into buckets.

**Reference enumerator.** `StreetGame` walked by `CfrTrainer`, selected with `--reference`. Same extensive-game rules, a different implementation, used to check the batch solver. It refuses trees above 200,000 terminals.

**Extensive game.** The interface `CfrTrainer` requires: `root`, chance and terminal predicates, `p1_utility`, chance probabilities, `infoset`, `acting_player`, `action_count`, and child functions. `ExtensiveGame` checks the shape at compile time (`docs/ARCHITECTURE.md`).

## Learning a strategy

**Counterfactual regret.** At an information set, for each action, how much better that action would have been than the strategy actually played, weighted by the opponent's reach and by chance's reach. Hero's own reach does not weight the regret.

**Regret matching.** The current strategy. Each action's probability is its positive cumulative regret divided by the sum of positive regrets. If every regret is non-positive, the strategy is uniform (`src/solver/regret_matching.cpp`).

**Cumulative regret.** The sum of counterfactual regrets over iterations, stored per slot and action. CFR+ floors it at 0 after the player's pass. Vanilla, linear CFR, and DCFR leave it signed.

**CFR (vanilla).** One traversal updates both players. Regrets stay signed. The average strategy weights each iterate by the acting player's reach.

**CFR+.** The default. Players update on alternating passes. The strategy is frozen at the start of the pass. After the pass, only the updating player's cumulative regret is floored at 0. The average strategy also multiplies by the iteration index (1, 2, 3, …). Schedule file: `src/solver/postflop/algorithms/cfr_plus.hpp`.

**Frozen pass.** `--frozen`. Regret matching is computed once into the sigma workspace and held for the whole pass, so a child is reached with that frozen probability. DCFR, PCFR+, and `--threads` above 1 all require it on the public tree. Explorer calls this the frozen combo pass.

**Linear CFR.** Iteration `t` multiplies both the new regret and the average-strategy contribution by `t`. Available on `kuhn_solver` as `linear` or `linear_cfr`. The street batch schedules do not implement it. Checkpoint tag `2` still exists so an old file can name it.

**DCFR.** Discounted CFR, default parameters `(1.5, 0, 2)` from Brown and Sandholm (`include/solver/dcfr.hpp`). Alternating frozen passes, signed regrets, a discount of the updating player's whole row after the pass, average weight `t^2`. With beta 0 the negative discount is exactly 1/2. CLI: `--algorithm dcfr` and `--frozen` on `street_solver`.

**PCFR+.** Predictive CFR+. Regret matching sees cumulative regret plus `m`, the instantaneous counterfactual regret from the previous pass. Cold start sets `m` to 0. The CFR+ floor still runs after the pass. CLI: `--algorithm pcfr_plus` and `--frozen` on `street_solver`. A `.psol` payload version 3 can store `m`. Versions 1 and 2 reload it as a cold start.

**Average strategy.** The strategy the solver reports and evaluates. It is the reach-weighted (and, for CFR+, iteration-weighted) mixture of the iterates, not the last iterate. Own-reach means the weight is the acting player's probability of arriving at the information set.

**Reach.** The probability of arriving at a node, multiplying strategy probabilities and chance probabilities along the path. Opponent-and-chance reach weights counterfactual regret. The acting player's reach weights the average strategy.

**Node lock.** A constraint applied after regret matching, for as long as training runs with that lock set. `FullNode` writes one probability row onto every combo at the public node. `SelectedCombos` writes it only onto listed combo indexes. A row of zeros is rejected. An absent lock is unlocked. A lock that puts probability 0 on an action is a real constraint, not an unlock (`include/solver/node_lock.hpp`).

**Strategy edit.** A session overlay that rewrites the prepared average for browsing and EV. It does not constrain the next CFR update. Continue and resolve-locked discard it. It is not saved in the `.psol` (`include/solver/strategy_edit.hpp`).

**Resolve-locked.** Explorer route that keeps the current solution as a baseline and solves again under the locks. The default rebuilds from zero regrets. `warm_start` keeps the regrets and strategy sums and trains further. The new solve gets a new solution id.

## Measuring the result

**Best response (BR).** The strategy that maximizes one player's payoff when the opponent's average strategy is held fixed. Exact on the solved tree. Ties take the lower action index. Computed from the deepest information set back to the root.

**Nash gap, NashConv.** The sum of the two unilateral gains: how much player 0 gains by best-responding, plus how much player 1 gains by best-responding. Printed as `nash_gap`. Under zero-sum chips this equals `u0(BR0) + u1(BR1)`. With rake, ICM, or incentives, use the sum of gains from `EvaluationResult`, not that chip identity. Zero means neither seat has a profitable deviation on this tree.

**Accuracy.** NashConv / 2. This is the exploitability number the CLI and the `--accuracy` stop use. `accuracy_fraction_of_pot` divides Accuracy by the pot in chips. Do not divide the Nash gap by the pot and call that Accuracy.

**Chip EV.** Expected net chips under the average strategy, root-centered, including investments already in the pot. `player0_expected_utility` is OOP's chip EV when the payoff model is plain chips.

**Conditional action value.** For one hand at one decision, the expected utility of forcing a legal action once and following the average strategy afterward. A legal action with probability 0 still has a value. This is not a best response. Study can show it in local chips (fold displayed as 0) or in the root-centered number.

**Check-down equity.** Expected fraction of the pot won at showdown, tie worth one half, if no further betting is modeled. Units are a fraction in `[0, 1]`. `equity_calculator` computes it by enumerating boards. Study's node equity uses `StreetBatchSolver::checkdown_equity` and the cached rank tables. Either way it is not chip EV.

**Pair-runout.** One legal private-hand pair times one board completion, the work unit of the standalone equity enumerator. `kDefaultMaxPairRunouts` is 1,100,000, enough for a full-range river and not enough for a full-range turn.

## Files and session

**`street-config 1`.** Line-oriented config. First line is the version. Later lines are single fields (`board`, `pot`, `oop-range`, size lists, …). Unknown fields, repeated fields, and any version other than 1 are rejected. The parser does not build the tree. Format then parse then format yields the same text.

**`.psol`.** Checkpoint. The config text rebuilds the tree. The tables are the regrets, the strategy sums, and the completed iteration count for that tree. Kind 1 is the street engine. Kind 2 is the legacy river engine. Recent files are listed from `~/.poker-solver/recent_psol.txt` (override with `POKER_SOLVER_RECENT_FILE`), capped at 10.

**Solution id / job id.** Explorer names published solutions `sN` and jobs `jN`. A new solve expires the previous solution id. Continue keeps the same solution id and trains more iterations from the stored regrets.

**`memory_mib`.** Engine allocation budget in mebibytes (1,048,576 bytes each). Default 1024. This is the solver's own charge counter, not the operating system's resident set size.

**Sample.** Explorer's progress chunk. `samples` (default 5, clamped to 1–20) is how many eval points the UI asks for across the requested iterations. The street CLI's `--eval-every` is a different knob: it sets how often Accuracy is measured while a threshold is armed.
