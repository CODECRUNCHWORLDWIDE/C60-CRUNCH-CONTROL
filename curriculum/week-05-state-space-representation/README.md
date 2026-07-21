# Week 5 — State-space representation

> **Goal:** by Sunday you can write any linear system in state-space matrix form, simulate it with matrix operations, find its poles as the eigenvalues of A, and explain why this representation scales to the multi-input, multi-output systems that transfer functions handle awkwardly.

Transfer functions are great for one input and one output. Real systems — a drone with three axes, a robot arm with many joints — have several of each, and transfer functions get clumsy fast. **State space** is the representation that scales: it packs the whole system into four matrices `(A, B, C, D)` and turns control into linear algebra. This is the language of modern control and of everything from here on — pole placement, LQR, observers, and the Kalman filter all live in state space. The good news: you already met the state in Week 1. Now you'll give it a matrix form and discover that a system's poles are just the **eigenvalues of A**.

## Learning objectives

By the end of this week, you will be able to:

- **Write** a linear system in state-space form ẋ = Ax + Bu, y = Cx + Du, and identify each matrix's role.
- **Convert** between a differential equation, a transfer function, and a state-space model.
- **Simulate** a state-space system with matrix operations and with scipy.signal.
- **Compute** system poles as the eigenvalues of A, and connect stability to eigenvalue real parts.
- **Explain** why state space handles multi-input/multi-output systems that transfer functions cannot cleanly.

## Prerequisites

- The previous week's mini-project, committed and working.

## This week

**Lectures**

1. [Lecture 1 — The four matrices: A, B, C, D](lecture-notes/01-state-space-form.md)
2. [Lecture 2 — Simulating state space, and poles as eigenvalues](lecture-notes/02-simulating-and-eigenvalues.md)
3. [Lecture 3 — Multi-input/multi-output, and converting representations](lecture-notes/03-mimo-and-conversions.md)

**Exercises**

1. [Exercise 1 — Put three systems in state-space form](exercises/exercise-01-write-the-matrices.md)
2. [Exercise 2 — Simulate in state space; verify poles two ways](exercises/exercise-02-simulate-and-verify.md)
3. [Exercise 3 — Build and simulate a MIMO system](exercises/exercise-03-a-mimo-system.md)

**Challenges**

1. [Challenge 1 — Same system, different coordinates](challenges/challenge-01-coordinate-transform.md)
2. [Challenge 2 — Linearize a nonlinear system into state space](challenges/challenge-02-linearize-a-pendulum.md)

**Then:** the [mini-project](mini-project/) is the week's real build. Finish it before Week 6.

## Deliverable

A notebook that writes the mass-spring-damper (and one multi-state system, e.g. a two-mass system) in (A, B, C, D) form, simulates it via matrix integration, computes poles as eig(A) and confirms they match the transfer-function poles, and demonstrates a two-output system.

See also: [homework](homework.md) · [quiz](quiz.md) · [resources](resources.md).
