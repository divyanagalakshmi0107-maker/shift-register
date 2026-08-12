# 4-Bit Shift Register using Verilog HDL

## Introduction

A shift register is a sequential digital circuit used to store and
shift binary data. This project implements a 4-bit Serial-In
Parallel-Out (SIPO) shift register using Verilog HDL.

## Features

- 4-bit shift register
- Serial data input
- Parallel data output
- Positive-edge triggered clock
- Synchronous reset

## Block Diagram

Serial Input
     |
     v
+----+----+    +----+----+    +----+----+    +----+----+
|   Q0    | -> |   Q1    | -> |   Q2    | -> |   Q3    |
+---------+    +---------+    +---------+    +---------+
     ^              ^              ^              ^
     +-------------- Clock ------------------------+

## Operation

At every positive edge of the clock, the data shifts one position.

For example:

Serial input:
1 -> 0 -> 1 -> 1

Register output:

0000
0001
0010
0101
1011

## Files

- `shift_register.v` - Verilog design module
- `shift_register_tb.v` - Testbench
- `simulation_output.txt` - Simulation results

## Truth/Operation Table

| Clock Edge | Serial Input | Register Output |
|------------|--------------|-----------------|
| Reset      | 0            | 0000            |
| 1          | 1            | 0001            |
| 2          | 0            | 0010            |
| 3          | 1            | 0101            |
| 4          | 1            | 1011            |

## Applications

- Data storage
- Serial-to-parallel conversion
- Digital communication
- Data transfer
- Temporary data storage

## Tools

- Verilog HDL
- ModelSim
- Vivado
- GTKWave

## Author

Your Name