# Appendix F — IDE Setup for Modern C++ with VS Code

## Learning Objectives

- Install and configure VS Code for production-grade C++ development
- Set up clangd as the language server (superior to Microsoft's IntelliSense for C++)
- Configure CMake Tools for build integration
- Set up debugging with GDB/LLDB inside VS Code
- Configure sanitizers, formatting, linting, and code intelligence
- Integrate GoogleTest and coverage reporting

---

## Table of Contents

1. [Why VS Code for C++](#why-vscode)
2. [Prerequisites](#prerequisites)
3. [Essential Extensions](#extensions)
4. [Project Structure](#project-structure)
5. [Configuring clangd](#clangd)
6. [CMake Tools Integration](#cmake-tools)
7. [Build Tasks](#build-tasks)
8. [Debugging Configuration](#debugging)
9. [Sanitizer Builds](#sanitizers)
10. [Code Formatting (clang-format)](#formatting)
11. [Static Analysis (clang-tidy)](#static-analysis)
12. [Testing and Coverage](#testing)
13. [Keyboard Shortcuts](#shortcuts)
14. [Workspace Settings Reference](#settings-reference)
15. [Troubleshooting](#troubleshooting)

---

## Why VS Code for C++

VS Code with clangd provides:

- **Accurate code intelligence** — powered by the same engine as Clang, not heuristic parsing
- **Instant diagnostics** — errors shown as you type, not on build
- **Go-to-definition / Find references** — works across headers, templates, and macros
- **Inlay hints** — shows deduced types, parameter names, return types inline
- **Refactoring** — rename, extract, fix-includes
- **Cross-platform** — identical setup on Linux, macOS, and WSL on Windows
- **Free and open source**

---

## Prerequisites

### Linux (Debian/Ubuntu)

```bash
# Compiler toolchain:
sudo apt-get update
sudo apt-get install -y \
    build-essential \
    clang-18 \
    clang-tools-18 \
    clangd-18 \
    clang-format-18 \
    clang-tidy-18 \
    lldb-18 \
    cmake \
    ninja-build \
    git \
    python3-pip

# Make clang-18 the default:
sudo update-alternatives --install /usr/bin/clang   clang   /usr/bin/clang-18   100
sudo update-alternatives --install /usr/bin/clang++ clang++ /usr/bin/clang++-18 100
sudo update-alternatives --install /usr/bin/clangd  clangd  /usr/bin/clangd-18  100
sudo update-alternatives --install /usr/bin/clang-format clang-format \
    /usr/bin/clang-format-18 100
sudo update-alternatives --install /usr/bin/clang-tidy   clang-tidy \
    /usr/bin/clang-tidy-18   100
sudo update-alternatives --install /usr/bin/lldb    lldb    /usr/bin/lldb-18    100

# GCC (alternative compiler):
sudo apt-get install -y gcc-13 g++-13
sudo update-alternatives --install /usr/bin/gcc gcc /usr/bin/gcc-13 100
sudo update-alternatives --install /usr/bin/g++ g++ /usr/bin/g++-13 100

# vcpkg (optional, recommended):
git clone https://github.com/microsoft/vcpkg.git ~/vcpkg
~/vcpkg/bootstrap-vcpkg.sh
echo 'export VCPKG_ROOT=$HOME/vcpkg' >> ~/.bashrc
echo 'export PATH=$VCPKG_ROOT:$PATH' >> ~/.bashrc
```

### macOS

```bash
# Xcode command line tools:
xcode-select --install

# Homebrew:
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

# Toolchain:
brew install llvm cmake ninja git

# Add to ~/.zshrc:
echo 'export PATH="/opt/homebrew/opt/llvm/bin:$PATH"' >> ~/.zshrc
source ~/.zshrc

# Verify:
clang++ --version  # should show Homebrew LLVM
clangd --version
```

### Windows (WSL2 — Recommended)

```powershell
# In PowerShell (admin):
wsl --install -d Ubuntu-24.04
wsl --set-default-version 2
```

Then follow the Linux instructions inside WSL. In VS Code, install the **WSL extension** and open your project with `code .` from inside WSL.

---

## Essential Extensions

Install these extensions in VS Code (`Ctrl+Shift+X` → search):

| Extension | ID | Purpose |
|---|---|---|
| **clangd** | `llvm-vs-code-extensions.vscode-clangd` | Language server (code intelligence) |
| **CMake Tools** | `ms-vscode.cmake-tools` | Build system integration |
| **CMake** | `twxs.cmake` | CMake syntax highlighting |
| **CodeLLDB** | `vadimcn.vscode-lldb` | LLDB debugger (superior to GDB on macOS) |
| **C/C++ Extension Pack** | `ms-vscode.cpptools-extension-pack` | GDB debugging + misc tools |
| **GitLens** | `eamodio.gitlens` | Git blame, history, diff |
| **Error Lens** | `usernamehakobyan.error-lens` | Inline error display |
| **Even Better TOML** | `tamasfe.even-better-toml` | TOML syntax (for Cargo/config files) |
| **Hex Editor** | `ms-vscode.hexeditor` | Inspect binary files |

### Install via CLI

```bash
code --install-extension llvm-vs-code-extensions.vscode-clangd
code --install-extension ms-vscode.cmake-tools
code --install-extension twxs.cmake
code --install-extension vadimcn.vscode-lldb
code --install-extension ms-vscode.cpptools-extension-pack
code --install-extension usernamehakobyan.error-lens
```

> **Important**: After installing clangd, VS Code will prompt you to disable IntelliSense (the Microsoft C/C++ extension's own engine). Accept — clangd is superior. The C/C++ extension is still needed for GDB debugging.

---

## Project Structure

A well-structured C++ project for VS Code:

```
my-project/
├── .vscode/
│   ├── settings.json        ← per-project VS Code settings
│   ├── tasks.json           ← build/test tasks
│   ├── launch.json          ← debugger configurations
│   └── c_cpp_properties.json ← fallback (for non-clangd users)
├── .clang-format            ← formatting rules
├── .clang-tidy              ← static analysis rules
├── CMakeLists.txt           ← top-level build
├── CMakePresets.json        ← build presets
├── vcpkg.json               ← package manifest (optional)
├── include/
│   └── mylib/
│       └── widget.h
├── src/
│   ├── widget.cpp
│   └── main.cpp
└── tests/
    └── test_widget.cpp
```

---

## Configuring clangd

clangd reads a `compile_commands.json` file (generated by CMake) to understand your project. This is the key to accurate code intelligence.

### Step 1: Generate compile_commands.json

```cmake
# CMakeLists.txt — add this line:
set(CMAKE_EXPORT_COMPILE_COMMANDS ON)
```

Or via CMakePresets.json (preferred):

```json
{
  "version": 6,
  "configurePresets": [
    {
      "name": "debug",
      "displayName": "Debug",
      "generator": "Ninja",
      "binaryDir": "${sourceDir}/build/debug",
      "cacheVariables": {
        "CMAKE_BUILD_TYPE": "Debug",
        "CMAKE_CXX_STANDARD": "20",
        "CMAKE_EXPORT_COMPILE_COMMANDS": "ON",
        "CMAKE_CXX_COMPILER": "clang++",
        "CMAKE_C_COMPILER": "clang"
      }
    },
    {
      "name": "release",
      "displayName": "Release",
      "generator": "Ninja",
      "binaryDir": "${sourceDir}/build/release",
      "cacheVariables": {
        "CMAKE_BUILD_TYPE": "Release",
        "CMAKE_CXX_STANDARD": "20",
        "CMAKE_EXPORT_COMPILE_COMMANDS": "ON",
        "CMAKE_CXX_COMPILER": "clang++"
      }
    },
    {
      "name": "asan",
      "displayName": "Debug + ASan",
      "inherits": "debug",
      "binaryDir": "${sourceDir}/build/asan",
      "cacheVariables": {
        "CMAKE_CXX_FLAGS": "-fsanitize=address,undefined -fno-sanitize-recover=all -fno-omit-frame-pointer",
        "CMAKE_EXE_LINKER_FLAGS": "-fsanitize=address,undefined"
      }
    }
  ],
  "buildPresets": [
    { "name": "debug",   "configurePreset": "debug" },
    { "name": "release", "configurePreset": "release" },
    { "name": "asan",    "configurePreset": "asan" }
  ],
  "testPresets": [
    {
      "name": "debug",
      "configurePreset": "debug",
      "output": { "outputOnFailure": true },
      "execution": { "noTestsAction": "error" }
    }
  ]
}
```

After CMake configure, symlink `compile_commands.json` to the project root so clangd finds it automatically:

```bash
# One-time setup (or add to CMakeLists.txt):
ln -sf build/debug/compile_commands.json compile_commands.json
```

Or configure clangd to find it:

```json
// .vscode/settings.json
{
  "clangd.arguments": [
    "--compile-commands-dir=${workspaceFolder}/build/debug",
    "--background-index",
    "--clang-tidy",
    "--header-insertion=iwyu",
    "--completion-style=detailed",
    "--function-arg-placeholders=true",
    "--fallback-flags=-std=c++20"
  ]
}
```

### Step 2: clangd Configuration File

Create `.clangd` in the project root:

```yaml
# .clangd
CompileFlags:
  Add:
    - "-std=c++20"
    - "-Wall"
    - "-Wextra"
  Remove:
    - "-W*"                    # remove unknown warning flags
    - "-march=*"               # clangd doesn't need arch flags

Diagnostics:
  ClangTidy:
    Add:
      - modernize-*
      - performance-*
      - readability-*
      - bugprone-*
      - cppcoreguidelines-*
    Remove:
      - modernize-use-trailing-return-type   # too pedantic
      - cppcoreguidelines-avoid-magic-numbers
  UnusedIncludes: Strict

InlayHints:
  Enabled: true
  ParameterNames: true
  DeducedTypes: true
  Designators: true
  BlockEnd: true

Hover:
  ShowAKA: true               # show typedef aliases

Index:
  Background: Build           # index in background on startup
```

---

## CMake Tools Integration

CMake Tools (the VS Code extension) integrates the full CMake workflow:

```json
// .vscode/settings.json (CMake Tools settings)
{
  "cmake.configureOnOpen": true,
  "cmake.buildDirectory": "${workspaceFolder}/build/${buildType}",
  "cmake.generator": "Ninja",
  "cmake.parallelJobs": 0,           // 0 = use all cores
  "cmake.copyCompileCommands": "${workspaceFolder}/compile_commands.json",
  "cmake.options.statusBarVisibility": "compact",
  "cmake.defaultVariants": {
    "buildType": {
      "default": "debug",
      "choices": {
        "debug":   { "short": "Debug",   "buildType": "Debug" },
        "release": { "short": "Release", "buildType": "Release" }
      }
    }
  }
}
```

### CMake Tools Workflow

```
Status bar (bottom of VS Code):
  [CMake: Debug] [Build] [▶ Run] [🐛 Debug] [⚙ Configure]
       ↑               ↑         ↑
   active preset    build all   launch target

Keyboard shortcuts:
  Ctrl+Shift+P → "CMake: Configure"    ← re-run cmake
  Ctrl+Shift+P → "CMake: Build"        ← build
  Ctrl+Shift+P → "CMake: Run Tests"    ← run ctest
  Ctrl+Shift+P → "CMake: Debug"        ← launch debugger
  F7                                   ← build (default)
  Shift+F5                             ← run without debug
```

---

## Build Tasks

Define custom build tasks for flexibility beyond CMake Tools:

```json
// .vscode/tasks.json
{
  "version": "2.0.0",
  "tasks": [
    {
      "label": "CMake: Configure (Debug)",
      "type": "shell",
      "command": "cmake --preset debug",
      "options": { "cwd": "${workspaceFolder}" },
      "group": "build",
      "presentation": { "reveal": "always", "panel": "shared" }
    },
    {
      "label": "CMake: Build (Debug)",
      "type": "shell",
      "command": "cmake --build --preset debug --parallel",
      "options": { "cwd": "${workspaceFolder}" },
      "group": { "kind": "build", "isDefault": true },
      "problemMatcher": ["$gcc"],
      "presentation": { "reveal": "always", "panel": "shared" }
    },
    {
      "label": "CMake: Build (Release)",
      "type": "shell",
      "command": "cmake --build --preset release --parallel",
      "options": { "cwd": "${workspaceFolder}" },
      "group": "build",
      "problemMatcher": ["$gcc"]
    },
    {
      "label": "CMake: Build (ASan)",
      "type": "shell",
      "command": "cmake --preset asan && cmake --build --preset asan --parallel",
      "options": { "cwd": "${workspaceFolder}" },
      "group": "build",
      "problemMatcher": ["$gcc"]
    },
    {
      "label": "Run Tests",
      "type": "shell",
      "command": "ctest --preset debug --output-on-failure -V",
      "options": { "cwd": "${workspaceFolder}" },
      "group": { "kind": "test", "isDefault": true },
      "presentation": { "reveal": "always", "panel": "shared" }
    },
    {
      "label": "Run Tests (ASan)",
      "type": "shell",
      "command": "ASAN_OPTIONS=halt_on_error=1:detect_leaks=1 UBSAN_OPTIONS=halt_on_error=1:print_stacktrace=1 ctest --preset debug --output-on-failure -V",
      "options": { "cwd": "${workspaceFolder}/build/asan" },
      "group": "test",
      "presentation": { "reveal": "always", "panel": "shared" }
    },
    {
      "label": "Clean Build",
      "type": "shell",
      "command": "rm -rf build && cmake --preset debug && cmake --build --preset debug --parallel",
      "options": { "cwd": "${workspaceFolder}" },
      "group": "build"
    }
  ]
}
```

**Run tasks**: `Ctrl+Shift+B` → build default; `Ctrl+Shift+P` → "Tasks: Run Task" for others.

---

## Debugging Configuration

### GDB (Linux)

```json
// .vscode/launch.json
{
  "version": "0.2.0",
  "configurations": [
    {
      "name": "Debug (GDB)",
      "type": "cppdbg",
      "request": "launch",
      "program": "${workspaceFolder}/build/debug/myapp",
      "args": [],
      "stopAtEntry": false,
      "cwd": "${workspaceFolder}",
      "environment": [],
      "externalConsole": false,
      "MIMode": "gdb",
      "miDebuggerPath": "/usr/bin/gdb",
      "setupCommands": [
        {
          "description": "Enable pretty-printing for GDB",
          "text": "-enable-pretty-printing",
          "ignoreFailures": true
        },
        {
          "description": "Set disassembly flavor to Intel",
          "text": "-gdb-set disassembly-flavor intel",
          "ignoreFailures": true
        }
      ],
      "preLaunchTask": "CMake: Build (Debug)"
    },
    {
      "name": "Debug with ASan (GDB)",
      "type": "cppdbg",
      "request": "launch",
      "program": "${workspaceFolder}/build/asan/myapp",
      "args": [],
      "cwd": "${workspaceFolder}",
      "MIMode": "gdb",
      "miDebuggerPath": "/usr/bin/gdb",
      "environment": [
        { "name": "ASAN_OPTIONS",  "value": "abort_on_error=1:detect_leaks=1" },
        { "name": "UBSAN_OPTIONS", "value": "print_stacktrace=1:halt_on_error=1" }
      ],
      "setupCommands": [
        { "text": "-enable-pretty-printing", "ignoreFailures": true }
      ],
      "preLaunchTask": "CMake: Build (ASan)"
    },
    {
      "name": "Attach to Process (GDB)",
      "type": "cppdbg",
      "request": "attach",
      "program": "${workspaceFolder}/build/debug/myapp",
      "processId": "${command:pickProcess}",
      "MIMode": "gdb",
      "setupCommands": [
        { "text": "-enable-pretty-printing", "ignoreFailures": true }
      ]
    }
  ]
}
```

### LLDB (macOS / Linux with CodeLLDB extension)

```json
// .vscode/launch.json (add to configurations array)
{
  "name": "Debug (LLDB)",
  "type": "lldb",
  "request": "launch",
  "program": "${workspaceFolder}/build/debug/myapp",
  "args": [],
  "cwd": "${workspaceFolder}",
  "preLaunchTask": "CMake: Build (Debug)",
  "sourceMap": {
    "/proc/self/cwd": "${workspaceFolder}"
  }
},
{
  "name": "Debug Test (LLDB)",
  "type": "lldb",
  "request": "launch",
  "program": "${workspaceFolder}/build/debug/tests",
  "args": ["--gtest_filter=${input:gtestFilter}"],
  "cwd": "${workspaceFolder}",
  "preLaunchTask": "CMake: Build (Debug)"
}
```

### Debugging Tips in VS Code

```
F5          → Start debugging
F10         → Step over (next line)
F11         → Step into (enter function)
Shift+F11   → Step out (finish function)
F9          → Toggle breakpoint on current line
Ctrl+Shift+F5 → Restart debugging session
Shift+F5    → Stop debugging

Conditional breakpoints:
  Right-click breakpoint → Edit Breakpoint → add condition: x > 5

Logpoints (print without stopping):
  Right-click gutter → Add Logpoint → "Value of x: {x}"

Watch expressions:
  Debug panel → WATCH → + → enter expression

Memory view:
  Debug Console → -exec x/16xb &myvar
```

---

## Sanitizer Builds

Integrate sanitizer runs directly into VS Code:

```json
// .vscode/tasks.json — add to tasks array:
{
  "label": "Configure ASan",
  "type": "shell",
  "command": "cmake --preset asan",
  "options": { "cwd": "${workspaceFolder}" },
  "group": "build"
},
{
  "label": "Build & Run Tests (ASan)",
  "type": "shell",
  "command": "cmake --build --preset asan --parallel && cd build/asan && ASAN_OPTIONS=halt_on_error=1:detect_leaks=1 UBSAN_OPTIONS=halt_on_error=1:print_stacktrace=1 ctest -V --output-on-failure",
  "options": { "cwd": "${workspaceFolder}" },
  "group": "test",
  "problemMatcher": {
    "owner": "asan",
    "pattern": {
      "regexp": "^.*#\\d+\\s+0x[0-9a-f]+ in (.+) (.+):(\\d+)$",
      "message": 1, "file": 2, "line": 3
    }
  }
}
```

---

## Code Formatting (clang-format)

### .clang-format Configuration

```yaml
# .clang-format — place in project root
BasedOnStyle: Google
Language: Cpp
Standard: c++20

# Indentation:
IndentWidth: 4
TabWidth: 4
UseTab: Never
AccessModifierOffset: -4
IndentCaseLabels: true

# Line length:
ColumnLimit: 100

# Braces:
BreakBeforeBraces: Attach
BraceWrapping:
  AfterClass: false
  AfterFunction: false
  AfterNamespace: false
  BeforeElse: false

# Sorting:
SortIncludes: CaseSensitive
IncludeBlocks: Regroup
IncludeCategories:
  - Regex:    '^"'               # project headers first
    Priority: 1
  - Regex:    '^<[a-z_]+>'      # C++ standard headers
    Priority: 2
  - Regex:    '^<'              # system/third-party headers
    Priority: 3

# Alignment:
AlignConsecutiveAssignments: Consecutive
AlignConsecutiveDeclarations: false
AlignTrailingComments: true

# Spacing:
SpaceAfterTemplateKeyword: false
SpaceBeforeParens: ControlStatements
SpacesInAngles: Never
SpacesInContainerLiterals: false

# Misc:
AllowShortFunctionsOnASingleLine: Inline
AllowShortIfStatementsOnASingleLine: Never
AllowShortLoopsOnASingleLine: false
PointerAlignment: Left         # int* p not int *p
ReferenceAlignment: Left       # int& r not int &r
```

### VS Code Formatting Settings

```json
// .vscode/settings.json
{
  "editor.formatOnSave": true,
  "editor.formatOnType": false,
  "editor.defaultFormatter": "llvm-vs-code-extensions.vscode-clangd",
  "[cpp]": {
    "editor.defaultFormatter": "llvm-vs-code-extensions.vscode-clangd"
  },
  "[c]": {
    "editor.defaultFormatter": "llvm-vs-code-extensions.vscode-clangd"
  },
  "clangd.onConfigChanged": "restart"
}
```

**Format shortcuts**: `Shift+Alt+F` (format file), `Ctrl+K Ctrl+F` (format selection).

---

## Static Analysis (clang-tidy)

### .clang-tidy Configuration

```yaml
# .clang-tidy — place in project root
Checks: >
  -*,
  modernize-*,
  -modernize-use-trailing-return-type,
  performance-*,
  readability-*,
  -readability-magic-numbers,
  -readability-named-parameter,
  bugprone-*,
  cppcoreguidelines-*,
  -cppcoreguidelines-avoid-magic-numbers,
  -cppcoreguidelines-pro-bounds-array-to-pointer-decay,
  clang-analyzer-*,
  misc-*,
  -misc-non-private-member-variables-in-classes

CheckOptions:
  - key:   readability-identifier-naming.ClassCase
    value: CamelCase
  - key:   readability-identifier-naming.FunctionCase
    value: lower_case
  - key:   readability-identifier-naming.VariableCase
    value: lower_case
  - key:   readability-identifier-naming.PrivateMemberSuffix
    value: _
  - key:   modernize-use-default-member-init.UseAssignment
    value: true
  - key:   performance-unnecessary-value-param.AllowedTypes
    value: std::string_view

WarningsAsErrors: "bugprone-*,clang-analyzer-*"

HeaderFilterRegex: "include/.*"

FormatStyle: file
```

### Run clang-tidy from VS Code

clangd runs clang-tidy automatically if `--clang-tidy` is in `clangd.arguments`. Warnings appear inline as yellow squiggles.

For a full project sweep:

```json
// .vscode/tasks.json — add:
{
  "label": "clang-tidy: Full Project",
  "type": "shell",
  "command": "run-clang-tidy -p build/debug -j$(nproc) -fix-errors 2>&1 | tee /tmp/clang-tidy.log",
  "options": { "cwd": "${workspaceFolder}" },
  "group": "build",
  "problemMatcher": {
    "owner": "clang-tidy",
    "fileLocation": "absolute",
    "pattern": {
      "regexp": "^(/.+):(\\d+):(\\d+): (warning|error): (.+) \\[(.+)\\]$",
      "file": 1, "line": 2, "column": 3, "severity": 4, "message": 5, "code": 6
    }
  }
}
```

---

## Testing and Coverage

### Running GoogleTest from VS Code

CMake Tools discovers tests automatically via `gtest_discover_tests()`. Use the **Testing** panel (flask icon in the sidebar):

```
Testing panel:
  ▶ Run All Tests
  🔍 Filter tests by name
  ▶ Run individual test
  🐛 Debug individual test
```

For the debug-a-single-test workflow:

```json
// .vscode/launch.json — add:
{
  "name": "Debug Single GTest",
  "type": "cppdbg",
  "request": "launch",
  "program": "${workspaceFolder}/build/debug/tests",
  "args": ["--gtest_filter=${input:testFilter}"],
  "stopAtEntry": false,
  "cwd": "${workspaceFolder}",
  "MIMode": "gdb",
  "setupCommands": [
    { "text": "-enable-pretty-printing", "ignoreFailures": true }
  ],
  "preLaunchTask": "CMake: Build (Debug)"
},
// inputs section:
"inputs": [
  {
    "id": "testFilter",
    "type": "promptString",
    "description": "GoogleTest filter (e.g. MyTest.SpecificCase)",
    "default": "*"
  }
]
```

### Coverage (gcovr / lcov)

```json
// .vscode/tasks.json — add:
{
  "label": "Generate Coverage Report",
  "type": "shell",
  "command": "cmake -B build/coverage -DCMAKE_CXX_FLAGS='--coverage' -DCMAKE_BUILD_TYPE=Debug && cmake --build build/coverage --parallel && cd build/coverage && ctest -V && gcovr --root ${workspaceFolder} --html-details coverage.html --exclude '.*tests/.*' --exclude '.*_deps/.*' && echo 'Report: build/coverage/coverage.html'",
  "options": { "cwd": "${workspaceFolder}" },
  "group": "test"
}
```

Install the **Coverage Gutters** extension (`ryanluker.vscode-coverage-gutters`) to show coverage inline in the editor.

---

## Complete `.vscode/settings.json` Reference

```json
{
  // ─── Editor ───────────────────────────────────────────────
  "editor.formatOnSave": true,
  "editor.formatOnType": false,
  "editor.tabSize": 4,
  "editor.insertSpaces": true,
  "editor.rulers": [100],
  "editor.renderWhitespace": "boundary",
  "editor.wordWrap": "off",
  "editor.inlayHints.enabled": "on",
  "editor.bracketPairColorization.enabled": true,
  "editor.guides.bracketPairs": true,
  "editor.minimap.enabled": false,
  "editor.suggest.insertMode": "replace",

  // ─── Files ────────────────────────────────────────────────
  "files.trimTrailingWhitespace": true,
  "files.insertFinalNewline": true,
  "files.associations": {
    "*.cppm": "cpp",
    "*.ixx":  "cpp",
    "*.tpp":  "cpp",
    "*.h":    "cpp"
  },
  "files.exclude": {
    "**/build": true,
    "**/.cache": true
  },

  // ─── clangd ───────────────────────────────────────────────
  "clangd.arguments": [
    "--background-index",
    "--background-index-priority=low",
    "--clang-tidy",
    "--header-insertion=iwyu",
    "--header-insertion-decorators=true",
    "--completion-style=detailed",
    "--function-arg-placeholders=true",
    "--fallback-flags=-std=c++20",
    "--query-driver=/usr/bin/clang++,/usr/bin/g++",
    "--log=error"
  ],
  "clangd.onConfigChanged": "restart",
  "clangd.serverCompletionRanking": true,
  "C_Cpp.intelliSenseEngine": "disabled",   // disable MS IntelliSense; use clangd

  // ─── CMake Tools ──────────────────────────────────────────
  "cmake.configureOnOpen": true,
  "cmake.generator": "Ninja",
  "cmake.parallelJobs": 0,
  "cmake.copyCompileCommands": "${workspaceFolder}/compile_commands.json",
  "cmake.buildDirectory": "${workspaceFolder}/build/${buildType}",
  "cmake.options.statusBarVisibility": "compact",

  // ─── Formatting ───────────────────────────────────────────
  "[cpp]": {
    "editor.defaultFormatter": "llvm-vs-code-extensions.vscode-clangd"
  },
  "[cmake]": {
    "editor.defaultFormatter": "twxs.cmake"
  },

  // ─── Search/Exclusions ────────────────────────────────────
  "search.exclude": {
    "**/build": true,
    "**/.cache": true,
    "**/vcpkg_installed": true
  },

  // ─── Terminal ─────────────────────────────────────────────
  "terminal.integrated.defaultProfile.linux": "bash",
  "terminal.integrated.env.linux": {
    "ASAN_OPTIONS":  "color=always",
    "UBSAN_OPTIONS": "color=always:print_stacktrace=1"
  }
}
```

---

## Keyboard Shortcuts

| Action | Shortcut |
|---|---|
| **Build** | `Ctrl+Shift+B` |
| **Run tests** | `Ctrl+Shift+P` → "CMake: Run Tests" |
| **Start debugging** | `F5` |
| **Step over** | `F10` |
| **Step into** | `F11` |
| **Step out** | `Shift+F11` |
| **Toggle breakpoint** | `F9` |
| **Go to definition** | `F12` |
| **Go to declaration** | `Ctrl+F12` |
| **Find all references** | `Shift+F12` |
| **Rename symbol** | `F2` |
| **Format document** | `Shift+Alt+F` |
| **Quick fix / code action** | `Ctrl+.` |
| **Show hover info** | `Ctrl+K Ctrl+I` |
| **Go to file** | `Ctrl+P` |
| **Go to symbol in file** | `Ctrl+Shift+O` |
| **Go to symbol in workspace** | `Ctrl+T` |
| **Command palette** | `Ctrl+Shift+P` |
| **Toggle terminal** | `` Ctrl+` `` |
| **Split editor** | `Ctrl+\` |
| **Toggle sidebar** | `Ctrl+B` |

---

## Troubleshooting

### clangd not finding headers / wrong errors

```bash
# 1. Verify compile_commands.json exists and is up to date:
ls -la compile_commands.json    # should be a symlink or file
cat compile_commands.json | python3 -m json.tool | head -30

# 2. Re-run CMake configure:
cmake --preset debug

# 3. Restart clangd:
Ctrl+Shift+P → "clangd: Restart Language Server"

# 4. Check clangd log:
Ctrl+Shift+P → "clangd: Open Log"
```

### Debugger not hitting breakpoints

```
1. Verify the binary has debug symbols:
   nm -a build/debug/myapp | grep debug_info  # should produce output
   file build/debug/myapp                      # should say "with debug_info"

2. Ensure binary built in Debug mode (not Release):
   cmake --preset debug (not release)

3. For clang-compiled binaries, prefer LLDB (CodeLLDB extension) over GDB
   — better C++ template support

4. Disable optimisations: -O0 in Debug build flags
```

### clangd slow / high CPU on first open

```
clangd is building its background index. This is one-time per project.
Status bar shows "clangd: indexing..." — wait for it to complete.

Speed up indexing:
  - Add "--background-index-priority=low" to avoid blocking work
  - Exclude build/ and vcpkg_installed/ from the index:

# .clangd
Index:
  Background: Build
  StandardLibrary: true

# Or in settings.json:
"clangd.arguments": ["--background-index-priority=low"]
```

### IntelliSense conflict with clangd

```json
// Disable MS IntelliSense entirely when using clangd:
// .vscode/settings.json
{
  "C_Cpp.intelliSenseEngine": "disabled",
  "C_Cpp.autocomplete": "disabled",
  "C_Cpp.errorSquiggles": "disabled"
}
```

### WSL: VS Code doesn't see WSL compiler

```bash
# In WSL terminal:
which clangd   # should return /usr/bin/clangd-18 or similar

# In VS Code: use "WSL: Reopen in WSL" command
# Or: open VS Code from WSL terminal with:
code .

# Verify Remote - WSL extension is installed and connected
# Status bar bottom-left should show: ">< WSL: Ubuntu"
```

### clang-tidy warnings not showing

```bash
# 1. Verify .clang-tidy is in project root:
ls .clang-tidy

# 2. Verify clangd arguments include --clang-tidy:
# settings.json: "clangd.arguments": ["--clang-tidy", ...]

# 3. clang-tidy only runs on files in compile_commands.json
# Open a .cpp file (not .h) to see warnings

# 4. Check clangd log for clang-tidy errors:
Ctrl+Shift+P → "clangd: Open Log" → search for "tidy"
```

---

## Summary

A production-ready VS Code C++ setup requires:

1. **Toolchain**: Clang 18+ (or GCC 13+), clangd, clang-format, clang-tidy, Ninja, CMake 3.20+
2. **Extensions**: clangd, CMake Tools, CodeLLDB (macOS) or C/C++ (Linux for GDB)
3. **`compile_commands.json`**: generated by CMake (`CMAKE_EXPORT_COMPILE_COMMANDS ON`), symlinked to root
4. **`.clangd`**: configure diagnostics, inlay hints, include-what-you-use
5. **`CMakePresets.json`**: debug, release, and sanitizer presets
6. **`.clang-format`**: consistent formatting, enforced on save
7. **`.clang-tidy`**: static analysis, shown inline via clangd
8. **`launch.json`**: GDB/LLDB configurations for debugging and test debugging
9. **`tasks.json`**: build, test, sanitizer, and coverage tasks

With this setup, VS Code provides IDE-class C++ development with the full power of the Clang toolchain — accurate refactoring, zero-latency diagnostics, integrated debugging, and sanitizer-driven correctness checks.

---

## Further Reading

- clangd documentation — <https://clangd.llvm.org>
- CMake Tools documentation — <https://github.com/microsoft/vscode-cmake-tools/blob/main/docs>
- VS Code C++ debugging — <https://code.visualstudio.com/docs/cpp/cpp-debug>
- clang-format options — <https://clang.llvm.org/docs/ClangFormatStyleOptions.html>
- clang-tidy checks — <https://clang.llvm.org/extra/clang-tidy/checks/list.html>
- CodeLLDB documentation — <https://github.com/vadimcn/codelldb/blob/master/MANUAL.md>
