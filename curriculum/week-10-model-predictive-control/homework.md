# Week 10 — Homework

MPC is the capstone of optimal control. Solidify it before we make everything run on a real digital clock next week.

## Tasks

- Write, in your own words, the three steps of the receding-horizon loop and why only the first move is applied.
- Explain why LQR cannot handle a hard actuator limit and how MPC does, referencing the optimization formulation.
- Extend your MPC mini-project to add a rate constraint |u_{k+1} − u_k| ≤ Δu_max and show its effect on the control signal.
- Read an MPC primer (resources) and write three sentences on the difference between hard and soft constraints and when to use each.

## Definition of done

A committed notebook that: implements a receding-horizon MPC solving a constrained QP each step; verifies the unconstrained case matches LQR; imposes both input and state constraints and demonstrates MPC respecting limits that clipped LQR violates; explores the horizon trade-off (behavior and solve time); and handles infeasibility with soft state constraints — all on a plant where the constraints genuinely bind, with plots of state, control, and active constraints.

Submit by committing your work to your course repo under `week-10/`.
