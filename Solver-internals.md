## Tree construction

`StreetBatchSolver` builds one public betting tree and reuses its structure across the legal runouts. The starting board sets the number of streets left. The size lists and betting rules determine the actions at each public decision. Tree edits apply before the training tables are allocated.

The root distribution gives each compatible pair of hole-card combos a probability proportional to the product of their weights. For a fixed pair, the next board card is uniform over the remaining deck. At a deal node, the range-level probability of a card depends on the pairs that reach it.

An information set is a public line and board plus the acting player’s combo. Each legal runout gets its own strategy rows. A combo can have a row and still have zero reach under the current strategy. Single-action rows have implicit probability 1.

## Range data at a node

| Field | Meaning |
| --- | --- |
| `reach` | The combo’s starting weight times the probabilities of its own actions along the line, with board conflicts removed. |
| `marginal` | The combo’s conditional probability after accounting for compatible opponent reach. Use it to aggregate frequencies and EVs. |
| `structural` | Whether the combo has support in the tree. A supported combo can have zero reach under the current strategy. |

Use `reach` to build a new tree from a node. The new tree accounts for card removal when it forms the joint distribution.

## A CFR+ iteration

1. Build a strategy from the current regrets and hold it fixed for OOP’s pass.
2. Walk the tree and add each action’s advantage over the mix to OOP’s regrets, weighted by chance and IP’s reach. Accumulate OOP’s strategy sum using own reach and the iteration weight.
3. Floor OOP’s regrets at zero. Refresh the strategy, run IP’s pass, and floor IP’s regrets.

The traversal carries reach by combo and evaluates showdown in batches. With multiple threads, a frozen pass splits work by the first future public card and reduces the results in card order. [CFR+ schedule](https://github.com/matt-azar/poker-solver/blob/main/src/solver/postflop/algorithms/cfr_plus.hpp)

Vanilla CFR keeps signed regret totals. DCFR discounts signed totals and weights later strategy samples more heavily. PCFR+ uses the previous pass’s instantaneous regret to predict the next mix. The production DCFR and PCFR+ schedules require frozen passes. [Algorithm schedules](https://github.com/matt-azar/poker-solver/tree/main/src/solver/postflop/algorithms)

## Evaluation

Normalize the strategy sums to get the average. Evaluate that profile, then compute a best response for each player with the other player fixed. The sum of the two deviation gains is NashConv. The accuracy stop uses half that sum, normally divided by the starting pot.

A node query evaluates the average profile on the selected line. For action EV it conditions on the actor’s combo and compatible opponent reach, forces one action, then follows the average. The equity query uses the reaching ranges and a check-down to showdown. [Mathematics](https://github.com/matt-azar/poker-solver/blob/main/docs/MATHEMATICS.md)

## Storage and continuation

The compact tables store regrets, strategy sums, and one reusable strategy workspace as floats. Value reductions use doubles. Memory planning estimates the engine’s allocator charges. Process RSS is a separate measurement.

A `.psol` stores the tree configuration and training tables so Continue can start with the same iteration count and schedule. It also stores node locks. [[Explorer API]]
