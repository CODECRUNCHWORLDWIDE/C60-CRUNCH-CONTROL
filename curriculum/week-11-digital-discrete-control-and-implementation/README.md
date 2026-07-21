# Week 11 — Digital/discrete control & implementation

> **Goal:** by Sunday you can discretize a continuous controller correctly, choose a sample rate, analyze stability in discrete time (poles inside the unit circle), and account for the real-world implementation effects — computational delay, quantization, and finite word length — that a continuous design ignores.

Every controller you've built lived in continuous time. Real controllers run on a digital computer that **samples** the sensor on a clock tick, computes, and updates the actuator — then waits for the next tick. That discretization changes the rules: stability is now about poles inside the **unit circle**, not the left half-plane; the sample rate becomes a critical design choice; and effects a continuous model ignores — computational delay, sensor quantization, finite numeric precision — can wreck a controller that looked perfect in simulation. This week bridges your continuous designs to code that runs on real hardware, which is where control actually lives.

## Learning objectives

By the end of this week, you will be able to:

- **Discretize** a continuous plant and controller, and explain the zero-order-hold sampling model.
- **Choose** a sample rate using the plant's dynamics and the Nyquist limit, and see what too-slow sampling does.
- **Analyze** discrete-time stability via poles inside the unit circle (the z-plane analog of the left half-plane).
- **Account for** computational delay, sensor quantization, and finite word-length effects on a real controller.
- **Implement** a discrete controller as it would run on hardware: sample, compute, hold, repeat.

## Prerequisites

- The previous week's mini-project, committed and working.

## This week

**Lectures**

1. [Lecture 1 — Sampling and discretizing the loop](lecture-notes/01-sampling-and-discretization.md)
2. [Lecture 2 — Choosing the sample rate and discrete stability](lecture-notes/02-sample-rate-and-z-plane.md)
3. [Lecture 3 — Delay, quantization, and finite word length](lecture-notes/03-real-world-effects.md)

**Exercises**

1. [Exercise 1 — Discretize a plant and controller](exercises/exercise-01-discretize.md)
2. [Exercise 2 — Find the sample rate that breaks it](exercises/exercise-02-sample-rate.md)
3. [Exercise 3 — Add quantization and computational delay](exercises/exercise-03-quantization-and-delay.md)

**Challenges**

1. [Challenge 1 — Implement a controller in fixed-point](challenges/challenge-01-fixed-point.md)
2. [Challenge 2 — Compensate for a known delay](challenges/challenge-02-delay-compensation.md)

**Then:** the [mini-project](mini-project/) is the week's real build. Finish it before Week 12.

## Deliverable

A notebook that takes a continuous controller (PID or state feedback), discretizes it, runs it on the plant with realistic sampling, and demonstrates the effects of sample rate, computational delay, and quantization — showing a rate slow enough to degrade or destabilize the loop, and the fix.

See also: [homework](homework.md) · [quiz](quiz.md) · [resources](resources.md).
