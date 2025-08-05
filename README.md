# 🚀 RISC-V 32-bit Single-Cycle Processor

This project implements a 32-bit single-cycle processor based on the RISC-V RV32I instruction set. Developed using Verilog HDL, this processor is designed as an educational and foundational model to understand CPU architecture and instruction execution.


## 📌 Project Overview

A single-cycle processor executes **one instruction per clock cycle**. All standard stages of instruction execution—**Instruction Fetch**, **Decode**, **Execute**, **Memory Access**, and **Write Back** —are completed within a single clock pulse.
This design is not optimized for performance but focuses on clarity, simplicity, and modularity, making it ideal for learning computer architecture and RTL (Register Transfer Level) design.




## ⚙️ Supported Instruction Set

The processor supports the **RV32I** instruction set:
| Instruction Type | Instructions                     |
| ---------------- | -------------------------------- |
| **R-type**       | `ADD`, `SUB`, `AND`, `OR`, `SLT` |
| **I-type**       | `ADDI`, `LW`, `JALR`             |
| **S-type**       | `SW`                             |
| **B-type**       | `BEQ`                            |
| **J-type**       | `JAL`                            |


## 🔧 Processor Components & Block Functions

### 1️⃣ Program Counter (PC)
- Holds the address of the current instruction.
- Updated every cycle by either `PC+4` or `PC + offset`.

### 2️⃣ Instruction Memory
- A ROM holding 32-bit wide machine code.
- Addressed using the PC.

### 3️⃣ Register File
- Contains 32 registers (`x0` to `x31`).
- Supports dual-read and single-write.
- `x0` is hardwired to zero.

### 4️⃣ ALU (Arithmetic Logic Unit)
- Performs operations: `ADD`, `SUB`, `AND`, `OR`, `SLT`.
- Operands are selected from register or immediate sources.

### 5️⃣ Data Memory
- RAM for `lw` and `sw` instructions.
- Supports word-aligned access.

### 6️⃣ Control Unit
- Decodes instruction opcode and generates control signals like:
  - `RegWrite`, `MemWrite`, `ALUSrc`, `Branch`, `ResultSrc`, etc.

### 7️⃣ Immediate Generator
- Extracts and sign-extends immediate values based on instruction type.

### 8️⃣ ALU Control Unit
- Decides the ALU operation based on `funct3`, `funct7`, and ALUOp.

### 9️⃣ MUXes
- Used to select between register and immediate data, memory or ALU result, PC paths.

### 🔟 Adders
- Used to compute `PC+4` and branch target addresses.


## 🧪 Simulation & Testing

- **Tested using**: Verilog testbench and `dump.vcd` waveforms.
- Instructions tested: `addi`, `add`, `lw`, `sw`, `beq`.
- Used GTKWave to visualize PC, register write values, ALU outputs, and memory accesses.

- **Simulation Commands**:
```bash
iverilog -o sim.out src/*.v testbench/riscv_tb.v
vvp sim.out
gtkwave dump.vcd
```


## 📊 Synthesis Summary

This project was synthesized using [Vivado] for resource utilization, logic optimization, and RTL verification.  
- ✔️ RTL Elaboration  
- ✔️ Timing reports  
- ✔️ Schematic generation  


