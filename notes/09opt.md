# Optimisations

Marcin Benke, MIM UW

Compiler Construction --- lecture 9

## Overview

Today:

- SSA form and phi functions; leaving SSA and critical edges
- copy/constant propagation, constant folding, dead code elimination
- abstract values and fixpoints: constants through phi and loops, branches on constants, known calls
- scope: local, regional, global, interprocedural
- dominators: what may be reused where
- common subexpression elimination, local and global; aliasing
- code motion, strength reduction
- block layout and peephole optimisation: improving the final x86 code
- interprocedural propagation, inlining, compile-time evaluation

### The pipeline

![](opt-pipeline.svg)

Most optimisations run on the CFG (CFun); layout and peephole on the final x86 code.

## SSA (Static Single Assignment) Form

Code analyses and transformations are easier for a special form: each variable has only one definition.

This form is called SSA: Static Single Assignment

- **statically** (i.e. textually) each variable is assigned only once
- this assignment can be executed many times, in a loop

How to transform code into SSA?

Rosen, Wegman, Zadeck 1988; Cytron et al.: *Efficiently computing static single assignment form...* (1991)

### SSA transform - basic blocks

Within a basic block, transforming to SSA is simple:<br/>
replace every variable definition by a fresh variable definition
(renaming uses accordingly), e.g.

```python
i = n
r = 1
r = r * i
i = i - 1
return r
```
gets transformed to
```python
i1 = n
r1 = 1
r2 = r1 * i1
i2 = i1 - 1
return r2
```

### SSA transform - CFG

A problem occurs when the same variable is defined on two meeting paths:

<!--
```
entry:
  i = n;  r = 1;  goto L1
L1:
  if i <= 1 goto L3 else L2
L2:
  i = i-1; r = r*i; goto L1
L3: return r
```
-->

![](ssa-cfg.svg)


### SSA transform - CFG

Renaming leads to a problem: what should we assign to `i1` and `r1`?<br/>
Their values depend on the edge through which `L1` is entered.

<!--
```
entry:
  i0 = n;  r0 = 1;  goto L1
L1:
  i1 = ?; r1 = ?
  if i1 <= 1 goto L3 else L2
L2:
  i2 = i1-1; r2 = r1*i2; goto L1
L3: return r1
```
-->

![](ssa-cfg-renamed.svg)


### Surprising solution - the phi function

We introduce so called *phi* (for phony) function,
choosing the right variant depending on where we came from:<br/>
along the edge `entry -> L1`, `i1 = i0`; along `L2 -> L1`, `i1 = i2`.

<!--
```
entry:
  i0 = n;  r0 = 1;  goto L1
L1:
  i1 = phi(entry:i0, L2:i2); r1 = phi(entry:r0, L2:r2)
  if i1 <= 1 goto L3 else L2
L2:
  i2 = i1-1; r2 = r1*i2; goto L1
L3: return r1
```
-->

![](ssa-cfg-phi.svg)

### Inserting phi nodes

Where to insert phi nodes?

We want to ensure we will never use an undefined variable

Every path from entry to use must pass the definition.

Simplest solution - insert phi

- at the start of each block having more than one incoming edge,
- for all live variables.

A more clever solution is to compute the dominator tree and insert phi at dominance frontiers (see the supplement at the end)

### Inserting phi nodes

A simple algorithm:

1. for each block with predecessors $B_1,\ldots,B_n$ (n>1)
1. for each variable $v$ live at the start of the block
1. at the start of the block insert `v = phi(B1:v,..., Bn:v)` (sic!)
1. systematically rename variables (next slide)
1. remove redundant phi nodes

### Renaming variables

Visit the blocks in *reverse postorder* (every block after its predecessors, except
along back edges),<br/>
keeping the current name of every variable:

- a definition (also a phi) gets a fresh name, which becomes current
- a block with phi nodes starts with their names; a block with one predecessor
  starts with the names its predecessor ended with
- fill in the phi arguments last: for `P:v`, the name of `v` at the end of `P`

Factorial, in the order `entry`, `L1`, `L2`, `L3`:

```
entry: i0 = n; r0 = 1                      ends with i0, r0
L1:    i1 = phi(entry:i0, L2:?); r1 = ...  ends with i1, r1
L2:    i2 = i1 - 1; r2 = r1 * i2           ends with i2, r2
L3:    return r1
```

Last, the `L2` arguments: `i1 = phi(entry:i0, L2:i2)`, `r1 = phi(entry:r0, L2:r2)`.

### Removing redundant phi nodes

- all arguments are the same: `v = phi(w, w)` gets replaced by `v = w` (which can be copy-propagated)
- all are `w` or `v` itself: `v = phi(w, v)` gets replaced by `v = w`

The latter is a non-obvious redundant phi form that can occur in tight loops, e.g.

```
L9:
   i4 = phi(L5: i3, L9: i4)
   ...
   goto L9
```

