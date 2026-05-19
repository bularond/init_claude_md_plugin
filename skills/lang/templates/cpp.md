# CLAUDE.md — C++ Backend

## Project context
_Backend service in C++. Describe what it serves (e.g., low-latency RPC, real-time pricing engine, game server)._

## Stack
- C++20 (or C++23 if your toolchain supports it)
- **CMake** as build system (`CMakeLists.txt`)
- **vcpkg** or **Conan** for dependency management
- HTTP / RPC framework: `drogon`, `crow`, or **gRPC** for service-to-service
- Async: `Boost.Asio` (or stdlib `<coroutine>` with a framework on top)
- Logging: `spdlog`
- JSON: `nlohmann/json` (ergonomic) or `simdjson` (read-only, fast)
- Config: `tomlplusplus` or `yaml-cpp`
- Tests: **GoogleTest** + **GoogleMock**, or **Catch2**
- Linting: `clang-tidy`; formatting: `clang-format` (committed `.clang-format`)
- Sanitizers in CI: AddressSanitizer, UndefinedBehaviorSanitizer, ThreadSanitizer

## Setup
```bash
# vcpkg (one-time):
git clone https://github.com/microsoft/vcpkg.git ~/vcpkg && ~/vcpkg/bootstrap-vcpkg.sh

# Configure + build:
cmake -B build -S . \
  -DCMAKE_BUILD_TYPE=Debug \
  -DCMAKE_TOOLCHAIN_FILE=~/vcpkg/scripts/buildsystems/vcpkg.cmake
cmake --build build -j
```

## Common tasks
```bash
cmake --build build                          # incremental build
ctest --test-dir build --output-on-failure   # run tests
cmake --build build --target run-clang-tidy  # static analysis
clang-format -i $(git ls-files '*.cpp' '*.hpp')
# Sanitizer build:
cmake -B build-asan -S . -DCMAKE_BUILD_TYPE=Debug -DENABLE_ASAN=ON
```

## Conventions
- **C++20 features by default** — `concepts`, `ranges`, `std::span`, `<format>`. Don't reach for Boost where the stdlib now suffices.
- **RAII for all resources.** No raw `new` / `delete` outside factories. `std::unique_ptr` is the default; `shared_ptr` only when ownership is genuinely shared.
- **Pass by const reference** for non-trivial types; by value for small types and when you'll move. Return by value (RVO / NRVO handles it).
- **No exceptions across module boundaries** if you use gRPC / FFI. Convert to status codes at the edge.
- **Header hygiene** — forward-declare in headers, include in `.cpp`. Use `#pragma once` (consistently — not mixed with include guards).
- **No `using namespace std;`** in headers. Ever.
- **`constexpr` / `consteval`** for compile-time work. Avoid macros except for portability shims.
- **One TU per source file**, mirroring header structure: `src/foo/bar.cpp` ↔ `include/foo/bar.hpp`.
- **Sanitizers run in CI.** ASan + UBSan on every PR; TSan periodically.

## Where things live
- `CMakeLists.txt` — top-level build config.
- `cmake/` — modules, find scripts.
- `include/<project>/` — public headers.
- `src/` — implementation.
- `tests/` — GoogleTest / Catch2 cases.
- `third_party/` or `vcpkg.json` — dependencies.
- `.clang-format`, `.clang-tidy` — committed style.

## Gotchas
- **Undefined behavior is silent** in release builds. Run UBSan / ASan often.
- Dangling references from temporaries (`auto& x = getTemp().field;`) compile but crash. Be cautious with `auto&` on chained calls.
- Static initialization order across translation units is unspecified — use function-local statics or `std::call_once`.
- ABI compatibility breaks across stdlib versions and compiler flag changes (libstdc++ vs libc++, `_GLIBCXX_USE_CXX11_ABI`). Pin everything to a single toolchain.
- Implicit conversions and narrowing — turn on `-Wconversion -Wshadow -Wpedantic` and treat warnings as errors.
- Don't reinvent threading primitives; use `std::jthread` (C++20) which joins on destruction.
