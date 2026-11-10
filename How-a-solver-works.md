Counterfactual regret minimization (CFR) trains a strategy for each combo in a betting tree. Each iteration values the actions, adds to their regret totals, and uses those totals to choose the next frequencies.

[Build the game](#1-build-the-game) · [Two iterations by hand](#5-two-cfr-iterations) · [Measure accuracy](#8-measure-accuracy) · [Run it in Study](#9-run-it-in-study)

## 1. Build the game

A postflop solve starts with a board, a pot, a stack behind, and two ranges. The sizes you enter determine the betting options. On the flop and turn, the tree also branches on the cards still to come. The hand ends at a fold or showdown, where the solver can count the chips won or lost.

The **public node** is the board and line so far. A player also knows their own combo. The histories consistent with that information form an **information set**. CFR keeps one row of action frequencies for the whole set. If two deals differ only in the opponent’s hand, the player uses the same mix in both.

Use this river with zero rake. The two OOP combos have equal weight and both are compatible with IP’s kings.

| Input | Value |
| --- | --- |
| Board | `Ah Kd 7c 4s 2h` |
| Pot / stack behind | `100` / `100` chips |
| OOP range | `AcAd,5c5d` |
| IP range | `KsKc` |
| River OOP bets | `50` |
| River IP bets | Blank |
| Max raises | `0` |

OOP has two strategy rows, one for top set and one for a pair of fives. If OOP bets, IP has one call frequency with middle set. It applies whether OOP is value betting or bluffing.

```mermaid
flowchart TD
    O["OOP acts"] -->|Check| S["IP checks back, pot 100"]
    O -->|Bet 50| I["IP faces the bet"]
    I -->|Fold| F["OOP wins the pot"]
    I -->|Call| C["Showdown, pot 200"]
```

## 2. Value one decision

Start at the end of a line. To value an action, take it once, then use the current strategies for the decisions that follow. Work back through each branch. At a later decision, average its action values by their frequencies. At a deal, average by the card probabilities given the remaining deck. For a fixed pair of hands on the turn, each of the 44 possible rivers has weight 1/44.

The payoffs below count chips from the decision onward. A winner gets the pot less any chips they added from that decision. A fold is worth zero at the decision facing the bet.

| Combo | Check | Bet and IP folds | Bet and IP calls |
| --- | ---: | ---: | ---: |
| OOP `AcAd` | 100 | 100 | 150 |
| OOP `5c5d` | 0 | 100 | −50 |

IP’s call is worth −50 against aces and +150 against fives. In this tree the solver treats half the starting pot as each player’s prior investment. Subtract 50 from the values above to express them in root-centered chips. The shift leaves the differences between actions intact.

Suppose every row starts 50/50. IP calls half the time. Betting with fives is worth $0.5(100)+0.5(-50)=25$ chips. Checking is worth 0. The current mix is worth 12.5. Taking the bet every time at this decision would gain 12.5 over that mix. Checking every time would give up 12.5.

In general, if $Q_I(a)$ is the action EV at information set $I$ and $\sigma(I,a)$ is the frequency of action $a$, the mixed value is

$$
V_I=\sum_a \sigma(I,a)Q_I(a).
$$

Evaluate every legal action, even one with zero frequency. Its value is needed to compute the regret of skipping it.

## 3. Counterfactual reach

A complete history $h$ includes both hands. At the root, a legal hand pair’s chance weight is proportional to the product of the two combo weights. To reach a later history, multiply by the probabilities of the board cards and of both players’ actions along that line.

For a regret update, use just the chance and opponent factors.

$$
w(h)=\pi_{\mathrm{chance}}(h)\pi_{\mathrm{opp}}(h).
$$

These factors cover the actions and deals **before** the decision. The action EVs already account for what happens afterward. The counterfactual reach of $I$ is $Z_I=\sum_{h\in I} w(h)$. When $Z_I>0$, use weights $w(h)/Z_I$ over the possible hidden histories to compute $Q_I(a)$. The regret increment is

$$
r_I(a)=Z_I\bigl(Q_I(a)-V_I\bigr).
$$

Say OOP always checks a certain flop combo in the current strategy. The solver can still evaluate it on a turn after OOP bets and IP calls. If a particular compatible deal has chance weight 0.10 and IP calls 40%, that history has counterfactual weight 0.04. A 5-chip improvement there adds 0.20 to the regret. The update leaves out OOP’s own flop betting frequency. Otherwise that turn row would learn nothing until OOP started betting the flop with the combo.

In the river game, OOP’s counterfactual weight at each starting row is 0.5, the probability of being dealt that combo. At IP’s decision each OOP hand contributes 0.5 times its bet frequency. If the opponent and chance give the row zero weight, its regret totals get no increment on that pass.

## 4. Regret matching and CFR+

Keep a total $R_I(a)$ for every action in the row. To choose the next mix, give each action a share of the positive total. A row with regrets $(-4,2,6)$ plays its actions $(0\%,25\%,75\%)$. When all the totals are zero or negative, split the frequency evenly.

Vanilla CFR adds each increment to the signed total. CFR+ does the same addition and then floors the updated total at zero.

$$
R_I(a)\gets\max\bigl(0, R_I(a)+r_I(a)\bigr).
$$

If an action has a total of 2 and gets an increment of −5, vanilla CFR stores −3. CFR+ stores 0. An increment of +1 on the next pass leaves vanilla at −2 and brings CFR+ to +1. In CFR+ the action can gain frequency as soon as it starts accumulating positive regret again.

Hold’em Study’s default CFR+ schedule gives OOP and IP one pass each per iteration. Hold the strategy fixed for OOP’s pass, add the regrets from all compatible histories, then floor the OOP totals. Refresh the mix and repeat for IP. IP’s pass sees OOP’s updated mix. Flooring happens after summing the contributions to a row.

## 5. Two CFR+ iterations

Start with zero regrets, so every two-action row plays 50/50.

### Iteration 1

With IP calling half the time, both OOP combos gain 12.5 chips over their current mix by always betting. Multiply by 0.5 for the chance of holding each combo.

| OOP combo | Check EV | Bet EV | Mixed EV | Regret increment (Check, Bet) |
| --- | ---: | ---: | ---: | --- |
| `AcAd` | 100 | 125 | 112.5 | (−6.25, +6.25) |
| `5c5d` | 0 | 25 | 12.5 | (−6.25, +6.25) |

After flooring, both rows are $(0,6.25)$, so both combos now bet every time. IP sees a bet every hand. Half the bets are bluffs, so the call is worth $0.5(-50)+0.5(150)=50$. IP’s 50/50 mix is worth 25. Its increments for Fold and Call are $(-25,+25)$, with reach weight 1. After flooring, IP always calls.

### Iteration 2

Aces still prefer to bet. Their bet is worth 150, so checking loses another $0.5(50)=25$ in regret and its total stays at zero. The bet total stays at 6.25.

Fives are currently always betting into a call, worth −50. Switching to check saves 50, worth $0.5(50)=25$ in regret. The fives’ row becomes $(25,6.25)$, which gives betting 20% of the frequency.

IP now sees a bet on $0.5(1)+0.5(0.2)=0.6$ of hands. The fives account for $0.1/0.6=1/6$ of those bets. Calling is worth $150(1/6)-50(5/6)=-50/3$. IP still calls every time on this pass, so folding gains $50/3$ relative to that mix. The fold regret grows by $0.6(50/3)=10$. The call total stays at 25, giving IP a new call frequency of $25/(10+25)=5/7$.

**Try it.** Use IP’s new call frequency of $5/7$ to compute the fives’ bet frequency after the next OOP pass.

<details>
<summary>Answer</summary>

Betting is worth $100-150(5/7)=-50/7$. The current mix bets 20%, so it is worth $-10/7$. Multiply each action’s gain over the mix by 0.5 to get increments of $+5/7$ for Check and $-20/7$ for Bet. Both updated totals are positive. The new row is $(180/7,95/28)$, so the fives bet $19/163$, about 11.7%.

</details>

## 6. Average the strategy

The frequencies that train the next iteration come from regret matching. The frequencies you browse in Study come from accumulated play. Save each seat’s frequencies as used on its pass, before updating its regrets.

Suppose a combo reaches a decision 10% of the time through its own actions in one iteration and always bets there. In a second equally weighted iteration it reaches 90% of the time and always checks. Give each iteration 100 starts. Ten visits come from the first and 90 from the second, so the average bets 10%.

Write $\pi_i^t(I)$ for own reach at that row on iteration $t$, and $\alpha_t$ for the iteration’s weight. The average is

$$
\bar{\sigma}(I,a)=
\Bigl[\sum_{t=1}^{T}\alpha_t\,\pi_i^t(I)\,\sigma^t(I,a)\Bigr]
/
\Bigl[\sum_{t=1}^{T}\alpha_t\,\pi_i^t(I)\Bigr].
$$

Vanilla CFR uses $\alpha_t=1$. Hold’em Study’s CFR+ uses $\alpha_t=t$. After two iterations in the river game, the fives’ average bet frequency is $(1\cdot0.5+2\cdot1)/(1+2)=5/6$. The 20% bet frequency goes into the **next** pass.

## 7. Find the equilibrium by hand

Let $p$ be the kings’ call frequency. Fives check for 0 or bet for $100(1-p)-50p=100-150p$. To mix with fives, OOP needs the bet to be worth zero. That gives $p=2/3$.

At that call frequency, aces gain $50p$ by betting, so they bet every time. Let $b$ be the fraction of fives that bet. Since the two starting hands are equally likely, the bluff share among bets is $q=b/(1+b)$.

To mix with kings, IP needs calling to be worth the same as folding. The call EV is $150q-50(1-q)=200q-50$. Set it to zero and get $q=1/4$. Solving $b/(1+b)=1/4$ gives $b=1/3$.

Each row is now a best response to the other player. Aces bet every time, fives bet one third of the time, and kings call two thirds of the time. OOP makes $100+50(2/3)$ with aces and 0 with fives. The average is $200/3$ chips from the river decision onward, or $50/3$ chips of root-centered EV.

**Try it.** Change the bet to 100. Find the kings’ call frequency, the fraction of fives that bet, and the fraction of bets that are bluffs.

<details>
<summary>Answer</summary>

The fives’ bet EV is $100-200p$, so $p=1/2$. The kings’ call EV is $200q-100(1-q)$, so $q=1/3$. Since $q=b/(1+b)$, the fives bet half the time.

</details>

## 8. Measure accuracy

A best response keeps the other player’s strategy fixed and finds the highest EV available by changing your own strategy across the tree. Compute the gain for each seat from the root. Their sum is the **Nash gap**, also called NashConv.

For the initial 50/50 profile, OOP’s best response is to bet both hands. IP’s best response is to call every bet. That gains 25 chips on the half of hands that face a bet. Evaluate each response separately against the original opponent mix.

| Seat | EV in the 50/50 profile | EV after its best response | Gain |
| --- | ---: | ---: | ---: |
| OOP | +12.5 | +25 | 12.5 |
| IP | −12.5 | 0 | 12.5 |

The Nash gap is 25 chips. **Accuracy** is half the gap, here 12.5 chips or 12.5% of the starting pot. An accuracy target of `0.005` in Build means 0.5% of the starting pot.

The gap is a root measure for the ranges and sizes you chose. A 10-chip improvement on a line reached once in a thousand hands adds 0.01 chips at the root if you change just that decision. When you study a particular line, check the action EVs of the exact combo. At equilibrium, two actions that a reaching combo mixes have equal EV.

<details>
<summary>Why minimizing regret leads to equilibrium</summary>

For simultaneous vanilla CFR, let $E_i(T)$ be player $i$’s total regret relative to the best fixed strategy in hindsight over $T$ iterations. The deviation can change the whole strategy. CFR bounds $E_i(T)$ by adding up the largest positive regret in each of player $i$’s information sets. Regret matching bounds those terms by order $\sqrt{T}$ for a fixed finite game.

In a two-player zero-sum game with perfect recall, the reach-weighted average has the same realization probabilities as averaging the iterations. Payoff against a fixed strategy is linear in those probabilities. Thus the best fixed deviation across the iterations is a best response to the opponent’s average. The two players’ realized payoffs cancel when their regrets are added, which gives

$$
\mathrm{NashConv}(\bar{\sigma})=\bigl[E_0(T)+E_1(T)\bigr]/T.
$$

The right-hand side is bounded by a constant times $1/\sqrt{T}$. The engine measures the gap by evaluating both best responses on the reported average.

</details>

## 9. Run it in Study

Enter the inputs in [section 1](#1-build-the-game) on a fresh **Build** draft. Leave the raise and other bet boxes blank. Use **CFR+** in Settings and leave **Accuracy** and **Time limit** blank for these runs.

1. Set **Iterations** to 1 and run **Solve**. In **Study**, open `AA` and `55` at the root. Follow **Bet 50** and open `KK` to see the call frequency.
2. Set **Iterations** to 2 and run a fresh **Solve**. The strategy should show the two-iteration averages.
3. Run a fresh solve with 4,000 iterations and compare it with the equilibrium above.

| Iterations | Aces bet | Fives bet | Kings call | Nash gap (chips) |
| ---: | ---: | ---: | ---: | ---: |
| 1 | 50% | 50% | 50% | 25 |
| 2 | 83.33% | 83.33% | 83.33% | 20.83 |
| 4,000 | ≈100% | ≈33.33% | ≈66.68% | ≈0.0030 |

<details>
<summary>Run the same tree from the command line</summary>

```sh
./build/street_solver --board Ah,Kd,7c,4s,2h --pot 100 --stack 100 \
  --oop-range AcAd,5c5d --ip-range KsKc --oop-river-bets 0.5 \
  --ip-river-bets - --no-all-in --max-raises 0 --frozen \
  --algorithm cfr_plus --iterations 4000
```

</details>

- Zinkevich, Johanson, Bowling, and Piccione introduced CFR and proved the regret bound. [Regret Minimization in Games with Incomplete Information](https://papers.nips.cc/paper_files/paper/2007/hash/08d98638c6fcd194a4b1e6992063e944-Abstract.html)
- Tammelin introduced CFR+ and regret matching+. [Solving Large Imperfect Information Games Using CFR+](https://arxiv.org/abs/1407.5042)
- For the implementation, see [[Solver internals]] and the [CFR+ schedule](https://github.com/matt-azar/poker-solver/blob/main/src/solver/postflop/algorithms/cfr_plus.hpp).