Observe that `i4` is always equal to `i3`, hence all uses of `i4` can be replaced by `i3`.

Replacing may make another phi redundant: repeat until none is left.


### Eliminating phi nodes

How to generate x86 code for `phi`, once we are done with the transformations?<br/>
Phi-assignments "live on the edges": push them back along these edges.

![](ssa-cfg-no-phi.svg)

### Eliminating phi nodes

Note:

- resulting code is obviously not SSA anymore, hence "when we're done"
- this generates extra assignments, but we can get rid of them<br/>
  (move biasing will usually give all variants of `i` one register, and all variants of `r` another)
- it may be worthwhile to do register allocation on the SSA form (efficient algorithms)

### SSA - copy/constant propagation

In SSA, assignments of the form `a = b` are easy to eliminate

- just replace every use of `a` with `b`
- this is called constant propagation if b is a constant, copy propagation if b is a variable.

``` python
entry:
  # i0 = n;  r0 = 1; # eliminated!
  goto L1
L1:
  i1 = phi(entry:n, L2:i2); r1 = phi(entry:1, L2:r2)
  if i1 <= 1 goto L3 else L2
L2:
  i2 = i1-1; r2 = r1*i2; goto L1
L3: return r1
```

### Copy propagation without SSA

Without SSA we need to be careful which occurrences of `a` can be replaced, e.g.

```python
a = 1
b = input_int()
if b > 0: a = b
print(a)
```

`print(a)` can become neither `print(1)` nor `print(b)`: two definitions of `a` reach it.

In SSA, that `a` is `a2 = phi(a0, a1)`, with no single value to propagate.

### Eliminating phi nodes after propagation

```python
s = 0; i = 0
while i < n:
    j = i
    i = i + 1
    if i > 5:
        s = s + j
print(s)
```

In SSA:

```
L1: s1 = phi(entry:0, L2:s1, L3:s2)
    i1 = phi(entry:0, L2:i2, L3:i2)
    if i1 < n goto L2 else L4
L2: j1 = i1; i2 = i1 + 1
    if i2 > 5 goto L3 else L1
L3: s2 = s1 + j1
    goto L1
L4: print(s1)
```

Copy propagation replaces `j1` by `i1`: now `L3` reads `s2 = s1 + i1`.<br/>
In SSA that is fine --- `i1` has one definition, and it is still the value from the start of the iteration.

### Eliminating phi nodes: a wrong result

```
L1: s1 = phi(entry:0, L2:s1, L3:s2)
    i1 = phi(entry:0, L2:i2, L3:i2)
    if i1 < n goto L2 else L4
L2: i2 = i1 + 1
    if i2 > 5 goto L3 else L1
L3: s2 = s1 + i1
    goto L1
L4: print(s1)
```

Now eliminate the phi nodes. The copies for an edge go at the end of its source block<br/>
 --- but `L2` ends with a conditional jump, so its copy has to go *before* the jump:

```
L2: i2 = i1 + 1
    i1 = i2                      # copy for L2 → L1
    if i2 > 5 goto L3 else L1
L3: s2 = s1 + i1                 # meant: the old i1
    s1 = s2; i1 = i2; goto L1    # copies for L3 → L1
```

### Eliminating phi nodes: why it is wrong

```
L2: i2 = i1 + 1
    i1 = i2                      # copy for L2 → L1
    if i2 > 5 goto L3 else L1
L3: s2 = s1 + i1                 # meant: the old i1
```

The copy for `L2 → L1` runs on the way to `L3` as well, and `i1` is still live there:
with `i1 = 5`, `L3` adds 6 instead of 5.

Before propagation `L3` read `j1`, saved before the copy, and all was well:
propagation made `i1` live past the copy.

### Splitting critical edges

A *critical edge* goes from a block with several successors to a block with several
predecessors.<br/>
Its copies have no block of their own: put a new block on the edge.

```
L2: i2 = i1 + 1;
    if i2 > 5 goto L3 else L5
L5: i1 = i2
    goto L1                    # the copies for L2 → L1
L3: s2 = s1 + i1;
    s1 = s2
    i1 = i2
    goto L1
```

- the copies on one edge happen *at once*:<br/>
`a = phi(.., P:b)`, `b = phi(.., P:a)` is a swap ---
  use a temporary or `XCHG`

Briggs et al.: *Practical improvements to the construction and destruction of SSA form* (1998)

### Where critical edges come from

`explicate_control` makes them in several ways:

- an empty branch --- `else: pass` too --- is just `goto` the join, so the test jumps there directly
- `and`/`or`: the tests share their targets

```
start: if a > 0 goto L5 else L3
L5:    if b > 0 goto L4 else L3  # both edges into L3 are critical
```

- a loop at the end of an `if` branch: its exit jumps straight to the join

