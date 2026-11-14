# Config

`street-config 1` is the spot file. The first line is the version. One field per line. A space separates the key and the value. Use LF and a final newline.

`tree-edit`, `incentive`, and `edge-tag` may repeat. Every other key appears once.

Sample: `configs/street_default.txt`. Templates: `configs/templates/`. Parser: [`engine/src/game/street_config.zig`](https://github.com/matt-azar/poker-solver/blob/main/engine/src/game/street_config.zig).

`street-config-check` parses a file and prints the tenths form of pot and stack. [[Command line]]

## Spot

| Key | Value |
| --- | --- |
| `board` | 3, 4, or 5 card codes. Example: `Kh Kd 7c`. |
| `pot` | Chip amount. `100` is 100 chips. Stored as tenths. |
| `stack` | Effective stack, same unit as `pot`. |
| `oop-range` | Out-of-position weights. |
| `ip-range` | In-position weights. |
| `first-to-act` | `0` is OOP. `1` is IP. |
| `max-raises` | Raise cap on a street. |
| `allow-all-in` | `0` or `1`. |
| `allow-three-bet` | `0` or `1`. |
| `geometric` | `0` or `1`. |
| `all-in-threshold` | Number. |
| `pot-cap` | Number. `0` is off. |
| `merge-threshold` | Number. |
| `rake-rate` | Fraction. |
| `rake-cap` | Chip cap. |
| `icm-stacks` | ICM stack list. |
| `icm-payouts` | ICM payout list. |
| `memory-mib` | Memory budget in MiB. |
| `threads` | Worker count. |
| `oop-raise-multiples` | Raise-multiple list. |
| `ip-raise-multiples` | Raise-multiple list. |

A range is a comma-separated list. A token is a class (`QQ+`, `AKs`, `AKo`) or a combo (`AhAd`). `:weight` sets the weight. A missing weight is 1. Parser: `engine/src/poker/range.zig`.

## Sizes

Street keys: `oop-bets`, `ip-bets`, `oop-raises`, `ip-raises`, and the same names with `-flop-`, `-turn-`, or `-river-` in the middle. Donk keys: `oop-donk`, `oop-flop-donk`, `oop-turn-donk`, `oop-river-donk`.

Tokens, from `engine/src/poker/size_spec.zig`:

| Token | Meaning |
| --- | --- |
| `0.5` or `50%` | Pot fraction. `1` is the pot. `50%` is half the pot. |
| `20c` | 20 chips. |
| `2.5x` | Raise multiple. Legal on raise lists. |
| `e`, `2e`, `3e` | Geometric. The number is the street count. Bare `e` uses 0. |
| `a`, `allin`, `all-in` | All-in. |
| `-`, `x`, `none` | Empty list. |

Bet and donk lists reject `2.5x`.

## Repeating lines

`tree-edit` changes one public line. `incentive` adds a path payoff. `edge-tag` labels an edge. Each of those lines can appear more than once.
