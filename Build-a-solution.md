# Build a solution

The center of the menu bar has **Study**, **Build**, **Equity**, **Compare**, and **Library**. Click **Build**.

A new session opens with this draft:

| Field | Value |
| --- | --- |
| Board | `Ah Kd 7c 4s 2h` |
| Pot | `100` |
| Stack | `200` |
| OOP | `AA` |
| IP | `KK` |
| Bet, raise, and donk boxes | empty |
| Max raises | `1` |
| Merge threshold (%) | `10` |
| Pot cap | `0` |
| Iterations | `200` |
| Accuracy (pot fraction) | empty. Placeholder `off`. |
| Time limit (s) | empty. Placeholder `off`. |

OOP acts first on each street. IP acts second. Both players use **Stack**. **Pot** is the chips already in the middle. Use the same unit in both boxes.

## Run the opening draft with one bet

1. Under **Betting tree**, in **River OOP bets**, type `50`.
2. Click **Preview tree**.
3. Click **Refresh preview**.
4. The root lists Check and a bet of half the pot.
5. Click **Solve** on the status bar, or open the **Solve** menu and click **Solve**. Press `S` when the cursor is outside a text box.
6. The status bar shows **Building**, then **Solving**, with **Iter**, **EV**, and **Nash**.
7. When the phase reads **Complete**, click **Study**.

[[Read a solution]] uses this spot.

**Pause**, **Continue**, and **Stop** are on the status bar and in the **Solve** menu. **Pause** finishes the current iteration and leaves a solution you can browse. **Continue** adds iterations. **Stop** ends the run. **Solve** starts a new run from the current Build draft. A second **Solve** stays disabled while one is running.

If **Solve** is disabled, the red list at the top of Build names the missing field. An empty **Board** shows `Required for a postflop solve`.

## Enter a different hand

| Field | What to type |
| --- | --- |
| Board | 3, 4, or 5 cards, separated by spaces. `Ks 8h 4s` is a turn. `Ks 8h 4s 2d` is the turn with the turn card. Five cards is a river. |
| Pot | Chips in the middle before the first action of this solve. |
| Stack | Chips behind for each player. |
| Max raises | Raises after the first bet of a street. `0` allows bets and no raises. `1` allows one raise. |

Ranges are under **Ranges**. Each side has **Catalogue**, **Show range text**, **Clear**, **Undo**, and **Redo**. **Swap** exchanges OOP and IP.

1. Click **Show range text** on OOP.
2. Replace the text. Repeat for IP.
3. Or click **Catalogue** and pick a chart. That chart replaces the range text.
4. Or paint the 13×13 grid. **Paint weight** is the weight of the next paint. Click a cell that already has that weight to clear it.

Range text examples:

| Text | Result |
| --- | --- |
| `AA,KK` | Those hands at full weight |
| `KQs:0.5` | Each available suited combo at weight 0.5 |
| `KQs:0.5,KcQc:1` | The later token sets `KcQc` |

Cards on the board are removed from the range.

**Open ranges in Equity** copies the board and both ranges into the **Equity** tab.

## Bet sizes

Boxes, in order:

- Flop OOP bets, Flop IP bets, Flop OOP raises, Flop IP raises
- Turn OOP bets, Turn IP bets, Turn OOP raises, Turn IP raises, Turn donk
- River OOP bets, River IP bets, River OOP raises, River IP raises, River donk

There is no flop donk box.

Separate sizes with commas. `50 75` is rejected. `50, 75` is two sizes.

| Token | Result |
| --- | --- |
| `50` or `50%` | 50% of the pot |
| `150` | 150% of the pot |
| `0.5` | Half pot |
| `20c` | 20 chips |
| `2.5x` | 2.5 times the bet being faced. Use this in a raise box. |
| `e` | Geometric size over the streets left, including this street. On the river, all-in. |
| `2e`, `3e` | That many geometric sizes |
| `a` | All-in |
| empty bet box | Check only |
| empty raise box | No raises |
| empty donk box | No donk |
| `-` | Empty list, same as an empty box |

A percent raise uses the pot after the call. IP bets 50 into a pot of 100. A raise of `50` calls 50 and adds 100. The raise-to is 150.

**Turn donk** and **River donk** are used when IP bet the previous street and OOP is first to act. On a solve that starts on the turn or the river, an opening lead goes in that street’s **OOP bets** box.

**Pot cap** `0` leaves the cap off. **No 3-bet** limits the street to a bet and a call or fold after one raise. **Merge threshold (%)** `0` turns merging off. The opening value is `10`.

**Save tree** and **Open tree** open **Betting trees**. A saved tree stores sizes and line edits. It leaves the board, the ranges, and the stop fields alone.

## Preview tree

**Preview tree** starts collapsed. Expand it and click **Refresh preview**.

Each decision lists its actions with **Force**, **Remove**, and **Add size…**. Those buttons add a line under **Applied edits**. **Drop** removes one line. **Clear edits** removes all of them. **Solve** uses the edits.

The preview also shows **Plan peak** and **Budget**. **over budget** means the tree is above the memory setting.

## Stop fields

| Field | Effect |
| --- | --- |
| Iterations | Maximum iterations |
| Accuracy (pot fraction) | Stop when accuracy is at or below this fraction of the pot. Empty is off. `0.005` is 0.5% of the pot. |
| Time limit (s) | Stop after this many seconds, at an iteration boundary. Empty is off. |

The gear at the right of the menu bar opens **Settings**. **Algorithm** is `CFR+`, `Vanilla CFR`, or `DCFR`. **EV display** is `Local EV (Fold = 0)` or `Global EV (root-centered)`. **Threads** and **Memory MiB** are in the same dialog.

[[Read a solution]]
