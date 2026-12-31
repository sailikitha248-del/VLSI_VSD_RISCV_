Basic RISC-V CPU micro-architecture Using TL-Verilog and Makerchip

## Table of Contents

1. [Introduction](#1-introduction)
2. [Workshop Objectives](#2-workshop-objectives)
3. [Tools and Environment](#3-tools-and-environment)
4. [RISC-V Architecture](#4-risc-v-architecture)
5. [Example RISC-V Block Diagram](#5-example-risc-v-block-diagram)
6. [RISC-V Shell Code and Reference Solutions](#6-risc-v-shell-code-and-reference-solutions)
7. [Makerchip Environment](#7-makerchip-environment)
8. [CPU Microarchitecture](#8-cpu-microarchitecture)
9. [Lab 1: Next PC](#9-lab-1-next-pc)
10. [Lab 2: Instruction Fetch](#10-lab-2-instruction-fetch)
11. [Lab 3: Instruction Types Decode](#11-lab-3-instruction-types-decode)
12. [Lab 4: Instruction Immediate Decode](#12-lab-4-instruction-immediate-decode)
13. [Lab 5: Instruction Field Decode](#13-lab-5-instruction-field-decode)
14. [Lab 6: Register File Read and Write](#14-lab-6-register-file-read-and-write)
15. [Register File Internal Architecture](#15-register-file-internal-architecture)
16. [Lab 7: ALU Implementation](#16-lab-7-alu-implementation)
17. [Lab 8: Branch Implementation](#17-lab-8-branch-implementation)
18. [Sum of 1 to 9 Assembly Program](#18-sum-of-1-to-9-assembly-program)
19. [Lab 9: Testbench](#19-lab-9-testbench)
20. [Simulation and Verification](#20-simulation-and-verification)
21. [Important Formulas and Concepts](#21-important-formulas-and-concepts)
22. [Conclusion](#28-conclusion)


---

## 1. Introduction

RISC-V is an open-standard Instruction Set Architecture (ISA) based on Reduced Instruction Set Computer (RISC) principles. It defines the instructions that a processor can execute and provides a simple and extensible architecture for processor design, software development, and hardware implementation.

The RISC-V MYTH (Microprocessor for You in Thirty Hours) Workshop introduces processor design through practical labs. The workshop uses TL-Verilog and the Makerchip platform to develop and understand a simple RISC-V CPU.

The exercises build the processor step by step, starting with the Program Counter (PC), followed by instruction fetch, instruction decoding, register-file operations, ALU operations, branch control, and verification using a testbench.

## 2. Workshop Objectives

- Understand the RISC-V instruction set architecture.
- Study the basic organization of a RISC-V processor.
- Understand the instruction fetch and decode process.
- Implement Program Counter and next-PC logic.
- Connect instruction memory to the processor.
- Decode instruction formats and fields.
- Generate sign-extended immediate values.
- Implement register-file read and write operations.
- Understand the internal structure of an array/register file.
- Implement arithmetic and logical operations using an ALU.
- Implement conditional branch logic and PC redirection.
- Verify the processor by running an assembly program and checking its result.

## 3. Tools and Environment

| Tool / Technology | Purpose |
|---|---|
| RISC-V ISA | Defines the processor instruction set |
| TL-Verilog | Hardware description language used in the workshop |
| Makerchip | Online editor, compiler, simulator, and visualization platform |
| Verilator | Simulation and verification support in the Makerchip flow |
| Waveform Viewer | Displays signal values over simulation cycles |
| GitHub | Stores source code and project documentation |

### 3.1 Makerchip Workflow

1. Open the Makerchip platform.
2. Load the RISC-V lab starting-point code.
3. Edit or uncomment the required TL-Verilog statements.
4. Compile the design.
5. Run the simulation.
6. Inspect the log for errors or pass messages.
7. Observe the generated diagram and waveforms.
8. Debug the design if necessary.
9. Save the completed source code outside Makerchip.

### 3.2 Test-Driven Development

The workshop follows a test-driven development approach:

1. Understand the expected behavior and test condition.
2. Implement the required hardware functionality.
3. Compile and simulate the design.
4. Check the output against the expected result.
5. Debug and repeat until the test passes.

## 4. RISC-V Architecture

RISC-V is a load-store architecture. Arithmetic and logical operations normally use registers as operands. Load instructions transfer data from memory to registers, and store instructions transfer data from registers to memory.

### 4.1 Main Processor Components

| Component | Function |
|---|---|
| Program Counter (PC) | Holds the address of the instruction being fetched |
| Instruction Memory (IMem) | Stores program instructions |
| Instruction Decoder | Identifies the instruction and extracts its fields |
| Register File (RF) | Stores general-purpose registers |
| Arithmetic Logic Unit (ALU) | Performs arithmetic, logical, and comparison operations |
| Data Memory (DMem) | Stores and retrieves program data |
| Control Logic | Generates control signals for the datapath |
| Multiplexer (MUX) | Selects one of multiple input values |

### 4.2 RV32I Registers

The RV32I base architecture has 32 integer registers, each 32 bits wide. Register `x0` is hardwired to zero.

| Register | ABI name | Common use |
|---|---|---|
| x0 | zero | Constant zero |
| x1 | ra | Return address |
| x2 | sp | Stack pointer |
| x3 | gp | Global pointer |
| x4 | tp | Thread pointer |
| x5–x7 | t0–t2 | Temporaries |
| x8–x9 | s0–s1 | Saved registers |
| x10–x17 | a0–a7 | Function arguments / return values |
| x18–x27 | s2–s11 | Saved registers |
| x28–x31 | t3–t6 | Temporaries |

## 5. Example RISC-V Block Diagram

The example block diagram shows the main datapath and control flow of a simple RISC-V processor.
<img width="1103" height="605" alt="Screenshot 2026-12-31 193300" src="https://github.com/user-attachments/assets/d6ca7551-b3a2-4f72-be2d-7dd4eb512962" />

### 5.1 Block Functions

**Program Counter (PC)**
- Holds the address of the current instruction.
- Supplies an address to instruction memory.
- Normally advances to the next sequential instruction.
- Can be redirected to a branch or jump target.

**Instruction Memory (IMem)**
- Stores the program instructions.
- Uses the PC-derived address to select an instruction.
- Outputs the instruction to the decoder.

**Decoder (Dec)**
- Identifies the instruction type and operation.
- Extracts register indexes and immediate fields.
- Produces control information used by the datapath.

**Register File Read (RF Rd)**
- Reads the source operands specified by `rs1` and `rs2`.
- Supplies operand values to the ALU and other datapath logic.

**Arithmetic Logic Unit (ALU)**
- Performs arithmetic operations such as addition and subtraction.
- Performs logical operations such as AND, OR, and XOR.
- Performs comparisons for branch decisions.

**Data Memory (DMem)**
- Reads data for load instructions.
- Writes data for store instructions.

**Register File Write (RF Wr)**
- Writes the result to destination register `rd`.
- The write-back value may come from the ALU or data memory, depending on the instruction.

### 5.2 Simplified Datapath

```text
                     +------------------+
                     | Program Counter  |
                     |       PC         |
                     +--------+---------+
                              |
                              v
                     +------------------+
                     | Instruction      |
                     | Memory (IMem)    |
                     +--------+---------+
                              |
                              v
                     +------------------+
                     | Instruction      |
                     | Decoder          |
                     +--------+---------+
                              |
                              v
                     +------------------+
                     | Register File    |
                     | Read (RF Rd)     |
                     +--------+---------+
                              |
                              v
                     +------------------+
                     |       ALU        |
                     +---+----------+---+
                         |          |
                         v          v
                 +-------------+  +----------------+
                 | Data Memory |  | Register File  |
                 |   DMem      |  | Write (RF Wr)  |
                 +------+------+  +----------------+
                        |
                        +------> Load data to write-back path
```

### 5.3 Instruction Execution Flow

1. The PC supplies the instruction address.
2. Instruction memory returns the instruction.
3. The decoder identifies the operation and extracts fields.
4. The register file supplies source operands.
5. The ALU performs the required operation or comparison.
6. Data memory is accessed for load and store instructions.
7. The selected result is written to the destination register when required.
8. The next-PC logic selects the sequential address or a control-flow target.

## 6. RISC-V Shell Code and Reference Solutions

The workshop provides a starting-point shell and reference-solution support for the labs. The screenshots show a Makerchip template containing solution macros and a CPU visualization macro.

Workshop repository:

https://github.com/stevehoover/RISC-V_MYTH_Workshop

### 6.1 Shell Template Shown in the Workshop

```verilog
\m4_TLV_version 1d: tl-x.org

\SV

// ========================================
// For use in Makerchip for the MYTH Workshop
// Provides reference solutions
// without visibility to source code.
// ========================================

// Default Makerchip TL-Verilog Code Template

m4_include_lib(['m4+solutions.private.tlv'])

// Macro providing required top-level module definition,
// random stimulus support, and Verilator configuration.

m4_makerchip_module

\TLV

m4+solutions(50)
m4+cpu_viz(@4)

\SV

endmodule
```

**Note:** This is a transcription of the visible template structure in the supplied screenshot. The private solution library and macro definitions are supplied by the workshop environment; the snippet alone is not a complete standalone processor implementation.

### 6.2 Reference Solution Instructions

The workshop slide explains the following process:

- When stuck on a particular lab, use the slide number as the parameter to the `m4+solutions` macro instantiation.
- Compile and simulate the design.
- A reference solution will build, but its source code will not be visible.
- Use waveforms, diagrams, and visualization to understand the expected circuit.
- Refer to the workshop repository for updated information and support links.

## 7. Makerchip Environment

Makerchip provides an integrated environment for editing and understanding hardware designs.

| Section | Purpose |
|---|---|
| Editor | Write TL-Verilog and SystemVerilog |
| NAV-TLV | Navigate the TL-Verilog design |
| Log | View compile messages, warnings, errors, and test results |
| Diagram | View the generated hardware structure |
| VIZ | View processor visualization |
| Waveform | Inspect signal values over time |

The generated diagram and waveform are useful for checking whether the PC, instruction memory, decoder, register file, ALU, and write-back signals behave as expected.

## 8. CPU Microarchitecture

The workshop visualization organizes the processor into stages. The illustrated simple pipeline uses fetch, decode/execute, and write-back stages.

| Stage | Main activity |
|---|---|
| Stage 0 | Instruction fetch |
| Stage 1 | Instruction decode, register read, and execution |
| Stage 2 | Result write-back |

```text
+----------------------+   +----------------------+   +----------------------+
| Stage 0              |   | Stage 1              |   | Stage 2              |
| Instruction Fetch    |-->| Decode and Execute   |-->| Register Write-Back  |
+----------------------+   +----------------------+   +----------------------+
```

Pipeline stages allow different instructions to occupy different stages at the same time. Signals that are needed in later stages must be carried forward with the correct pipeline alignment.

## 9. Lab 1: Next PC

### 9.1 Objective

Implement the Program Counter update logic. After reset, the PC should start at zero and then advance by one 32-bit instruction (four bytes) for each sequential instruction.
<img width="1283" height="666" alt="Screenshot 2026-12-31 195350" src="https://github.com/user-attachments/assets/b1e8e08b-50df-4b7a-a3f1-c0ddfd66b0e4" />

### 9.2 Reset and Increment Behavior

Conceptually:

```text
If reset is active:
    PC = 0
Otherwise:
    PC = PC + 4
```

### 9.3 Formula

For sequential instruction execution:

\[
PC_{next} = PC + 4
\]

The increment is four because each base RV32I instruction is 32 bits (4 bytes) wide.

### 9.4 Conceptual RTL

```verilog
next_pc = pc + 4;

if (reset)
    pc = 0;
else
    pc = next_pc;
```

This is pseudocode illustrating the behavior, not a direct replacement for the workshop's stage-aligned TL-Verilog code.

### 9.5 Expected PC Values

| Instruction number | PC address |
|---:|---:|
| 1 | 0 |
| 2 | 4 |
| 3 | 8 |
| 4 | 12 |
| 5 | 16 |
| 6 | 20 |

### 9.6 Verification

1. Compile and simulate the design.
2. Observe the PC signal in the waveform.
3. Confirm that reset initializes the PC to zero.
4. Confirm that the PC advances by four for sequential instructions.
5. Save the working design.

## 10. Lab 2: Instruction Fetch

### 10.1 Objective

Add instruction memory to the processor and connect it to the PC so that the processor can fetch the program instructions.

### 10.2 Instruction Memory Interface

The workshop slide identifies these interface signals:

| Signal | Direction | Description |
|---|---|---|
| `$imem_rd_en` | Input | Read enable |
| `$imem_rd_addr` | Input | Instruction memory read address |
| `$imem_rd_data[31:0]` | Output | 32-bit instruction data |

### 10.3 Fetch Operation

1. The PC provides the current byte address.
2. The instruction memory read-enable signal is asserted.
3. The address selects an instruction-memory entry.
4. Instruction memory returns the 32-bit instruction.
5. The fetched instruction is passed to the decoder.

### 10.4 Address Calculation

Because instructions are four bytes wide:

\[
\text{Instruction index} = \frac{PC}{4}
\]

For an aligned RV32I instruction address, this is equivalent to selecting the address bits beginning at bit 2:

```text
instruction_index = PC[31:2]
```

The exact address width and memory indexing expression depend on the memory macro used in the workshop template.

### 10.5 Verification

- Enable the instruction-memory portion of the lab as directed by the slide.
- Compile and inspect the log.
- Observe the fetched instruction signal.
- Confirm that the instruction memory is read at the expected PC addresses.
- Check that the instruction signal changes as the PC advances.

## 11. Lab 3: Instruction Types Decode

### 11.1 Objective

Determine the instruction format from the instruction bits. The workshop slide shows the instruction type being determined using `instr[6:2]` and `instr[4:2]` patterns.

### 11.2 Main Instruction Formats

| Format | Purpose | Common instructions |
|---|---|---|
| R-Type | Register-register operations | ADD, SUB, AND, OR, XOR |
| I-Type | Immediate arithmetic, loads, and indirect jump | ADDI, LW, JALR |
| S-Type | Store operations | SW, SH, SB |
| B-Type | Conditional branches | BEQ, BNE, BLT, BGE |
| U-Type | Upper immediate operations | LUI, AUIPC |
| J-Type | Unconditional PC-relative jump | JAL |
<img width="1290" height="645" alt="Screenshot 2026-12-31 195446" src="https://github.com/user-attachments/assets/e1930b47-195b-486b-9561-5232b0dbf5c2" />

### 11.3 Opcode Field

The opcode occupies bits `[6:0]` of the 32-bit instruction:

```text
31                         7 6       0
+---------------------------+---------+
|       Other fields        |  opcode |
+---------------------------+---------+
```

### 11.4 Common Opcode Values

| Instruction class | Opcode `[6:0]` |
|---|---|
| Load | `0000011` |
| I-type arithmetic | `0010011` |
| AUIPC | `0010111` |
| Store | `0100011` |
| R-type arithmetic | `0110011` |
| LUI | `0110111` |
| Branch | `1100011` |
| JALR | `1100111` |
| JAL | `1101111` |

The decoder also uses fields such as `funct3` and `funct7` to distinguish operations that share an opcode.

### 11.5 Decode Verification

Check the decoded instruction type in simulation and confirm that each instruction is classified correctly.

## 12. Lab 4: Instruction Immediate Decode

### 12.1 Objective

Generate a 32-bit immediate value from the instruction according to its format.

An immediate is a constant encoded inside an instruction. For RV32I, immediate values are generally sign-extended to 32 bits.
<img width="1248" height="650" alt="Screenshot 2026-12-31 195526" src="https://github.com/user-attachments/assets/0a720069-c3c0-41ca-b73d-fd1bdc737bf6" />

### 12.2 Immediate Formats

**I-Type**

```text
31                 20 19   15 14  12 11    7 6      0
+--------------------+-------+------+-------+--------+
|      imm[11:0]     |  rs1  |funct3|  rd   | opcode |
+--------------------+-------+------+-------+--------+
```

\[
imm_I = signextend(instr[31:20])
\]

**S-Type**

```text
31      25 24    20 19   15 14  12 11      7 6      0
+----------+--------+-------+------+----------+--------+
| imm[11:5]|  rs2   |  rs1  |funct3| imm[4:0] | opcode |
+----------+--------+-------+------+----------+--------+
```

\[
imm_S = signextend(\{instr[31:25], instr[11:7]\})
\]

**B-Type**

```text
31 30       25 24    20 19   15 14  12 11     8 7 6      0
+--+-----------+--------+-------+------+---------+-+--------+
|12| 10:5      |  rs2   |  rs1  |funct3| 4:1     |11| opcode |
+--+-----------+--------+-------+------+---------+-+--------+
```

\[
imm_B = signextend(\{instr[31],instr[7],instr[30:25],instr[11:8],1'b0\})
\]

The least-significant bit is zero because branch targets are at least two-byte aligned in the base encoding.

**U-Type**

```text
31                         12 11    7 6      0
+----------------------------+-------+--------+
|          imm[31:12]        |  rd   | opcode |
+----------------------------+-------+--------+
```

\[
imm_U = \{instr[31:12],12'b0\}
\]

**J-Type**

```text
31 30             21 20 19       12 11    7 6      0
+--+-----------------+-+-----------+-------+--------+
|20|     10:1        |11|  19:12   |  rd   | opcode |
+--+-----------------+-+-----------+-------+--------+
```

\[
imm_J = signextend(\{instr[31],instr[19:12],instr[20],instr[30:21],1'b0\})
\]

### 12.3 Immediate Generation Summary

| Type | Immediate construction |
|---|---|
| I | Sign-extend `instr[31:20]` |
| S | Sign-extend `{instr[31:25], instr[11:7]}` |
| B | Sign-extend `{instr[31], instr[7], instr[30:25], instr[11:8], 0}` |
| U | `{instr[31:12], 12'b0}` |
| J | Sign-extend `{instr[31], instr[19:12], instr[20], instr[30:21], 0}` |

### 12.4 Verification

Check that the generated immediate has the correct bit placement and sign extension for each instruction format.

## 13. Lab 5: Instruction Field Decode

### 13.1 Objective

Extract the fields required for instruction execution, including:

- `opcode`
- `rd`
- `funct3`
- `rs1`
- `rs2`
- `funct7`
- `imm`
<img width="1256" height="652" alt="Screenshot 2026-12-31 195616" src="https://github.com/user-attachments/assets/269472a4-7235-4ff9-a474-ac374c9bef81" />

### 13.2 R-Type Format

```text
31       25 24    20 19    15 14   12 11     7 6      0
+-----------+--------+--------+-------+--------+--------+
|  funct7   |  rs2   |  rs1   |funct3 |   rd   | opcode |
+-----------+--------+--------+-------+--------+--------+
```

### 13.3 I-Type Format

```text
31                 20 19    15 14   12 11     7 6      0
+--------------------+--------+-------+--------+--------+
|      imm[11:0]     |  rs1   |funct3 |   rd   | opcode |
+--------------------+--------+-------+--------+--------+
```

### 13.4 S-Type Format

```text
31       25 24    20 19    15 14   12 11      7 6      0
+-----------+--------+--------+-------+----------+--------+
| imm[11:5] |  rs2   |  rs1   |funct3 | imm[4:0] | opcode |
+-----------+--------+--------+-------+----------+--------+
```

### 13.5 B-Type Format

```text
31 30       25 24    20 19    15 14   12 11     8 7 6      0
+--+-----------+--------+--------+------+---------+-+--------+
|12| imm[10:5] |  rs2   |  rs1   |funct3| imm[4:1]|11| opcode |
+--+-----------+--------+--------+------+---------+-+--------+
```

### 13.6 U-Type Format

```text
31                         12 11     7 6      0
+----------------------------+--------+--------+
|          imm[31:12]        |   rd   | opcode |
+----------------------------+--------+--------+
```

### 13.7 J-Type Format

```text
31 30             21 20 19       12 11     7 6      0
+--+-----------------+-+-----------+--------+--------+
|20| imm[10:1]       |11| imm[19:12]|   rd   | opcode |
+--+-----------------+-+-----------+--------+--------+
```

### 13.8 Common Field Extraction

```verilog
opcode = instr[6:0];
rd     = instr[11:7];
funct3 = instr[14:12];
rs1    = instr[19:15];
rs2    = instr[24:20];
funct7 = instr[31:25];
```

These expressions describe the standard RISC-V bit fields. In TL-Verilog, use the workshop's signal naming and stage conventions.

### 13.9 Validity Checks

The workshop slide introduces instruction-valid conditions so that fields are used only when they belong to a valid instruction type.

For example, the `rs2` field is meaningful for R-type, S-type, and B-type instructions. It is not a source-register field for every instruction format.

A conceptual validity condition is:

```text
rs2_valid = is_R_type OR is_S_type OR is_B_type
```

The decoder should use instruction-type validity signals to avoid treating immediate bits as register indexes.

## 14. Lab 6: Register File Read and Write
<img width="1207" height="602" alt="Screenshot 2026-12-31 195713" src="https://github.com/user-attachments/assets/068a7086-f8fe-43c6-96fc-1f790c9574ed" />

### 14.1 Objective

Implement register-file operations so the processor can read source registers and write results into destination registers.

The register file shown in the workshop is a **two-read, one-write register file**.

### 14.2 Register File Interface

| Signal | Description |
|---|---|
| `$reset` | Reset signal |
| `$rf_wr_en` | Register write enable |
| `$rf_wr_index[4:0]` | Destination register index |
| `$rf_wr_data[31:0]` | Data to write |
| `$rf_rd_en1` | Read-port 1 enable |
| `$rf_rd_index1[4:0]` | Source register 1 index |
| `$rf_rd_data1[31:0]` | Source register 1 data |
| `$rf_rd_en2` | Read-port 2 enable |
| `$rf_rd_index2[4:0]` | Source register 2 index |
| `$rf_rd_data2[31:0]` | Source register 2 data |

### 14.3 Register Write Operation

When a valid instruction writes a result:

1. The destination register index is supplied through `rd`.
2. The result is supplied to the write-data input.
3. The write-enable signal is asserted.
4. The selected register is updated.

Conceptually:

```text
if (write_enable AND destination_register != 0):
    register[destination_register] = write_data
```

### 14.4 Register Read Operation

The register file reads the source registers selected by `rs1` and `rs2`.

```text
read_data1 = register[rs1]
read_data2 = register[rs2]
```

### 14.5 Special Rule for x0

In RISC-V, `x0` always contains zero. Writes to `x0` must be ignored.

Conceptually:

```text
if (write_enable AND rd != 0):
    register[rd] = write_data
```

Even if a write is attempted to `x0`, reading `x0` must return zero.

### 14.6 Write-Back Data

The write-back value depends on the instruction:

| Instruction | Value written to `rd` |
|---|---|
| Arithmetic / logical instruction | ALU result |
| Load instruction | Data memory read data |
| JAL | Address of the instruction after the jump (`PC + 4`) |
| JALR | Address of the instruction after the jump (`PC + 4`) |
| Store instruction | No register write |
| Branch instruction | No register write |

### 14.7 Verification

1. Provide correct register-file input assignments.
2. Enable writing when the destination register is valid.
3. Run the simulation.
4. Observe register read and write signals.
5. Confirm that values are stored and read correctly.
6. Confirm that writes to `x0` are disabled.

## 15. Register File Internal Architecture

The workshop's “Arrays – What's inside?” slide illustrates a low-level implementation of a one-read, one-write array. It shows how a register array can be built using storage elements, write selection, and read selection.

### 15.1 Array Interface

| Signal | Description |
|---|---|
| `$reset` | Reset input |
| `$wr_en` | Write enable |
| `$wr_index` | Write address |
| `$wr_data[31:0]` | Write data |
| `$rd_en` | Read enable |
| `$rd_index` | Read address |
| `$rd_data[31:0]` | Read data |

### 15.2 Internal Operation

**Write path**
1. The write address selects one storage element.
2. The write-enable signal determines whether the selected element is updated.
3. The write data is stored in the selected location.

**Read path**
1. The read address selects a storage element.
2. A multiplexer selects the stored value.
3. The selected value appears at the read-data output when read is enabled.

### 15.3 Conceptual Array Structure

```text
                 Write Address
                       |
                       v
Write Enable ---> Address Decoder
                       |
                       v
Write Data ------> Register Array
                       |
                       v
                 Read Multiplexer
                       ^
                       |
                  Read Address
                       |
                       v
                   Read Data
```

### 15.4 Register File Organization

A 32-register file with 32-bit registers stores:

\[
32 \times 32 = 1024 \text{ bits}
\]

A two-read, one-write register file has two independent read paths and one write path.

## 16. Lab 7: ALU Implementation

### 16.1 Objective

Implement the Arithmetic Logic Unit (ALU), which performs arithmetic and logical operations required by decoded instructions.
<img width="926" height="452" alt="Screenshot 2026-12-31 193329" src="https://github.com/user-attachments/assets/3a71a13f-bafb-4cc3-b8a7-8ae762d529db" />

### 16.2 ALU Inputs and Output

| Signal | Description |
|---|---|
| Operand A | Usually the value read from `rs1` |
| Operand B | Usually the value read from `rs2` or the immediate |
| ALU control | Selects the operation |
| ALU result | Result of the selected operation |
<img width="1206" height="697" alt="Screenshot 2026-12-31 195749" src="https://github.com/user-attachments/assets/edfe224d-66ed-4ef4-a9fe-5f4f176e3338" />

### 16.3 Common ALU Operations

| Operation | Function |
|---|---|
| ADD | Addition |
| SUB | Subtraction |
| AND | Bitwise AND |
| OR | Bitwise OR |
| XOR | Bitwise XOR |
| SLL | Logical left shift |
| SRL | Logical right shift |
| SRA | Arithmetic right shift |
| SLT | Set less than, signed |
| SLTU | Set less than, unsigned |

### 16.4 Basic Operations

Addition:

\[
Result = A + B
\]

Subtraction:

\[
Result = A - B
\]

Bitwise AND:

\[
Result = A \land B
\]

Bitwise OR:

\[
Result = A \lor B
\]

Bitwise XOR:

\[
Result = A \oplus B
\]

### 16.5 Operand Selection

For register-register instructions, operand B comes from the second source register.

For immediate instructions, operand B comes from the decoded immediate.

Conceptually:

```text
operand_a = register_read_data1

if instruction uses immediate:
    operand_b = immediate
else:
    operand_b = register_read_data2
```

### 16.6 Verification

- Check that the decoder generates the correct ALU control.
- Check both operands.
- Observe the ALU result.
- Test arithmetic and logical instructions.
- Confirm that the result is written to the correct destination register when required.

## 17. Lab 8: Branch Implementation

### 17.1 Objective

Implement branch target calculation and branch control so that the PC can be redirected when a branch condition is satisfied.

### 17.2 Branch Target Address

The branch target is calculated by adding the sign-extended branch immediate to the branch instruction's PC:

\[
PC_{target} = PC + imm_B
\]

### 17.3 Branch Condition

The ALU or comparison logic evaluates the two source operands according to the branch instruction.

| Branch instruction | Condition |
|---|---|
| BEQ | `rs1 == rs2` |
| BNE | `rs1 != rs2` |
| BLT | Signed `rs1 < rs2` |
| BGE | Signed `rs1 >= rs2` |
| BLTU | Unsigned `rs1 < rs2` |
| BGEU | Unsigned `rs1 >= rs2` |

### 17.4 Branch Decision

Conceptually:

```text
if branch_instruction AND branch_condition_is_true:
    next_pc = branch_target
else:
    next_pc = pc + 4
```

### 17.5 PC Selection

\[
PC_{next} =
\begin{cases}
PC + imm_B, & \text{if branch is taken}\\
PC + 4, & \text{otherwise}
\end{cases}
\]

### 17.6 Branch Datapath

```text
             +------------------+
             | Current PC       |
             +--------+---------+
                      |
                      v
             +------------------+
             | Add Branch       |
             | Immediate        |
             +--------+---------+
                      |
                      v
                Branch Target
                      |
                      v
              +---------------+
              | PC Multiplexer|
              +-------+-------+
                      ^
                      |
             Branch Taken Signal
                      ^
                      |
              +---------------+
              | Comparison    |
              | Logic / ALU   |
              +---------------+
```

### 17.7 Branch Lab Procedure

1. Compute the branch target PC using `PC + immediate`.
2. Generate the branch-taken signal from the comparison result.
3. Modify the PC selection logic to use the previous cycle's branch target when the previous instruction was a taken branch.
4. Compile and simulate.
5. Check the PC redirection in the waveform.
6. Confirm that the program produces the expected sum of values 1 through 9.
<img width="1250" height="655" alt="Screenshot 2026-12-31 195959" src="https://github.com/user-attachments/assets/1e6f150b-907a-4942-ac2c-08ef9f7d0a91" />

### 17.8 Jump Address Notes

For completeness, the base ISA also defines jump instructions:

- `JAL`: target is `PC + imm_J`; the destination register receives `PC + 4`.
- `JALR`: target is `(rs1 + imm_I) & ~1`; the destination register receives `PC + 4`.

## 18. Sum of 1 to 9 Assembly Program

The workshop uses an instruction-memory test program that calculates the sum of integers from 1 through 9.

### 18.1 Expected Result

\[
1+2+3+4+5+6+7+8+9=45
\]

### 18.2 Example RISC-V Assembly

The following is a clear RV32I example of the calculation. It illustrates the intended program behavior; the exact instruction-memory contents in the workshop may use different registers or instruction encodings.

```asm
    addi x10, x0, 0      # x10 = sum = 0
    addi x11, x0, 1      # x11 = current number = 1
    addi x12, x0, 9      # x12 = final number = 9

loop:
    add  x10, x10, x11   # sum = sum + current number
    addi x11, x11, 1     # current number = current number + 1
    bge  x12, x11, loop  # repeat while 9 >= current number

done:
    jal  x0, done        # remain at done
```

At the end of the loop, register `x10` contains 45.

### 18.3 Execution Table

| Iteration | Number added | Running sum |
|---:|---:|---:|
| 1 | 1 | 1 |
| 2 | 2 | 3 |
| 3 | 3 | 6 |
| 4 | 4 | 10 |
| 5 | 5 | 15 |
| 6 | 6 | 21 |
| 7 | 7 | 28 |
| 8 | 8 | 36 |
| 9 | 9 | 45 |

### 18.4 Register Usage

| Register | Purpose |
|---|---|
| x10 | Accumulated sum |
| x11 | Current number |
| x12 | Final number, 9 |

## 19. Lab 9: Testbench

### 19.1 Objective

Create a test condition that tells Makerchip when the processor simulation has passed.

The workshop testbench slide checks the value stored in register `x10`, which contains the sum of the numbers 1 through 9.

### 19.2 Expected Value

\[
Expected\ Result = 1+2+3+4+5+6+7+8+9 = 45
\]

### 19.3 Test Condition Shown in the Workshop

The screenshot shows this TL-Verilog test expression:

```verilog
*passed = |cpu/xreg[10]>>5$value == (1+2+3+4+5+6+7+8+9);
```

This expression monitors the value of register `x10` in the CPU visualization and compares it with the expected sum, 45. The `>>5` stage reference and hierarchical signal path are specific to the workshop's TL-Verilog design.
<img width="1917" height="963" alt="Screenshot 2026-12-31 195305" src="https://github.com/user-attachments/assets/a6b6acf3-16f1-44db-a098-800150876226" />

### 19.4 Verification Steps

1. Run the processor simulation.
2. Allow the sum program to execute.
3. Monitor register `x10`.
4. Confirm that the final value is 45.
5. Check the Makerchip log for the passed message.

### 19.5 Expected Result

```text
Register x10 = 45

1 + 2 + 3 + 4 + 5 + 6 + 7 + 8 + 9 = 45

Test Status: PASSED
```

## 20. Simulation and Verification

Simulation is used to verify the processor's behavior before considering the design complete.

### 20.1 Signals to Observe

| Signal | What to verify |
|---|---|
| PC | Starts at zero and advances correctly |
| Instruction | Matches the instruction-memory contents |
| Opcode | Correctly identifies the instruction |
| `rs1` and `rs2` | Correct source-register indexes |
| `rd` | Correct destination-register index |
| Immediate | Correctly generated and sign-extended |
| Register read data | Matches the selected registers |
| ALU result | Matches the selected operation |
| Branch taken | Correctly reflects the branch condition |
| Branch target | Equals PC plus branch immediate |
| Register write enable | Asserted only for instructions that write a register |
| Register `x10` | Reaches the expected value of 45 |

### 20.2 Debugging Checklist

- Check the Makerchip log for syntax and compilation errors.
- Verify reset behavior.
- Verify the PC sequence.
- Verify instruction-memory addressing.
- Check instruction type and field decoding.
- Check immediate bit placement and sign extension.
- Confirm that register `x0` remains zero.
- Confirm that register writes occur only when enabled.
- Check ALU operation selection.
- Check branch comparisons and target calculation.
- Confirm that the testbench reports a pass.

## 21. Important Formulas and Concepts

### 21.1 Sequential PC

\[
PC_{next}=PC+4
\]

### 21.2 Instruction Memory Index

\[
Instruction\ Index=PC/4
\]

### 21.3 Branch Target

\[
Branch\ Target=PC+imm_B
\]

### 21.4 JAL Target

\[
JAL\ Target=PC+imm_J
\]

### 21.5 JALR Target

\[
JALR\ Target=(rs1+imm_I)\ \&\ \sim 1
\]

### 21.6 Sum of First n Natural Numbers

\[
S=\frac{n(n+1)}{2}
\]

For `n = 9`:

\[
S=\frac{9(9+1)}{2}=45
\]

### 21.7 Register File Storage

For 32 registers of 32 bits each:

\[
32\times32=1024\ bits
\]

## 22. Conclusion

The RISC-V MYTH Workshop provides practical experience in understanding and implementing the fundamental components of a RISC-V processor using TL-Verilog and Makerchip.

The labs build the processor step by step, beginning with the Program Counter and instruction fetch logic. They then introduce instruction decoding, immediate generation, register-file operations, ALU functionality, and branch control.

The final sum-of-1-to-9 program demonstrates how these components work together. The testbench verifies the processor by checking that register `x10` contains the expected result of 45.

Through these exercises, the workshop develops a practical understanding of processor datapaths, control logic, instruction execution, simulation, and hardware verification.
