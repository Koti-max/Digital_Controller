# Digital Controller Specifications

## Project Overview
This project involves specifying the logic for a simulated digital controller based on provided practice data.

## Truth Table & Logic Summary
The controller behaves as a 2-input AND gate with an active-high reset and an active-high enable.
- **Reset condition:** `reset = 1` forces the output to `0`.
- **Enable condition:** `enable = 0` keeps the output at `0`.
- **Active condition:** Output is `1` only when `reset = 0`, `enable = 1`, and both inputs are `1`.

### Boolean Equation
expected_output = (NOT reset) AND enable AND input_a AND input_b