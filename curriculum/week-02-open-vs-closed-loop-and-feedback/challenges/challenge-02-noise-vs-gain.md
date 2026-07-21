# Challenge 2 — The gain you want vs. the gain you can afford

Feedback amplifies both correction and noise. Quantify that trade.

1. Take your closed-loop mass-spring-damper. Add realistic **measurement noise**: the controller sees `y = x₁ + noise`, where noise is small Gaussian jitter each step.
2. For increasing `Kp`, measure two things: how fast the system responds (rise time or settling time) *and* how much the control signal `u` jitters (its standard deviation). Tabulate both versus `Kp`.
3. You now have the core trade: higher `Kp` = faster response but noisier, more aggressive actuator. Plot response speed and control jitter against `Kp` on twin axes.
4. Recommend a `Kp` for a scenario where the actuator is expensive to wear out (so jitter is costly), and a different one where speed is critical. Justify each.

**Deliverable:** the trade-off plot and two justified gain recommendations. Real control design is choosing a point on this curve — there is no free lunch, only an informed choice.
