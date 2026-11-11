**Study**. The matrix is the player to act.

Click an action above the matrix to follow it. The action history goes back. Click a hand class for suit combos under **Hands**.

## Strategy and EV

Turn example from [[Build a solution]]. Follow **Check → Bet 50**. Open `A8s`. At 200 iterations of CFR+:

| Combo | Action |
| --- | --- |
| `As8s` | Call almost always |
| `Ac8c`, `Ad8d` | Fold almost always |

The cell frequency is the reach-weighted average of those combos.

| Label | Value |
| --- | --- |
| **Actions** | Frequency across the acting range |
| **Range** | Hands that reach the node |
| Reach, action frequency 0 | 0% for that action |
| Reach 0 | No frequency |

**Overlay → EV** or **EV+Eq**. EV and equity load when a decision opens. Strategy can show first.

| Quantity | Definition |
| --- | --- |
| Action EV | That action once, then the solved strategies |
| Mixed EV | Action EVs weighted by that combo’s frequencies |
| **Local EV** | Fold is 0 |
| **Global EV** | From the root, including earlier investment |

**Settings → Open settings → EV display** switches Local and Global.

## Runouts

Continue **Check → Bet 50 → Call**. Before the river, **Runouts → Refresh**. OOP and IP EV by card.

In the example, BB’s EV from the start of the turn solve is about +59 chips on `Qs` and +17 on `Qc`.

Click `Qs`. Follow BB’s check. **Compare cards** holds the line and lists BTN’s bet frequency on each river. `Qs` and `Qc` both have a 200-chip pot and a 150-chip bet. Click a row to open that river.

## Equity, categories, value

Equity is the showdown share of the pot for the reaching ranges. A tie is half.

**Equity** in the lower panel lists a range and its bands. Click a band for the hands. **Open in Equity** copies the board and reaching ranges into the calculator.

**Categories** on a flop or turn lists draw tags. On a river it lists made-hand shares. A combo can carry more than one draw tag.

**Value / Bluffs** lists hands that bet or raise relative to an equity cutoff.

| Mode | Equity used |
| --- | --- |
| **At this node** | Current board, opponent range before the bet |
| **After call** | Calling line of that combo’s most frequent bet or raise |

The cutoff is the filter on the panel. Action EV for the combo is on the same row.

The **Equity** workspace takes 2 to 6 ranges, an optional board, and optional dead cards. **Auto**, **Exact**, or **Monte Carlo**, then **Calculate**.

## Accuracy

The status bar **Nash** is the sum of the two best-response gains. Accuracy is half of Nash. **Accuracy (pot fraction)** `0.005` in Build is 0.5% of the pot. The solve stops at the first check at or below the target.

[[How a solver works]]
