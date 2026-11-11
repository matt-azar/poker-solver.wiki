# Read a solution

Click **Study** in the center of the menu bar after a solve reaches **Complete**.

This page uses the spot from [[Build a solution]]: river `Ah Kd 7c 4s 2h`, pot 100, stack 200, OOP `AA`, IP `KK`, **River OOP bets** `50`.

## The screen

Top strip: board, **Pot**, **Stack / SPR**, **To act**, **Line**.

Under that, the action history. Click an earlier step to go back.

The grid is the player to act. Buttons above the grid are the actions at this node. Click one to follow it.

The right side is **Actions**, then **Hands**. Click a cell. **Hands** lists the suit combos in that cell.

The bottom panel is the lower dock. **View → Show lower dock** opens it if it is hidden. Tabs:

| Tab | Contents |
| --- | --- |
| Compare runouts | The same line on each turn or river card |
| Equity | Equity histogram and hands in a band |
| Categories | Made hands, or draw tags on a flop or turn |
| Value / Bluffs | Hands that bet or raise |

**View → Dual range layout** shows both matrices. **View → Single matrix** returns to one.

## Follow the bet

1. **To act** reads OOP. The grid is aces.
2. Click the bet button above the grid.
3. **To act** reads IP. The grid is kings.
4. Click a cell. **Hands** lists `KsKc` and the other king combos that the board allows. The board uses `Kd`, so that combo is absent.

**Strategy**, **Range**, and **EV** sit above the grid.

| Button | Grid |
| --- | --- |
| Strategy | Action frequencies |
| Range | Weight of hands that reach the node |
| EV | Action EV. Disabled on a deal or a showdown. |

A hand that reaches and takes an action 0% of the time shows 0 for that action. A hand with no reach shows no frequency.

## EV and equity

**Overlay** is next to the mode buttons.

| Overlay | Cell text |
| --- | --- |
| Off | Frequencies only |
| EV | Action EV |
| Eq | Equity |
| EV+Eq | Both |

`EV…` or `Eq…` means that number is still loading. **Color** tints cells by the overlay. **Weight fill** sets the cell height from the range weight.

**Settings** (the gear) → **EV display**:

| Setting | Fold |
| --- | --- |
| Local EV (Fold = 0) | 0 |
| Global EV (root-centered) | Chip result from the start of the solve, including chips already in the pot |

Action EV is the result of taking that action once and then following the solved strategy. Mixed EV weights those action EVs by the combo’s frequencies.

Equity is the showdown share of the pot for the ranges that reach the node. A tie is half. The **Equity** tab lists OOP and IP averages, ten bands, and the hands in the band you click.

**Solve → Calculate EV** requests action EVs for the open decision. Opening a decision also starts that load.

## Runouts, categories, bets

**Compare runouts** is on the top strip when the board has 4 or 5 cards and the node is a decision. The same control is the first lower-dock tab. It holds the betting line and lists each card. Click a row to open that card.

**Categories** on a river lists made-hand shares. On a flop or turn it lists draw tags. One combo can carry more than one draw tag.

**Value / Bluffs** lists hands that bet or raise.

| Control | Effect |
| --- | --- |
| At this node | Equity on the current board |
| After call | Equity after the call of that combo’s most used bet or raise |
| Equity threshold | Percent cutoff. The `<` / `>` button picks the side. |
| Refresh | Reloads the list |
| Gear | Minimum bet percent and minimum reach |

## Equity tab in the menu bar

**Equity** in the center of the menu bar is a separate calculator. It takes 2 to 6 ranges. Board and dead cards are optional. Choose **Auto**, **Exact**, or **Monte Carlo**, then **Calculate**.

From Build, **Open ranges in Equity** fills that calculator from the current board and ranges.

## Accuracy on the status bar

**Nash** is the sum of the two best-response gains, in chips and as a percent of the pot. Accuracy is half of the chip Nash gap. **Accuracy (pot fraction)** on Build is the stop target. `0.005` stops at 0.5% of the pot. An empty box leaves the target off, and the run stops at **Iterations** or **Time limit (s)**.

[[How a solver works]]
[[Locks and saves]]
