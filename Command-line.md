Run these examples from the repository root after [[Build from source]]. On Windows, use the corresponding `.exe` under `build/Release`.

## Solve a postflop tree

```sh
./build/street_solver --config configs/street_default.txt --frozen --iterations 200 \
  --accuracy 0.005 fraction --eval-every 20 --report report.txt
```

This runs at most 200 iterations and checks for 0.5% pot accuracy every 20 iterations. The supplied config defines a small turn tree. Use a different board, range pair, and size list to change the tree. [[Config]]

| Flag | Effect |
| --- | --- |
| `--config FILE` or `--config -` | Read a street document from a file or stdin. Later flags override its fields. |
| `--algorithm vanilla\|cfr_plus\|dcfr\|pcfr_plus` | Select the update schedule. DCFR and PCFR+ require `--frozen` on the production tree. |
| `--frozen --threads N` | Use a fixed strategy within each pass and allow parallel runout work. |
| `--time-limit SECONDS` | Stop at an iteration boundary when the time limit is reached. |
| `--plan-memory` | Build a plan for the tree and print whether it fits the budget. |
| `--report FILE` | Write the `strategy-report 1` summary. Use `-` to print it alongside the normal output. |

`player0_expected_utility` is OOP’s root EV. `nash_gap` is the sum of the two unilateral best-response gains. `accuracy` is half that sum in chips. `accuracy_fraction_of_pot` divides it by the starting pot. Pass `chips` after the accuracy target to stop in chip units.

## River JSON

```sh
./build/river_solver --config configs/river_default.json --iterations 40
```

`river_solver` reads the five-card JSON format and runs the shared postflop engine. Use `--print-strategies` for strategy rows. Use `--reference` on small cases to run the reference enumerator.

## Showdown equity

```sh
./build/equity_calculator --board Ks,8h,4s,2d --oop KcJd --ip AsQs,AdAh --json
```

This enumerates showdown equity for the two ranges. The work limit is in compatible hand-pair runouts. Set it with `--max-pair-runouts`.

## Reference games

The default build includes `kuhn_solver` and `leduc_solver`. They exercise the generic trainer on games small enough to check independently. Run either with `--help` for its flags.
