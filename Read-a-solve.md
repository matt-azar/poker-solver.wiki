In **Study**, the matrix belongs to the player to act. Click an action above the matrix to follow it. Use the action history to go back. Click a hand class to see its suit combos under **Hands**.

## Strategy and EV

In the [[Build a spot]] example, follow **Check → Bet 50** and open `A8s`. At 200 iterations of CFR+, `As8s` calls almost every time with the nut flush draw. `Ac8c` and `Ad8d` nearly always fold. The cell looks mixed because it averages the suit combos that reach the decision.

**Actions** gives the frequency across the acting range. **Range** shows which hands reach the node. A hand that reaches and never calls has a 0% call frequency. A hand with zero reach has no frequency for the line.

Select **EV** or add **EV+Eq** from **Overlay**. EV and equity start loading when you open a decision. The strategy can appear while those numbers are still loading.

Action EV forces that action once, then follows the solved strategies. The mixed EV weights each action by its frequency for that combo. **Local EV** puts a fold at zero, so a call worth `+2` gains two chips over folding. **Global EV** measures from the start of the solved spot and includes earlier investment. Change the basis under **Settings → Open settings → EV display**.

## Compare rivers

Continue down **Check → Bet 50 → Call**. Before dealing the river, open **Runouts** and click **Refresh** to see OOP and IP EV by card. In the example, BB’s EV from the start of the turn solve is about +59 chips on `Qs` and +17 on `Qc`.

Click `Qs` to deal it. Follow BB’s check and choose **Compare cards**. The report holds the line fixed and shows how often BTN bets on each river. Both `Qs` and `Qc` have a 200-chip pot and a 150-chip bet available. On `Qs` the flush gets there. Click a row to open that decision on its river.

## Equity and betting ranges

Equity is the expected share of the pot if the reaching ranges check down. Use **Equity** in the lower panel to inspect either range and click an equity band to see its hands. **Open in Equity** copies the board and reaching ranges into the calculator.

Use **Categories** to see which draws reach a flop or turn decision, or how much of each range is one pair, two pair, and so on at a river decision. A combo can count under more than one draw.

Use **Value / Bluffs** to see which hands bet or raise above or below an equity cutoff. **At this node** uses the opponent range before the bet. **After call** uses the calling line for each combo’s most frequent aggressive size. The cutoff is a filter you set. A combo’s action EV is where you can check the cost of taking a different line.

Use the separate **Equity** workspace for a calculation from scratch. Enter two to six ranges and add any board or dead cards. Choose **Auto**, **Exact**, or **Monte Carlo**, then click **Calculate**.

## Accuracy

The status bar shows **Nash**, the sum of the two best-response gains. Accuracy is half that number. Set **Accuracy (pot fraction)** to `0.005` in Build for a 0.5% pot target. The stop uses the first check at or below that target. [[How a solver works]]
