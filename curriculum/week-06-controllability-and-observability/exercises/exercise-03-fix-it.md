# Exercise 3 — Fix an uncontrollable or unobservable system

**Goal:** turn the diagnosis into a design fix.

## Tasks

1. Take your uncontrollable system from Exercise 1. Add a second input (a new column in B) that gives the uncontrollable mode a handle. Re-run the test and show it's now controllable.
2. Take your unobservable system from Exercise 2. Add a sensor (a new row in C) that makes the hidden mode visible. Re-run and show it's now observable.
3. For a system that's uncontrollable but whose uncontrollable mode is *stable*, argue that it's still **stabilizable** and explain why that might be acceptable.
4. Check the **conditioning**: for a *nearly* uncontrollable system, compute the singular values of 𝒞 and show one is tiny — the near-failure the rank test alone would miss.

## Deliverable

A notebook showing an added actuator restoring controllability, an added sensor restoring observability, and a conditioning analysis of a marginal case. This is control design as diagnosis-and-repair.
