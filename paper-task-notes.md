[n] is estimated task complexity

these are ordered roughly by importance

# [1] array binary search
nice to have.

implement `ToStream` for arrays but perform binary search within `seek`

# [2] repeatable benchmarks
- implement a benchmarking script
- plots

# [2] memo (scott probably)
investigate what memo is actually doing

argue that memo is sufficient for all contraction orders

# [2] graph example (scott)
- demonstrate semiring generality power: implemant the (min, +) semiring, the (adjacency matrix * shortest path vector) computation, and iterate that for SSSP/all-pairs SP

# [2] rank-polymorphic multiply (and contract)
need to have: index labeling notation for both data structures and functions

very nice to have: avoid redundancy of labeling every factor with its shape
  - elaborator?
  - macro sufficient?
  - convince `Expand` to function as a Coe

# [3] verification (praneeth)
he's on it

# [2] RBNode traversal
implement toStream for RBNode.

prove correctness.

see upperBound function in traversals.lean

profile and compare to "iterate + locate" strategy (traverse one data structure and call `find?` on another), index/value array traversal (asymptotic speedup/constant speedup)

# [3] state tuple allocation issue

need to have: at least one example where we (by hand or otherwise) compile an example without allocation

very nice to have: a working pipeline in lean with no allocation

the code generator is too wild to ensure that the state tuple is `reset` properly.

https://leanprover.zulipchat.com/#narrow/stream/270676-lean4/topic/constructor.20reuse.20across.20types/near/416949428

scott recompiled lean; hasn't tested yet

# [1] nested sum syntax

`sum i,j: foo`

# [2] implement projection?

(complement of contraction) sum over all attributes not named:

```
t : (a -> b -> c -> d) 
pi a: t = sum b: sum c: t 
```

# [2] implement stream add

# [2] parallelize the outer loop
- write something that uses tasks for simple parallelism

# [2.5] vectorization?
can we access AVX from lean?

# [3] implement an (adaptive) radix trie 
for String data

https://db.in.tum.de/~leis/papers/ART.pdf

# [2] example from J?
compare/contrast to some one-liners written in J

# [2] saturating contraction optimization
- example
- implement short-circuit or for contraction

# [4] implement in another language
we may add this before camera ready, but it is not a focus for submission. 

scott to spend ~1hr on monday on this

morphic, Rust, Koka on shortlist 