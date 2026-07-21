# Week 2 — Open vs closed loop & feedback

> **Goal:** by Sunday you can build both an open-loop and a closed-loop controller for the same plant in simulation, explain precisely what feedback corrects (disturbance, model error, drift) and what it costs (noise sensitivity, possible instability), and demonstrate both with your own plots.

Week 1 built a plant that moves on its own. This week you push back. There are two fundamentally different ways to command a system: **open loop** (send a command and hope) and **closed loop** (measure the output and correct). Feedback — closing the loop — is the single most important idea in control, and it is a genuine double-edged sword: it makes a system robust to things you didn't model, and it can also make a perfectly stable plant oscillate itself apart. You'll build both, break one on purpose, and learn the trade that every later controller manages.

## Learning objectives

By the end of this week, you will be able to:

- **Build** an open-loop controller and show exactly where it fails: disturbance, model error, and drift.
- **Build** a closed-loop (feedback) controller for the same plant and show it correcting those same failures.
- **Explain** the error signal `e = r − y` and how proportional feedback `u = K·e` acts on it.
- **Demonstrate** that too much feedback gain can destabilize a stable plant, and connect it to loop delay.
- **Distinguish** the roles of the reference, disturbance, and measurement noise in a feedback loop.

## Prerequisites

- The previous week's mini-project, committed and working.

## This week

**Lectures**

1. [Lecture 1 — Open loop vs. closed loop: the fundamental choice](lecture-notes/01-open-vs-closed-loop.md)
2. [Lecture 2 — Proportional feedback and the error signal](lecture-notes/02-proportional-feedback.md)
3. [Lecture 3 — Feedback's dark side: delay, gain, and instability](lecture-notes/03-feedback-can-destabilize.md)

**Exercises**

1. [Exercise 1 — Watch open loop fail](exercises/exercise-01-open-loop-fails.md)
2. [Exercise 2 — Close the loop and reject the disturbance](exercises/exercise-02-close-the-loop.md)
3. [Exercise 3 — Push the gain until it breaks](exercises/exercise-03-find-the-instability.md)

**Challenges**

1. [Challenge 1 — Design a thermostat two ways](challenges/challenge-01-thermostat-design.md)
2. [Challenge 2 — The gain you want vs. the gain you can afford](challenges/challenge-02-noise-vs-gain.md)

**Then:** the [mini-project](mini-project/) is the week's real build. Finish it before Week 3.

## Deliverable

A notebook comparing open-loop vs. proportional closed-loop control on the mass-spring-damper: both tracking a reference, both hit with a disturbance, with plots showing the closed loop rejecting the disturbance the open loop cannot — plus a demonstration of a gain high enough to destabilize.

See also: [homework](homework.md) · [quiz](quiz.md) · [resources](resources.md).
