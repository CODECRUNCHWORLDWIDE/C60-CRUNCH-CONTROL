# Mini-Project — A Controllability & Observability Analyzer

## Brief

Build the analysis tools that must run *before* any controller or estimator design, and use them to develop the structural intuition for when control is even possible. These go/no-go tests are the professional first step of every control project.

## Requirements

1. **Two testers:** `controllability(A, B)` and `observability(A, C)`, each returning the matrix and its rank, matching the Lecture definitions.
2. **A battery of systems:** apply both tests to (a) the mass-spring-damper, (b) the double integrator, (c) a deliberately uncontrollable system (identical decoupled subsystems, one input), and (d) a deliberately unobservable system (a mode invisible to C). Report ranks and pass/fail.
3. **Structural explanation:** for each failure, explain *why* — the symmetry or decoupling that causes it — not just the number.
4. **Duality demo:** numerically confirm that `(A, C)` is observable iff `(Aᵀ, Cᵀ)` is controllable.
5. **Repair:** for the failing systems, add the actuator or sensor that fixes the property, and re-test.
6. **Conditioning:** for a near-uncontrollable system, report the singular values of 𝒞 and discuss why full rank isn't the whole story.

## Stretch

- Implement the sensor-placement analysis (Challenge 1) on the two-mass system.
- Cross-check ranks against `python-control`'s `ctrb`/`obsv` functions.

## What you're proving

You can answer, before wasting a day on design, the two questions that decide feasibility: can I steer this system, and can I see its state? And you can go beyond the yes/no to diagnose *why* and prescribe the fix — the mark of someone who understands control structurally, not just procedurally.
