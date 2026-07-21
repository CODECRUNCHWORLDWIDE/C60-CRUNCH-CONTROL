# Lecture 3 — Shipping a control project others can trust

A control design that only you can run and only you understand isn't finished. The capstone's final skill is packaging your work so someone else can clone it, reproduce your results, understand your choices, and trust your claims. This is what turns a project into a portfolio piece and, eventually, a system people rely on.

## A reproducible repository

Someone should be able to clone your repo and reproduce your headline result with minimal friction:
- **Pinned dependencies** (`requirements.txt` with versions) so it runs the same on another machine.
- **Clear entry points:** a script or notebook that runs the simulation and regenerates the key plots. `python simulate.py` should just work.
- **Saved artifacts:** the plant model, the controller gains/design, and the validation results, organized and named.
- **The code that made every figure** — no orphan plots whose generating code is lost.

## A README that leads with results and limits

Your README is the first thing a reader sees. Lead with what matters:
1. **What it is** — the plant, the goal, the controller in one paragraph.
2. **The result** — the spec, and a plot or table showing it's met. Front and center.
3. **The limitations** — the operating envelope and failure modes, stated plainly. A reader trusts a project that names its own limits far more than one that claims perfection.
4. **How to reproduce** — the commands to run it.
5. **The design reasoning** — why this controller, why these gains/weights, what you tried.

```mermaid
flowchart TD
  A["What it is"] --> B["The result"]
  B --> C["The limitations"]
  C --> D["How to reproduce"]
  D --> E["The design reasoning"]
```
*The order a trustworthy README leads with: results and limits before recipe.*

## A control 'design report' (the model-card analog)

Borrow the discipline of a model card from ML: a short document stating the controller's **intended operating conditions**, the **assumptions** (model, noise, delay), the **validated envelope**, the **known failure modes**, and **what would need to change** to extend it. Anyone deploying your controller needs exactly this to use it safely. On a real system, this document is a safety artifact — control code that moves physical things without a documented envelope is negligent.

## Be able to defend every choice

Prepare to answer the questions a reviewer *will* ask: Why this controller and not a simpler one? How do you know it's stable — show the poles. Where does it fail? What happens under model error? Why these Q/R (or these gains)? How would it behave on real hardware (sampling, delay, quantization)? Being able to *defend* your design — not just present it — is what demonstrates you understand it. A crisp two-paragraph defense anticipating the toughest critique is worth writing.

## The honesty that underwrites it all

Control moves real things, so the ethics run through the whole deliverable: don't claim stability you haven't shown, don't hide the failure modes, don't validate only on the happy path, and respect the actuator and the human by designing for the limit and the safe failure. A capstone that meets a slightly weaker spec but is honestly validated and clearly bounded is worth more than one claiming a stronger spec you can't back — because someone might actually build the honest one.

## What you've built

Twelve weeks ago you asked what a differential equation had to do with a moving thing. Now you can take a dynamic system from a physical model, through feasibility analysis, controller design, optimal and predictive methods, state estimation, nonlinear handling, and digital implementation, to a validated, documented, trustworthy control solution — and defend every choice in it. That is a control engineer.

**Takeaway:** ship a reproducible repo (pinned deps, clear entry points, saved artifacts), a README that leads with results *and* limitations, and a design report documenting the operating envelope and failure modes. Be able to defend every choice with evidence. Honesty about stability and limits isn't optional garnish — it's the core of trustworthy control.
