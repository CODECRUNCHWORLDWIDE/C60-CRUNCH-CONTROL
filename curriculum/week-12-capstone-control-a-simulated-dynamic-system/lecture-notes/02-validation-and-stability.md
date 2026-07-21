# Lecture 2 — Validating honestly and proving stability

A controller that meets its spec in the *one* simulation you tuned it on is not validated — it's fitted. Honest validation is the heart of the capstone and the discipline that separates control engineering from control demos. This lecture is how you prove your controller works, not just that it worked once.

## The cardinal rule: validate on what you didn't tune

Tune on one scenario; validate on *others* the controller has never seen. Specifically:

- **Disturbances it wasn't tuned against:** a different wind profile, a larger load step, a bump at a different time. If it only rejects the disturbance you tuned on, it's overfit to that disturbance.
- **Measurement noise:** add realistic sensor noise (if you didn't tune with it) and confirm the loop stays stable and the actuator doesn't thrash.
- **Model error:** validate on a plant whose parameters differ from your design model (±20–30% mass, stiffness, delay). A controller that only works on its nominal model is fragile — real plants are never exactly the model.
- **Actuator saturation:** confirm the real actuator limit is respected and the loop behaves (anti-windup, or MPC's constraints) when it saturates.
- **Initial conditions across the envelope:** not just the one start you tuned from.

```mermaid
flowchart TD
  A["Tune on one scenario"] --> B["Controller candidate"]
  B --> C["Validate: unseen disturbances"]
  B --> D["Validate: sensor noise"]
  B --> E["Validate: model error"]
  B --> F["Validate: actuator saturation"]
  B --> G["Validate: initial condition spread"]
  C --> H["Documented operating envelope"]
  D --> H
  E --> H
  F --> H
  G --> H
```
*Tuning on one case, then proving the controller on cases it never saw.*

## Prove stability, don't assert it

"It settled in my simulation" is evidence, not proof. Back it with the tools you built:

- **Poles / eigenvalues:** show the closed-loop poles (continuous in the left half-plane, or discrete inside the unit circle). For an observer-based design, show both controller and observer poles.
- **Margins:** where applicable, report gain and phase margins — how much gain or delay the loop tolerates before instability. A design with tiny margins is a design one surprise from failing.
- **Nonlinear reach:** if your plant is nonlinear, state the region where your linear design is valid (Week 9), or give a Lyapunov argument for a larger region. Report the *envelope*, not a single lucky trajectory.

## Quantify against the spec

For every number in your specification, produce the measured value from validation and show it meets (or misses) the target. A table of spec-vs-achieved, across multiple validation scenarios, is the core evidence. If you miss a spec, say so and analyze why — an honestly-analyzed miss beats a hidden one.

## Name the failure modes

Every controller fails somewhere. Find and state your envelope's edges: the largest disturbance it rejects, the tilt beyond which the pendulum falls, the model error past which it goes unstable, the fastest setpoint change it tracks. This isn't admitting weakness — it's the operating envelope, the single most useful thing you can hand the next engineer. A control system whose limits are documented is trustworthy; one whose limits are unknown is a hazard, per this course's first ethic.

## The stress test mindset

Actively try to *break* your controller. Push disturbances up until it fails. Increase model error until poles cross the boundary. Slow the sample rate until it destabilizes. Each breaking point is a documented edge of the envelope. Engineers who stress their own designs ship trustworthy ones; those who only run the happy path ship surprises.

**Takeaway:** validate on disturbances, noise, model error, saturation, and initial conditions you did *not* tune against. Prove stability with poles and margins, not assertion. Produce a spec-vs-achieved table across scenarios. Actively stress-test to find and document the operating envelope and failure modes — a controller with known limits is trustworthy; one without is dangerous.
