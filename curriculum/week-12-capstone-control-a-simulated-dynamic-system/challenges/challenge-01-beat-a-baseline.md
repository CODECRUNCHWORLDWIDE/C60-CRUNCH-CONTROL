# Challenge 1 — Beat a baseline, provably

The capstone's bar: your controller should beat a documented baseline, and you should *prove* the win is real, not luck.

1. Implement a simple **baseline** controller for your plant — usually a hand-tuned PID or a bang-bang controller. Measure its performance against your spec.
2. Show your main controller (LQR, MPC, observer-based) beating the baseline on the spec metrics — and, importantly, on the *validation* scenarios (disturbance, noise, model error), where a good design's advantage should show most.
3. Prove the win is robust: report performance across several disturbance profiles and initial conditions (or a few random seeds for the noisy cases), not one cherry-picked run.
4. If your fancy controller *doesn't* clearly beat a well-tuned PID, that's a legitimate and valuable finding — analyze why (maybe the plant doesn't need more), and say so honestly.

**Deliverable:** the head-to-head comparison with evidence it's robust, or an honest analysis if the baseline holds its own. A well-analyzed 'PID was enough' beats a fake 'my MPC wins.'
