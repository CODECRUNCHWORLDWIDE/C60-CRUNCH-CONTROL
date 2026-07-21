# Week 4 — Quiz

Ten questions. Answer key below.

**1. A linear system is stable if and only if:**

- A. All its zeros are negative
- B. It has no imaginary poles
- C. Its DC gain is 1
- D. All its poles have negative real parts (lie in the left half-plane)

**2. The imaginary part of a pole determines:**

- A. The decay rate
- B. The oscillation frequency of that response component
- C. The steady-state error
- D. The DC gain

**3. Percent overshoot of a second-order step response depends on:**

- A. The damping ratio ζ only
- B. ωn only
- C. The sample time
- D. The DC gain

**4. Settling time (2%) is approximately:**

- A. π/ωn
- B. 1/ζ
- C. ζ·ωn
- D. 4/(ζ·ωn)

**5. A critically damped system (ζ = 1) gives:**

- A. Maximum overshoot
- B. Sustained oscillation
- C. The fastest response with no overshoot
- D. An unstable response

**6. For the mass-spring-damper, ωn and ζ are:**

- A. ωn = √(k/m), ζ = b/(2√(km))
- B. ωn = m/k, ζ = k/b
- C. ωn = b, ζ = m
- D. ωn = k/m, ζ = b

**7. Increasing proportional gain Kp on the spring, with no derivative term, tends to:**

- A. Decrease ωn
- B. Increase ωn (faster) but decrease ζ (more overshoot)
- C. Increase damping
- D. Leave the poles unchanged

**8. Derivative gain Kd affects the characteristic polynomial by:**

- A. Adding to the constant term
- B. Removing a pole
- C. Changing the numerator only
- D. Adding to the s coefficient, increasing damping

**9. Designing gains by matching m·s²+(b+Kd)·s+(k+Kp) to s²+2ζωn·s+ωn² is:**

- A. Impossible
- B. Pole placement: choosing where the closed-loop poles go and solving for gains
- C. The same as open-loop control
- D. Only valid for unstable plants

**10. A far-left extra pole (much faster than the dominant pair) can often be:**

- A. Ignored, because its fast response barely affects the dominant behavior
- B. The main driver of overshoot
- C. Removed from the plant physically
- D. Treated as unstable

---

## Answer key

1. **D. All its poles have negative real parts (lie in the left half-plane)** — Each pole contributes e^(σt); stability requires every σ < 0, i.e. all poles in the left half-plane.
2. **B. The oscillation frequency of that response component** — A pole σ + jω gives e^(σt) times oscillation at frequency ω; nonzero ω means the response rings.
3. **A. The damping ratio ζ only** — PO = 100·exp(−ζπ/√(1−ζ²)) is a function of ζ alone; ωn sets timing, not overshoot magnitude.
4. **D. 4/(ζ·ωn)** — ts ≈ 4/(ζωn); it's governed by the real part of the poles, σ = ζωn, the decay rate.
5. **C. The fastest response with no overshoot** — ζ = 1 is the boundary: it reaches the setpoint as fast as possible without overshooting.
6. **A. ωn = √(k/m), ζ = b/(2√(km))** — Matching m·s²+b·s+k to the canonical form gives these standard expressions.
7. **B. Increase ωn (faster) but decrease ζ (more overshoot)** — Kp adds to the constant term, raising ωn while leaving the s-coefficient fixed, so ζ falls.
8. **D. Adding to the s coefficient, increasing damping** — Kd·ẋ adds to the b·s term, so it directly increases the damping ratio.
9. **B. Pole placement: choosing where the closed-loop poles go and solving for gains** — You specify target poles via ζ and ωn, then solve the coefficient equations for the gains.
10. **A. Ignored, because its fast response barely affects the dominant behavior** — The dominant-pole approximation: poles 5–10× further left decay so fast they contribute little to the overall response.
