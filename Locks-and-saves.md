# Locks and saves

Use the solved spot from [[Build a solution]]. Click **Study**. Follow the bet so IP is to act, or stay on OOP’s first decision. A lock applies to the decision that is open.

## Lock one hand

1. **Tree → Node locking…**. The dialog title is **Node Locking**.
2. Click **Selected combos**.
3. Click the hand on the grid. The count next to the buttons shows how many combos are selected.
4. Set the action sliders. The row must sum to 1. An all-zero row is rejected.
5. Click **Save & Close**.

**Full node** applies one mix to every combo at the decision.

Other buttons in the dialog:

| Button | Effect |
| --- | --- |
| Lock selected | Saves the selected combos on this board |
| Lock selected on line | Saves those combos on every runout of this line |
| Lock all hands | Saves one mix for every combo on this board |
| Lock line across runouts | Saves that mix on every runout of this line |
| Unlock selected | Removes the lock from the selected combos |
| Unlock node | Removes the lock at this node |
| Clear all locks | Removes every lock on the solution |
| Cancel | Closes the dialog and drops the unsaved draft |
| Seed from strategy | Copies the current frequencies into the sliders |
| Revert draft | Restores the sliders to the last seeded values |

The list **Locks on solution** shows the saved locks. The current node is marked.

## Resolve and compare

In the same dialog, **Resolve locked** trains again with the locks. Leave **Warm-start from current strategy** unchecked to start from zero regrets. Check it to keep the current training state.

**Resolve locked** is also under **Solve** and under **Tree**.

After that run, the previous solution is the baseline. **Compare to baseline** turns on. It is in the lock dialog, the **Solve** menu, and the **Tree** menu.

Click **Compare** in the center of the menu bar.

| Control | Effect |
| --- | --- |
| All hands | Every combo |
| Locked only | Combos with a lock |
| Sort `|Δ| max` | Largest frequency change first |
| Sort `Combo` | Alphabetical |
| Base | Frequency in the baseline |
| Scen | Frequency in the locked solve |
| Δ | Scen minus Base |

**Open in Study** returns to the node.

## Strategy editor

**Tree → Open strategy editor**.

This changes the frequencies used for the matrix and for EV. A lock is **Tree → Node locking…**.

| Button | Effect |
| --- | --- |
| Seed from strategy | Copies the trained mix into the sliders |
| Apply strategy edit | Stores the sliders for browsing |
| Clear selected edits | Clears the selected combos |
| Clear node edits | Clears this node |
| Clear all strategy edits | Clears every edit |

Rows must sum to 1. Until they do, the dialog shows `Cannot apply — probabilities must sum to 1`.

## Save

**File → Save solution…** writes a `.psol`. The file holds the tree, the training state, and the locks.

**File → Open solution…** loads a `.psol`.

**Library → Recent solutions** lists recent files. **Open** loads one and switches to **Study**. **Refresh** reloads the list.

**Templates** and **Range presets** are on the same page. **Apply** on a template fills Build. **Apply into** on a range preset chooses **OOP** or **IP**.

**Continue** on the status bar, or **Solve → Continue**, adds iterations to the open solution. Shortcut `C`. **Stop** is `X`.
