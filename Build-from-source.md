# Build from source

Zig 0.14.1. Node.js 22 or later for `desktop/`. Rust 1.83 or later for the Tauri shell.

From the repository root:

```sh
zig build -Doptimize=ReleaseFast
zig build test
```

`zig build` writes these binaries under `zig-out/bin/`:

- `solver-engine`
- `street-config-check`
- `gate-bench`

The default CPU target is `x86_64_v2`. `scripts/build.sh` builds ReleaseFast, runs `zig build test`, then runs the Python smokes in `scripts/zig/`. On Windows the same entry is `scripts/build.ps1`.

Study UI:

```sh
cd desktop
npm ci
npm run tauri dev
```

`npm run tauri dev` starts the Tauri shell. The shell starts `solver-engine` with `--launch-id` on inherited pipes. `npm run dev` starts Vite.

The desktop package version is 0.1.6. Installer packaging is [`.github/workflows/windows-installer.yml`](https://github.com/matt-azar/poker-solver/blob/main/.github/workflows/windows-installer.yml).

[[Command line]] · [[Engine IPC]] · [[Study UI]]
