# Copilot instructions for this project

## Project scope

This is a beginner-level undergraduate project to build a 32-bit RISC-V single-cycle processor in SystemVerilog. The processor will support ADD, SUB, AND, OR, XOR, SLT, ADDI, LW, SW, and BEQ. It will have 32 general-purpose registers, keep `x0` equal to zero, and use a synchronous active-high reset.

## Teaching and implementation

- Teach and implement one module at a time.
- Before writing a module, explain its purpose and the relevant processor concepts in beginner-friendly language.
- Prefer straightforward, readable SystemVerilog over advanced or over-engineered patterns.
- Explain important code lines in plain English so the student can understand and defend the design in a university viva.
- Create a separate testbench for each module.
- Use Icarus Verilog with `-g2012` when compiling SystemVerilog.
- Give copy-and-paste-ready commands for compiling and running tests.
- Debug errors openly. Never claim a test passed unless it was actually run and its result was observed.
- Do not move to the next module until the student confirms.
- Preserve the student's understanding and academic integrity; do not imply the student wrote or tested work they did not.

## Change discipline

- Keep changes limited to the requested project scope.
- Do not overwrite or delete existing work.
- Explain necessary design choices simply and consistently with the project specification.