You can add one pass before SSA construction:<br/>
for every edge P → B, P with several successors and B with several predecessors,
insert an empty block.

Until the phi nodes are gone, nothing may merge these blocks
away;<br/>
block layout removes the empty ones at the end.

### Dead code elimination

Dead code:

- assignments to variables that are never used
- blocks never jumped to

The latter is just a matter of code size, the former costs processor cycles.

Careful: an unused result does not make a computation dead.<br/>
In `x = input_int()` with `x` unused, drop the assignment but keep the call: it still reads the input.<br/>
The same goes for any call that may print.

### Dead code elimination: an example

Look at the example from the third lecture:
```python
a = 5; b = 30; c = a; b = 10; c = c + b
print(c)
```
transformed to SSA

```python
a = 5             Lb = {}        La = {a}
b1 = 30           Lb = {a}       La = {a}      <--- DEAD CODE
c1 = a            Lb = {a}       La = {c1}
b2 = 10           Lb = {c1}      La = {b2,c1}
c2 = c1 + b2      Lb = {b2,c1}   La = {c2}
print(c2)         Lb = {c2}      La = {}
```

### After DCE

```python
a = 5             Lb = {}        La = {a}
c1 = a            Lb = {a}       La = {c1}
b2 = 10           Lb = {c1}      La = {b2,c1}
c2 = c1 + b2      Lb = {b2,c1}   La = {c2}
print(c2)         Lb = {c2}      La = {}
```

but we may also perform Constant Propagation

```python
a = 5             Lb = {}      La = {}    <-- DEAD
c1 = 5            Lb = {}      La = {}    <-- DEAD
b2 = 10           Lb = {}      La = {}    <-- DEAD
c2 = 5 + 10       Lb = {}      La = {c2}  <-- PUNK (NOT DEAD)
print(c2)         Lb = {c2}    La = {}
```

### Constant folding

We are left with

```python
c2 = 5 + 10
print(c2)
```

which we can fold and propagate to

```
print(15)
```

### Propagating constants through phi

Replacing `a = 5` everywhere is easy. But what about

```python
c = phi(L1: 5, L2: 5)      # always 5
d = phi(L1: 5, L2: 7)      # not a constant
e = c + 10                 # always 15, because c is
```

and loops, where a `phi` uses a variable defined further down?

We compute an *abstract value* for every SSA variable, and keep
improving it until nothing changes.

### The lattice

| value | meaning |
|---|---|
| ⊥ | no value seen yet |
| `5`, `10`, ... | always this constant |
| ⊤ | not a constant |

Values only move up: ⊥ → constant → ⊤.

(Some books draw this upside down, with ⊤ for "no value yet".)

Useless trivia: the kanji for ⊥ (bottom) is 下 and kanji for  ⊤ (top) is 上. Go figure.

### Combining values

At a `phi`, combine the arguments:

- ⊥ with anything gives the other one
- a constant with the same constant gives that constant
- anything else gives ⊤

At an operation:

- if any operand is ⊤, the result is ⊤
- else if any operand is ⊥, the result is ⊥
- else compute it --- that is constant folding: `5 + 10` → `15`

### Iterating to a fixpoint
Let *n* be an argument of a function with the body:

```python
k = 3
i = 0
while i < n:
    k = 6 - k
    i = i + 1
print(k)
```

in SSA:

```python
entry: k0 = 3; i0 = 0; goto L1
L1:    k1 = phi(entry:k0, L2:k2); i1 = phi(entry:i0, L2:i2)
       if i1 < n goto L2 else L3

L2:    k2 = 6 - k1; i2 = i1 + 1; goto L1

L3:    print(k1)
```

Start every variable at ⊥, then evaluate every definition again and
again, until nothing changes.

### Iterating to a fixpoint: the passes

```python
entry: k0 = 3; i0 = 0; goto L1
L1:    k1 = phi(entry:k0, L2:k2); i1 = phi(entry:i0, L2:i2)
       if i1 < n goto L2 else L3
L2:    k2 = 6 - k1; i2 = i1 + 1; goto L1
L3:    print(k1)
```

Start every variable at ⊥, then evaluate every definition again and
again, until nothing changes.

| pass  | k0 | i0 | k1 | i1 | k2 | i2 | n |
|------ |----|----|----|----|----|----|----|
| start | ⊥ | ⊥ | ⊥ | ⊥ | ⊥ | ⊥ | ⊤ |
| 1     | 3 | 0 | 3 | 0 | 3 | 1 | ⊤ |
| 2     | 3 | 0 | 3 | ⊤ | 3 | ⊤ | ⊤ |

Pass 3 changes nothing: done. So `print(k1)` is `print(3)`.<br/>
Each value changes at most twice, so this terminates (for *v* variables at most *2v+1* passes):
the same "repeat until nothing changes" as liveness round a loop.

### Branches on constants

When the condition of a branch is a constant, only one edge can be taken:

