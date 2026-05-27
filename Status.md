## Status

KGPC is **alpha software** with the headline self-hosting milestone
already met (see [FPC Bootstrap](FPC-Bootstrap)).  The "alpha" label
is about language coverage, code-quality, and flag/API stability —
*not* about the bootstrap goal.

### Maturity at a glance

| Area                                | State                                          |
|-------------------------------------|------------------------------------------------|
| Build on Linux x86-64               | Stable                                         |
| Build via MSYS2 (MSYS / MINGW64 / UCRT64 / CLANG64) | Stable in CI                  |
| Build via Wine cross-compile        | Stable in CI                                   |
| Compiler self-test suite            | 1000+ tests green                              |
| FPC RTL compatibility               | Substantial subset compiles and runs           |
| **FPC self-host**                   | **Stages 0–3 verified** end-to-end             |
| Tagged releases                     | `0.0.1` is the first                           |
| API / flag stability                | None promised; expect breaking changes         |

### Platforms

| Host                          | Status                                  |
|-------------------------------|-----------------------------------------|
| Linux x86-64                  | Primary target; fully tested            |
| MSYS2 (MSYS)                  | CI green; POSIX-emulating layer         |
| MSYS2 (MINGW64 / UCRT64 / CLANG64) | CI green; Windows ABI            |
| Wine cross-compile (MinGW64)  | CI green                                |
| macOS                         | Not regularly tested                    |
| BSD                           | Not regularly tested                    |
| ARM64                         | Not supported (no AArch64 codegen)      |

x86-64 is the only target ABI today.  Adding a second back end would
live under `KGPC/CodeGenerator/<arch>/`; no work has started there.

### What works well

- The full bootstrap chain (Stage 0 → Stage 3).
- Programs using the KGPC-shipped RTL (`KGPC/Units/`) and staying
  within the FPC `{$mode objfpc}` language subset.
- Substantial portions of the FPC RTL: `system.pp`, `sysutils.pp`,
  `classes.pp`, `dateutils.pp`, `math.pp`, `baseunix.pp`, `unix.pp`,
  `typinfo.pp`, `fgl.pp`, `keyboard.pp`, `crt.pp`, `objpas.pp` — these
  compile and link against either the bundled units or the real FPC
  RTL via the `-Drun_fpc_rtl_tests=true` build option.
- Class hierarchies with virtual methods, constructors, destructors,
  abstract methods, type helpers, interfaces, and generics.
- ShortString / AnsiString / UnicodeString interop along the FPC
  pass-by-reference conventions.
- ASAN-clean runs under `MALLOC_PERTURB_=249`.

### What is known-broken or limited

- A small set of language constructs from the broader FPC universe —
  the canonical list is in
  [`STATUS.md`](https://github.com/Kreijstal/Pascal-Compiler/blob/master/STATUS.md)
  under "Known open compiler bugs".  None of them gate Stages 0-3.
- The legacy lex/yacc front end under `KGPC/Parser/LexAndYacc/` has
  been removed; the cparser combinator front end is the only entry.
- A small set of tests with platform-specific assumptions that the
  harness skips automatically (`POSIX_ONLY_TESTS`, `SYSV_ABI_ONLY_TESTS`
  in `tests/harness/auto_discovery.py`).

### Versioning

Releases stay in the `0.0.x` range while the compiler is alpha —
language coverage and the flag surface are still moving.  `0.1.0`
will be the first release with a stable enough surface to make
compatibility promises about; `1.0.0` is reserved for a stable
language + flag surface (no timeline).

### Authoritative status doc

The single source of truth for what works today is
[`STATUS.md`](https://github.com/Kreijstal/Pascal-Compiler/blob/master/STATUS.md)
in the repository.  This wiki page is a friendly summary; if it
disagrees with `STATUS.md`, treat the in-repo file as correct.
