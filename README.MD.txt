# Half Adder (Verilog)

A simple half adder implemented in Verilog, simulated in Xilinx Vivado.

## Truth Table

| A | B | Sum | Carry |
|---|---|-----|-------|
| 0 | 0 |  0  |   0   |
| 0 | 1 |  1  |   0   |
| 1 | 0 |  1  |   0   |
| 1 | 1 |  0  |   1   |

## Files
- `half_adder.v` — design module
- `half_adder_tb.v` — testbench

## How it works
- **Sum** = A XOR B
- **Carry** = A AND B