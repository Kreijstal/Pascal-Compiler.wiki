## Kreijstal Gwinn Pascal Compiler (KGPC)

KGPC is a Pascal compiler written in **C**, targeting **x86-64** Linux,
Windows (Win64), and MSYS2.  Its reason for existing is to compile the
Free Pascal Compiler (FPC) without needing FPC or a proprietary
Delphi-compatible compiler as a seed — i.e. to provide an independent
self-hosting path for Pascal.

### Status at a glance

- **FPC self-host stages 0 → 3 verified.**  KGPC compiles `pp.pas` →
  `pp_bootstrap`; `pp_bootstrap` recompiles `pp.pas` → `pp_stage2`;
  `pp_stage2 -h` prints the FPC banner; the stage-3 compiler builds and
  runs user programs.  CI exercises the whole chain on every push.
- **Version 0.0.1** — alpha.  The "alpha" is about flag/API stability
  and language coverage breadth, not the bootstrap goal.
- **1000+ self-tests green** under the dedicated harness, plus a
  separate "FPC RTL tests" mode that links against the real FPC runtime.
- **Single backend** so far: x86-64 (SysV and Win64 ABIs).

### Where to go next

| Looking for...                       | Page                                              |
|--------------------------------------|---------------------------------------------------|
| How to build and run KGPC            | [Getting Started](Getting-Started)                |
| The compilation pipeline             | [Architecture](Architecture)                      |
| Bootstrap reproduction commands      | [FPC Bootstrap](FPC-Bootstrap)                    |
| What works / what is known broken    | [Status](Status)                                  |

### Canonical sources in the repo

These wiki pages are short, friendly summaries; the authoritative
documents live alongside the code:

- [`docs/ARCHITECTURE.md`](https://github.com/Kreijstal/Pascal-Compiler/blob/master/docs/ARCHITECTURE.md)
  — pipeline, source layout, type system.
- [`docs/FPC_BOOTSTRAP.md`](https://github.com/Kreijstal/Pascal-Compiler/blob/master/docs/FPC_BOOTSTRAP.md)
  — every reproduction command for the bootstrap chain.
- [`STATUS.md`](https://github.com/Kreijstal/Pascal-Compiler/blob/master/STATUS.md)
  — current self-host milestone and the small set of open compiler bugs.
- [`CHANGELOG.md`](https://github.com/Kreijstal/Pascal-Compiler/blob/master/CHANGELOG.md)
  — release notes per version.

### License and contributing

See `LICENSE` and `CONTRIBUTING.md` in the repository root.  Bug
reports and patches both welcome.
