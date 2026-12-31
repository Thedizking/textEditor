# textEditor

A small text editor written in C++ using SDL2 and SDL2_ttf.

## Windows build with CMake

Install CMake and vcpkg, then install the dependencies:

```powershell
vcpkg install sdl2 sdl2-ttf --triplet x64-windows
```

Configure and build from the repository root:

```powershell
cmake -S . -B build -DCMAKE_TOOLCHAIN_FILE="<vcpkg-root>\scripts\buildsystems\vcpkg.cmake"
cmake --build build --config Release
```

Run the editor:

```powershell
.\build\Release\textEditor.exe <filename>
```

## Linux build

Install SDL2 and SDL2_ttf development packages, then run:

```bash
cmake -S . -B build
cmake --build build
./build/textEditor <filename>
```
