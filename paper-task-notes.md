[n] is estimated task complexity

these are ordered roughly by importance

# [4] write the paper (scott to start)
- contributions, 
- stream fusion -> container fusion outline [done]
- outline/overview [scott next: demo expressions to support elaborator work]
- big motivating example,
- related work [scott next, then fred]
- the rest

# [0] profiling
make sure you can profile the output code! you probably need it to spot when something isn't being inlined

# [1] binary search
currently we can traverse an array as a stream by incrementing the position (`ofArrayPair`).

task: implement `ToStream` for arrays but perform binary search within `seek`

# [1] other key types [scott soon]
combinators are generic, but we need to test other key types besides Nat; at least String. 

for an arbitrary inductive type, we could test performance with `deriving Ord`

# [2] repeatable benchmarks (scott later)
- implement a benchmarking script
- plots

# [0] question:
in classic Stream fusion, each operation is defined as `ofStream [stream op] toStream`,
and successive `toStream ∘ ofStream = id` pairs are eliminated by the compiler.

does Lean offer something like this?

A: i think no

# [2] sparse benchmarks
- implement a test case for product of random sparse matrices
- implemant the (min, +) semiring, the (adjacency matrix * shortest path vector) computation, and iterate that for SSSP/all-pairs SP
- can we construct any interesting Lean-related graphs and compute something?
- ...

# [2] rank-polymorphic multiply (and contract) (scott/kyle)
we want to be able to write `a * b`, even when `a` and `b` have differing shape.
(check out how annoying the current matrix multiply example is)

if you're familiar with the old code, see ShapeInference for one approach

# [3] verification (praneeth)
- option 1: rewrite existing formalism using Bool instead of Prop (I think I'm in favor of this for simplicity)
- option 2: show that new situation evaluates equivalently to existing ones
  - task: sketch out how this would look

- specify container type as associative array
- prove correctness of containers we use in benchmarks
- talk about compositionality

# [2] RBNode traversal (praneeth)
implement toStream for RBNode.

starting point: reimplement the following, but in a way that maintains a zipper to suspend the traversal:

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

profile and compare to "iterate + locate" strategy (traverse one data structure and call `find?` on another), index/value array traversal (asymptotic speedup/constant speedup)

# [2] implement add

# [3] bigger motivating example
- some relational query involving filter/map/join could be enough

- probabilistic inference? (scott: give example)
- ray tracer?
- something resembling instance search?
- full relational interface to a number of collection data types?
- any tactics we could optimize?

# [3] unbox tuples
We probably need a way to automatically uncurry (via Lean LCNF manipulation?)
the `fold.go` function so that nested tuples are non constructed when the
stream being computed is an iterated product.

alternatively, one structure with multiple fields performs better than an iterated `Prod`,
so maybe a macro approach to transform `a ∗ b ∗ c ∗ d` into a stream with a bespoke structure might be possible (kyle?).

# [1] `USize`
check usize vs small nat performance

# [2] macro dsl
alternative to writing `eval/stream` and 

# [2] investigate more aggressive constructor reuse
see:
https://leanprover.zulipchat.com/#narrow/stream/270676-lean4/topic/constructor.20reuse.20across.20types/near/416949428

we could comment one line, rebuild Lean, see 

# [2] parallelize the outer loop
- write something that uses tasks for simple parallelism

# [2.5] vectorization?
maybe the ray tracer example

# [3] implement an (adaptive) radix trie 
for String or ByteArray data

https://db.in.tum.de/~leis/papers/ART.pdf

# [2] example from J?
compare/contrast to some one-liners written in J

# [2] saturating add optimization
- example
- implement short-circuit or for contraction

# [4] implement in another language
putting this last because we need to flesh out the story of the paper and the motivating examples before we can make a clear plan about what features we need in the library; we want to prioritize these before we start spending programming time on a second implementation.

Rust and Koka both seem like potentially compelling alternatives to Lean.