# Getting started

Source build. Players install the Windows app from [[Install]]. Commands match `README.md`, `examples/streets.md`, `examples/river.md`, `src/cli/street_main.cpp`, and `src/cli/river_main.cpp`. Full flags: [[Command line]]. Config files: [[Config]]. Study screens: [[Study]]. HTTP: [[Explorer API]]. Index: [[Developers]].

## Requirements

- CMake 3.16 or newer
- C++20. GCC 10+ or Clang 11+ on Linux and WSL2. Visual Studio 2019+ or MinGW-w64 GCC on Windows.
- Node.js 22 or newer, for `desktop/` only

No Python. No third-party C++ libraries.

## Windows installer

Unsigned NSIS setup on the latest GitHub Release: `Holdem-Study-windows-x64-setup.exe`. Tags look like `v0.1.0-windows`.

[Holdem Study (Windows)](https://github.com/matt-azar/poker-solver/releases/latest/download/Holdem-Study-windows-x64-setup.exe)

Per-user install. Stops a running Study UI or engine, places `holdem-explorer.exe` next to the UI, and starts that process on `127.0.0.1:8765` before the UI connects. WebView2 may install on first run. The binary is unsigned, so SmartScreen can warn.

`/releases/latest` changes when a maintainer pushes a `v*-windows` tag. The README says the `v0.1.0-windows` cut (2026-11-01) does not include Study assistant fixes merged after that date. A newer build is the `holdem-study-windows-installer` artifact from a green **Windows Installer** run on `main`, or `cd desktop && npm run tauri:build`.

## Build

Linux, WSL2, or MinGW:

```sh
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build
ctest --test-dir build --output-on-failure
```

Visual Studio:

```bat
cmake -S . -B build -G "Visual Studio 17 2022" -A x64
cmake --build build --config Release
ctest --test-dir build -C Release --output-on-failure
```

`"Visual Studio 16 2019"` works if that generator is installed. Single-config builds write binaries to `build/`. The Visual Studio generator writes them to `build\Release\`.

Binaries: `street_solver`, `river_solver`, `explorer`, `equity_calculator`. `kuhn_solver` and `leduc_solver` build when `POKER_SOLVER_ENABLE_REFERENCE` is ON (default). `explorer` builds when `POKER_SOLVER_ENABLE_LEGACY_RIVER` is ON (default), because old river-kind `.psol` files open on `RiverBatchSolver`.

Debug:

```sh
cmake -S . -B build-debug -DCMAKE_BUILD_TYPE=Debug
cmake --build build-debug
```

## street_solver

No arguments. The defaults are in `src/cli/street_main.cpp`.

| Field | Value |
| --- | --- |
| Board | `Kh Kd 7c 4s` |
| Pot / stack | 100 / 100 |
| OOP / IP | `AhAd` / `2c3d` |
| OOP bet | `1` (pot) |
| All-in | off |
| `max_raises` | 1. Facing raises only. The opening bet does not count. |
| Algorithm / iterations | CFR+, 400 |

`configs/street_default.txt` is the same spot in `street-config 1` (`3d2c` is the same combo as `2c3d`). `--config` does not set iterations or the algorithm. Both commands below run 400 iterations of CFR+ unless you pass `--iterations` or `--algorithm`.

```sh
./build/street_solver
./build/street_solver --config configs/street_default.txt
```

Visual Studio binary: `build\Release\street_solver.exe`.

Example from `examples/streets.md`. The default OOP bet stays `1`. `--max-raises 0` forbids raises. IP bet sizes stay empty, so IP has no bet after OOP checks.

```sh
./build/street_solver \
  --board Ah,Kd,7c \
  --oop-range QcQd \
  --ip-range JcJd \
  --no-all-in \
  --max-raises 0 \
  --iterations 1
```

Phases printed: `start`, construction, `cache_init`, training, `final`. Final fields:

- `player0_expected_utility` — OOP chips under the average strategy
- `nash_gap` — NashConv
- `accuracy` — NashConv / 2
- `deterministic: yes`. Runouts are enumerated. There is no RNG.
- `abstraction: fixed bet sizes, not every legal chip amount`

`--help` exits 0. Unknown flags exit 2. `--config -` reads `street-config 1` from stdin. Flags after `--config` override the file.

`docs/STREETS.md` records the queens-versus-jacks flop with a check-only tree: value `41.6161616162` over 1,980 runouts, Nash gap 0. The command above is one iteration, so its utility is not that number.

## river_solver

Five-card boards only. `src/cli/river_main.cpp` maps the river config to `StreetConfig` and calls `StreetBatchSolver`. No-argument spot: `Ah Kd 7c 4s 2h`, pot 100, stack 200, `AA` vs `KK`, bets `0.5` and `1` for both seats, all-in on, `max_raises` 2, 500 iterations of CFR+. Same spot as `configs/river_default.json`.

```sh
./build/river_solver --config configs/river_default.json
./build/river_solver --iterations 2000 --algorithm cfr_plus
```

`river_solver --help` lists `vanilla` and `cfr_plus`. DCFR and PCFR+ are `street_solver` flags and need `--frozen`. See [[How the solver works]].

`--reference` on either CLI uses `StreetGame` and `CfrTrainer`. `StreetGame` rejects more than 200,000 terminals.

## Report and memory plan

```sh
./build/street_solver --config configs/street_default.txt --iterations 40 --report report.txt
./build/street_solver --config configs/street_default.txt --plan-memory
```

`--report FILE` (`-` for stdout) writes `strategy-report 1`: board, pot, stack, algorithm, iterations, Nash gap, and one `root-action` line per root action. Root probabilities on the public tree are the reach-weighted mix of the acting player's hands (`include/solver/strategy_report.hpp`).

`--plan-memory` prints `estimated_peak_bytes`, the budget, deal and infoset counts, and `fits_budget`. It does not train. `estimated_peak_bytes` is the construction plan.

## Equity

```sh
./build/equity_calculator \
  --board "Kh Kd 7c 4s" \
  --oop "AhAd,9c9d" \
  --ip "AhAc:1,2c3d:1e-18"
```

Output is each range's equity, as a fraction of the pot. A tie is worth one half. `--max-pair-runouts` or `POKER_EQUITY_MAX_PAIR_RUNOUTS` sets the work ceiling. The library default allows a full-range river and rejects a full-range turn (`docs/EQUITY.md`).

## Study UI

```sh
./build/explorer --port 8765
```

```sh
cd desktop && npm install && npm run dev
```

Open `http://127.0.0.1:5173`. Vite proxies `/api` to explorer. Explorer listens on `127.0.0.1` only.

Built UI, no Vite:

```sh
cd desktop && npm run build
./build/explorer --port 8765
```

Open `http://127.0.0.1:8765`. Explorer serves `desktop/dist` when that directory exists, otherwise `legacy/ui/`.

Study solves, browses one node, calculates action EVs, locks a node, edits the displayed average for the session, compares two solutions, and saves `.psol`. Build Preview calls `POST /api/tree-preview` once and shows the public actions plus the memory plan. Force, remove, and add-size become `tree_edits` on the solve. **Create Build spot from here** on a street-start OOP turn or river decision builds a draft from reaching ranges, node pot, and effective stack. See `docs/DESKTOP_UI.md` and `docs/EXPLORER.md`.

## Tests

```sh
ctest --test-dir build --output-on-failure
```

`CMakeLists.txt` registers engine, study, HTTP, and equity suites. Desktop tests: `npm test` in `desktop/`.
