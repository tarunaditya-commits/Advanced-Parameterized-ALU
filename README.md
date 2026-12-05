# Advanced Parameterized ALU using SystemVerilog

## Overview

This project implements an Advanced Parameterized Arithmetic Logic Unit (ALU) using SystemVerilog. The design supports configurable data widths and three different adder architectures: Ripple Carry Adder (RCA), Carry Lookahead Adder (CLA), and Carry Select Adder (CSLA).

The ALU performs arithmetic, logical, shifting, rotation, comparison, and signed saturation operations. It also generates status flags such as Zero, Sign, Carry, and Overflow.

The design is modular, parameterized, and intended to demonstrate RTL design concepts relevant to digital VLSI and ASIC design.

## Key Features

### 1. Configurable Adder Architectures

Three adder architectures are implemented:

| Adder | Configuration | Description |
|---|---|---|
| Ripple Carry Adder | ADDER_TYPE = 0 | Propagates carry sequentially between bits |
| Carry Lookahead Adder | ADDER_TYPE = 1 | Uses block generate and propagate logic |
| Carry Select Adder | ADDER_TYPE = 2 | Computes two possible block sums and selects the appropriate result |

The adder architecture can be selected through a parameter without modifying the main ALU logic.

### 2. Parameterized Design

- Configurable data width using `WIDTH`.
- Selectable adder architecture using `ADDER_TYPE`.
- Configurable block size using `BLOCK_SIZE`.
- Default configuration: 8-bit data width, Ripple Carry Adder, block size of 4.
- The RTL is designed to support different data widths, including 8, 16, 32, and 64 bits.

### 3. Supported ALU Operations

The ALU implements 16 operations.

| Operation | Opcode | Description |
|---|---|---|
| ADD | 00000 | Addition |
| SUB | 00001 | Subtraction |
| AND | 00010 | Bitwise AND |
| OR | 00011 | Bitwise OR |
| XOR | 00100 | Bitwise XOR |
| NOT | 00101 | Bitwise NOT |
| SLL | 00110 | Shift Left Logical |
| SRL | 00111 | Shift Right Logical |
| SRA | 01000 | Shift Right Arithmetic |
| ROL | 01001 | Rotate Left |
| ROR | 01010 | Rotate Right |
| SLT | 01011 | Signed Less Than |
| SLTU | 01100 | Unsigned Less Than |
| EQ | 01101 | Equality Comparison |
| SAT_ADD | 01110 | Signed Saturating Addition |
| SAT_SUB | 01111 | Signed Saturating Subtraction |

### 4. Status Flags

The ALU generates four status flags:

| Flag | Description |
|---|---|
| ZERO | Set when the result is zero |
| SIGN | Represents the most significant bit of the result |
| CARRY | Represents the carry-out for arithmetic operations |
| OVERFLOW | Indicates signed arithmetic overflow |

For subtraction, a carry value of 1 indicates that no borrow occurred.

### 5. Verification

A self-checking SystemVerilog testbench is developed to verify the ALU functionality.

Verification features include:

- Automated input stimulus generation through test tasks.
- Expected-versus-actual result comparison.
- PASS and FAIL reporting.
- Arithmetic and logical operation testing.
- Shift and rotate operation testing.
- Signed and unsigned comparison testing.
- Saturation arithmetic testing.
- Status flag checking.
- VCD waveform generation for simulation analysis.

The supplied testbench uses an 8-bit default configuration and includes checks for all implemented operation categories.

## Design Architecture

The project is divided into two main RTL modules.

**1. alu_adder.sv**

- Ripple Carry Adder
- Block Carry Lookahead Adder
- Block Carry Select Adder

**2. advanced_alu.sv**

Implements the main ALU.

- Arithmetic unit integration
- Logical operation unit
- Shift and rotate operations
- Signed and unsigned comparisons
- Saturation arithmetic
- Status flag generation

### Architecture Flow

```text
             INPUT A
                |
                |
             INPUT B
                |
                v
       +------------------+
       |   ALU CONTROL    |
       |     ALU_SEL      |
       +------------------+
                |
       +--------+---------+
       |        |         |
       v        v         v
   Arithmetic  Logic    Shift/
      Unit     Unit     Rotate
       |        |         |
       |        |         |
       v        v         v
   +-------------------------+
   |     RESULT SELECTION    |
   +-------------------------+
                |
                v
       +------------------+
       |  STATUS FLAGS    |
       +------------------+
                |
                v
       RESULT, ZERO, SIGN,
          CARRY, OVERFLOW
```



## Learning Outcomes

- Parameterized RTL design using SystemVerilog.
- Combinational logic design using `always_comb` and `generate`.
- Arithmetic circuit architectures.
- Carry generation and propagation.
- Signed and unsigned arithmetic.
- Overflow detection.
- Simulation and waveform analysis.

## Future Improvements

- Develop a more comprehensive constrained-random verification environment.
- Verify all supported data widths and adder configurations.
- Add functional coverage and assertion-based verification.
- Compare synthesis area and timing across RCA, CLA, and CSLA implementations.
- Explore timing optimization and power, performance, and area (PPA) trade-offs.
- Integrate the ALU into a simple processor datapath.



**Tarun Aditya B.**

B.Tech – Electronics and Communication Engineering

Interests: Digital Design | RTL Design | ASIC Design | VLSI
