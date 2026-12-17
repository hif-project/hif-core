# hif-core

**hif-core** is the shared C++ AST/IR library for the HIF toolchain: it defines the HDL-Independent Format (HIF) data model that every other repo in the toolchain reads, writes, or transforms. It leverages modern C++17 features and integrates with the [Poco](https://pocoproject.org/) libraries for Foundation, Util, and XML support.

Part of the HIF project. See https://github.com/hif-project for the
complete list of repositories and tools.

![CI](https://github.com/hif-project/hif-core/actions/workflows/ci.yml/badge.svg?branch=develop)

## Features

- Modular C++17 codebase
- Strict compiler warnings (configurable)
- Optional warnings-as-errors
- Integrated code analysis with clang-tidy
- Doxygen documentation with enhanced styling (Doxygen Awesome CSS)

## Requirements

- Linux (primary platform, tested in CI); macOS also works, see [Building on macOS](#building-on-macos)
- CMake ≥ 3.20, a C++17 compiler (GCC or Clang)
- Poco libraries (Foundation, Util, XML)
- (Optional) Doxygen for documentation (also needs git and network access, to download the theme)
- (Optional) clang-tidy for static analysis

On Ubuntu/Debian:

```sh
# Option 1: required packages only
sudo apt install build-essential cmake libpoco-dev

# Option 2: everything, including documentation and static analysis
sudo apt install build-essential cmake libpoco-dev git doxygen clang-tidy
```

## Building

All commands below are run from the repository root.

```sh
cmake -B build
cmake --build build --parallel
```

### Options

- `STRICT_WARNINGS` (default: ON): Enable strict compiler warnings.
- `WARNINGS_AS_ERRORS` (default: OFF): Treat all warnings as errors.

```sh
cmake -B build -DSTRICT_WARNINGS=ON -DWARNINGS_AS_ERRORS=ON
```

### Installing

```sh
sudo cmake --install build
```

(Default install prefix is `/usr/local`. Downstream repos in this toolchain don't require an install — they locate a sibling `hif-core` checkout/build directly, see their own READMEs.)

## Running tests

```sh
ctest --test-dir build --output-on-failure
```

## Code analysis

The clang-tidy targets exist only if `clang-tidy` is installed. If you install it after configuring, run `cmake -B build` again.

```sh
cmake --build build --target hif_clang_tidy       # report
cmake --build build --target hif_clang_tidy_fix   # apply automatic fixes
```

The report covers every source and header, one file at a time, so it takes several minutes. To save it, or to check a single file:

```sh
cmake --build build --target hif_clang_tidy > build/tidy-report.txt 2>&1
clang-tidy -p build src/BListHost.cpp
```

`hif_clang_tidy_fix` rewrites the sources, even where there are compiler errors: commit your work first and review the diff afterwards.

## Documentation

If Doxygen is available:

```sh
cmake --build build --target hif_documentation
```

## Building on macOS

Tested on Apple Silicon with AppleClang (Xcode Command Line Tools) and Homebrew. The steps are the same as on Linux, with these differences.

Install the dependencies with Homebrew:

```sh
# Option 1: required packages only
brew install cmake poco

# Option 2: everything, including documentation and static analysis
brew install cmake poco doxygen graphviz llvm
```

macOS has no `clang-tidy`: it comes with Homebrew's `llvm`, which is not put on the `PATH`. Append it to the end of the `PATH`, so that AppleClang stays the compiler, before running `cmake -B build`, otherwise the clang-tidy targets are not created:

```sh
export PATH="$PATH:$(brew --prefix llvm)/bin"
clang-tidy --version   # should print the Homebrew LLVM version
```

The `export` lasts only for the current terminal; add the same line to `~/.zshrc` to keep it.

Then build and test as above:

```sh
cmake -B build
cmake --build build --parallel
ctest --test-dir build --output-on-failure
```

Notes:

- The library is built as `build/libhif.dylib` (not `libhif.so`).
- `sprintf is deprecated` warnings come from Apple's SDK and do not stop the build.
- To install without `sudo`, choose a prefix in your home directory: `cmake --install build --prefix ~/hif-install`. Downstream repos do not need it.

## License

BSD 2-Clause. See [LICENSE.md](LICENSE.md).
