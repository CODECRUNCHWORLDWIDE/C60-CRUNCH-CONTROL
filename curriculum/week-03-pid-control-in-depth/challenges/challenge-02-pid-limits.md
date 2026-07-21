# Challenge 2 — Find a plant PID struggles with

PID is not universal. Find and characterize a case where it's a poor fit.

1. Build a plant with a significant **transport delay** (a pure time delay between command and effect — e.g. temperature at the end of a long pipe). Try to tune PID for a fast, well-damped response. You'll find delay forces you to detune (lower gains) severely.
2. Alternatively, build an **unstable** or **highly oscillatory** plant (e.g. an inverted pendulum linearization) and show PID can stabilize it only in a narrow gain window, if at all.
3. Characterize the limitation: what property of the plant makes PID struggle, and what would a model-based controller (preview of Weeks 7–10) do better?
4. Write a paragraph on when you'd reach past PID.

**Deliverable:** the difficult plant, your best PID attempt, and an honest analysis of the limitation. Knowing a tool's boundary is knowing the tool.
