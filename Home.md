# poker-solver

Heads-up no-limit Hold'em solver for one postflop tree. You set the board, the two ranges, the pot, the stack, and the bet sizes. The solver returns a strategy for that tree.

The board is a flop (3 cards), a turn (4), or a river (5). Streets still to come are dealt inside the tree. Every runout uses the same bet sizes.

## Players

The app is Holdem Study.

| Page | Contents |
| --- | --- |
| [[Players]] | What the app solves |
| [[Install]] | Windows setup |
| [[How CFR works]] | CFR and CFR+ in plain language |
| [[Build a spot]] | Enter the hand and run it |
| [[Read a solve]] | Strategy, EV, equity, accuracy |
| [[Locks and saves]] | Locks, compare, save |

## Developers

Source build, command line, and the engine.

| Page | Contents |
| --- | --- |
| [[Developers]] | Index of the code pages |
| [[Getting started]] | Build from source |
| [[Command line]] | Solver flags |
| [[Config]] | `street-config 1` and river JSON |
| [[How the solver works]] | Tree, CFR, pipeline |
| [[Study]] | Study UI map |
| [[Explorer API]] | Local HTTP routes |
| [[Repository guide]] | Directories and entry points |
| [[Concepts]] | Terms in the code |

Documented against `main` at `48ea498`. No public license. See `LICENSE` in the repository.
