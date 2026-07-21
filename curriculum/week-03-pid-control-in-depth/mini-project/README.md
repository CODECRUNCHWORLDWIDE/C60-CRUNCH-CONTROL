# Mini-Project — A Field-Ready PID Controller

## Brief

Build a PID controller you would actually trust on hardware: correct three-term structure, tuned to a real specification, and hardened against the three practical traps. This controller becomes a baseline you'll compare every later method against.

## Requirements

1. **PID class:** P, I, and D terms; anti-windup (integration paused or clamped under actuator saturation); derivative-on-measurement (no reference kick); optional low-pass filter on the derivative.
2. **Plant:** the mass-spring-damper with an actuator limit (`clip(u, u_min, u_max)`) and optional measurement noise.
3. **Specification:** meet stated targets for rise time, percent overshoot, steady-state error, and settling time on a unit step. Include the metric-computing helper functions.
4. **Tuning log:** document the gains you chose and the reasoning behind each adjustment.
5. **Robustness demos:** (a) a large setpoint step that saturates the actuator, showing anti-windup prevents overshoot; (b) a reference step showing derivative-on-measurement eliminates the kick; (c) if you add noise, the filtered derivative keeping the command smooth.
6. **Write-up:** which terms you actually needed (P, PI, PD, or full PID) and why, for this plant.

## Stretch

- Add a disturbance step midway and show the integral term rejecting it to zero steady-state error.
- Compare your hand tuning to a Ziegler–Nichols starting point (Challenge 1).

## What you're proving

You can build, tune, and harden the most widely deployed controller in the world — and explain every term and every fix. When you meet LQR and MPC later, you'll know exactly what they buy over a well-tuned PID, because you'll have a real one to compare against.
