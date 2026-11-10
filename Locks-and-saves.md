## Lock an opponent tendency

Suppose BB calls every `A8s` on the turn in the [[Build a solution]] example. See how BTN bets when that response is fixed.

1. Save the original solution with **File → Save solution…**.
2. Follow **Check → Bet 50** to BB’s decision. Open **Tree → Node locking…**.
3. Choose **Selected combos** and select `A8s`. Set Call to `1` and Fold to `0`. Frequencies for the selected combos must sum to 1. Choose **Save & Close**.
4. Run **Solve → Resolve locked**. Return to BTN’s turn decision and open **Compare**. The **|Δ| max** sort puts the biggest frequency changes first. In the example, locking the calls costs BB about 0.8 chips of root EV.

**Full node** applies one mix to every combo at the decision. To free a combo or a node again, use **Unlock selected** or **Unlock node**. Resolve again to study the revised constraints.

A locked resolve starts from scratch by default. **Warm-start from current strategy** carries over training state. Compare uses the previous in-session revision as the baseline. Save the new solution under a separate filename if you want to keep both.

## Try a mix without solving again

Use **Tree → Open strategy editor** to change the mix used for browsing and EV. Clear the edit to get the trained mix back. These edits last for the session and are cleared when you continue or resolve. Use a node lock if you want the solver to adapt around a fixed strategy.

## Reopen and continue

**File → Save solution…** writes a `.psol` with the tree configuration, trained state, and locks. Open it with **File → Open solution…** or from **Library → Recent solutions**. Choose **Continue** to add iterations to the saved solution.
