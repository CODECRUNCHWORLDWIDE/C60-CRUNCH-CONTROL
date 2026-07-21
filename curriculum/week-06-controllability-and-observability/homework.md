# Week 6 — Homework

These properties gate everything next: make the tests automatic before designing controllers and observers.

## Tasks

- Prove, on paper, that the mass-spring-damper is controllable from the force input by computing [B AB] and its rank.
- Explain in writing, with the flywheel example, why identical decoupled subsystems driven by one input are uncontrollable.
- Extend your analyzer to print the Kalman-decomposition dimensions (how many states are controllable, observable, both) for any system.
- Read the controllability/observability sections of Åström & Murray (resources) and write three sentences on stabilizability vs. controllability.

## Definition of done

A committed notebook with reusable controllability(A,B) and observability(A,C) functions, applied to at least four systems (controllable, uncontrollable, observable, unobservable), each with rank reported and the structural reason for pass/fail explained; a numerical demonstration of the controllability/observability duality; and a conditioning analysis distinguishing 'technically' from 'practically' controllable.

Submit by committing your work to your course repo under `week-06/`.
