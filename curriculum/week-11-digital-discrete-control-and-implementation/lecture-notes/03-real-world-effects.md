# Lecture 3 — Delay, quantization, and finite word length

A controller can be perfect in floating-point simulation and fail on hardware because of effects the simulation ignored: the computation takes *time*, the sensor and actuator have *finite resolution*, and the processor has *finite precision*. This lecture is the reality check that makes your code trustworthy on real silicon — directly serving the course's 'prove it before you ship' ethic.

## Computational delay

Sampling, computing, and updating the actuator takes real time. If the computation of `u[k]` isn't ready until partway through the period, the actuator update is *delayed* — often modeled as one full sample of delay (compute this period, apply next period). Delay erodes stability margin (Week 2's lesson), so this is not cosmetic:

- Model it: add a one-step input delay to your discrete plant and re-check the unit-circle poles.
- Mitigate it: keep the computation short (a reason MPC is hard on fast, cheap hardware), or explicitly compensate for the known delay in the design (e.g. a Smith predictor, or including the delay state in the model).

```mermaid
sequenceDiagram
  participant Sensor
  participant Controller
  participant Actuator
  Note over Sensor,Actuator: Period k
  Sensor->>Controller: y of k
  Note over Controller: compute u of k during period k
  Note over Sensor,Actuator: Period k plus 1
  Controller->>Actuator: apply u of k
  Sensor->>Controller: y of k plus 1
```
*A one-step computational delay: u of k is computed during period k but only reaches the actuator in period k plus 1.*

## Quantization

Real sensors and actuators have **finite resolution**. A 12-bit ADC splits its range into 4096 levels; the measured `y` is *rounded* to the nearest level. Similarly the actuator command is quantized. This rounding is a small nonlinear error injected into the loop:

- It acts like a **noise** floor — the controller can't resolve state finer than one quantization level, so it may **limit-cycle** (hunt) around the setpoint by a few least-significant bits.
- Coarser quantization (fewer bits) means a larger dead-band and more hunting. High gains amplify quantization noise just as they amplify sensor noise.

Simulate it by rounding `y` and `u` to a finite resolution and observe the small persistent jitter or limit cycle it causes.

## Finite word length

The processor stores numbers with **finite precision**. On a floating-point CPU this is usually negligible, but on a fixed-point microcontroller (common in cheap embedded control) it matters:

- **Coefficient rounding:** your carefully computed gains get rounded when stored, shifting the poles slightly — occasionally enough to destabilize a marginally stable design.
- **Accumulation error:** the integral term accumulates rounding error over time; on fixed-point it can drift or overflow. Anti-windup and careful scaling matter more here.
- **Overflow:** fixed-point arithmetic wraps around on overflow (catastrophic — a large positive number becomes negative). You must scale variables to their ranges and saturate deliberately.

## Integer and fixed-point implementation

Deploying to a microcontroller often means **fixed-point** arithmetic (no FPU). The controller math is the same, but every variable needs a chosen scale (how many bits are the fractional part), and every operation must be checked for overflow. This is meticulous engineering — and it's why a control design isn't 'done' until it runs correctly in the target's actual number format.

## The implementation checklist

Before trusting a digital controller on hardware:
- Sample rate ≥ 10–30× the bandwidth, with anti-aliasing filtering.
- Discrete closed-loop poles verified inside the unit circle, *including* the modeled computational delay.
- Quantization simulated; hunting/limit-cycle amplitude acceptable.
- Anti-windup present; integral scaled against overflow.
- Behavior validated in the target number format (fixed vs. floating point), not just float64.

## The honest close

Every controller in this course was designed in an idealized continuous or floating-point world. Real deployment lives in samples, delays, and finite bits — and a controller that ignores them is not validated, only simulated. Bridging that gap, carefully and skeptically, is the last technical skill before the capstone.

**Takeaway:** real digital control must account for computational delay (erodes margin — model and compensate it), quantization (finite ADC/DAC resolution — causes hunting and a noise floor), and finite word length (coefficient rounding, accumulation, and overflow — critical on fixed-point). Verify the loop in the target's actual number format with these effects modeled, not just in idealized float.
