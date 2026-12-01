# 🚀 Superscalar 4-Wide Out-of-Order RISC-V Core

## Overview

This repository presents the design and implementation of a **Superscalar 4-Wide Out-of-Order (OoO) RISC-V Processor** developed in Verilog HDL. The processor is designed to explore and demonstrate advanced modern CPU microarchitecture concepts such as:

* Instruction-Level Parallelism (ILP)
* Register Renaming
* Dynamic Scheduling
* Speculative Execution
* In-Order Retirement
* Memory Dependency Handling

The architecture follows a modern out-of-order execution model similar to contemporary high-performance processors, making this project highly suitable for:

* Academic learning
* Computer architecture research
* FPGA prototyping
* RTL design practice
* Microarchitecture experimentation

The processor supports **4-wide fetch, decode, dispatch, execution, and retirement**, enabling multiple instructions to be processed simultaneously for improved throughput and performance.

---

# 🏗️ Processor Architecture

## Superscalar 4-Wide OoO Pipeline

The processor uses a deeply pipelined out-of-order architecture with multiple execution stages and dynamic instruction scheduling.

### Major Pipeline Stages

1. **Instruction Fetch (IF)**

   * Fetches up to 4 instructions per cycle.
   * Integrates branch prediction for speculative execution.

2. **Decode & Rename (ID/RN)**

   * Decodes RISC-V instructions.
   * Performs register renaming using the Physical Register File (PRF).
   * Eliminates WAR and WAW hazards.

3. **Dispatch & Issue**

   * Instructions are dispatched into Reservation Stations (RS).
   * Dynamic scheduling allows instructions to execute when operands become ready.

4. **Execute (EX)**

   * Multiple execution units operate in parallel.
   * Supports arithmetic, logic, memory, and branch operations.

5. **Writeback (WB)**

   * Results are written into the Physical Register File.
   * Dependent instructions are awakened through operand forwarding.

6. **Commit / Retirement**

   * Instructions retire in program order using the Reorder Buffer (ROB).
   * Ensures precise architectural state.

---

# 📌 Key Architectural Features

## ✅ High-Performance Back-end

### 🔹 4-Wide Dispatch & Commit

Capable of fetching, dispatching, executing, and retiring up to **4 instructions per cycle**, significantly increasing throughput.

### 🔹 3-Stage Pipelined Multiplier

Includes a pipelined MUL/MULH unit that allows multiple multiplication operations to overlap without stalling the pipeline.

### 🔹 Dynamic Scheduling

Implements an **Issue Queue (IQ)** and **Reservation Stations (RS)** to dynamically dispatch instructions as soon as operands become ready.

---

## 🔵 Hardware Hazard Management

### 🔹 Full Register Renaming

Uses a **128-entry Physical Register File (PRF)** managed using a **Register Alias Table (RAT)**.

Benefits:

* Eliminates false dependencies
* Improves parallelism
* Enables aggressive out-of-order scheduling

### 🔹 Memory Disambiguation

Advanced **Load Store Queue (LSQ)** supports:

* Out-of-order memory accesses
* Store-to-load forwarding
* Memory dependency tracking

### 🔹 Speculative Execution

Integrated Branch Prediction Unit (BPU) enables speculative execution and rapid recovery on branch misprediction.

---

# 📊 Verified Performance Metrics

The processor was validated using multiple benchmark programs and hardware simulation workloads.

| Benchmark     | Focus Area        | Peak IPC | Status |
| ------------- | ----------------- | -------- | ------ |
| Maximum ILP   | Global Throughput | 3.28     | ✅ PASS |
| WAW/WAR Tests | Rename Logic      | 3.10     | ✅ PASS |
| Pipelined MUL | Math Throughput   | 3.10     | ✅ PASS |
| Fibonacci     | Data Dependency   | 2.19     | ✅ PASS |
| Branch/Jump   | Control Hazards   | 3.22     | ✅ PASS |

---

# 📖 ISA Support

## Supported Instruction Set

### Arithmetic Instructions

* `add`
* `sub`
* `and`
* `or`
* `xor`

### Immediate Instructions

* `addi`
* `andi`
* `ori`

### Memory Instructions

* `lw`
* `sw`

### Control Instructions

