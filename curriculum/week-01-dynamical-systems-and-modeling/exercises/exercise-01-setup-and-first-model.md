# Exercise 1 — Set up SciPy and model a falling body

**Goal:** a working environment and your first `ẋ = f(x, u)`.

## Steps

1. Create a fresh virtual environment (`python -m venv .venv && source .venv/bin/activate`) and install `numpy`, `scipy`, `matplotlib`, and `jupyter`.
2. In a notebook, print `numpy.__version__` and `scipy.__version__`.
3. Model a ball falling under gravity with linear air drag: `m·v̇ = m·g − c·v`. Write it as a first-order equation in the single state `v` (velocity).
4. By hand (no solver yet), compute the **terminal velocity** — the `v` where `v̇ = 0`. Confirm it equals `m·g / c`.

## Deliverable

A notebook cell defining `deriv(v, u)` for the falling body and a printed terminal-velocity value. Seeding a habit: always know the equilibrium *before* you simulate.
