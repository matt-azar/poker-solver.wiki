Build from the repository root with CMake and a C++20 compiler. Use Node.js 22.12 or later for the desktop UI.

## Linux or WSL

```sh
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build --parallel
(cd build && ctest --output-on-failure)
```

## Windows

Use a Visual Studio 2022 developer shell.

```powershell
cmake -S . -B build -G "Visual Studio 17 2022" -A x64
cmake --build build --config Release --parallel
Push-Location build
ctest -C Release --output-on-failure
Pop-Location
```

The Visual Studio build puts executables under `build/Release`. To build a single program, pass `--target` with its name. [[Command line]]

## Run Study against the local engine

Start the engine from the repository root.

```sh
./build/explorer --port 8765
```

On Windows, run `.\build\Release\explorer.exe --port 8765`. In a second terminal, start the UI.

```sh
cd desktop
npm ci
npm run dev
```

Open `http://127.0.0.1:5173`. Vite forwards `/api` to `127.0.0.1:8765`. Run `npm test` from `desktop/` for the UI tests. Run `npm run build` there to write `desktop/dist`, which `explorer` can serve on port 8765.

For the packaged Windows app, see [[Install]]. For packaging changes, see the [desktop build notes](https://github.com/matt-azar/poker-solver/blob/main/docs/DESKTOP_UI.md#desktop-packaging).
