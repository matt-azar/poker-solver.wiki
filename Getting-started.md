# Getting started

Build the C++ engine, run one solve, then optionally open the Study UI. Commands below match `README.md`, `examples/streets.md`, `examples/river.md`, and the defaults in `src/cli/street_main.cpp` and `src/cli/river_main.cpp`.

## Requirements

- CMake 3.16 or newer
- A C++20 compiler: GCC 10+ or Clang 11+ on Linux and WSL2; Visual Studio 2019+ or MinGW-w64 GCC on Windows
- Node.js 22 or newer, only if you develop or package `desktop/`

The solver does not need Python or a third-party C++ library.

## Windows installer

The unsigned NSIS setup is attached to the latest GitHub Release as `Holdem-Study-windows-x64-setup.exe` (tags look like `v0.1.0-windows`):

[Holdem Study (Windows)](https://github.com/matt-azar/poker-solver/releases/latest/download/Holdem-Study-windows-x64-setup.exe)

The installer is per-user. It stops a running Study UI or engine, places `holdem-explorer.exe` beside the UI, and on launch starts that sidecar on `127.0.0.1:8765` before the UI connects. WebView2 may install on first run. The binary is not code-signed, so Windows SmartScreen can warn. No CMake or npm step.

`/releases/latest` moves only when a maintainer pushes a new `v*-windows` tag. The README records that the `v0.1.0-windows` cut (2026-11-01) does not include Study assistant fixes merged after that date. A newer build is the `holdem-study-windows-installer` artifact from a green **Windows Installer** Actions run on `main`, or `cd desktop && npm run tauri:build`.

## Build

Linux, WSL2, or MinGW:

```sh
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build
ctest --test-dir build --output-on-failure
```

Windows with Visual Studio:

```bat
cmake -S . -B build -G "Visual Studio 17 2022" -A x64
cmake --build build --config Release
ctest --test-dir build -C Release --output-on-failure
```

Use `"Visual Studio 16 2019"` if that is the generator you have. Single-config builds put binaries in `build/`. The Visual Studio generator puts them in `build\Release\`.

You should see `street_solver`, `river_solver`, `explorer`, and `equity_calculator`. `kuhn_solver` and `leduc_solver` are built when `POKER_SOLVER_ENABLE_REFERENCE` is ON, which is the default. `explorer` is built when `POKER_SOLVER_ENABLE_LEGACY_RIVER` is ON, also the default, because opening an old river-kind `.psol` still needs `RiverBatchSolver`.

Debug:

```sh
cmake -S . -B build-debug -DCMAKE_BUILD_TYPE=Debug
cmake --build build-debug
```

## First solve

With no arguments, `street_solver` solves the turn spot hard-coded in `src/cli/street_main.cpp`:

| Field | Value |
| --- | --- |
| Board | `Kh Kd 7c 4s` |
| Pot / stack | 100 / 100 |
| OOP / IP | `AhAd` / `2c3d` |
| OOP bet | pot (`1`) |
| All-in switch | off |
| `max_raises` | 1 (facing raises; the opening bet does not count) |
| Algorithm / iterations | CFR+, 400 |

`configs/street_default.txt` is that spot as a `street-config 1` document (`3d2c` is the same combo as `2c3d`). Iterations and the algorithm stay on the command line. `--config` does not set them, so both of these run 400 iterations of CFR+ unless you pass `--iterations` or `--algorithm`:

```sh
./build/street_solver
./build/street_solver --config configs/street_default.txt
```

On Windows with the Visual Studio generator, the binary is `build\Release\street_solver.exe`.

A one-iteration smoke run from `examples/streets.md`. It keeps the CLI's default pot-sized OOP bet, sets the flop to queens versus jacks, and turns raises off with `--max-raises 0`. IP's bet list stays empty, so IP has no pot-fraction bet when OOP checks:

```sh
./build/street_solver \
  --board Ah,Kd,7c \
  --oop-range QcQd \
  --ip-range JcJd \
  --no-all-in \
  --max-raises 0 \
  --iterations 1
```

The process prints `phase: start`, then construction, cache init, training, and `phase: final`. The final block includes:

- `player0_expected_utility` — out-of-position expected chips under the average strategy
- `nash_gap` — NashConv
- `accuracy` — NashConv / 2
- `deterministic: yes (runouts enumerated; no RNG)`
- `abstraction: fixed bet sizes, not every legal chip amount`

`--help` prints the flag list and exits 0. Unknown flags exit 2. `--config -` reads a `street-config 1` document from stdin. Flags after `--config` override fields from the file.

`docs/STREETS.md` records a check of the queens-versus-jacks flop when the tree is check-only: the value matches the average over all 1,980 turn-and-river runouts, `41.6161616162`, and the Nash gap is 0. The one-iteration command above is a smoke run, so its printed utility is not that fully solved number.

### River front end

`river_solver` only accepts a five-card board. It converts the river config into a `StreetConfig` and solves with `StreetBatchSolver` (`src/cli/river_main.cpp`). With no arguments the spot is `Ah Kd 7c 4s 2h`, pot 100, stack 200, `AA` versus `KK`, bet sizes `0.5` and `1` for both seats, all-in allowed, `max_raises` 2, 500 iterations of CFR+. That is `configs/river_default.json`.

```sh
./build/river_solver --config configs/river_default.json
./build/river_solver --iterations 2000 --algorithm cfr_plus
```

`river_solver --help` lists algorithms `vanilla` and `cfr_plus`. DCFR and PCFR+ are `street_solver` flags and require `--frozen`. See [[How the solver works]].

`--reference` on either CLI walks `StreetGame` with `CfrTrainer` instead of the batch engine. `StreetGame` rejects a reference enumeration above 200,000 terminals.

### Strategy summary

```sh
./build/street_solver --config configs/street_default.txt --iterations 40 --report report.txt
```

`--report FILE` (or `-` for stdout) writes a `strategy-report 1` document: board, pot, stack, algorithm, iterations, Nash gap, and one `root-action` line per legal root action. On the public tree those probabilities are the reach-weighted mix across the acting player's hands. The file is a script-facing summary, not a job queue (`include/solver/strategy_report.hpp`).

### Memory plan

```sh
./build/street_solver --config configs/street_default.txt --plan-memory
```

This prints `estimated_peak_bytes`, the budget, deal and infoset counts, and `fits_budget`. It does not train. The estimate is a labeled plan. It is not the measured engine heap and it is not process RSS.

## Check-down equity

```sh
./build/equity_calculator \
  --board "Kh Kd 7c 4s" \
  --oop "AhAd,9c9d" \
  --ip "AhAc:1,2c3d:1e-18"
```

The result is a fraction of the pot won at showdown if the hands check it down. It is a different number from chip EV. Raise or lower the work ceiling with `--max-pair-runouts` or `POKER_EQUITY_MAX_PAIR_RUNOUTS`. The library default admits a full-range river and rejects a full-range turn (`docs/EQUITY.md`).

## Study UI

Terminal 1, after the build above:

```sh
./build/explorer --port 8765
```

Terminal 2:

```sh
cd desktop && npm install && npm run dev
```

Open `http://127.0.0.1:5173`. Vite proxies `/api` to the explorer. The server listens on `127.0.0.1` only.

To serve the built UI from the engine, with no Vite process:

```sh
cd desktop && npm run build
./build/explorer --port 8765
```

Then open `http://127.0.0.1:8765`. `explorer` prefers `desktop/dist` when that directory exists, and otherwise serves `legacy/ui/`.

In Study you can solve, browse one node at a time, calculate action EVs, lock a node, edit the displayed average for the session, compare two saved solutions, and save a `.psol`. Build has a collapsible Preview tree: one `POST /api/tree-preview` returns the public actions and a labeled memory plan. Force, remove, and add-size in that tree become `tree_edits` on the solve. From a street-start out-of-position turn or river decision, **Create Build spot from here** drafts a new spot from the reaching ranges, the node pot, and the effective stack. Details: `docs/DESKTOP_UI.md` and `docs/EXPLORER.md`.

## Tests

```sh
ctest --test-dir build --output-on-failure
```

`CMakeLists.txt` splits suites into engine, study, HTTP, and equity. Desktop tests are `npm test` inside `desktop/`.
