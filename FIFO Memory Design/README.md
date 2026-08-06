# FIFO Memory Design using Verilog

## 📌 Project Overview

This project implements a synchronous FIFO (First-In, First-Out) memory using Verilog HDL.

FIFO is a memory structure where the first data written into the memory is the first data read out.

This project includes:

- 8-bit data width
- 8 memory locations
- Write and Read operations
- Full and Empty status flags
- Testbench for simulation
- Waveform verification

---

## Features

- Synchronous FIFO
- 8 × 8-bit Memory
- Write Pointer
- Read Pointer
- Full Flag
- Empty Flag
- Easy FPGA implementation

---

## Block Diagram

          Write Data
               |
               v
        +----------------+
        |      FIFO      |
        |                |
clk --->|                |----> Read Data
wr_en ->|                |
rd_en ->|                |
        +----------------+
         |           |
      Full Flag   Empty Flag

---

## Inputs

- clk
- reset
- wr_en
- rd_en
- data_in[7:0]

## Outputs

- data_out[7:0]
- full
- empty

---

## Project Files

- fifo.v
- fifo_tb.v
- waveform.vcd
- simulation.png

---

## Software Used

- Verilog HDL
- ModelSim
- Vivado
- Icarus Verilog
- GTKWave

---

## Author

Harshitha Gangireddy