# Lecture 3 — Combining observer and controller: output feedback

You have a controller that needs the full state (Week 7) and an observer that estimates it (this week). Combine them: feed the *estimate* into the controller. The remarkable **separation principle** says you can design the two independently and the combination just works.

## Output-feedback control

You can't measure `x`, so you can't compute `u = −Kx`. Instead, estimate `x̂` with the observer and use *that*:

```
u = −K·x̂           # feed back the estimate, not the true state
```

The observer runs alongside, consuming `u` and `y` and producing `x̂`; the controller consumes `x̂` and produces `u`. Together they form an **output-feedback controller** — it needs only the measured output `y`, not the full state. This is what makes state-feedback control usable on real, partially-sensed systems.

```mermaid
flowchart LR
  CTRL["Controller u = negative K x-hat"] --> PLANT["Plant"]
  PLANT --> Y["Measured output y"]
  Y --> OBS["Observer estimates x-hat"]
  CTRL --> OBS
  OBS --> CTRL
```
*Output feedback closes the loop through the plant using only the measured output y; the observer and controller pass x-hat and u between them.*

## The separation principle

Here's the elegant part. Write the combined system's dynamics in terms of the true state `x` and the estimation error `e = x − x̂`. The closed-loop eigenvalues turn out to be **exactly the union** of:
- the controller poles (eigenvalues of `A − BK`), and
- the observer poles (eigenvalues of `A − LC`).

They don't interact. So you can **design K and L completely separately** — pick controller poles for the response you want, pick observer poles for fast estimation — and the combined system has both sets, guaranteed stable if each is. That's the separation principle, and it's why estimation and control are taught (and built) as separate modules that snap together.

```python
# design independently, then combine
K = place_poles(A, B, controller_poles).gain_matrix
L = place_poles(A.T, C.T, observer_poles).gain_matrix.T
# closed-loop eigenvalues = controller_poles ∪ observer_poles (they separate)
```

## LQG: the optimal combination

Combine the *optimal* controller (LQR) with the *optimal* observer (Kalman filter) and you get **LQG** — Linear Quadratic Gaussian control. It's the optimal output-feedback controller for a linear system with Gaussian noise: LQR handles the control cost, the Kalman filter handles the estimation, and separation lets you design them independently. LQG is a genuine workhorse of aerospace and industrial control.

## The honest caveats

Separation is exact only for the *linear, known-model* case. In reality:
- **Observer lag costs you.** The estimate isn't instantaneous, so the real closed loop is a little slower and less robust than the state-feedback ideal. This is why you make the observer faster than the controller.
- **Model error breaks the guarantee.** Separation assumes the observer's model matches the plant. When it doesn't, the neat pole-splitting degrades — verify robustness by simulating with a perturbed plant.
- **LQG can have poor robustness margins** (the famous "LQG has no guaranteed margins" result), unlike LQR alone. Tools like loop-transfer recovery exist to fix it — beyond this course, but know the caveat.

## The full picture

You now have every piece of linear control: model (W1), feedback (W2), the response language (W4), state space (W5), the feasibility tests (W6), optimal control (W7), and optimal estimation (W8). Output feedback via observer + controller is the assembly of all of it — the architecture running in most real control systems on Earth.

**Takeaway:** feed the observer's estimate into the state-feedback controller: u = −Kx̂. The separation principle says the closed-loop poles are just the controller poles plus the observer poles, so you design K and L independently. LQR + Kalman = LQG, the optimal output-feedback controller. Verify robustness — separation is exact only for a perfect linear model.
