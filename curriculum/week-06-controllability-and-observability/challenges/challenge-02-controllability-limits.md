# Challenge 2 — The cost of weak controllability

Full rank says 'controllable', but *how* controllable matters. Explore the gray zone.

1. Build a system with a mode that's technically controllable but *weakly* so — e.g. an input that couples to one mode strongly and another only faintly (tune a coupling term small but nonzero).
2. Confirm `rank(𝒞) = n` (technically controllable) but the smallest singular value of 𝒞 is tiny.
3. Try to design a controller (you can jump ahead using `scipy.signal.place_poles`) that moves the weak mode significantly. Observe the enormous gains required.
4. Write up: why is 'technically controllable' not the same as 'practically controllable', and what real-world limits (actuator saturation, noise amplification) make weak controllability dangerous?

**Deliverable:** the conditioning analysis and the gain-explosion demonstration, with your reflection. This is the honesty the rank test alone can't give you.
