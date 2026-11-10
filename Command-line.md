# Command line

Flags from `src/cli/street_main.cpp`, `src/cli/river_main.cpp`, and `src/cli/equity_main.cpp`. First-run commands are on [[Getting started]]. Size tokens are on [[Config]].

Binaries are `./build/<name>` after a single-config Release build, or `build\Release\<name>.exe` with the Visual Studio generator.

## street_solver

Flop (3 cards), turn (4), or river (5). Default algorithm is CFR+. Default iterations are 400. No-argument spot is on [[Getting started]].

| Flag | Meaning |
| --- | --- |
| `--config FILE` | Read `street-config 1`. `-` reads stdin. Later flags override the file. |
| `--board Ah,Kd,7c` | 3, 4, or 5 cards. Commas or spaces. |
| `--pot N`, `--stack N` | Chips. Stored internally as tenths. |
| `--oop-range TEXT`, `--ip-range TEXT` | `Range::parse` text. See [[Concepts]]. |
| `--oop-bets`, `--ip-bets` | Shared bet list. Comma-separated tokens. |
| `--oop-flop-bets`, `--oop-turn-bets`, `--oop-river-bets` | Per-street OOP bets. IP has the same three flags. |
| `--oop-raises`, `--ip-raises` | Raise lists. A `2.5x` token is stored as a raise-to multiple. An omitted list copies that seat's bets when no multiples were parsed. |
| `--oop-flop-raises` and the turn, river, and IP twins | Per-street raises. |
| `--oop-donk`, `--oop-flop-donk`, `--oop-turn-donk`, `--oop-river-donk` | Donk sizes. First street has no donk. |
| `--merge-threshold F` | Collapse sizes within fraction `F` of the larger chip amount. `0` keeps each amount. |
| `--pot-cap F` | `1` cuts a larger increment to the pot. `0` leaves the size. |
| `--no-three-bet` | A bet and one raise. No further raise. |
| `--all-in-threshold F` | Fraction of the starting stack. A larger size becomes all-in when all-ins are allowed. |
| `--rake-rate`, `--rake-cap` | Pot rake. Default 0. |
| `--icm-stacks`, `--icm-payouts` | Tournament ICM. Omitted means chip EV. |
| `--incentive label\|tag,PLAYER,KEY,DELTA` | Repeatable. Applied at terminals. |
| `--edge-tag [PLAYER,]ACTION,TAG[,TAG...]` | Repeatable. Tags a public edge. |
| `--all-in`, `--no-all-in` | All-in switch. Default on in `StreetConfig`, off in the no-argument CLI spot. |
| `--max-raises N` | Facing raises per street. The opening bet does not count. |
| `--iterations N` | Cap. |
| `--algorithm NAME` | `vanilla`, `cfr_plus`, `dcfr`, `pcfr_plus`. Also accepts `vanilla_cfr` and `cfr+`. |
| `--dcfr-alpha`, `--dcfr-beta`, `--dcfr-gamma` | DCFR parameters. Require `--algorithm dcfr`. Defaults 1.5, 0, 2. |
| `--accuracy X [fraction\|chips]` | Stop on Accuracy. `fraction` is Accuracy / pot (default). `chips` is absolute chips. |
| `--eval-every N` | Accuracy check interval. With `--accuracy` and no `--eval-every`, the CLI uses 20. |
| `--time-limit SECONDS` | Stop after the next finished iteration. Prints `time_limit_reached: 1` when the clock stops the run. |
| `--memory-mib N` | Engine budget. Default 1024. Zero is rejected. |
| `--threads N` | Frozen-pass threads, including the caller. 1 through 64. `N > 1` requires `--frozen`. |
| `--plan-memory` | Print the byte plan and exit. Rejected with `--reference`. |
| `--reference` | `StreetGame` + `CfrTrainer`. Rejects more than 200,000 terminals. |
| `--frozen` | One public-tree pass per player. Required for DCFR, PCFR+, and `--threads` above 1. |
| `--report FILE` | Write `strategy-report 1`. `-` is stdout. |
| `--help`, `-h` | Usage, exit 0. |

Unknown flags exit 2.

Final stdout includes `player0_expected_utility`, `player0_best_response_utility`, `player1_best_response_utility`, `nash_gap`, `accuracy`, `accuracy_fraction_of_pot`, and `nash_gap_fraction_of_pot`. See [[Home]] for the definitions.

## river_solver

Five cards only. Maps the config onto `StreetConfig` and uses `StreetBatchSolver`. Default iterations 500. Algorithms in `--help`: `vanilla` and `cfr_plus`.

| Flag | Meaning |
| --- | --- |
| `--config file.json` | River JSON. See [[Config]]. |
| `--board`, `--pot`, `--stack` | Same roles as `street_solver`. |
| `--oop-range`, `--ip-range` | Range text. |
| `--oop-bets`, `--ip-bets`, `--oop-raises`, `--ip-raises` | Size lists. |
| `--all-in`, `--no-all-in`, `--max-raises N` | Same meaning as the street CLI. |
| `--rake-rate`, `--rake-cap`, `--icm-stacks`, `--icm-payouts` | Same payoff flags. |
| `--incentive`, `--edge-tag` | Repeatable, same grammar as `street_solver`. |
| `--first oop\|ip` | First to act. |
| `--iterations`, `--algorithm vanilla\|cfr_plus` | Training. |
| `--gap-threshold X` | Accuracy in chips. |
| `--accuracy X [fraction\|chips]` | Stop metric. |
| `--eval-every N`, `--eval-interval N` | Check cadence. |
| `--time-limit SECONDS` | Wall clock. Same stop rule as `street_solver`. |
| `--print-strategies` | Print strategies. |
| `--reference` | `StreetGame` + `CfrTrainer`. |
| `--report FILE` | `strategy-report 1`. |

## equity_calculator

Equity for a fixed board. Does not build a betting tree.

```sh
./build/equity_calculator \
  --board "Kh Kd 7c 4s" \
  --oop "AhAd,9c9d" \
  --ip "AhAc:1,2c3d:1e-18" \
  --max-pair-runouts 1100000 \
  --json
```

`--max-pair-runouts` overrides `POKER_EQUITY_MAX_PAIR_RUNOUTS`. The library default is 1,100,000 pair-runouts, which allows a full-range river and rejects a full-range turn. Exit 0 prints the result. Exit 1 is bad input, 2 is a bad weight, 3 is the work limit, 4 is cancellation, 5 is a numerical failure (`docs/EQUITY.md`).

## Reference games

Built when `POKER_SOLVER_ENABLE_REFERENCE` is ON.

```sh
kuhn_solver --iterations 100000 --algorithm cfr_plus --gap-threshold 0.001 --eval-interval 1000
leduc_solver --iterations 1000 --algorithm cfr_plus
```

`kuhn_solver` algorithms: `vanilla`, `cfr_plus`, `linear`, `dcfr`. These binaries train `CfrTrainer` on the small games. They are separate from Study. Rules: `docs/MATHEMATICS.md` and `docs/auxiliary/reference/LEDUC.md`.
