# Challenge 2 — Compensate for a known delay

Delay erodes stability, but a *known* delay can be compensated. Try it.

1. Build a plant with a significant known delay (computational plus actuator, a few samples). Show that a controller tuned ignoring the delay has poor margin or is unstable.
2. Implement a **delay compensation** approach: either extend the state-space model to include the delay as extra states (delay states) and design on the augmented model, or implement a **Smith predictor** (predict the delayed output with the model so the controller acts on the prediction).
3. Show the compensated controller recovering the performance the naive one lost.
4. Discuss the catch: delay compensation relies on knowing the delay and the model accurately — what happens if the assumed delay is wrong?

**Deliverable:** the naive-vs-compensated comparison and your analysis of the compensation's model-dependence. Handling delay honestly is a core embedded-control skill.