```python
entry: c0 = 1; if c0 > 0 goto L1 else L2
L1:    r1 = 10; goto L3
L2:    r2 = 20; goto L3
L3:    r3 = phi(L1:r1, L2:r2)
```

`r3` is `10`: a `phi` ignores arguments that arrive along edges that are
never taken.

So track reachable edges (and hence blocks) along with the values:

- start with only `entry` reachable
- add an edge, and its target, when the condition at its source allows it
- a `phi` combines only the arguments of edges added so far

This is *sparse conditional constant propagation* (Wegman, Zadeck 1991).

### Constant in structures

We can go further and try to look for constants in tuples:

``` python
t = (6,7)
print(t[0])
```

can be improved to

```python
print(6)
```

However, with mutable tuples, beware of aliasing (more in a moment).

It can be disputable whether it is worthwhile, but there is one interesting use-case: known calls.

### Known calls as constant propagation

Global function references are constants too. Last week's known calls:

```python
def inc(x: int) -> int:
    g = closure{1}({lambda_0},)    # g holds a closure of lambda_0...
    return (begin: clos = g        # ...so does clos, a copy of g...
                   clos[0](clos, x))   # ...so this call is known
```

- `clos = g` is a copy: propagate it, and the call becomes `g[0](g, x)`
- `g[0]` is a constant: element 0 of a closure is the `FunRef`, written
  once, by the compiler
- a call through a constant `FunRef` folds into a direct call:

```python
    return lambda_0(g, x)          # callq lambda_0, no heap access
```

### Scope of an optimisation

How much code a transformation looks at (Cooper, Torczon: *Engineering a Compiler*, ch. 8):

| scope | looks at | today |
|---|---|---|
| local | one basic block | LCSE, peephole |
| regional | a loop; a path in the dominator tree | GCSE, code motion, strength reduction |
| global | a whole function | SSA, SCCP, DCE, block layout |
| interprocedural | the whole program | propagation across calls (IPSCCP), inlining |

Each step up finds more, but a fact must hold on more paths, and the analysis costs more.<br/>
Names are not always precise: "global" CSE along the dominator tree is in fact regional.

### Local CSE

Local Common Subexpression Elimination (LCSE): within a basic block.


If multiple assignments share a RHS, we can compute it just once, e.g. consider

```python
    print(a + b)
    print(a + b)
    return a+b
```
RCO will produce the left column; we can replace all `a + b` (except the first) by `t1`:

```python
    t1 = a + b                  t1 = a + b
    print(t1)                   print(t1)
    t2 = a + b                  t2 = t1
    print(t2)         =>        print(t2)
    t3 = a + b                  t3 = t1
    return t3                   return t3
```

and copy propagation then eliminates the redundant assignments.

### Local CSE and SSA

Note that SSA is very helpful here, consider

```python
    print(a + b)          t1 = a0 + b0; print(t1)
    a = b*b               a1 = b0 * b0
    print(a + b)    =>    t2 = a1 + b0; print(t2)
    b = a-1               b1 = a1 - 1
    return a+b            t3 = a1 + b1; return t3
```
Now every `a+b` is a different value --- and the SSA names show it.

Without SSA, the table must drop `a + b` whenever `a` or `b` is assigned.

### Dominators

D **dominates** B: every path from `entry` to B passes through D.
The closest such D ≠ B is B's *immediate dominator*: its parent in the tree.

![](dominators.svg)

- the loop header `L1` dominates the loop and everything after it
- the join `L6`: dominated by `L3`, but neither by `L4` nor by `L5`,
  so it cannot reuse `a + b` from `L5` (we may have come through `L4`)
- *back edge* B → H: H dominates B, so H is a loop header (here `L2 → L1`)

### Computing dominators

```
Dom(entry) = {entry}
Dom(B)     = {B} ∪ ⋂ { Dom(P) | P a predecessor of B }
```

Like liveness (lecture 4), but forwards and with ∩ instead of ∪: iterate until nothing changes.

Start with Dom(B) = all blocks (except for `entry`): sets only shrink, so this terminates.

- why ⋂: a path to B may come through *any* predecessor, so D ≠ B is on all of them only if it dominates *every* predecessor
- during the iteration, Dom(P) holds *candidates*: blocks for which we have not yet found a path to P avoiding them

### Computing dominators: block by block

![](dominators-cfg.svg){style="float: right; width: 31%"}

Initially Dom(B) = all, then visit in reverse postorder:

::: {style="width: 69%"}
```
Dom(L1) = {L1} ∪ (Dom(entry) ∩ Dom(L2))
        = {L1} ∪ ({entry} ∩ all)
        = {entry, L1}
Dom(L2) = {L2} ∪ Dom(L1) = {entry,L1,L2}
Dom(L3) = {L3} ∪ Dom(L1) = {entry,L1,L3}
Dom(L4) = {L4} ∪ Dom(L3) = {entry,L1,L3,L4}
Dom(L5) = {L5} ∪ Dom(L3) = {entry,L1,L3,L5}
Dom(L6) = {L6} ∪ (Dom(L4) ∩ Dom(L5))
        = {entry,L1,L3,L6}
```
:::

