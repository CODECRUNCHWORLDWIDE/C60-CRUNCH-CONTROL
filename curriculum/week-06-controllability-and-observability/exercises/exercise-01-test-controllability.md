# Exercise 1 — Build and test the controllability matrix

**Goal:** implement and apply the controllability test.

## Tasks

1. Write `controllability(A, B)` returning the matrix `[B AB … Aⁿ⁻¹B]` and its rank.
2. Test it on the mass-spring-damper (with force input). Confirm it's controllable (rank 2).
3. Test the double integrator. Confirm controllable.
4. Construct a deliberately **uncontrollable** system: two identical decoupled subsystems driven by the *same* input in the *same* way (so their difference can't be controlled). Show `rank(𝒞) < n` and identify the uncontrollable direction.

## Deliverable

A notebook with the controllability test applied to three systems, ranks reported, and the uncontrollable direction of the fourth identified and explained physically.
