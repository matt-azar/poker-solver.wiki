CFR stands for counterfactual regret minimization. It starts with a strategy for each player, evaluates the actions for each legal combo at each decision, then updates the strategies. It repeats this on the betting tree you built.

## One decision

A river combo checks 75% and bets 25%. Checking is worth 2 chips and betting is worth 6. The mix is worth `0.75 × 2 + 0.25 × 6 = 3` chips. Relative to the mix, checking costs 1 chip and betting gains 3.

CFR adds those differences to a running total for each action. The actual update weights the difference by chance and the opponent’s play along the line. Your own frequency of taking the line stays out of the regret update. This is how the solver can learn what to do at a decision it rarely reaches through its own play.

The next strategy splits its frequency in proportion to positive cumulative regret. With no positive regret it splits evenly. In the example, if the totals started at zero, the next mix bets 100%. The EVs can change on the next pass as the opponent adjusts.

## CFR+

Hold’em Study defaults to CFR+. It updates OOP and IP in separate passes and floors each updated regret total at zero after the pass. A previously bad action can start gaining frequency as soon as its regret turns positive. Vanilla CFR keeps negative totals.

The strategy you browse is an average across iterations. An iteration contributes more for a combo that takes the line more often. CFR+ also gives later iterations more weight.

## How close is the solve?

Freeze IP’s average strategy and find OOP’s best response. Measure OOP’s gain over the average strategy. Do the same with OOP fixed and IP responding. Add the gains for the Nash gap. Divide by two for accuracy.

If OOP can gain 0.4 chips and IP can gain 0.6, the Nash gap is 1 chip and accuracy is 0.5 chips. In a 100-chip starting pot, that is 0.5% of the pot. This measures how much each player can gain using the actions in the tree.

At equilibrium, any two actions a reaching combo genuinely mixes have equal EV. When studying a close spot, look at the EV difference for the exact combo. A small frequency change between two nearly equal actions can cost very little.

[[How the solver works]] has the implementation details.
