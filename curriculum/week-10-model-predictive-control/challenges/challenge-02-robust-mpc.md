# Challenge 2 — MPC under model error and disturbance

MPC optimizes against its *model*. Test what happens when the model is wrong.

1. Give your MPC a model that differs from the true plant (20–30% parameter error) and add an unmeasured disturbance. Show the nominal MPC developing a steady-state tracking error (its model-based prediction is biased).
2. **Fix it** with one of: (a) an integral/disturbance-estimation augmentation (estimate the constant disturbance and feed it into the prediction), or (b) re-tuning to be less aggressive. Show the steady-state error removed.
3. Push the model error until the MPC violates a constraint it thought it was respecting (because its prediction was wrong) and discuss the danger of trusting predictions from a bad model.
4. Write up: how does MPC's model-dependence compare to PID's model-freedom as a robustness consideration?

**Deliverable:** demonstrations of MPC's model-error sensitivity and a fix for the steady-state offset, with your robustness analysis. Honest MPC knows its predictions are only as good as its model.
