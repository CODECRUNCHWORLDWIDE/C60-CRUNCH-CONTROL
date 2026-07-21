# Challenge 1 — Hand tuning vs. a tuning rule

There are systematic PID tuning methods; the classic is **Ziegler–Nichols**. Compare a rule to your intuition.

1. Implement the Ziegler–Nichols ultimate-gain method: raise `Kp` (with `Ki=Kd=0`) until the closed loop oscillates with constant amplitude; record that ultimate gain `Ku` and oscillation period `Tu`. Use the Z–N table to set `Kp, Ki, Kd`.
2. Simulate the Z–N tuning's step response and measure overshoot and settling.
3. Now hand-tune from that starting point to improve it (Z–N is known to be aggressive, often ~25% overshoot). Show your improvement.
4. Write up: what did Z–N get you as a starting point, and where did human judgment beat the rule?

**Deliverable:** the Z–N result, your improved tuning, and the comparison. Tuning rules give a starting point; knowing when to override them is the craft.
