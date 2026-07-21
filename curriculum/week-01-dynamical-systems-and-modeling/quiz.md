# Week 1 — Quiz

Ten questions. Answers and reasoning at the bottom — try each before you scroll.

**1. The 'state' of a dynamic system is best defined as:**

- A. The smallest set of variables that, with future inputs, determines future behavior
- B. The control input
- C. Its current output only
- D. The list of its parameters

**2. A second-order differential equation is converted to state form by:**

- A. Taking its Laplace transform
- B. Setting all derivatives to zero
- C. Differentiating it twice more
- D. Introducing extra states for the value and its lower derivatives

**3. Forward Euler updates the state using the rule:**

- A. x(t+dt) = x(t) · f(x, u)
- B. x(t+dt) = f(x, u) / dt
- C. x(t+dt) = x(t) + dt · f(x, u)
- D. x(t+dt) = x(t) − dt · x(t)

**4. If forward Euler makes an undamped oscillator gain energy over time, the cause is:**

- A. A bug in the physics
- B. The wrong initial condition
- C. Too much damping
- D. Numerical error from too large a step size

**5. For the mass-spring-damper m·ẍ = u − b·ẋ − k·x, the equilibrium under a constant force u is at position:**

- A. x = 0
- B. x = u/m
- C. x = u/k
- D. x = u/b

**6. Which of these systems is nonlinear?**

- A. An RLC circuit
- B. A resistor with v = i·R
- C. A mass-spring-damper
- D. A pendulum with θ̈ = −(g/ℓ)·sin(θ)

**7. The plant, in control terminology, is:**

- A. The physical system being controlled
- B. The measurement noise
- C. The reference signal
- D. The controller you design

**8. Why build a hand-written Euler integrator before using solve_ivp?**

- A. To understand integration so the simulation is never a black box
- B. To avoid installing SciPy
- C. Euler is always more accurate
- D. solve_ivp cannot handle nonlinear systems

**9. A good physics sanity check on a damped system's simulation is:**

- A. Position should be constant
- B. Velocity should equal position
- C. Energy should grow
- D. Total energy should only decrease

**10. Why must modeling precede controller design?**

- A. Models are required by SciPy
- B. Controllers are models
- C. A controller is a prediction about the plant's response, which requires a model
- D. You cannot plot without a model

---

## Answer key

1. **A. The smallest set of variables that, with future inputs, determines future behavior** — State is the system's minimal memory: for a mass-spring you need position and velocity, not just position.
2. **D. Introducing extra states for the value and its lower derivatives** — An n-th order equation becomes n first-order equations by stacking value and derivatives into the state vector.
3. **C. x(t+dt) = x(t) + dt · f(x, u)** — New state = old state + slope times a small time step; that is the definition of forward Euler.
4. **D. Numerical error from too large a step size** — Euler assumes constant slope across the step; with a large dt on an oscillator this injects spurious energy.
5. **C. x = u/k** — At equilibrium ẍ = ẋ = 0, so u = k·x, giving x = u/k.
6. **D. A pendulum with θ̈ = −(g/ℓ)·sin(θ)** — The sin(θ) term makes the pendulum nonlinear; the others are linear in their states.
7. **A. The physical system being controlled** — The plant is the thing obeying physics that you are trying to make behave.
8. **A. To understand integration so the simulation is never a black box** — The course principle is to build the idea once by hand, then use the robust library tool for real work.
9. **D. Total energy should only decrease** — With damping, mechanical energy is dissipated, so it must be non-increasing; growth signals an integrator error.
10. **C. A controller is a prediction about the plant's response, which requires a model** — You cannot decide how to push a system until you can predict how it responds, and that prediction is the model.
