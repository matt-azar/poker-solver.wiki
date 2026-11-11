Counterfactual regret minimization (CFR) trains a strategy for each combo in a betting tree. Each iteration values the actions, adds to their regret totals, and uses those totals to choose the next frequencies.

[Build the game](#1-build-the-game) · [Two iterations by hand](#5-two-cfr-iterations) · [Measure accuracy](#8-measure-accuracy) · [Run it in Study](#9-run-it-in-study)

## 1. Build the game

A postflop solve has a board, a pot, a stack behind, and two ranges. The size lists are the betting options. Flop and turn trees also branch on the cards still to come. The hand ends at a fold or showdown.

The **public node** is the board and line so far. A player also knows their own combo. The histories consistent with that information form an **information set**. CFR keeps one row of action frequencies for the whole set. If two deals differ only in the opponent’s hand, the player uses the same mix in both.

Example river. Zero rake. The two OOP combos have equal weight. Both are compatible with IP’s kings.

| Input | Value |
| --- | --- |
| Board | `Ah Kd 7c 4s 2h` |
| Pot / stack behind | `100` / `100` chips |
| OOP range | `AcAd,5c5d` |
| IP range | `KsKc` |
| River OOP bets | `50` |
| River IP bets | Blank |
| Max raises | `0` |

OOP has one strategy row for `AcAd` and one for `5c5d`. After an OOP bet, IP has one call frequency for `KsKc`.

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

Initial mix: 50% on each action. IP calls 50%. Betting with fives is worth $0.5(100)+0.5(-50)=25$ chips. Checking is worth 0. The mix is worth 12.5. Always betting gains 12.5 over the mix. Always checking loses 12.5.

In general, if $Q_I(a)$ is the action EV at information set $I$ and $\sigma(I,a)$ is the frequency of action $a$, the mixed value is

$$
V_I=\sum_a \sigma(I,a)Q_I(a).
$$

Action EV is computed for every legal action, including frequency 0.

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

Example. OOP’s current flop frequency for a combo is 0. A turn history after a bet and a call is still evaluated. Chance weight 0.10 and an IP call of 40% give counterfactual weight 0.04. A 5-chip improvement adds 0.20 to the regret. The update omits OOP’s own flop frequency.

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

Aces bet. Bet EV is 150. Check regret increases by $0.5(50)=25$. The check total stays 0. The bet total stays 6.25.

Fives are currently always betting into a call, worth −50. Switching to check saves 50, worth $0.5(50)=25$ in regret. The fives’ row becomes $(25,6.25)$, which gives betting 20% of the frequency.

IP now sees a bet on $0.5(1)+0.5(0.2)=0.6$ of hands. The fives account for $0.1/0.6=1/6$ of those bets. Calling is worth $150(1/6)-50(5/6)=-50/3$. IP still calls every time on this pass, so folding gains $50/3$ relative to that mix. The fold regret grows by $0.6(50/3)=10$. The call total stays at 25, giving IP a new call frequency of $25/(10+25)=5/7$.

Next OOP pass, with IP calling $5/7$. Betting is worth $100-150(5/7)=-50/7$. The 20% mix is worth $-10/7$. Increments, times reach 0.5, are $+5/7$ for Check and $-20/7$ for Bet. The new row is $(180/7,95/28)$. Fives bet $19/163$, about 11.7%.

## 6. Average the strategy

The frequencies that train the next iteration come from regret matching. The frequencies you browse in Study come from accumulated play. Save each seat’s frequencies as used on its pass, before updating its regrets.

Example. Iteration weights are equal. A combo reaches on 10% of its own actions and always bets, then reaches on 90% and always checks. Per 100 starts, 10 visits bet and 90 check. The average bets 10%.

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

Same tree with a bet of 100. Fives’ bet EV is $100-200p$, so kings call $p=1/2$. Kings’ call EV is $200q-100(1-q)$, so the bluff share is $q=1/3$. Fives bet half the time.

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
<summary>Regret bound</summary>

For simultaneous vanilla CFR, let $E_i(T)$ be player $i$’s total regret relative to the best fixed strategy in hindsight over $T$ iterations. The deviation can change the whole strategy. CFR bounds $E_i(T)$ by adding up the largest positive regret in each of player $i$’s information sets. Regret matching bounds those terms by order $\sqrt{T}$ for a fixed finite game.

In a two-player zero-sum game with perfect recall, the reach-weighted average has the same realization probabilities as averaging the iterations. Payoff against a fixed strategy is linear in those probabilities. Thus the best fixed deviation across the iterations is a best response to the opponent’s average. The two players’ realized payoffs cancel when their regrets are added, which gives

$$
\mathrm{NashConv}(\bar{\sigma})=\bigl[E_0(T)+E_1(T)\bigr]/T.
$$

The right-hand side is bounded by a constant times $1/\sqrt{T}$. The engine measures the gap by evaluating both best responses on the reported average.

</details>

## 9. Run it in Study

Enter the inputs in [section 1](#1-build-the-game) on a fresh **Build** draft. Leave the raise and other bet boxes blank. Use **CFR+** in Settings and leave **Accuracy** and **Time limit** blank for these runs.

1. Set **Iterations** to 1 and run **Solve**. In **Study**, open `AA` and `55` at the root. Follow **Bet 50** and open `KK` for the call frequency.
2. Set **Iterations** to 2 and run a fresh **Solve**. Study shows the two-iteration averages.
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
