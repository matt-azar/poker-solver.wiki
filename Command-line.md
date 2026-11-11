Run these examples from the repository root after [[Build from source]]. On Windows, use the corresponding `.exe` under `build/Release`.

## Solve a postflop tree

```sh
./build/street_solver --config configs/street_default.txt --frozen --iterations 200 \
  --accuracy 0.005 fraction --eval-every 20 --report report.txt
```

Cap 200 iterations. Accuracy check every 20 iterations at 0.5% of pot. The config is a small turn tree. [[Config]]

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

`river_solver` reads five-card JSON and runs the postflop engine. `--print-strategies` prints strategy rows. `--reference` runs the reference enumerator.

## Showdown equity

```sh
./build/equity_calculator --board Ks,8h,4s,2d --oop KcJd --ip AsQs,AdAh --json
```

Showdown equity for the two ranges. `--max-pair-runouts` caps compatible hand-pair runouts.

## Reference games

Default build includes `kuhn_solver` and `leduc_solver`. Flags: `--help`.
