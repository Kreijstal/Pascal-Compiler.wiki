## Architecture

KGPC is a relatively classical compiler: a parse → semcheck → optimise
→ codegen pipeline, with each stage isolated behind its own subdirectory
under `KGPC/`.  The pipeline is intentionally lightweight — no
mid-level SSA IR, no optimising passes beyond dead-code elimination
and a peephole pass on the emitted instruction list.

```
  input.p ──► parse ──► load units ──► semcheck ──► mark-used ──► codegen ──► output.s
                │           │             │             │             │
                ▼           ▼             ▼             ▼             ▼
            Tree_t      Tree_t per   SymTab_t     used-flag bits   .s file
            (AST)       used-unit                  in subprogram
                                                   nodes
```

### Front end (cparser)

`cparser/` is a parser-combinator library used to recognise Pascal
syntax.  It produces a generic `ast_t` tree (tagged enum nodes,
sibling-linked).  `KGPC/Parser/ParseTree/from_cparser*` converts that
into the compiler's strongly-typed `Tree_t` AST.

The parser-combinator approach lets the Pascal grammar live as data
(combinators built from `seq`, `multi`, `between`, …) rather than
hand-written recursive descent, which keeps the grammar small and
debuggable.  See [`cparser/ARCHITECTURE.md`](https://github.com/Kreijstal/Pascal-Compiler/blob/master/cparser/ARCHITECTURE.md).

### Semantic analysis

`KGPC/Parser/SemanticCheck/` is responsible for name resolution, type
checking, generic instantiation, VMT construction for classes, and a
handful of language-specific transformations (`with` flattening,
`for-in` lowering, constructor/destructor rewrites).

The symbol table is a **parent-pointer scope tree** rooted at a
builtin scope, with one child per loaded unit and further children for
procedures, classes, and `with`-statements.

### Type system

`KgpcType` (in `KGPC/Parser/ParseTree/KgpcType.h`) is the single
source of truth for type representation, used by both the semantic
checker and the code generator.  Type kinds live in `type_tags.h` as
`#define` constants (`INT_TYPE`, `RECORD_TYPE`, `SET_TYPE`, …).

### Code generation

`KGPC/CodeGenerator/Intel_x86-64/` is the only target back end today.
It lowers `Tree_t` directly to AT&T-syntax x86-64 assembly text via
an instruction-list (`ListNode_t`) accumulator.  Notable submodules:

- `codegen.c` — top-level entry (~6.8k LOC).
- `codegen_expression.c` and `codegen_expr_*.c` — expression lowering.
- `codegen_subprograms.c` — procedure / function prologue + epilogue.
- `codegen_vmt.c` — virtual method tables for classes.
- `graph_coloring_allocator.c` — Chaitin-style register allocator.
- `stackmng/` — stack-frame layout.
- `expr_tree/` — expression-tree IR used during lowering.
- `ir/` — per-callsite IR built for the optimisation passes.

Both SysV-AMD64 and Win64 calling conventions are supported; see
`abi_constants.h` for the magic numbers (shadow space, set sizes, VMT
slot offsets).

### Linking

KGPC only emits `.s`.  Assembling and linking is delegated to `gcc`
(or `clang`) via the Meson build; the C runtime under `KGPC/runtime_*.c`
is compiled into a static library that the user program links against.

### See also

For the authoritative document with file-by-file source layout, see
[`docs/ARCHITECTURE.md`](https://github.com/Kreijstal/Pascal-Compiler/blob/master/docs/ARCHITECTURE.md).
