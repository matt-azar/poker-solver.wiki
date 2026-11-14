# Command line

Solves from Study run inside `solver-engine`. The Tauri shell owns that process. `zig build` also installs `street-config-check` and `gate-bench`.

## street-config-check

```sh
./zig-out/bin/street-config-check configs/street_default.txt
```

The program reads one `street-config 1` file and prints:

```text
ok board_len=<n> pot_tenths=<n> stack_tenths=<n> bytes=<n>
```

`pot` and `stack` in the file are chip amounts. The printed fields are those amounts times 10. A missing path exits 2.

Source: `cli/src/main.zig`. Parser: `engine/src/game/street_config.zig`. [[Config]]

## gate-bench

```sh
./zig-out/bin/gate-bench configs/street_default.txt --iterations 2 --threads 1 --label sample --skip-eval
```

| Flag | Meaning |
| --- | --- |
| `--iterations N` | Iteration cap. Default 2. |
| `--threads N` | Worker count. |
| `--label NAME` | Run label. Default `unnamed`. |
| `--skip-eval` | Skip NashConv. |
| `--eval-root` | Root EV only. |
| `--accuracy X` | Stop target. Follow with `fraction` or `chips`. |
| `--eval-every N` | Iterations between Accuracy checks. |
| `--time-limit SECONDS` | Soft time cap. |

`--accuracy` runs one frozen CFR+ iteration at a time. The run stops when Accuracy is at or under the threshold, the time limit hits, or the iteration cap hits. Source: `cli/src/gate_bench.zig`.

Flop-scale runs go through `scripts/zig/run-gate-bounded.sh`.

## solver-engine

```sh
./zig-out/bin/solver-engine --launch-id local
```

The process reads framed JSON on stdin and writes framed JSON on stdout. Log lines go to stderr. Operations: [[Engine IPC]].
