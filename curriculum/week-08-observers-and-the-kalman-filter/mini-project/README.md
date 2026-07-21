# Mini-Project — Output-Feedback Control of a Partially Sensed Plant

## Brief

Control a plant you can only partially measure — the realistic case. You'll estimate the hidden state, fuse a noisy sensor optimally, and feed the estimate into your Week-7 controller, assembling the full output-feedback architecture that runs most real systems.

## Requirements

1. **Plant:** a system whose full state you cannot directly measure (e.g. the inverted pendulum measuring only positions/angles, not velocities; or the mass-spring measuring position only). Confirm observability.
2. **Luenberger observer:** design `L` by placing the error-dynamics poles (of A − LC) faster than your controller. Start from a wrong initial guess and show the estimation error decaying to zero.
3. **Kalman filter:** add realistic measurement noise, characterize it to set R, tune Q, and implement the predict-update cycle. Show the filter beating a fixed-gain observer on the noisy signal.
4. **Output feedback:** combine your estimator with a state-feedback controller (LQR or pole placement): `u = −Kx̂`. Stabilize (or track with) the plant using *only* measured outputs.
5. **Separation verification:** confirm numerically that the combined closed-loop eigenvalues equal the union of the controller and observer poles.
6. **Robustness check:** perturb the plant model 20% from the observer's model and report how the output-feedback loop degrades.

## Stretch

- Assemble a full LQG controller (LQR + Kalman) and compare it to the pole-placement + Luenberger version.
- Add innovation gating to reject sensor outliers (Challenge 2) and show it protecting the estimate.

## What you're proving

You can control what you can only partially see — the universal real-world condition. You understand estimation as the dual of control, you can fuse a noisy sensor optimally, and you can assemble the observer-plus-controller architecture that, thanks to the separation principle, snaps together from independently designed parts. This is complete linear control.
