# Full Subtractor using Verilog

## Overview
A Full Subtractor is a combinational logic circuit that subtracts three binary inputs:
- A (Minuend)
- B (Subtrahend)
- Bin (Borrow Input)

It produces:
- Difference (D)
- Borrow Out (Bout)

## Truth Table

| A | B | Bin | Difference | Borrow |
|---|---|-----|------------|--------|
|0|0|0|0|0|
|0|0|1|1|1|
|0|1|0|1|1|
|0|1|1|0|1|
|1|0|0|1|0|
|1|0|1|0|0|
|1|1|0|0|0|
|1|1|1|1|1|

## Boolean Expressions

Difference = A ^ B ^ Bin

Borrow = (~A & B) | (~A & Bin) | (B & Bin)

## Files

- `full_subtractor.v` → Verilog source code
- `full_subtractor_tb.v` → Testbench
- `simulation_results.txt` → Simulation output
- `waveform.png` → GTKWave output

## Software Used

- Icarus Verilog
- GTKWave

## How to Run

Compile

```bash
iverilog -o fs full_subtractor.v full_subtractor_tb.v
```

Run

```bash
vvp fs
```

Generate Waveform

```bash
gtkwave full_subtractor.vcd
```

## Author

