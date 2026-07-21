# Challenge 1 — When is a system 'really' second order?

Real plants have many poles, but often two dominate. Investigate the **dominant pole** approximation.

1. Build a third-order system (e.g. cascade the spring with a fast first-order actuator lag `1/(τs+1)` with small `τ`). It has three poles.
2. Show that when the extra pole is far to the left (fast, `τ` small), the response looks almost exactly like the second-order system — the far pole barely matters.
3. Now make the extra pole slow (large `τ`, close to the others) and show the second-order approximation breaks down.
4. State a rule of thumb: how far left must a pole be to be safely ignored? (Common answer: 5–10× the real part of the dominant poles.)

**Deliverable:** plots showing the approximation holding and breaking, plus your rule of thumb with justification. Dominant-pole reasoning is how engineers simplify complex plants — used with judgment.
