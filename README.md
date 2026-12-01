# 32-bit RISC-V Single-Cycle Processor

## Project objectives

- Design a simple 32-bit RISC-V processor with a single-cycle datapath.
- Support a focused set of ten instructions.
- Verify the design with separate SystemVerilog testbenches.
- Keep the implementation and explanations understandable to a beginner.

## Supported instructions

| Type | Instructions |
| --- | --- |
| R-type | ADD, SUB, AND, OR, XOR, SLT |
| I-type | ADDI, LW |
| S-type | SW |
| B-type | BEQ |

The processor will have 32 general-purpose registers, with `x0` always reading as zero. Reset will be synchronous and active-high.

## Development tools

- Windows 10
- Visual Studio Code
- GitHub Copilot
- Icarus Verilog 14.0
- SystemVerilog

Compile SystemVerilog using Icarus Verilog's `-g2012` option. Add and test processor modules one at a time; no processor modules have been implemented yet.
