# AGENTS.md

`lean-redis` is an experimental re-implementation of Redis in Lean 4. Pull requests from outside contributors are not accepted.

## Goal and order of work

1. **Verify first:** model Redis behavior in Lean 4 and prove properties about it.
2. **Optimize second:** once the target properties are verified, improve performance to match or beat the original Redis without breaking those proofs.

Do not trade away verified guarantees for speed silently. If an optimization changes what is proved or expands what must be trusted, say so clearly before making the trade-off.

## Working with the maintainer

The maintainer relies heavily on AI agents to write Lean and does not fully understand Lean code. Follow these rules on every change:

- **Explain in plain English:** when introducing or changing definitions, specifications, theorems, or proofs, explain what is actually proved, what assumptions it rests on, and why the design was chosen.
- **Never overstate proofs:** do not claim a property is proven unless Lean typechecks the relevant modules with zero `sorry`s and no unexpected axioms (check with `#print axioms`).
- **Flag anything that weakens a guarantee:** explicitly call out any `sorry`, custom `axiom`, `partial`, `unsafe`, `@[implemented_by]`, `@[extern]`, or C/FFI code. Note that `@[implemented_by]` and `@[extern]` replace the proved definition at runtime, and the Lean compiler, runtime, FFI, OS, and network remain outside what Lean verifies.

## Build notes

- When Lean's toolchain `bin/` directory is on `PATH`, bare `clang` may resolve to Lean's bundled `clang` rather than the system compiler. Invoke `/usr/bin/clang` explicitly when you need the system compiler (for example, to build a C baseline or external benchmark).
- Lean checks proofs when modules are built and erases them from compiled binaries; performance of Lean code can be sensitive to allocation, reference counting, and loop lowering, so measure changes rather than guessing.

## To decide

These are open and intentionally left for the maintainer to choose:

- Lean 4 toolchain version and Lake project layout
- Which Redis subset, data types, protocol surface, and properties to specify and verify first
- How to benchmark against upstream Redis (reference version, workload, and harness)
