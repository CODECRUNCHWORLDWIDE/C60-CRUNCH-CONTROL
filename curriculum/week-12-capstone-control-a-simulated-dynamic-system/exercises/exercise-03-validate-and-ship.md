# Exercise 3 — Validate honestly and package it

**Goal:** prove it works beyond the happy path, and ship it.

## Tasks

1. Run the **honest validation** (Lecture 2): disturbances, noise, ±20–30% model error, actuator saturation, and initial conditions you did *not* tune against. Produce a spec-vs-achieved table across these scenarios.
2. **Stress test:** push each condition until the controller fails, and record the operating envelope and failure modes.
3. **Digital check:** discretize and confirm the loop survives realistic sampling and delay (Week 11), or state clearly if it's simulation-only and why.
4. **Package:** a reproducible repo (pinned deps, entry-point script, saved plots), a README leading with results and limitations, and a short design report documenting the envelope and failure modes.

## Deliverable

The full validation suite, the documented operating envelope, and the shipped repo with README and design report. This exercise *is* most of the capstone — the honest validation and clear communication are what make the project trustworthy.
