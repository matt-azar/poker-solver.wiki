# Players

Holdem Study solves one heads-up postflop spot.

You give it a board, two ranges, a pot, a stack, and a list of bet and raise sizes. The board is already dealt: 3 cards starts on the flop, 4 on the turn, 5 on the river. The solver plays the streets that are left. A flop solve deals the turn and the river. A turn solve deals the river. A river solve has no more cards to come.

The sizes you enter are the only sizes in the tree. The same sizes are used on every turn card and every river card.

OOP acts first on each street. IP acts second. Both players have the same stack behind. The pot is money already posted, split evenly.

The run produces a strategy for that tree, and a number for how far that strategy still is from equilibrium.

| Page | Contents |
| --- | --- |
| [[Install]] | Install Holdem Study on Windows |
| [[How CFR works]] | How the solver finds a strategy |
| [[Build a spot]] | Ranges, sizes, and Solve |
| [[Read a solve]] | The matrix, EV, equity, and accuracy |
| [[Locks and saves]] | Lock a line, compare two runs, save the file |

[[Developers]] is the code documentation.