A second pass changes nothing.

Had we started from {}: Dom(L1) = {L1} ∪ ({entry} ∩ {}) = {L1}, wrong:
the back edge from `L2` counts before we know anything about `L2`.
(The optimistic start again, like ⊥ for constants.)

### Global CSE

Similar to LCSE, but across block boundaries.

```python
    print(a + b)
    if a > b: r = a - b
    else:     r = a + b
    print(a + b)
    return r
```

a bit more tricky, but SSA helps:

```python
start: t1 = a + b; print(t1)
       if a > b goto L1 else L2
L1:    r1 = a - b; goto L3
L2:    r2 = a + b; goto L3
L3:    r3 = phi(L1:r1, L2:r2)
       t2 = a + b; print(t2)
       return r3
```

`r2` and `t2` can both become `t1`; `r3` cannot --- it is `a - b` on one path.

### A pitfall

Consider very similar code:

```python
start: if a > b goto L1 else L2
L1:    r1 = a - b; goto L3
L2:    r2 = a + b; goto L3
L3:    r3 = phi(L1:r1, L2:r2)
       t2 = a + b; print(t2)
       return r3
```

if we just replace all `a + b` (except first) by r2:

```python
start: if a > b goto L1 else L2
L1:    r1 = a - b; goto L3
L2:    r2 = a + b; goto L3
L3:    r3 = phi(L1:r1, L2:r2)
       t2 = r2; print(t2)       # r2 is undefined when we came from L1
       return r3
```

Oops. GCSE is a little more difficult after all. Every use of a variable must be dominated by its definition.

### GCSE along the dominator tree

Walk the dominator tree from the root, carrying a map *m : expression → variable*:

- in block B, for each `x = a op b`:<br/>
  if `a op b` is in the map, replace it by `x = m[a op b]`, otherwise add `a op b ↦ x`
- the children of B in the tree inherit the map; when leaving B, drop what B added

In the pitfall, the tree is `start` → {`L1`, `L2`, `L3`}:
`r2 = a + b` is forgotten when we leave `L2`, so `t2 = a + b` in `L3` stays.<br/>
In the first example, `t1 = a + b` is in `start`, which dominates everything: `r2 = t1`, `t2 = t1`.

SSA is what makes the table this simple: `a` and `b` are never reassigned, so an entry never
becomes invalid while it is visible.<br/>
(It pays to normalise first: `a + b` and `b + a` are the same expression.)


### Aliasing

Lecture 7: two names for one tuple are *aliases*. With mutable tuples, they limit reuse:

```python
x = t[0]
u[0] = 5
y = t[0]       # y == x ?
```

`t[0]` is not an SSA variable: it lives in memory, and `u[0] = 5` changes it if `t is u`.

Deciding which names may refer to the same object is *alias analysis*.

### Aliasing: which loads may be reused

- immutable tuples (the basic version): a load is like `a + b` --- CSE and propagation as usual
- mutable tuples: after a store, keep only the loads it surely does not touch:
  a different index (`t[1]`), or a tuple that surely is not `u` (e.g. `t` allocated after `u` got its value)
- after a call, forget all loads: the callee may write to any tuple it can reach
  (`print` writes to none, so it does not count)
- in GCSE, "in between" means on *any* path, also through blocks that do not dominate the second load
  (loops too); simplest: reuse mutable loads within a block only

### Aliasing and boxes

Lecture 8 boxes a captured variable that is assigned to:

```python
def f(a: int) -> Callable[[int], int]:
    y = (uninitialized,)
    y[0] = a
    h = lambda x: x + y[0]
    y[0] = y[0] + 1
    return h
```

- `y` was a variable; now it is in memory, out of reach of SSA
- in `f`: no call and no other store between `y[0] = a` and the read of `y[0]`,
  so that read can be replaced by `a` (*store-to-load forwarding*)
- in the `lambda`: `y[0]` must be read on every call --- `f` shares the box, and changed it

That is why we box only the variables that need it: captured *and* assigned to.

### Code motion
Loop invariant expressions (with no side-effects) can be computed before the loop, e.g.
```python
while i<=n-1:
   s = (s + f(i)) % n
   i += 1
```
can be replaced by

``` python
t = n-1
while i<=t:
   s = (s + f(i)) % n
   i += 1
```

**Problem:** register pressure may increase: `t` occupies a register for the whole loop.<br/>
If `t` would be spilled, do the inverse: *rematerialization* --- recompute `n-1` in the loop
instead of loading `t` from the stack. With `n` in a register, that is cheaper than the load.

### Code motion: when is it safe?

