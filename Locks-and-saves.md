## Lock

Example uses the turn solve in [[Build a solution]]. Lock BB to call every `A8s`.

1. **File → Save solution…** on the original.
2. Follow **Check → Bet 50**. **Tree → Node locking…**
3. **Selected combos**. Select `A8s`. Call `1`. Fold `0`. Selected rows sum to 1. **Save & Close**.
4. **Solve → Resolve locked**. Open BTN’s turn decision. **Compare**. Sort **|Δ| max**.

In the example, the lock costs BB about 0.8 chips of root EV.

| Control | Result |
| --- | --- |
| **Full node** | One mix for every combo at the decision |
| **Unlock selected** | Clears the selected combos |
| **Unlock node** | Clears the node |
| **Warm-start from current strategy** | Keeps the training state |
| Default resolve | Starts from zero regrets |

Compare uses the previous in-session revision as the baseline. A separate filename keeps both solutions.

## Strategy editor

**Tree → Open strategy editor** changes the mix used for browsing and EV. Clear restores the trained mix. Continue and Resolve locked drop the edits. The edits are session-only.

A node lock is the constraint **Resolve locked** trains under.

## Files

**File → Save solution…** writes a `.psol` with the tree, training state, and locks. **File → Open solution…** or **Library → Recent solutions** opens one. **Continue** adds iterations.
