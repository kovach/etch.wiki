[n] is estimated task complexity

# [0] profiling
make sure you can profile the output code! you probably need it to spot when something isn't being inlined

# [1] binary search
implement toStream for array + binary search for seek

# [2] sparse benchmarks
- implement a test case for product of random sparse matrices
- implemant the (min, +) semiring, the (adjacency matrix * shortest path vector) computation, and iterate that for SSSP/all-pairs SP
- ...

# [2] rank-polymorphic multiply
we want to be able to write `a * b`, even when `a` and `b` have differing shape.

if you're familiar with the old code, see ShapeInference for one approach

# [2] RBNode traversal
need to implement toStream for RBNode.
reimplement this but in a way that maintains a zipper to suspend the traversal:

```
/-- `upperBound? cut` retrieves the smallest entry greater than or equal to `cut`, if it exists. -/
@[specialize] def Std.RBNode.upperBoundP? (cut : α → Ordering) : RBNode α → Option α → Option α
  | .nil,          lb => lb
  | .node _ a y b, lb =>
    match cut y with
    | .lt => upperBoundP? cut a (some y)
    | .gt => upperBoundP? cut b lb
    | .eq => some y
```

profile and compare to "iterate + locate" strategy, index/value array traversal

# [3] unbox tuples
We probably need a way to automatically uncurry (via Lean LCNF manipulation?)
the `fold.go` function so that nested tuples are non constructed when the
stream being computed is an iterated product.

# [2] investigate more aggressive constructor reuse
see:
https://leanprover.zulipchat.com/#narrow/stream/270676-lean4/topic/constructor.20reuse.20across.20types/near/416949428

# [3] implement an (adaptive) radix trie 
for String or ByteArray data

https://db.in.tum.de/~leis/papers/ART.pdf
# [4] write the paper
contributions, outline, motivating example, the rest

## motivating example
maybe a database-style query is good enough