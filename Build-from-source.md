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

Visual Studio executables are under `build/Release`. One program: `--target NAME`. [[Command line]]

## Run Study against the local engine

Start the engine from the repository root.

```sh
./build/explorer --port 8765
```

Windows: `.\build\Release\explorer.exe --port 8765`. Second terminal:

```sh
cd desktop
npm ci
npm run dev
```

Open `http://127.0.0.1:5173`. Vite forwards `/api` to `127.0.0.1:8765`. UI tests: `npm test` in `desktop/`. `npm run build` writes `desktop/dist`. `explorer` serves that directory on port 8765.

Packaged app: [[Install]]. Packaging: [desktop build notes](https://github.com/matt-azar/poker-solver/blob/main/docs/DESKTOP_UI.md#desktop-packaging).