The hoisted expression is computed even if the loop body never runs:

```python
while i < n:
    s = s + a // b
    i = i + 1
```

`t = a // b` before the loop crashes when `b == 0` and `i >= n`; the original never divides.

Hoist only if

- its operands are not assigned in the loop (SSA: defined outside it)
- it has no side effects: not `f(i)`, not `input_int()`
- it cannot fail --- or the first iteration would evaluate it anyway, before any side effect
  (then hoist into `if i < n:`)<br/>
  In `print(i); s = s + a // b` it may not be hoisted: we would crash before printing

### Code motion: the preheader

The hoisted code goes into a *preheader*: a new block on the edge into the loop header,
which runs once and dominates the whole loop. Why a new block?

- the header may be entered from several blocks outside the loop:

```python
if c: x = 1          # both branches jump to the loop header
else: x = 2
while i < n: ...
```

- the block before the loop may branch elsewhere: in `if c: while ...`, the condition
  jumps straight to the header --- a critical edge again

The header's phi nodes now get their outside arguments from the preheader;
from several outside blocks, these first meet in a phi in the preheader.

### Strength reduction

Replace an operation by a cheaper one computing the same value:

```
x * 2   =>  x + x            addq %r, %r 
x * 8   =>  x << 3           salq $3, %r
x * 9   =>  x + (x << 3)     leaq (%r,%r,8), %r
x // 8  =>  x >> 3           sarq $3, %r
x % 8   =>  x & 7            andq $7, %r
```

`imulq` takes a few cycles, `idivq` tens; shifts, `addq` and `leaq` take one.

The last two are correct for negative `x` too, thanks to Python's floor division:
`-7 // 8 == -1 == -7 >> 3`, and `-7 % 8 == 1 == -7 & 7`.<br/>
C's `/` rounds towards zero, so a C compiler has to add a correction for negative `x`.

### Strength reduction in loops

With `k` not assigned in the loop, `i * k` grows by `k` in every iteration --- an *induction variable*.
Keep it in `j`, updated by addition:

```python
i = 0                      i = 0; j = 0
while i < n:               while i < n:
    s = s + i * k              s = s + j
    i = i + 1                  i = i + 1
                               j = j + k
```

Now `i` is used only in the test. If `k > 0` (and `n * k` does not overflow), test `j < n * k` instead, hoist `n * k`, and `i` is dead:

```python
j = 0; m = n * k
while j < m:
    s = s + j
    j = j + k
```

In C, this is how `a[i]` in a loop becomes a pointer advanced by 8 in every iteration.

### Block layout

Lecture 4 (stretch goal): remove dead blocks, merge a block into its only predecessor.<br/>
That still leaves plenty of jumps --- `fib` from lecture 6 has six, and the dead `block.0`:

```att
fib:                             block.2:
    pushq %rbp                       movq %r12, %rdi
    movq %rsp, %rbp                  subq $1, %rdi
    pushq %rbx                       ...
    pushq %r12                       addq %rcx, %rax
    jmp fib_start                    jmp fib_conclusion
block.0:                         fib_start:
    movq $0, %rax                    movq %rdi, %r12
    jmp fib_conclusion               cmpq $2, %r12
block.1:                             jl block.1
    movq %r12, %rax                  jmp block.2
    jmp fib_conclusion           fib_conclusion:
                                     popq %r12  ...
```

### Block layout: placing the blocks

A jump to the block placed right after it is not needed: control *falls through*. So choose the order of the blocks:

- start with the entry block; next, place the target of its final jump, if not placed yet --- and so on
- for `jl A; jmp B`: place `B` next and drop the `jmp`, or place `A` next and invert the condition: `jge B`
- when the target is already placed, keep the `jmp` and start a new chain from a block not placed yet
- start chains only from blocks reachable from the entry: dead blocks disappear
- a block that is just `jmp L`: jump to `L` directly instead

Every order is correct; a good one makes the frequent jumps fall through. A loop keeps at least one jump per iteration.

### fib after layout

```att
fib:                             block.2:
    pushq %rbp                       movq %r12, %rdi
    movq %rsp, %rbp                  subq $1, %rdi
    pushq %rbx                       callq fib
    pushq %r12                       movq %rax, %rbx
fib_start:                           movq %r12, %rdi
    movq %rdi, %r12                  subq $2, %rdi
    cmpq $2, %r12                    callq fib
    jge block.2                      movq %rax, %rcx
block.1:                             movq %rbx, %rax
    movq %r12, %rax                  addq %rcx, %rax
fib_conclusion:                      jmp fib_conclusion
    popq %r12
    popq %rbx
    popq %rbp
    retq
```

Six jumps down to two, and only the `jge` on the path of the base case.<br/>
Copying the conclusion into `block.2` would remove the last `jmp` too ---
*tail duplication*: a little code size for a jump.

### Peephole optimisation
Define a set of patterns — short code sequences that can be easily
improved, e.g. in the sequence

