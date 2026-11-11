Open **Build**.

| Cards | Street |
| --- | --- |
| 3 | Flop |
| 4 | Turn |
| 5 | River |

**Pot** is the amount in the middle. **Stack** is the effective stack behind. Same units for both.

**OOP** acts first. **IP** acts second.

## Turn example

| Build field | Input |
| --- | --- |
| Board | `Ks 8h 4s 2d` |
| Pot / Stack | `100` / `300` |
| OOP range (BB) | `KQ,KJ,88,44,A8s,AsJs,AsTs,76s` |
| IP range (BTN) | `AA,AK,KQ,KK,88,44,AsQs,AsJs,QJs,JTs` |
| Turn IP bets | `50` |
| River IP bets | `75` |
| Max raises / Iterations | `0` / `200` |

1. **Show range text**. Paste each range.
2. Clear the other bet, raise, and donk boxes.
3. Leave **Accuracy** and **Time limit** blank.
4. **Preview tree**. OOP starts with Check. IP can bet 50.
5. **Solve → Solve**.
6. Open **Study**. Follow **Check → Bet 50**.

## Ranges

Paint the grid, pick **Catalogue**, or paste range text.

| Text | Result |
| --- | --- |
| `KQs:0.5` | Each available suited combo at weight 0.5 |
| `KQs:0.5,KcQc:1` | Later token overrides that combo |

Board cards are removed from the range.

## Sizes

| Input | Action |
| --- | --- |
| `33, 75` | 33% pot and 75% pot |
| `20c` | 20 chips |
| `2.5x` | Raise to 2.5 times the opponent’s street total. Raise box. |
| `e` | Geometric over the streets left. On the river, all-in. |
| `a` | All-in |
| Blank or `-` | No bet, raise, or donk on that control |

A percent raise uses the pot after the call. IP bets 50 into 100. A `50` raise calls 50 and adds 100. The raise-to is 150.

**Turn donk** and **River donk** are OOP leads after IP bet the previous street. A solve that starts on the turn or river uses that street’s **OOP bets** for an opening lead.

**Max raises** counts raises after the opening bet. `1` allows the opening bet and one raise.

**Preview tree** lists the actions after size merges, stack caps, and tree edits. **Force**, **Remove**, and **Add size** edit one line.

## Assistant

**Assistant**. Example: `CO vs BB SRP, 100bb, flop Ks 8h 4s, CO opens 2.5bb`. [[Study assistant]]

## Continue or rebuild

| Control | Result |
| --- | --- |
| **Pause** | Browses the finished iterations |
| **Continue** | More iterations on that solution |
| **Solve** | New solve from the current Build inputs |

**Create Build spot** is on OOP’s first decision of the turn or the river. The draft copies that node’s board, reaching ranges, pot, and effective stack.

[[Read a solution]]
