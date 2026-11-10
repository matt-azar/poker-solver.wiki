# How CFR works

How the solver picks a strategy. No code. The default in Holdem Study is CFR+.

CFR is counterfactual regret minimization. It is a way to walk the betting tree over and over until neither player can gain much by changing only their own play.

## What the solve is looking for

A strategy says, for every decision, how often you take each allowed action with each hand.

A decision is one player, one public line, and one private combo. You do not know the opponent's cards. AhKd and AsKs each have their own mix.

The target is an equilibrium of the tree you built. At equilibrium, if your opponent keeps their mix, you cannot raise your EV by changing your mix, and they cannot raise theirs by changing theirs. The sizes you left out of the tree are not part of that claim.

The run does not jump to that mix. It starts from "every action equally often" and adjusts.

## The tree

The board you enter is already dealt. A flop solve then deals every remaining turn and every remaining river. A turn solve deals every remaining river. A river solve has no more cards. Nothing is sampled. Every legal card is included, weighted by how the current strategy reaches it.

Both players have the same stack behind. The pot is already posted, split evenly. OOP acts first on each street.

Chips are zero-sum before rake. What OOP wins, IP loses.

## One pass in words

An iteration is one pass over the tree with the current strategy.

For every decision the pass asks a chip question:

If I take this action here, and after that both of us follow the current strategy, what is my EV?

It asks that for every allowed action, and it also knows the EV of the mix you are using now. The gap between one action and the mix is the raw regret of that action on this pass.

Bet is worth 4 chips more than your current mix, so the bet picks up regret in its favor. Check is worth 4 chips less, so the check picks up regret against it.

Those gaps are added up across the pass. The next strategy is built from the running totals.

## Why the reach weight is there

The gap is multiplied by how often the opponent and the cards reach that decision. Your own frequency of reaching it is left out.

That is the counterfactual part. A hand you currently play rarely still gets a full update, as if you had arrived there. Otherwise a hand you never bet with would never learn that betting had become right.

The multiplier is the same for every action at that decision. It scales the regrets. It does not change which action is ahead.

## How the next mix is chosen

This step is regret matching.

Keep only the positive totals. Split the next strategy in proportion to those totals. An action whose running total is 0 or negative is dropped. If every total is 0 or negative, play every action equally again.

Example. After some passes the totals at one decision are bet 6, check 0, fold 3. The next mix is bet 6/9, check 0, fold 3/9.

The totals carry forward. One good pass does not wipe the earlier passes.

## The strategy on screen is the average

The mix used on the latest pass is not the strategy you study.

The app shows the average of the mixes used along the way. Each pass is weighted by how often you reached the decision. A line you reach on 1% of hands counts as 1% in the average.

Early passes are usually far from the equilibrium. The average is what moves toward it, and the accuracy number is computed on that average.

## CFR+

CFR+ is the default. It changes three things about the plain walk.

**One player at a time.** Pass 1 updates OOP completely, then updates IP completely. Pass 2 does the same. During your pass, both strategies stay frozen. The regrets for all of your decisions are added up, and only then is your strategy rebuilt. The opponent's totals are not touched on your pass.

**Negative totals are wiped.** After your pass, any action total below 0 is set to 0. An action that has been a net loss is forgotten. If that action becomes right later, it has to earn its way back from 0. This rule is called regret matching+.

**Later passes count more in the average.** Pass number 10 counts ten times as much as pass 1, on top of the reach weight. The first clumsy passes fade.

## Vanilla CFR

Vanilla CFR is the other choice in the algorithm menu.

Both players update in a single walk. Negative totals are kept, so an action that was bad for a long time needs many good passes before it is used again. Every pass counts equally in the average, still weighted by how often you reached the decision.

## A river you can finish by hand

The project checks this spot. River `Ah Kd 7c 4s 2h`. Pot 100. Stack 100. The only bet is all-in. OOP holds aces or fives, equal weight. IP holds kings.

The chip results for OOP:

| Line | Aces | Fives |
| --- | --- | --- |
| Check | +50 | −50 |
| Bet, and kings fold | +50 | +50 |
| Bet, and kings call | +150 | −150 |

Checked, this is a 50 chip pot share. Called, the all-in adds the 100 behind.

The equilibrium:

- Aces always bet.
- Fives bet half and check half.
- Kings call half and fold half.
- OOP's EV is +25.

Check the mixes against the table. Kings call half, so a bet is worth half of the fold result and half of the call result.

Aces for betting: half of +50 plus half of +150 is +100. Checking is +50. Betting wins by 50 chips, so aces never check.

Fives for betting: half of +50 plus half of −150 is −50. Checking is also −50. Fives are indifferent, and betting half is an equilibrium choice.

When aces always bet and fives bet half, a bet that kings see is aces 2/3 of the time and fives 1/3 of the time. Calling is worth (2/3)×(−150) + (1/3)×(+150) = −50 for kings. Folding is also −50. Kings are indifferent, and calling half is an equilibrium choice.

OOP's EV is half the time aces at +100 and half the time fives at −50, which is +25.

Now the same spot from a cold start. Totals begin at 0, so the first mix is even: every hand bets half, and kings call half.

**OOP's first pass**, against kings calling half.

Aces. Betting is worth +100. Checking is worth +50. The even mix is worth +75. Betting is 25 ahead. Checking is 25 behind. After the wipe, only the bet keeps a positive total, so aces bet every time from the next pass on.

Fives. Betting is worth −50. Checking is worth −50. The gap is 0. Fives stay on the even mix, which is the equilibrium bluff rate.

**IP's first pass**, after OOP has been updated. Aces now always bet. Fives still bet half. Kings are facing the 2/3 and 1/3 mix above, so calling and folding are both worth −50. The gap is 0. Kings stay on calling half.

From the second pass on, the mix being played is the equilibrium. The average still contains the first pass, where everyone bet or called half and OOP's EV of that mix is +12.5. Later passes are the +25 mix, and they are weighted more, so the average climbs toward +25 and the accuracy shrinks.

The project's checked CFR+ run of this spot is 24.9999102275 for OOP at 4,000 iterations. The Nash gap was 2.45089917903 at 40 iterations and 0.196997733488 at 4,000.

## What accuracy is measuring

After the average is formed, each player is allowed to play a perfect reply against the other player's average, on this same tree. The extra chips OOP can win that way, plus the extra chips IP can win that way, is the Nash gap.

Accuracy is half the Nash gap. The default unit in the app is a fraction of the pot. Smaller means the average is closer to equilibrium.

A gap does not mean the frequencies are still the first-pass mix. It means someone still has a chip incentive to deviate from the average.

## What this does not do

The walk only uses the actions in your tree. Adding a size adds a new action with its own regret. The solver does not invent sizes between the ones you listed.

Every combo keeps its own decisions. The solver does not sort hands into strength buckets and share a strategy inside a bucket.

Flop and turn solves use the same walk. The extra step is the deal. At a deal, every remaining card is visited. There is no random sample of runouts.

## DCFR

The algorithm menu also offers DCFR. Like CFR+, it updates one player at a time with both strategies frozen during the pass. It does not wipe negative totals. Each pass shrinks the old totals, positive and negative, and then adds the new gaps. Later passes count even more heavily in the average than they do in CFR+.

The formulas and the code path are on [[How the solver works]].