```
    movq a, %r8
    movq %r8, a
```

the latter instruction is superfluous and can be removed.

Move along the code with a small window (usually just a few
instructions). If a code in the window fits one of the patterns
— improve it.

### Peephole patterns

Some patterns, most of them from our own output:

```
movq x, %r
movq %r, x          =>  movq x, %r
cmpq $0, %r         =>  testq %r, %r
imulq $8, %r        =>  salq $3, %r       (1)
movq $0, %r         =>  xorq %r, %r       (1)
movq %rax, %rcx
movq %rbx, %rax     =>  addq %rbx, %rax   (2)
addq %rcx, %rax
```

Patterns have side conditions, here:

- for (1): the flags are not read afterwards ---
`xorq` between a `cmpq` and its `jl` would destroy the comparison;
- for (2): `%rcx` is dead afterwards.

The first one is lecture 6's `movq %rdi, %rbx; movq %rbx, %rdi`; the last one ends `block.2` of `fib`.

### Peephole: where in the pipeline

- after register allocation: the patterns talk about concrete registers,
  and many of them only appear once homes are known
- after block layout: blocks that are now adjacent can be looked at in one window
  (lecture 4: the move pair that block merging made adjacent)
- repeat until nothing matches: one rewrite may expose another

`patch_instructions` is a peephole pass of a kind: the window is one instruction,
and the patterns are what the encoding forbids.

## Interprocedural optimisation

### Interprocedural constant propagation

The lattice and iteration of constant propagation, now over all functions at once. New abstract values, starting at ⊥:
one per parameter of every function `f`, and `ret(f)` for its result.

- a call `y = f(a1, ..., an)` of a known `f` in a reachable block: combine each `ai` into parameter `i`
  of `f`, whose entry becomes reachable; `y` gets `ret(f)`
- `return e` in a reachable block of `f`: combine `e` into `ret(f)`
- `f` *escapes* (its `FunRef` is stored, passed or returned): we do not see all its calls,
  so its entry is reachable and its parameters are ⊤
- a call of an unknown function: the result is ⊤

One value per parameter, not per call: a parameter is a constant
if **every** call passes the same constant --- however many calls there are.

Callahan et al.: *Interprocedural constant propagation* (1986); Cooper, Torczon: *Engineering a Compiler*, ch. 9

### Interprocedural constant propagation: examples

```python
def power(b: int, e: int) -> int:
    if e == 0:
        return 1
    else:
        return b * power(b, e - 1)

print(power(2, input_int()))
print(power(2, 10))
```

- `b` gets 2, 2, and from the recursive call `b` itself: it is 2 (optimistic again)
- `e` gets ⊤, 10 and `e - 1`: ⊤
- `ret(power)`: first 1 (the recursive call is still ⊥), then also `2 * 1`: ⊤

Inside `power`, `b * ...` becomes `2 * ...` --- a shift.

### Interprocedural constant propagation: results

```python
def zero(x: int) -> int:
    print(x)
    return 0

y = zero(5) + 1     # y is 1, but the call stays: it prints
```

```python
def choose(n, f, g):
    if n > 0: result = f
    else:     result = g
    return result
h = choose(x, decrease, increase)     # x = input_int()
print(h(x))
```

`n` is ⊤; `f`, `g`: closures --- allocated, not constants, but their element 0 is:
`FunRef(decrease)`, `FunRef(increase)`. That is the value we track.<br/>
Both branches can be taken: `ret(choose)` and `h` are ⊤, and `h(x)` stays `callq *`.

### Interprocedural constant propagation: a constant argument

Now the only call is `h = choose(1, lambda x: x-1, lambda x: x+1)`, so `n` is `1`:

```python
choose_start: if n > 0 goto L1 else L2
L1:           result1 = f; goto L3
L2:           result2 = g; goto L3
L3:           result3 = phi(L1:result1, L2:result2)
              return result3
```

- `n > 0` is a constant, so the edge to `L2` is never taken
- `result3` ignores `result2`: it is the closure of `lambda_0`
- `h` is known, and `h(x)` becomes `callq lambda_0`

Removing `L2` is valid because **every** call passes `n = 1` (here: the only one).<br/>
Add `choose(x, ...)` anywhere, and `n` is ⊤ for all calls.

### Sets instead of constants

"Is `h` one known function?" needs one constant. "Can `h` be a closure
with free variables?" needs more:

| lattice | ⊥ | combine | for `h` |
|---|---|---|---|
| constants | no value yet | equal, or ⊤ | ⊤ |
| sets of functions | {} | union | {decrease, increase} |

No `lambda` reaches `h(x)`, so `decrease` and `increase` can be plain
function pointers: no closures, no allocation.

This is *control-flow analysis* (0-CFA): the same iteration, with a
richer lattice. It costs more --- cubic time in the worst case (Shivers 1991).

