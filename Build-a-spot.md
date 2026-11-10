# Build a spot

Open **Build** in Holdem Study. Enter the hand, then press Solve.

## The hand

| Field | What to enter |
| --- | --- |
| Board | 3, 4, or 5 cards. Example: `Ah Kd 7c`. |
| Pot | Chips already in the middle. |
| Stack | Chips behind for each player. Both players use this stack. |
| OOP range | The out-of-position range. OOP acts first. |
| IP range | The in-position range. |

Range text accepts `AA`, `AKs`, `AKo`, `AK`, `QQ+`, `22-77`, `ATs+`, and a single combo such as `AhKd`. A weight is `:0.5` after the hand. The last weight you set on a combo is the one that is kept.

You can also paint the 13×13 grid. The weight slider is the weight for the next paint. Click a cell that already has that weight to clear it. Drag to paint. Board cards are grey and cannot be selected.

**Range catalogue** imports a JSON range pack. Saved ranges in the catalogue can be edited in the app. **Swap** exchanges OOP and IP.

## Sizes

Build writes sizes as percents of the pot. `50` is half pot. `100` is pot.

| Entry | Result |
| --- | --- |
| A number | Percent of the pot. |
| Empty bet box | Check only. |
| Empty raise box | Use that street's bet sizes. |
| `-` | No raises. |
| `e`, `2e`, `3e` | Split the stack behind into that many equal bets over the streets left, including this one. On the river, `e` is all-in. |
| `a` | Add all-in. |
| `20c` | Bet 20 chips. |
| `2.5x` | Raise to 2.5 times what the opponent has put in on this street. |

Each street has its own bet, raise, and donk fields. A donk size is used when IP bet or raised the previous street and OOP is first to act. The flop has no donk.

Other switches, all optional:

- All-in threshold. A size that commits more than this fraction of the starting stack becomes all-in, when all-ins are allowed.
- Pot cap of 1. A larger bet or raise is cut down to the pot.
- No 3-bet. After a bet and a raise, the next player can only call or fold.
- Max raises. Counts raises you face. The first bet of a street does not count. `0` allows bets and forbids raises.
- Rake. A fraction of the pot at showdown or fold, with an optional chip cap. Leave both at 0 for no rake.
- Accuracy stop. The run stops when accuracy is at or below this fraction of the pot.
- Time limit. Seconds. The run stops after the current pass finishes.

## Tree preview

Preview starts collapsed. Open it to see the betting lines before you solve. Force keeps one action. Remove drops one action. Add size inserts one extra size. Those edits are part of the solve.

The preview also shows whether the tree fits in the memory budget. The default budget is 1024 MiB.

## Solve

**Solve** starts the run. If a run is already going, a second Solve is refused.

**Pause** keeps the iterations that have finished. You can browse that strategy and press **Continue** to train more.

**Stop** before any iteration finishes leaves you with no solution. **Stop** after at least one iteration keeps the finished work and marks the run cancelled.

**Continue** adds more iterations to the same saved state. Regrets carry forward. The algorithm stays the same.

## Start from a decision you are looking at

On the first OOP decision of the turn or the river, **Create Build spot from here** opens Build with the ranges that reach that node, the pot at that node, and the stack still behind. If IP bet the previous street, the donk sizes are filled in as the opening bets.

This action is not available when you are facing a bet. If the two stacks differ, the draft uses the smaller one.

Next: [[Read a solve]].
