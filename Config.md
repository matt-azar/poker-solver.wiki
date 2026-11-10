# Config

`street-config 1` is the text form of `StreetConfig`. Writer and parser: `include/game/street_config_text.hpp`. `street_solver --config` reads it. Formatting a parsed config yields the same text.

`river_solver --config` reads JSON, then converts it with `street_config_from_river`.

## Document rules

- First line is `street-config 1`.
- Each later line is one field, then a value.
- LF line endings. The file ends with a newline.
- Unknown fields, repeated scalar fields, extra spaces, and any version other than 1 are rejected.
- The parser does not build the tree. `StreetGame` still rejects a board that is not 3, 4, or 5 cards, a nonpositive pot, and a range pair with no legal hands.
- Empty size lists are omitted on write. A missing size field reads as an empty list.
- A size list written as `-` is explicit-empty and round-trips.
- `merge-threshold` is written only when it is not zero.
- Flags are `0` or `1`.

## Scalar fields

Written in this order:

| Field | Meaning |
| --- | --- |
| `board` | Cards separated by spaces, such as `Kh Kd 7c 4s`. |
| `pot`, `stack` | Chips. |
| `oop-range`, `ip-range` | Combo list in combo-index order, from `Range::to_combo_list`. |
| `first-to-act` | `0` is OOP. |
| `max-raises` | Facing raises per street. |
| `allow-all-in`, `allow-three-bet` | `0` or `1`. |
| `all-in-threshold`, `pot-cap` | Fractions. `0` leaves sizes unchanged. |
| `merge-threshold` | Omitted when zero. |
| `rake-rate`, `rake-cap` | Default 0. Cap `0` means uncapped. |
| `icm-stacks`, `icm-payouts` | Written when ICM is enabled. |
| `incentive` | Repeatable. `label` or `tag`, then player, key, delta. |
| `edge-tag` | Repeatable. Optional player, action key, tags. |
| `memory-mib` | Default 1024. |
| `threads` | Default 1. |

## Size fields

Omitted when empty. Order after the scalars:

`oop-bets`, `ip-bets`, `oop-raises`, `ip-raises`, then per-street `oop-flop-bets`, `oop-turn-bets`, `oop-river-bets`, and the IP bet and raise twins, then `oop-donk`, `oop-flop-donk`, `oop-turn-donk`, `oop-river-donk`, `oop-raise-multiples`, `ip-raise-multiples`.

| Token | Stored meaning |
| --- | --- |
| `0.5` | Pot fraction. |
| `75%` | Percent of pot. |
| `20c` | Chips. |
| `2.5x` | Raise-to multiple. Raise lists. |
| `e`, `2e`, `3e` | Geometric sizes. See [[Concepts]]. |
| `a` | All-in. |
| `-` | Explicit empty. Check-only. Does not inherit the shared list. |

A per-street list replaces the shared list on that street. A zero-length per-street list still uses the shared list. `-` does not. Raise lists stay separate from bet lists. The engine does not copy bets into an explicit-empty raise list.

`tree-edit` may repeat. Each value is one `TreeEditSet` line: `force - c`, `remove c/b50 b50`, `add-size - 0.33`. Compact tokens (`c`, `b50`, `r100`) avoid spaces in the line. Display labels also match at apply time.

## Example

`configs/street_default.txt`:

```text
street-config 1
board Kh Kd 7c 4s
pot 100
stack 100
oop-range AhAd:1
ip-range 3d2c:1
first-to-act 0
max-raises 1
allow-all-in 0
allow-three-bet 1
all-in-threshold 0
pot-cap 0
rake-rate 0
rake-cap 0
memory-mib 1024
threads 1
oop-bets 1
oop-raises 1
```

Iterations and the algorithm are CLI flags, not fields in this file.

## River JSON

`configs/river_default.json`:

| Key | Example |
| --- | --- |
| `board` | `["Ah", "Kd", "7c", "4s", "2h"]` |
| `pot` | `100` |
| `effective_stack` | `200`. `stack` is also accepted. |
| `oop_range`, `ip_range` | `AA`, `KK` |
| `oop_bet_sizes`, `ip_bet_sizes` | `[0.5, 1.0]` |
| `allow_all_in` | `true` |
| `max_raises` | `2` |
| `first_to_act` | `"oop"` |
| `algorithm` | `"cfr_plus"` |
| `iterations` | `500` |

An absent bet-size key on the explorer JSON path defaults to `0.5, 1`. A present empty array stays empty. An absent raise key copies that seat's bets when raise multiples are also empty. A present empty raise array stays empty. Details: `docs/RIVER.md` and `docs/EXPLORER.md`.