### Inlining

A known call can go one step further: copy the body of the function in place of the call.

```python
def sq(x: int) -> int:               x1 = 3
    return x * x                     r1 = x1 * x1     # folded: 9
                                     x2 = input_int()
print(sq(3) + sq(input_int()))  =>   r2 = x2 * x2
                                     print(r1 + r2)
```

- parameters become assignments; the variables of the body are renamed, as in `uniquify`
- `return e` becomes `r = e` and a jump to the code after the call
- in the `choose(1, ...)` example, `h(x)` becomes just `x - 1`

### Inlining: when to stop

Saved: argument moves, `callq`/`retq`, prelude and conclusion, caller-saved registers.<br/>
The bigger gain: propagation and folding now see across the call. But:

- every copy makes the code bigger: inline small functions, and functions called once
  (then the original can go --- unless its address escapes, lecture 8)
- recursion: inlining `fib` into itself never ends --- a bounded number of times, if at all
- the caller now has the live variables of both: more register pressure, maybe spills

Compilers use size thresholds, with a bonus for calls inside loops
and for calls with constant arguments (which folding will then shrink).

### Interprocedural propagation and inlining

What if the calls disagree? From cheap to precise:

- **interprocedural propagation**: one body, so only what holds for all calls;
  no code copied, recursion is just a fixpoint
- **cloning** (specialisation): a copy of `f` for the calls with the same constants ---
  `choose_1` for `choose(1, ...)`
- **inlining**: a copy per call --- *intra*procedural propagation suffices;
  but the code grows, and recursion stops it

They combine: interprocedural propagation finds the calls worth cloning or inlining.<br/>
GCC: `-fipa-cp`, `-fipa-cp-clone`; LLVM: `ipsccp`, function specialisation.

### Evaluating calls at compile time

```python
def fib(n: int) -> int:
    if n < 2:
        return n
    else:
        return fib(n - 1) + fib(n - 2)
print(fib(10))        # => print(55)
```

Inlining and folding taken to the extreme: all arguments are constants,
so run the function in the compiler, with an interpreter.

- only without side effects: no `print`, no `input_int`, also in callees
- the compiler must terminate even if the program does not:
  give the interpreter *fuel* (a step limit), emit the call when it runs out
- compute what the compiled code would: Python's `int` is unbounded, ours has 64 bits

This is EoC chapter 1's partial evaluator, applied to whole functions.

# Questions?

## Supplement: phi nodes at dominance frontiers

### Dominance frontiers

SSA needs: **the definition of a variable dominates all its uses**<br/>
(for a phi argument `P:v`: the definition of `v` dominates the end of `P`).

The **dominance frontier** DF(D): the blocks B where the dominance of D ends ---
D dominates a predecessor of B, but does not *strictly* dominate B (strictly: D ≠ B;
so a loop header can be in its own frontier).

In the CFG from "Dominators":

- DF(L4) = DF(L5) = {L6}: a variable assigned in `L4` needs a phi at the join `L6`
- DF(L2) = {L1}: a variable assigned in the loop body needs a phi in the loop header ---
  exactly where we put `i1` and `r1` in the factorial example

Place phi nodes at DF of every block assigning the variable; a phi is an assignment too, so repeat
for the blocks that got one (Cytron et al. 1991).

### Dominance frontiers: an example

```python
x = input_int()           # entry
s = 0
i = 0
while i < x:              # H
    if i > 5:             # B
        s = s + 2         # T
    else:
        s = s + i         # E
    i = i + 1             # J
print(s)                  # X
```

Dominator tree: `entry` → `H` → {`B`, `X`}, `B` → {`T`, `E`, `J`}

DF(T) = DF(E) = {J}, DF(B) = DF(J) = DF(H) = {H}

### Dominance frontiers: placing phi

| variable | assigned in | phi at |
|---|---|---|
| `x` | `entry` | nowhere: DF(entry) = {} |
| `s` | `entry`, `T`, `E` | `J`; that phi is an assignment, so also `H` |
| `i` | `entry`, `J` | `H` |

Three phi nodes, all of them needed.

The simple algorithm: `x`, `s` and `i` are live at the start of both `H` and `J` --- six phi nodes.

- round 1 removes `x` and `i` at `J`: both are `phi(w, w)`
- only then is `x = phi(entry: x0, J: x)` at `H` redundant: round 2

### Which one to use?

- dominance frontiers: phi only where different definitions meet, no cleanup rounds;
  the work grows with the number of assignments, not with live variables × joins
- but they ignore liveness: a variable assigned in both branches and never read after
  the join still gets a (dead) phi there.<br/>
  *Pruned SSA* uses both: a phi at the frontier only if the variable is live there
- on structured code (reducible CFGs, like ours) the simple algorithm, cleaned up,
  leaves no redundant phi either (Braun et al. 2013): the gain is speed, not a better result
