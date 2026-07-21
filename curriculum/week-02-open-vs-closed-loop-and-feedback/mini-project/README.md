# Mini-Project — Open Loop vs. Closed Loop, Head to Head

## Brief

Put open-loop and closed-loop control side by side on the same plant and prove, with plots, exactly what feedback buys and what it costs. This is the conceptual pivot of the whole course — from describing systems to commanding them.

## Requirements

1. **Plant:** your Week-1 mass-spring-damper, with an optional constant disturbance force and optional measurement noise you can switch on.
2. **Open-loop controller:** a constant `u = k·r` that should hold the setpoint under a perfect model. Show it working, then failing under a 30% stiffness error and under a disturbance.
3. **Closed-loop controller:** proportional feedback `u = Kp·(r − y)`. Show it tracking the reference and rejecting the *same* disturbance and model error the open loop couldn't.
4. **Quantify:** a table of steady-state error vs. `Kp ∈ {1, 5, 20}`, showing error shrinks but never reaches zero (motivating integral control next week).
5. **Instability demo:** with a small measurement delay, find and show a `Kp` at which the closed loop oscillates with growing amplitude. One plot of stable vs. unstable.
6. **Write-up:** a markdown cell stating, in your own words, what feedback corrected and what it cost (noise, stability limit).

## Stretch

- Add measurement noise and quantify how control-signal jitter grows with `Kp` (from Challenge 2).
- Try a reference that *changes* over time (a square wave) and compare open vs. closed tracking.

## What you're proving

You understand feedback as an engineer, not a slogan: you can show what it fixes (disturbance, drift, model error), what it costs (noise, possible instability), and that "more gain" is a trade, not a free win. Every controller after this is a smarter way to close this same loop.
