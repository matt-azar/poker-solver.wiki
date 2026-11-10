`street_solver --config` reads a `street-config 1` document. The first line is the version. Write one field per line, with a space between the key and its value. Use LF line endings and a final newline. Fields are unique except for `tree-edit`, `incentive`, and `edge-tag`.

## A small river tree

```text
street-config 1
board Ah Kd 7c 4s 2h
pot 100
stack 100
oop-range AcAd,5c5d
ip-range KsKc
first-to-act 0
max-raises 0
allow-all-in 0
allow-three-bet 1
all-in-threshold 0
pot-cap 0
rake-rate 0
rake-cap 0
memory-mib 1024
threads 1
oop-river-bets 1
ip-river-bets -
```

Save it as `river.txt` and pass `--config river.txt`. OOP can check or bet 100. After an OOP check, IP checks. The pot and stack are in chips. `first-to-act 0` starts the root with OOP. Later streets start with OOP.

## Size fields

A bare decimal is a pot fraction. `0.5` and `50%` both mean half pot. On a raise, the fraction applies to the pot after calling. `20c` is a fixed chip amount, `a` adds all-in, `e` is geometric, and `2.5x` is a raise to 2.5 times the opponent’s current street total.

Start with shared lists such as `ip-bets 0.33 0.75`. Set `ip-turn-bets` to override the turn. Use `-` for an explicit empty list. An omitted street field falls back to the shared list. Bet, raise, and OOP donk lists are separate.

`max-raises` counts raises after the opening bet. `pot-cap` caps the bet or raise increment by a multiple of the pot. `merge-threshold` is a fraction of the larger size. `tree-edit` applies to a public path, for example `tree-edit force - c` keeps only check at the root.

## Where to check the format

`format_street_config` emits the canonical document. Use it when writing a config from code. Pass the iteration cap, algorithm, and stopping options to the program running the solve. [[Command line]]

The river CLI also accepts JSON with keys such as `board`, `effective_stack`, and `oop_bet_sizes`. [Example river config](https://github.com/matt-azar/poker-solver/blob/main/configs/river_default.json)

See the source for the exact field grammar and sizing rules. [Street config parser](https://github.com/matt-azar/poker-solver/blob/main/include/game/street_config_text.hpp) · [Sizing rules](https://github.com/matt-azar/poker-solver/blob/main/include/game/street_config.hpp)
