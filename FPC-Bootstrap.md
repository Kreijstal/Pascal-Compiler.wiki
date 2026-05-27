## FPC Bootstrap

KGPC's headline goal is to compile the Free Pascal Compiler (FPC)
**without needing FPC** as a seed.  Progress is measured in
*stages* — each stage uses the previous stage's output to build the
next.

```
  ┌─ Stage 0: KGPC (this repository) ───────────────────────┐
  │  C source → x86-64 assembly                             │
  └────────────────────┬────────────────────────────────────┘
                       │ compiles
                       ▼
  ┌─ Stage 1: pp_bootstrap (FPC, compiled by KGPC) ─────────┐
  │  pp.pas → pp_bootstrap binary                           │
  └────────────────────┬────────────────────────────────────┘
                       │ recompiles pp.pas
                       ▼
  ┌─ Stage 2: pp_stage2 (FPC, compiled by pp_bootstrap) ────┐
  │  Runs successfully; reports the FPC help banner         │
  └────────────────────┬────────────────────────────────────┘
                       │ compiles user programs
                       ▼
  ┌─ Stage 3: hello-world built and executed by pp_stage2 ──┐
  │  End-to-end FPC self-hosting confirmed                  │
  └─────────────────────────────────────────────────────────┘
```

### Where we are

| Stage   | Status      | Notes                                                                 |
|---------|-------------|-----------------------------------------------------------------------|
| Stage 0 | ✅ Verified  | KGPC itself builds, runs, and passes its test suite                   |
| Stage 1 | ✅ Verified  | KGPC compiles & links `pp.pas` → `pp_bootstrap`; `pp_bootstrap -h` works |
| Stage 2 | ✅ Verified  | `pp_bootstrap` compiles `pp.pas` → `pp_stage2`; `pp_stage2 -h` works  |
| Stage 3 | ✅ Verified  | `pp_stage2` builds and runs a hello-world program end-to-end          |

CI runs the whole chain as
`tests.harness.test_compiler.TestCompiler.test_fpcrtl_pp_pas_bootstrap`
on every push to `master`, plus the Linux, MSYS2 (MSYS, MINGW64,
UCRT64, CLANG64), and Wine cross-compile workflows.

### Reproducing it locally

The shortest path:

```
git clone https://github.com/Kreijstal/Pascal-Compiler.git
cd Pascal-Compiler
git clone https://github.com/fpc/FPCSource
make -B -C FPCSource/compiler msg     # regenerate msgtxt.inc
meson setup build
ninja -C build compile-pp             # Stage 1: emits FPCSource/compiler/pp.s
```

`pp.s` is roughly 132 MB and assembles cleanly with `gcc`.  The
remaining link-and-recompile steps live in
[`docs/FPC_BOOTSTRAP.md`](https://github.com/Kreijstal/Pascal-Compiler/blob/master/docs/FPC_BOOTSTRAP.md)
and the helper script
[`scripts/fpc_bootstrap.sh`](https://github.com/Kreijstal/Pascal-Compiler/blob/master/scripts/fpc_bootstrap.sh).

### What is *not* yet verified

- **Fixed-point byte-identity** (`pp_stage2 == pp_stage3` byte-for-byte).
  CI confirms Stage 3 *produces working binaries*; it does not yet
  bit-compare a compiler compiled by Stage 2 with one compiled by
  Stage 3.  This is the classic strict "self-hosting confirmed" check.
- **Full FPC distribution** (compiler + RTL + packages) built from
  scratch starting at the KGPC seed.  Today's bootstrap leans on a
  same-source prebuilt RTL where the FPC `make` targets need a Pascal
  compiler to bring up.

### Open compiler bugs that *do not* gate the bootstrap

See [Status](Status) and `STATUS.md` for the up-to-date list of known
KGPC defects on FPC source beyond the verified Stages 0-3.
