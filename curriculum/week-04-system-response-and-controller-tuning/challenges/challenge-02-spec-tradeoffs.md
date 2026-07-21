# Challenge 2 — You can't have everything

Specifications often conflict. Explore the frontier.

1. Take the closed-loop spring and try to simultaneously achieve very fast rise time *and* very low overshoot *and* low control effort. Show that pushing one hurts another.
2. Specifically: to get faster (higher ωn) you need higher gains, which means larger `u` (more actuator effort) and, if you don't also raise damping, more overshoot.
3. Produce a plot or table mapping the trade: for several ωn targets at fixed ζ, record rise time, overshoot, and peak control effort `max|u|`.
4. Given an actuator limited to `|u| ≤ u_max`, what's the fastest response you can achieve without saturating? Find it.

**Deliverable:** the trade-off analysis and the actuator-limited fastest design. Real specs are negotiations against physics — this is that negotiation, made concrete.
