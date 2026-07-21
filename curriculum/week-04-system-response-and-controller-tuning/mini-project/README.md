# Mini-Project — From Specification to Verified Gains

## Brief

Close the loop between poles, metrics, and gains. Given a specification, you'll design a controller *analytically* — placing the closed-loop poles — and prove by simulation that it does what you designed it to. This replaces trial-and-error tuning with intent.

## Requirements

1. **Model and poles:** form `G(s) = 1/(m·s² + b·s + k)`, compute and plot its open-loop poles, and report ωn and ζ.
2. **Metric prediction:** implement the ζ/ωn formulas for percent overshoot, settling time, and peak time; verify them against a simulated open-loop step response (predicted-vs-measured table).
3. **Specification:** state a target — e.g. overshoot ≤ 5% (so ζ ≥ 0.7) and settling time ≤ 2 s (so ζωn ≥ 2).
4. **Design:** choose target poles meeting the spec, then solve for `Kp` and `Kd` by matching the closed-loop characteristic polynomial `m·s² + (b+Kd)·s + (k+Kp)` to the desired `s² + 2ζωn·s + ωn²`.
5. **Verify:** simulate the closed loop, measure actual overshoot and settling time, and confirm the spec is met. If not, diagnose why.
6. **Write-up:** explain, in poles, why raising Kp sped the system and dropped its damping, and why Kd restored damping.

## Stretch

- Add an integral term for zero steady-state error and discuss how the third pole it introduces affects the design.
- Include the actuator-effort trade-off from Challenge 2: report peak |u| for your design.

## What you're proving

You can design a controller from a specification using the pole/damping/metric language — the foundation of every model-based method to come. Tuning is no longer guessing; it's placing poles on purpose and proving you did.
