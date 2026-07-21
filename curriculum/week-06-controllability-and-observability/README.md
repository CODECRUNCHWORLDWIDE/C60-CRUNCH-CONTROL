# Week 6 — Controllability & observability

> **Goal:** by Sunday you can test whether a system is controllable (can any state be reached with the available inputs) and observable (can the full state be reconstructed from the measured outputs), build and rank the controllability and observability matrices, and explain what these properties mean for whether a controller or an estimator is even possible.

Before you design a controller (Week 7) or an estimator (Week 8), two questions decide whether the job is even possible. **Controllability:** with the actuators you have, can you steer the system to any state you want? **Observability:** with the sensors you have, can you figure out the full internal state from what you measure? These aren't tuning details — they're go/no-go tests. An uncontrollable mode can never be moved by your controller; an unobservable mode can never be seen by your estimator. This week gives you the linear-algebra tests for both, and the structural intuition for why a system might fail them — which often points to where to add an actuator or a sensor.

## Learning objectives

By the end of this week, you will be able to:

- **Define** controllability and observability precisely, and explain their practical stakes.
- **Build** the controllability matrix and test controllability by its rank.
- **Build** the observability matrix and test observability by its rank.
- **Diagnose** why a system is uncontrollable or unobservable — the structural reason, not just the number.
- **Connect** these properties to the feasibility of pole placement (Week 7) and observer design (Week 8).

## Prerequisites

- The previous week's mini-project, committed and working.

## This week

**Lectures**

1. [Lecture 1 — Controllability: can you steer it?](lecture-notes/01-controllability.md)
2. [Lecture 2 — Observability: can you see it?](lecture-notes/02-observability.md)
3. [Lecture 3 — Diagnosing structure, and the weaker cousins](lecture-notes/03-what-they-mean.md)

**Exercises**

1. [Exercise 1 — Build and test the controllability matrix](exercises/exercise-01-test-controllability.md)
2. [Exercise 2 — Build and test the observability matrix](exercises/exercise-02-test-observability.md)
3. [Exercise 3 — Fix an uncontrollable or unobservable system](exercises/exercise-03-fix-it.md)

**Challenges**

1. [Challenge 1 — Where should the one sensor go?](challenges/challenge-01-sensor-placement.md)
2. [Challenge 2 — The cost of weak controllability](challenges/challenge-02-controllability-limits.md)

**Then:** the [mini-project](mini-project/) is the week's real build. Finish it before Week 7.

## Deliverable

A notebook that tests controllability and observability for several systems (including a deliberately uncontrollable one and a deliberately unobservable one), builds the two matrices, computes their ranks, and explains structurally why each pass/fail happens.

See also: [homework](homework.md) · [quiz](quiz.md) · [resources](resources.md).
