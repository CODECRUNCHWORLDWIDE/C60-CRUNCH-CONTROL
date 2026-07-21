# Week 10 — Quiz

Ten questions. Answer key below.

**1. The 'receding horizon' in MPC means:**

- A. The horizon shrinks each step
- B. The controller optimizes over a fixed-length window that slides forward each step
- C. The cost is minimized once at the start
- D. The plant model recedes

**2. Each control step, MPC applies:**

- A. The entire optimized control sequence
- B. The average of the sequence
- C. The last move
- D. Only the first move of the optimized sequence, then re-optimizes

**3. Unconstrained MPC with a quadratic cost, a linear model, and an infinite horizon is equivalent to:**

- A. PID
- B. LQR
- C. A Kalman filter
- D. Open-loop control

**4. The primary capability MPC adds over LQR is:**

- A. Handling hard input and state constraints within the optimization
- B. Lower computational cost
- C. Faster sample rates
- D. No need for a model

**5. For a linear plant with a quadratic cost and linear constraints, the MPC problem each step is a:**

- A. Quadratic program (QP)
- B. Nonlinear least squares
- C. Eigenvalue problem
- D. Linear program

**6. Why does MPC apply only the first move and re-optimize, rather than executing the whole plan?**

- A. To make it open-loop
- B. To save memory
- C. So it can use a fresh measurement each step, closing the loop against disturbances and model error
- D. Because the solver only returns one move

**7. An MPC optimization is 'infeasible' when:**

- A. No control sequence satisfies all constraints from the current state
- B. The cost is zero
- C. The horizon is too long
- D. The solver is too slow

**8. A common remedy for state-constraint infeasibility is:**

- A. Ignoring the state
- B. Removing the actuator limits
- C. Soft constraints — allow violation at a heavy penalty via slack variables
- D. Shortening the horizon to zero

**9. The prediction horizon length is a trade-off between:**

- A. Accuracy and memory only
- B. Stability and observability
- C. Q and R
- D. Foresight (longer sees further) and computational cost (longer is slower to solve)

**10. Finite-horizon MPC is guaranteed stable when you add:**

- A. A longer sample time
- B. A terminal cost (e.g. the LQR cost-to-go) and/or a terminal constraint set
- C. More measurement noise
- D. A larger R only

---

## Answer key

1. **B. The controller optimizes over a fixed-length window that slides forward each step** — Each step, MPC re-optimizes over a horizon of the same length, shifted one step into the future.
2. **D. Only the first move of the optimized sequence, then re-optimizes** — Applying only the first move and re-solving with the new measurement is what makes MPC closed-loop feedback.
3. **B. LQR** — Without constraints and over an infinite horizon, the MPC optimization reduces exactly to the LQR solution.
4. **A. Handling hard input and state constraints within the optimization** — MPC bakes actuator and state limits into the optimization, which LQR's fixed-gain formula cannot express.
5. **A. Quadratic program (QP)** — Quadratic cost plus linear dynamics and constraints is a QP — a well-understood, efficiently solvable class.
6. **C. So it can use a fresh measurement each step, closing the loop against disturbances and model error** — Re-optimizing with the latest state turns the plan into feedback, correcting for reality diverging from prediction.
7. **A. No control sequence satisfies all constraints from the current state** — Hard constraints can leave no valid solution, e.g. a state already headed past a limit with insufficient control authority.
8. **C. Soft constraints — allow violation at a heavy penalty via slack variables** — Softening state constraints lets MPC always return a solution, violating minimally when it must; input limits stay hard.
9. **D. Foresight (longer sees further) and computational cost (longer is slower to solve)** — A longer horizon improves foresight but enlarges the QP; it should cover at least the plant's dominant settling time.
10. **B. A terminal cost (e.g. the LQR cost-to-go) and/or a terminal constraint set** — Terminal-cost and terminal-set ingredients make the finite-horizon problem account for the future and guarantee stability.
