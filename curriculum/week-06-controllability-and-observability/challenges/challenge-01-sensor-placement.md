# Challenge 1 — Where should the one sensor go?

You have a multi-state system and budget for only one sensor. Its placement decides observability.

1. Take the coupled two-mass system (4 states) from Week 5. For each candidate single measurement (position of mass 1, position of mass 2, velocity of mass 1, velocity of mass 2), test observability.
2. Find which single sensors make the whole system observable and which don't. Explain structurally why some work and some fail (hint: symmetry — measuring a symmetric combination may hide the antisymmetric mode).
3. Among the observable choices, compare **conditioning** of the observability matrix — some sensors observe the hidden states strongly, others barely.
4. Recommend the best single-sensor placement and defend it.

**Deliverable:** the observability results per sensor, the conditioning comparison, and your recommendation. Sensor placement is a real, high-stakes design decision — this is how you reason about it.
