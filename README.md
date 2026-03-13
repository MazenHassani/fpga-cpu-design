# FPGA CPU Design

A custom 8-bit CPU architecture designed and implemented in VHDL as a university FPGA lab project. The CPU is synthesised with Xilinx ISE and simulated using ISim.

---

## Architecture Overview

The CPU uses a classic **single shared 8-bit bus** design with the following components:

| Component | File | Description |
|---|---|---|
| **ALU** | `ALU.vhd` | 8-bit arithmetic/logic unit |
| **Control Unit** | `control_unit.vhd` | FSM-based instruction decoder and sequencer |
| **Data Path** | `Data_Path.vhd` | Connects registers, ALU, and bus |
| **Program Memory** | `Progrma_mem.vhd` | Instruction store + Program Counter + IR |
| **RAM** | `ram_memory.vhd` | Data memory |
| **Registers** | `reg.vhd` | General-purpose register file |
| **Top-level** | `My_CPU.vhd` | Integrates all components |
| **Testbench** | `test_b.vhd`, `mem_tb.vhd` | Behavioural simulation testbenches |

### Key specs

- **Data width:** 8 bits
- **Program counter:** 4 bits (16-instruction address space)
- **Registers:** Accumulator (ACC), R0, R1
- **ALU operations (3-bit opcode):**

  | `ALU_select` | Operation |
  |---|---|
  | `000` | A + B |
  | `001` | A − B |
  | `010` | A + 1 (increment) |
  | `011` | A − 1 (decrement) |
  | `100` | A AND B |
  | `101` | A OR B |
  | `110` | A XOR B |
  | `111` | NOT A |

- **Bus:** Single 8-bit tri-state shared bus connecting all units
- **Control:** Hardwired finite-state machine (FSM) in the Control Unit

---

## Files

### `MY_CPU_final.rar`

Complete Xilinx ISE project archive containing:

- VHDL source files (`.vhd`) for all CPU components
- ISE project file (`MY_CPU_final.xise`)
- XST synthesis scripts (`.xst`, `.prj`)
- ISim simulation build artefacts

### `CPU0.webm`

Demo video recorded during the lab session, showing the CPU running test programs on FPGA hardware. The video demonstrates the CPU executing instructions with register/bus state visible — likely captured from the ISim waveform viewer or from hardware output on an FPGA development board.

---

## Tools

| Tool | Purpose |
|---|---|
| **Xilinx ISE** (≈ 14.x) | Synthesis, implementation, bitstream generation |
| **ISim** | Behavioural simulation (bundled with ISE) |
| **VHDL** | Hardware description language |

> The project predates Vivado; it targets older Xilinx FPGA families (Spartan/Virtex) compatible with ISE 14.x.

---

## How to open

1. Install **Xilinx ISE 14.7** (available from the Xilinx/AMD archive).
2. Extract `MY_CPU_final.rar`.
3. Open `MY_CPU_final/MY_CPU_final.xise` in ISE Project Navigator.
4. Run **Simulate Behavioral Model** to launch ISim with `test_b.vhd`.
5. To synthesise and implement, target your FPGA part and run **Generate Programming File**.

---

## Project context

Academic FPGA lab project — originally created in 2011 and later revisited/updated in 2019. The goal was to design a minimal but complete CPU from scratch: fetch, decode, and execute a custom instruction set, all described at the register-transfer level in VHDL.
