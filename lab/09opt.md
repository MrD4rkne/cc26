None of this is obligatory. Points as in the extensions list:

| | extension | needs |
|---|---|---|
| **1** | SSA (preparatory step) | liveness across blocks (lab 5) |
| **2** | folding and propagation | 1 helps; without it, within a block only |
| **3** | LCSE/GCSE (1--2p) | LCSE: nothing; GCSE: 1 and dominators |
| **4** | partial/comptime evaluation | 2, and an interpreter for `Lfun` |
| **5** | block rearrangement (1--2p) | nothing |

Proposed, not yet on the extensions list:

| | extension | needs |
|---|---|---|
| **6** | peephole optimisation | live-after sets from register allocation |
| **7** | loop-invariant code motion, strength reduction | 1, dominators |
| **8** | inlining | 2; known calls (lab 8, extension 5) for calls through variables |

Every optimisation gets a flag to turn it on and off (`--fgcse` / `--fno-gcse` etc.),
and every test program must print the same with each of them on and off.
For each optimisation, add a test that would fail if it were done carelessly ---
the lecture's pitfalls are a good start.

### Extensions 1--4: SSA and what it makes easy

- **1** works on the program after `explicate_control`, one function at a time;
  the CFG is the one you built for liveness. A simple way:
    - insert `v = phi(...)` for every variable live at the start of a block with
      more than one predecessor
    - visit the blocks in reverse postorder, giving every definition a fresh name;
      a block with phi nodes starts with their names, a block with one
      predecessor starts with the names its predecessor ended with
    - fill in the phi arguments last, from what each predecessor ended with
    - remove redundant phi nodes (all arguments are `w` or `v` itself, as in `v = phi(w, w)`,
      `v = phi(w, v)`) until none is left

  You need a new statement for phi; it goes away again before `select_instructions`.
  Eliminating phi nodes by copies has two traps once propagation has moved things around:
  a copy at the end of a block with two successors runs on both edges, and
  `a = phi(b)`, `b = phi(a)` in one block is a swap --- the copies must not overwrite
  each other. Against the first, split critical edges before building SSA: for every
  edge from a block with several successors to a block with several predecessors,
  insert an empty block. Requiring `else` is not enough --- an empty branch, `and`/`or`
  and a loop exit all make such edges. Keep the empty blocks until the phi nodes are
  gone; block layout (5) removes them.
  Test: the lecture's factorial and the GCSE examples, and the programs that break a
  careless elimination: the critical-edge loop and the swap (blackboard exercises
  on leaving SSA). Each with the flag on and off.
- **2** the lattice from the lecture, iterated with a worklist over SSA variables;
  tracking which edges can be taken (SCCP) is a small addition and removes dead branches.
  Fold only what gives the same result as the compiled code would: our integers
  have 64 bits, and `x // 0` must not crash the compiler.
  Dead code elimination must keep calls: `x = input_int()` with `x` unused still reads.
  Test: both examples from the extensions list.
- **3** LCSE: a table from *expression* to *variable* within a block; normalise
  `a + b` and `b + a`. GCSE: the same table, carried down the dominator tree
  (compute dominators by the iteration from the lecture).
  Calls and `input_int()` are never common subexpressions. Reads from immutable tuples
  are like any other expression. With mutable tuples, a read may be reused only if
  no store in between can touch it (a different index, or surely another tuple) and
  there is no call in between. That is easy within a block (LCSE). In GCSE, "in between"
  means on any path, also through blocks the dominator-tree walk has left or not yet
  visited, loops included; the simple choice there is not to reuse such reads.
  Test: the pitfall from the lecture.
- **4** a function can be evaluated at compile time if all arguments of the call
  are constants and the function is *pure*: no `print`, no `input_int`, and
  calls only pure functions. That is a fixpoint over the call graph --- start
  from "pure" and keep marking impure, or recursive functions never qualify.
  Give the interpreter fuel; when it runs out, keep the call.
  Test: `fib(10)`, and a recursion that never ends --- the compiler must.

### Extensions 5 and 6: the final code

- **5** after `prelude_and_conclusion`, so that the prelude's `jmp` to the
  start block is covered too. Invert a conditional jump when that lets its
  target fall through; drop blocks unreachable from the entry.
  Argue for your order, and measure: a loop running many iterations.
- **6** last: after `patch_instructions`, and after block layout (5) if you have it ---
  blocks that became adjacent share a window. Patterns from the lecture; most need a side
  condition --- a register dead afterwards, or the flags not read before the
  next instruction that sets them. Repeat until nothing matches.
  Show the effect: count instructions before and after on your test programs.

### Extensions 7 and 8: loops and calls

- **7** find the loops: a back edge goes to a block that dominates its source.
  Hoist into a new preheader block only what is safe: operands not
  assigned in the loop, no side effects, and nothing that can fail (`//`),
  unless the first iteration would evaluate it anyway, before any side effect. Strength reduction: `i * k` with `i` an
  induction variable becomes an addition.
  Test: a loop that runs zero times with `x // 0` in its body, and one that prints before
  dividing by zero.
- **8** on the program after `explicate_control`: the body's blocks are copied
  with fresh labels and variable names, parameters become assignments, and
  `return e` becomes an assignment and a `goto` to the rest of the caller's block.
  Inline only small, non-recursive functions.
  Test: `sq(3) + sq(input_int())` from the lecture --- with 2, it folds `sq(3)`.
