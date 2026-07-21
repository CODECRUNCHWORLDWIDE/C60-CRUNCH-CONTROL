# Week 3 — PID control in depth

> **Goal:** by Sunday you can implement a PID controller from scratch, explain physically what each of the three terms does and why, tune one by hand to meet a specification, and handle the practical traps — integral windup, derivative kick, and noise on the derivative.

Last week you saw proportional control's two flaws: it leaves a steady-state error, and it rings when pushed. PID fixes both by adding two terms. The **integral** term erases steady-state error by accumulating it; the **derivative** term damps oscillation by anticipating. PID is by far the most-deployed controller on Earth — it runs the vast majority of industrial loops — precisely because it's simple, model-light, and effective. This week you build it fully, including the practical fixes (anti-windup, derivative-on-measurement) that separate a textbook PID from one you'd actually trust on hardware.

## Learning objectives

By the end of this week, you will be able to:

- **Implement** a discrete-time PID controller from scratch and explain each line.
- **Describe** physically what the P, I, and D terms each contribute, and the failure each one addresses.
- **Tune** a PID controller by hand to meet a specification on rise time, overshoot, and steady-state error.
- **Diagnose and fix** integral windup with anti-windup, and derivative kick with derivative-on-measurement.
- **Justify** when to use P, PI, PD, or full PID for a given plant and goal.

## Prerequisites

- The previous week's mini-project, committed and working.

## This week

**Lectures**

1. [Lecture 1 — P, I, and D: what each term is for](lecture-notes/01-the-three-terms.md)
2. [Lecture 2 — Implementing PID in discrete time](lecture-notes/02-implementing-pid.md)
3. [Lecture 3 — The traps: windup, derivative kick, and noise](lecture-notes/03-practical-pitfalls.md)

**Exercises**

1. [Exercise 1 — Build a PID class and control the plant](exercises/exercise-01-build-pid.md)
2. [Exercise 2 — Tune PID to a written specification](exercises/exercise-02-tune-to-spec.md)
3. [Exercise 3 — Reproduce and fix windup and derivative kick](exercises/exercise-03-windup-and-kick.md)

**Challenges**

1. [Challenge 1 — Hand tuning vs. a tuning rule](challenges/challenge-01-tuning-methods.md)
2. [Challenge 2 — Find a plant PID struggles with](challenges/challenge-02-pid-limits.md)

**Then:** the [mini-project](mini-project/) is the week's real build. Finish it before Week 4.

## Deliverable

A notebook with a from-scratch PID class controlling the mass-spring-damper, tuned to a stated specification, plus demonstrations of integral windup and derivative kick and the fixes for each — with before/after plots.

See also: [homework](homework.md) · [quiz](quiz.md) · [resources](resources.md).
