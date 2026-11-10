# Read a solve

After Solve finishes, the strategy for one decision is on screen. Buttons take you to the next action, or to the next board card when the node is a deal.

## Matrix

The grid is the player who is acting. A cell's color is the frequency you picked in the menu. The default frequency is the total of every bet and raise. You can switch the menu to one action.

The denominator is how often that group of hands reaches the node. A group that reaches and never bets shows 0. A group that does not reach shows no frequency. Open a cell for the suit combos and each action's probability.

Equity in the matrix, the hands list, and Value / Bluffs is shown to the nearest tenth of a percent. An equity of 0.555 is labeled 55.5%.

## EV

EV is in chips.

The default view is local. Chips already invested are treated as spent, so a fold shows 0. **Global** shows the chip result from the start of the solved hand, including those chips.

Per combo, each action has its own EV, and the mixed EV is the average of those using the strategy. A group line weights the combos by how often they reach the node. A group with no reach has no EV.

**Calculate EVs** runs this for the decision on screen. It is not computed while you are only looking at frequencies.

## Equity

Equity is the share of the pot a hand wins at showdown. A tie counts as half.

The Equity tab shows the OOP and IP averages, a histogram in ten bands from 0% to 100%, and the hands in the band you click. **Open in Equity** copies the weights of the hands that reach the node.

## Accuracy

Accuracy is the exploitability of the current strategy on this tree. The default unit is a fraction of the pot. Lower means closer to equilibrium. How that number is produced is in [[How CFR works]].

The Nash gap is twice the accuracy. The chart plots the gap across the samples taken during the run.

The strategy is an equilibrium of the sizes you allowed. It is not a solve of every legal chip amount.

## Categories

On a river, categories are made hands, from high card through straight flush. The fractions for one player sum to 1 over the hands that reach.

On a flop or turn, the tags are flush draw, open-ended straight draw, gutshot, and, on the flop only, backdoor flush and backdoor straight. A hand can have more than one tag, so the fractions need not sum to 1.

## Value / Bluffs

This tab lists hands that bet. A hand is included when its bet frequency is at least 1% and its reach is at least 0.005. Both cutoffs are in the settings menu.

The equity threshold defaults to 30%. One side of the threshold is value. The other side is bluffs. You can swap which side is which.

**At this node** uses equity on the current board. **After call** uses equity on the call of that hand's most likely bet or raise.

Columns are hand, bet percent, EV, equity, reach, and size. A row selects that combo on the matrix.

## Runouts

On a deal, each legal next card is listed. Its weight is how often the current strategy deals that card. A row opens that card.

**Compare cards on this line** shows the action mix for the same betting line on each turn or river card. Deal probability and reach are separate columns.

Next: [[Locks and saves]].
