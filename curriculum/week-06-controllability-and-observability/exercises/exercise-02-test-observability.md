# Exercise 2 — Build and test the observability matrix

**Goal:** implement and apply the observability test, and see the duality.

## Tasks

1. Write `observability(A, C)` returning `[C; CA; … ; CAⁿ⁻¹]` and its rank.
2. For the mass-spring-damper measuring **position only** (`C = [1, 0]`), show it's observable — you can infer velocity from position over time.
3. Now measure a state that leaves part of the system invisible: construct a system and a `C` where one mode never appears, and show `rank(𝒪) < n`.
4. **Verify the duality:** show that `(A, C)` observable ⟺ `(Aᵀ, Cᵀ)` controllable, by running your controllability test on the transposed system.

## Deliverable

A notebook demonstrating an observable and an unobservable case, plus a numerical confirmation of the controllability/observability duality. The duality is the week's most elegant idea.
