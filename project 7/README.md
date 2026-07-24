# Encoder and Decoder using Verilog

## Project Overview

This project implements a **4-to-2 Encoder** and a **2-to-4 Decoder** using Verilog HDL. It also includes testbenches for simulation and verification.

## Objectives

- Design a 4-to-2 Encoder.
- Design a 2-to-4 Decoder.
- Verify the functionality using testbenches.
- Simulate the design using ModelSim, Vivado, or any Verilog simulator.

## Encoder Truth Table

| D3 | D2 | D1 | D0 | Y1 | Y0 |
|----|----|----|----|----|----|
|0|0|0|1|0|0|
|0|0|1|0|0|1|
|0|1|0|0|1|0|
|1|0|0|0|1|1|

## Decoder Truth Table

| A1 | A0 | Y3 | Y2 | Y1 | Y0 |
|----|----|----|----|----|----|
|0|0|0|0|0|1|
|0|1|0|0|1|0|
|1|0|0|1|0|0|
|1|1|1|0|0|0|

## Software Required

- ModelSim
- Xilinx Vivado
- Icarus Verilog

## Files

- encoder.v
- decoder.v
- encoder_tb.v
- decoder_tb.v

## Expected Result

The encoder converts one active input into a binary output.

The decoder converts a binary input into one active output.
