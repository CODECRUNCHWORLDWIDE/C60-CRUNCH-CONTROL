# C60 · Crunch Control — Syllabus

> A free, open-source 12-week course that builds control systems from the differential equation up — modeling, feedback, PID, state-space, LQR, Kalman filtering, and MPC — every controller simulated by hand in Python before you trust it on anything that moves.

**School:** Autonomous Systems · **Level:** Intermediate · **Duration:** ~288 hours over 12 weeks

## Prerequisites

- Comfortable Python: functions, NumPy arrays, plotting with matplotlib. ([C1 Crunch Convos](../C1-Code-Crunch-Convos/) or equivalent.)
- High-school calculus and a willingness to meet linear algebra halfway — we teach the derivatives, matrices, and eigenvalues you need, but you should not fear the word "eigenvalue".
- A machine with 4 GB RAM and Python 3.11+. No hardware, GPU, or lab is required; every plant is simulated.
- Helpful, not required: [C5 Crunch AI & Data Science](../C5-CRUNCH-AI-DATA-SCIENCE/) for signals and numerical intuition.

## Grading & completion

You complete C60 · Crunch Control by finishing the twelve weekly mini-projects and
the Week 12 capstone. There is no proctored exam; the quizzes are for you. Each
week's mini-project has a **Definition of Done** — meet it before moving on.

## Weekly plan

| # | Week | Core objectives |
|---|------|-----------------|
| 1 | Week 1 — Dynamical systems & modeling | **Derive** a differential equation for a mass-spring-damper and an RC/RL circuit from first principles., **Convert** a second-order equation into first-order state form `ẋ = f(x, u)` and explain why solvers want it that way., **Integrate** a system numerically with forward Euler by hand, then with `scipy.integrate.solve_ivp`, and compare them. |
| 2 | Week 2 — Open vs closed loop & feedback | **Build** an open-loop controller and show exactly where it fails: disturbance, model error, and drift., **Build** a closed-loop (feedback) controller for the same plant and show it correcting those same failures., **Explain** the error signal `e = r − y` and how proportional feedback `u = K·e` acts on it. |
| 3 | Week 3 — PID control in depth | **Implement** a discrete-time PID controller from scratch and explain each line., **Describe** physically what the P, I, and D terms each contribute, and the failure each one addresses., **Tune** a PID controller by hand to meet a specification on rise time, overshoot, and steady-state error. |
| 4 | Week 4 — System response & controller tuning | **Compute** a transfer function from a differential equation and find its poles., **Predict** stability, speed, and overshoot from pole locations in the complex plane — before simulating., **Quantify** a step response with rise time, peak time, percent overshoot, settling time, and steady-state error. |
| 5 | Week 5 — State-space representation | **Write** a linear system in state-space form ẋ = Ax + Bu, y = Cx + Du, and identify each matrix's role., **Convert** between a differential equation, a transfer function, and a state-space model., **Simulate** a state-space system with matrix operations and with scipy.signal. |
| 6 | Week 6 — Controllability & observability | **Define** controllability and observability precisely, and explain their practical stakes., **Build** the controllability matrix and test controllability by its rank., **Build** the observability matrix and test observability by its rank. |
| 7 | Week 7 — Pole placement & LQR | **Design** a full-state-feedback controller u = −Kx and form the closed-loop matrix A − BK., **Place** the closed-loop poles at chosen locations for a controllable system (by hand and with scipy)., **Formulate** the LQR problem: the quadratic cost with weighting matrices Q and R. |
| 8 | Week 8 — Observers & the Kalman filter | **Build** a Luenberger observer that estimates the full state from measured outputs and a model., **Place** the observer's error-dynamics poles, using the duality with controller pole placement., **Explain** the Kalman filter as the optimal observer under Gaussian process and measurement noise. |
| 9 | Week 9 — Nonlinear control basics | **Find** the equilibria of a nonlinear system and classify their local stability via the Jacobian., **Linearize** a nonlinear system about an operating point and quantify the region where the approximation holds., **Apply** a Lyapunov function to prove stability without solving the differential equations. |
| 10 | Week 10 — Model predictive control (MPC) | **Formulate** the MPC optimization: predict over a horizon, minimize a cost, subject to dynamics and constraints., **Explain** the receding-horizon idea — optimize a sequence, apply the first move, repeat — and why it works., **Solve** the MPC quadratic program each step with a numerical optimizer, and apply it in closed loop. |
| 11 | Week 11 — Digital/discrete control & implementation | **Discretize** a continuous plant and controller, and explain the zero-order-hold sampling model., **Choose** a sample rate using the plant's dynamics and the Nyquist limit, and see what too-slow sampling does., **Analyze** discrete-time stability via poles inside the unit circle (the z-plane analog of the left half-plane). |
| 12 | Week 12 — Capstone: control a simulated dynamic system | **Frame** a control problem: a plant, a specification with numbers, and the disturbances and limits it must handle., **Design** an appropriate controller (PID, LQR, observer-based, or MPC) and justify the choice against the plant., **Tune** it to meet the specification, documenting the reasoning behind every gain and weight. |

## Capstone

In Week 12 you take one simulated dynamic system of your choice — an inverted pendulum on a cart, a quadrotor's altitude and attitude, a DC motor, a heating loop, or a two-tank level system — and design a complete control solution: model it, choose and justify a controller (PID, LQR, observer-based, or MPC), tune it against a design specification, then validate it honestly on a plant with disturbances, noise, and actuator limits it was not tuned against. The deliverable is a repo someone else can clone, run, and trust — with plots that prove the specification is met and a written account of where the controller would fail.

---

_Part of [Code Crunch Worldwide](https://github.com/CODECRUNCHWORLDWIDE)._
