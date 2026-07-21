# Exercise 3 — Explore horizon and infeasibility

**Goal:** feel MPC's key trade-offs and failure mode.

## Tasks

1. **Horizon sweep:** run your constrained MPC with horizons `N = 2, 5, 10, 30`. Show a too-short horizon making myopic (or unstable) choices and a long one behaving well but taking longer to solve (time it).
2. **Force infeasibility:** set up a situation where the state starts too close to a hard state constraint with too little control authority to satisfy it — show the QP returning infeasible (no solution).
3. **Fix it with soft constraints:** convert the hard state constraint to a soft one (slack variable with a heavy penalty) and show MPC now always returns a solution, violating the constraint minimally when it must.
4. Write two sentences on why input constraints stay hard while state constraints are often softened.

## Deliverable

A notebook with the horizon trade-off quantified (behavior and solve time), a demonstrated infeasibility, and the soft-constraint fix. You've met MPC's real engineering challenges.
