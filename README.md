# UART Controller (SystemVerilog)

## Overview

This project implements a UART (Universal Asynchronous Receiver/Transmitter) controller in SystemVerilog. It consists of separate transmitter and receiver modules, a baud rate generator, a top-level integration module, and a testbench for simulation and verification.

The design generates baud-rate enable pulses from the system clock and performs serial transmission and reception of 8-bit data.

---

## Project Structure

```
UART-Controller-main/
│
├── baud_rate_generator.sv   # Generates TX and RX baud enable pulses
├── uart_tx.v                # UART Transmitter
├── uart_rx.v                # UART Receiver
├── urat_top.v               # Top-level UART module
├── urat_tb.v                # Testbench
└── README.md
```

---

## Module Description

### 1. baud_rate_generator.sv

Generates baud-rate enable signals for both the transmitter and receiver using independent counters.

**Outputs**
- `tx_enb` : Transmitter baud enable pulse
- `rx_enb` : Receiver baud enable pulse

---

### 2. uart_tx.v

Implements the UART transmitter.

**Features**
- Serial transmission of 8-bit data
- Start bit generation
- Stop bit generation
- Shift register based transmission
- Baud-rate enable controlled

---

### 3. uart_rx.v

Implements the UART receiver.

**Features**
- Detects start bit
- Samples incoming serial data
- Receives 8-bit data
- Detects stop bit
- Baud-rate enable controlled

---

### 4. urat_top.v

Top-level module integrating

- Baud Rate Generator
- UART Transmitter
- UART Receiver

This module connects all UART blocks together.

---

### 5. urat_tb.v

SystemVerilog testbench used to verify UART operation.

The testbench

- Generates system clock
- Applies reset
- Sends test data
- Verifies transmitted and received data

---

## Features

- UART Transmitter
- UART Receiver
- Baud Rate Generator
- Configurable baud-rate counters
- Start and Stop bit handling
- Modular design
- Simulation testbench

---

## Design Flow

```
                 +----------------------+
                 | Baud Rate Generator  |
                 +----------+-----------+
                            |
          +-----------------+-----------------+
          |                                   |
      tx_enb                             rx_enb
          |                                   |
+-------------------+               +-------------------+
| UART Transmitter  | ---- TX ----> | UART Receiver     |
+-------------------+               +-------------------+
```

---

## Simulation

Compile all source files together.

Example compile order

1. `baud_rate_generator.sv`
2. `uart_tx.v`
3. `uart_rx.v`
4. `urat_top.v`
5. `urat_tb.v`

Run the simulation and observe the transmitted (`tx`) and received data in the waveform.

---

## Language

- SystemVerilog
- Verilog HDL

---

## Applications

- Serial communication
- FPGA-based UART interface
- Embedded systems
- Microcontroller communication
- ASIC/FPGA digital design projects
