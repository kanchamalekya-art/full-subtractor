# Full Subtractor Using Verilog

## Overview
A Full Subtractor is a combinational logic circuit that subtracts two binary bits while considering a borrow input. It produces a Difference output and a Borrow Out output.

### Inputs
- A : Minuend
- B : Subtrahend
- Bin : Borrow Input

### Outputs
- Difference
- Borrow Out

## Truth Table

| A | B | Bin | Difference | Borrow Out |
|---|---|-----|------------|------------|
| 0 | 0 | 0 | 0 | 0 |
| 0 | 0 | 1 | 1 | 1 |
| 0 | 1 | 0 | 1 | 1 |
| 0 | 1 | 1 | 0 | 1 |
| 1 | 0 | 0 | 1 | 0 |
| 1 | 0 | 1 | 0 | 0 |
| 1 | 1 | 0 | 0 | 0 |
| 1 | 1 | 1 | 1 | 1 |

## Boolean Expressions

Difference = A ^ B ^ Bin

Borrow Out = (~A & B) | (~A & Bin) | (B & Bin)

## Files
- full_subtractor.v : Verilog source code
- full_subtractor_tb.v : Testbench
- simulation_result.png : Simulation waveform

## Software Used
- Xilinx Vivado
- ModelSim
- Icarus Verilog

## Author
Your Name
