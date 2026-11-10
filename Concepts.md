## Hands and reach

| Term | Meaning in the solver |
| --- | --- |
| Combo | A specific two-card hand such as `As8s`. |
| Range weight | The starting weight assigned to one combo. Compatible hand-pair weights are multiplied and normalized to deal the hands. |
| Reach | A combo’s starting weight times the probabilities of its own actions on the line, with board conflicts removed. |
| Marginal | The conditional probability of a combo after accounting for compatible opponent reach. Use it to average strategy frequencies or EVs at a node. |
| Structural support | The combo can occur at the node with a legal opponent hand. It can have support with zero reach under the current strategy. |

When rebuilding a spot from a node, use its reach weights for both ranges. The new tree accounts for blockers when it forms the joint distribution.

## Tree and strategy

A public node is a board and action history. At a **decision**, one player acts. At a **chance node**, a card is dealt. A **terminal** settles a fold or showdown. An **information set** adds the acting player’s private combo to a decision.

The current strategy comes from regret matching. The average strategy comes from normalizing accumulated strategy sums. Study displays the average, with any session strategy edits applied. [[How a solver works]]

## Values

| Term | Meaning in the solver |
| --- | --- |
| Action EV | Force one action at the node, then follow the strategy on the remaining line. A zero-frequency action can have a defined EV. |
| Mixed EV | Average the action EVs using that combo’s frequencies. |
| Equity | Expected pot share at showdown under a check-down. |
| NashConv | Sum of the gains from the two unilateral best responses. |
| Accuracy | Half of NashConv, reported in chips or as a fraction of the starting pot. |

## Files

`street-config 1` specifies the game. `strategy-report 1` records a CLI solve summary. `.psol` stores enough training state to reopen and continue a solve. [[Config]] · [[Command line]] · [[Locks and saves]]
