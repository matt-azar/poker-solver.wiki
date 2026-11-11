Open **Build**. Use three board cards to start on the flop, four for the turn, or five for the river. **Pot** is the amount in the middle before anyone acts on that street. **Stack** is the effective stack behind. Use the same units for both.

Put the player who acts first in **OOP**. For a turn solve after a flop bet and call, give the bettor a betting range and the caller a calling range. The solve starts from those ranges.

## Run a turn solve

Use this small tree to study BB’s defense against a half-pot turn bet and BTN’s follow-up on the river. The ranges are simplified for the example.

| Build field | Input |
| --- | --- |
| Board | `Ks 8h 4s 2d` |
| Pot / Stack | `100` / `300` |
| OOP range (BB) | `KQ,KJ,88,44,A8s,AsJs,AsTs,76s` |
| IP range (BTN) | `AA,AK,KQ,KK,88,44,AsQs,AsJs,QJs,JTs` |
| Turn IP bets | `50` |
| River IP bets | `75` |
| Max raises / Iterations | `0` / `200` |

Use **Show range text** to paste each range. Clear the other bet, raise, and donk boxes. Leave **Accuracy** and **Time limit** blank for the example. Open **Preview tree** and confirm OOP starts with Check and IP can bet 50 chips. Choose **Solve → Solve**, then open **Study**. Follow **Check → Bet 50** to see BB’s response.

## Enter ranges

Paint the grid, pick a chart from **Catalogue**, or paste range text. `KQs:0.5` gives each available suited combo half weight. To set one combo separately, put it later in the list, as in `KQs:0.5,KcQc:1`. Board cards are removed from the playable range.

## Enter sizes

| Input | Action |
| --- | --- |
| `33, 75` | 33% pot and 75% pot. |
| `20c` | 20 chips. |
| `2.5x` | Raise to 2.5 times the opponent’s total on this street. Use this in a raise box. |
| `e` | Geometric sizing over the streets left. On the river, this is all-in. |
| `a` | Add all-in. |
| Blank or `-` | Skip this bet, raise, or donk option. |

A percentage raise applies to the pot after the call. If IP bets 50 into 100, a `50` raise calls 50, then adds 100. The raise is to 150.

Use **Turn donk** or **River donk** for OOP leads after IP was aggressive on the previous street of the tree. If the solve starts on the turn or river, put any opening lead in that street’s **OOP bets** box.

**Max raises** counts raises after the opening bet. Set it to 1 for a bet and one raise. **Preview tree** shows the actions the solver will use, including size merges, stack caps, and tree edits. Use **Force**, **Remove**, or **Add size** there to change a specific line.

## Draft a solution with the Assistant

Open **Assistant** and enter an OpenAI API key. Ask it to fill in Build with a request like `CO vs BB SRP, 100bb, flop Ks 8h 4s, CO opens 2.5bb`. Check the range source, pot, stack, and sizes before solving. Specify the solve’s rake rate and cap separately if you want rake applied postflop. The window, the questions it can answer, and undo are on [[Study assistant]].

## Run it longer or start a new solution

**Pause** keeps a browsable solution once an iteration has finished. **Continue** adds iterations to that solution. **Solve** starts over from the current Build inputs.

To change the tree from a particular turn or river, open OOP’s first decision on that street and choose **Create Build spot**. The draft takes the board, reaching ranges, pot, and effective stack from that decision. Check the new tree before solving.

[[Read a solution]]