* `beq`
* `bne`

The design is modular and extendable to additional **RV32I** and **RV32M** instructions.

---

# 🧠 Core Data Structures

## 🔶 Reorder Buffer (ROB)

The ROB tracks all in-flight instructions and guarantees in-order retirement.

### Responsibilities

* Precise exception handling
* Commit ordering
* Branch recovery
* Maintaining architectural correctness

---

## 🔶 Physical Register File (PRF)

Stores renamed physical register values.

### Benefits

* Removes false dependencies
* Enables parallel execution
* Supports aggressive scheduling

---

## 🔶 Reservation Stations (RS)

Buffers instructions waiting for operand availability.

### Functions

* Operand tracking
* Wakeup logic
* Dynamic issue selection
* Dependency resolution

---

## 🔶 Load Store Queue (LSQ)

Handles memory ordering and memory dependency resolution.

### Features

* Load/store separation
* Store forwarding
* Memory hazard handling
* Ordered memory commits

---

# ⚠️ Hazard Handling

## 🔹 RAW (Read After Write)

Solved using:

* Operand tagging
* Data forwarding
* Wakeup/select logic

## 🔹 WAR / WAW Hazards

Eliminated through:

* Register renaming
* Physical register allocation

## 🔹 Control Hazards

Managed using:

* Branch prediction
* Speculative execution
* Pipeline flushing

## 🔹 Memory Hazards

Handled using:

* Load Store Queue
* Dependency checking
* Store-to-load forwarding

---

# 🖼️ Datapath of the OoO RISC-V Core

The following datapath illustrates the complete architecture of the Out-of-Order RISC-V Processor including:

* Fetch Unit
* Decode/Rename Stage
* Reservation Stations
* Issue Queue
* Execution Units
* Reorder Buffer
* Physical Register File
* Load Store Queue
* Commit Logic

<p align="center">
  <img width="1417" height="532" alt="OoO RISC-V Datapath" src="https://github.com/user-attachments/assets/8d7a03c1-015c-4f61-a43f-4990729b2435" />
</p>

---

# 🛠️ Tools & Technologies Used

| Category     | Tool             |
| ------------ | ---------------- |
| HDL          | Verilog          |
| Simulation   | Vivado Simulator |
| Verification | Cocotb + Python  |
| FPGA Target  | PYNQ-Z2          |
| Environment  | WSL2 / Ubuntu    |

---

# 📂 Internal Project Structure

```text
rtl/           → Core Verilog modules (ALU, ROB, PRF, LSQ, etc.)
run_tests.py   → Automated benchmark suite
wrapper.py     → Python-to-HDL bridge for functional verification
sim_tb.py      → Cocotb-based simulation testbench
```

---

# ▶️ Getting Started

## Prerequisites

* Simulator: Icarus Verilog (v12.0)
* Verification: Python 3.12 with Cocotb
* Environment: WSL2 / Ubuntu (Recommended)

---

## Running Benchmarks

To reproduce IPC results and generate hardware performance reports:

```bash
python run_tests.py
```

---

# 🎯 Learning Goals

This project is intended to provide practical exposure to:

* Modern CPU microarchitecture
* Out-of-order execution engines
* Register renaming techniques
* Dependency tracking and scheduling
* Speculative execution
* Precise exception recovery
* Superscalar processor design
* FPGA-based processor implementation

---

# 🔮 Future Improvements

Planned future enhancements include:

* Advanced branch prediction algorithms
* Exception and interrupt handling
* L1 Instruction & Data Cache hierarchy
* RV32M multiplication/division extension
* Performance monitoring counters
* Better memory disambiguation
* Improved issue scheduling logic
* AXI-based memory interface

---

# 👨‍💻 Author

## Jishnu Madav

B.Tech — National Institute of Technology Karnataka (NITK Surathkal)

Focused on:

* Computer Architecture
* RTL Design
* FPGA Systems
* RISC-V Processors
* Digital VLSI Design

---

# 📜 Disclaimer

This processor is an educational and research-oriented implementation intended for learning modern CPU architecture concepts. It is not intended for production-grade deployment.

---

# ⭐ Acknowledgements

Inspired by modern superscalar processor architectures and open-source RISC-V hardware ecosystems.
