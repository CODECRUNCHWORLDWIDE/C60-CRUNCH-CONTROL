# Challenge 1 — Design a thermostat two ways

Model a room as a first-order thermal system: `C·Ṫ = q − (T − T_out)/R`, where `T` is room temperature, `q` is heater power, `T_out` is outside temperature, `C` is thermal capacitance, and `R` is thermal resistance to the outside.

1. Build an **open-loop** heater: pick a constant `q` you think holds `T = 21°C` for a given `T_out`. Show it works for that `T_out` and drifts when `T_out` changes (day to night).
2. Build a **closed-loop** thermostat with proportional control on the temperature error. Show it holds 21°C as `T_out` swings.
3. Real thermostats are often **on/off (bang-bang)** — full heat or none, switching on a threshold. Implement that too and compare: on/off is simpler and needs no tuning, but what's the cost? (Hint: look at how often the heater switches and how `T` behaves.)
4. Write a paragraph recommending one approach for a real home and defending it.

**Deliverable:** the three controllers, comparison plots, and your recommendation. This is a real engineering choice with no single right answer — the reasoning is the deliverable.
