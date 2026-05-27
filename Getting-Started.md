## Getting Started

### Prerequisites

KGPC is built with **Meson** and **Ninja**.  You also need a C
compiler, flex, bison, and (optionally) GMP and libunwind for
diagnostics.

On Arch:
```
sudo pacman -S meson ninja gcc flex bison gmp libunwind
```

On Debian/Ubuntu:
```
sudo apt-get install meson ninja-build gcc flex bison libfl-dev libgmp-dev libunwind-dev
```

On MSYS2 (UCRT64):
```
pacman -S mingw-w64-ucrt-x86_64-{meson,ninja,gcc,flex,bison,gmp,libunwind}
```

### Build

```
git clone https://github.com/Kreijstal/Pascal-Compiler.git
cd Pascal-Compiler
meson setup build
meson compile -C build
```

The result is `build/KGPC/kgpc`.

### Run tests

The compiler ships with 1000+ regression tests in `tests/test_cases/`
plus a separate "FPC RTL tests" mode that links against the real FPC
runtime.

Compiler self-tests:
```
meson test -C build
```

FPC RTL tests (slower; needs the `FPCSource/` submodule):
```
meson setup build-fpc -Drun_fpc_rtl_tests=true
meson test -C build-fpc "FPC RTL tests"
```

### Hello world

```pascal
program hello;
begin
  writeln('Hello, KGPC!');
end.
```

```
./build/KGPC/kgpc hello.p hello.s
cc -no-pie hello.s build/KGPC/libkgpc_runtime.a -o hello -lm
./hello
```

For a more realistic example using the bundled Pascal RTL, drop a
`uses sysutils;` at the top — KGPC's `KGPC/Units/` directory ships
FPC-compatible implementations of `sysutils`, `classes`, `math`,
`dateutils`, `baseunix`, `unix`, `crt`, `keyboard`, `objpas`, and more.

### Build flags worth knowing

| Flag                                | Effect                                              |
|-------------------------------------|-----------------------------------------------------|
| `--parse-only`                      | Run front end and semcheck; skip codegen.           |
| `--target-windows` / `--target windows` | Emit Win64-ABI code.                            |
| `--target-sysv` / `--target sysv`   | Emit SysV-AMD64-ABI code (default on Linux/macOS).  |
| `--dump-ast <file>`                 | Write a textual dump of the post-semcheck AST.      |
| `--asm-debug`                       | Annotate the emitted `.s` with source-level info.   |
| `-Fu <path>`                        | Add a Pascal unit search path (FPC-compatible).     |

`kgpc --help` lists the full set.
