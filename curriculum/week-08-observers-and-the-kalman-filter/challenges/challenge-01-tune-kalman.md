# Challenge 1 — Tune a Kalman filter for a real trade-off

The Kalman filter's Q and R encode real trust in model vs. sensor. Explore the trade honestly.

1. Take a plant with both a genuinely noisy sensor and a genuinely imperfect model (add an unmodeled disturbance the filter's model doesn't know about).
2. Sweep the ratio Q/R across several orders of magnitude. For each, measure the estimate's tracking error and its smoothness (variance of the estimate).
3. Show the trade: too much trust in the sensor (small R relative to Q) makes a jittery estimate; too much trust in the model (large R) makes a smooth but *laggy* estimate that misses the unmodeled disturbance.
4. Find and defend a Q/R that best balances tracking the disturbance against rejecting sensor noise.

**Deliverable:** the Q/R sweep with the trade-off quantified, and your defended choice. Real filter tuning is exactly this negotiation — there is no single correct answer, only an informed one.
