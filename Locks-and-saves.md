# Locks and saves

## Node lock

A lock forces frequencies at one decision. The solver then trains again under that constraint.

Open it from **Tree → Node locking**. Paint the grid or move the sliders. **Save & Close** stores the lock.

A lock can cover every combo at the node, or only the combos you select. The frequencies must sum to 100%. A row that is all zeros is rejected. Setting one action to 0% is a real lock. To remove the lock, delete it.

**Resolve locked** solves again with the locks in place. The solve you had stays available as the baseline, and the new solve gets its own place in the file list. By default the new solve starts from scratch. Warm start keeps the current regrets and adds more iterations under the locks.

## Strategy edit

The strategy editor changes the frequencies you are looking at, so EV and the matrix match the mix you typed. It does not change training.

Continue, and Resolve locked, both drop strategy edits. The edits are not written into the save file. Clearing an edit restores the trained average.

## Save

**Save** writes a `.psol` file. **Open** loads one. The file keeps the spot, the regrets, and the locks, so Continue resumes the same run.

The app keeps the 10 most recent files. A path that no longer exists drops off the list. Reopening one uses the same checks as Open.

## Compare

Compare takes two saved solves and one decision. It shows root EV and the accuracy gap for each, then the strategy of each hand and the difference. Locked hands are marked.

## Assistant

**Assistant** in the menu bar answers questions and can fill in a Build draft.

It needs an OpenAI key in the app. You must set a pot type. If you leave rake blank, the draft uses chip EV with no rake. If you leave the stack blank, the draft uses 100 big blinds.

The draft can come from the range catalogue, from a generated range, or from a blend of nearby saved ranges. If the draft conflicts with what is already on Build, you apply it yourself.
