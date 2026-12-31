# Complete Pipelined RISC-V CPU micro-architecture
# Pipelining Your RISC-V

## Overview

This module focuses on designing and implementing a pipelined RISC-V processor using **TL-Verilog and Makerchip IDE**. It explains how instructions are processed through different pipeline stages to improve processor performance and instruction throughput.

The implementation gradually develops a RISC-V processor by introducing pipeline stages, waterfall diagrams, hazard handling, register file bypassing, instruction decoding, ALU operations, data memory integration, and jump instructions.

The processor follows the RV32I base instruction set architecture (ISA).
<img width="1200" height="615" alt="Screenshot 2026-12-31 205051" src="https://github.com/user-attachments/assets/838ed93f-470c-45d0-80eb-3c90ac638a5d" />

## Objectives

- Understand the fundamentals of RISC-V pipelining.
- Learn how instructions execute across multiple pipeline stages.
- Understand waterfall diagrams and pipeline hazards.
- Implement valid signals and register file bypassing.
- Develop instruction decoding for RV32I instructions.
- Design ALU operations for arithmetic and logical instructions.
- Integrate data memory for load and store operations.
- Implement conditional branches and jump instructions.
- Simulate and debug the processor using Makerchip IDE.

## Tools and Technologies

| Tool / Technology | Purpose |
|---|---|
| TL-Verilog | Hardware description and pipeline design |
| Makerchip IDE | Online RTL design and simulation environment |
| RISC-V | Processor instruction set architecture |
| RV32I | 32-bit base integer instruction set |
| Waveform Viewer | Verification of signal timing |
| Verilog | Hardware description language |

## Table of Contents

1. [Pipelining Your RISC-V](#1-pipelining-your-risc-v)
2. [Waterfall Logic Diagram](#2-waterfall-logic-diagram)
3. [RISC-V Waterfall Diagram and Hazards](#3-risc-v-waterfall-diagram-and-hazards)
4. [Lab: 3-Cycle `$valid`](#4-lab-3-cycle-valid)
5. [Register File Bypass](#5-register-file-bypass)
6. [Lab: 3-Cycle RISC-V](#6-lab-3-cycle-risc-v)
7. [Lab: Branches](#7-lab-branches)
8. [Lab: Complete Instruction Decode](#8-lab-complete-instruction-decode)
9. [Lab: Complete ALU](#9-lab-complete-alu)
10. [Lab: Load Data](#10-lab-load-data)
11. [Lab: Jumps](#11-lab-jumps)

---

## 1. Pipelining Your RISC-V

### Introduction

Pipelining is a technique used in processor design to improve instruction execution efficiency. Instead of completing one instruction before starting another, pipelining divides instruction execution into multiple stages. Different instructions can then be processed simultaneously in different stages.

In this RISC-V implementation, pipeline stages are represented using TL-Verilog timing markers such as `@0`, `@1`, and `@2`.

### Main Pipeline Components

- **PC (Program Counter):** Stores the address of the next instruction.
- **PC MUX:** Selects the next instruction address.
- **Incrementer (+1):** Calculates the next sequential instruction address.
- **Instruction Memory (IMem Rd):** Reads instructions from memory.
- **Decoder (Dec):** Identifies the instruction type and operation.
- **Register File Read (RF Rd):** Reads source operands.
- **Comparator:** Compares values for branch instructions.
- **ALU:** Performs arithmetic and logical operations.
- **Register File Write (RF Wr):** Writes the result back into the register file.

### Pipeline Stages

| Stage | Operation |
|---|---|
| `@0` | Program counter and instruction fetch |
| `@1` | Instruction decoding and register reading |
| `@2` | ALU execution and register writeback |

### Important Concept

The `>>1` operator is used to align signals across pipeline cycles. It helps transfer information from one pipeline stage to another.

**Advantages:**
- Improves instruction throughput.
- Allows multiple instructions to execute simultaneously.
- Makes better use of processor hardware.
- Improves overall processor efficiency.

## 2. Waterfall Logic Diagram

### Introduction

A waterfall diagram represents how multiple instructions move through different pipeline stages over time.

Each instruction enters the pipeline at a different cycle. While one instruction is being decoded, another instruction can be fetched, and an earlier instruction can be written back.

### Pipeline Organization

| Pipeline Stage | Function |
|---|---|
| `@0` | PC, Instruction Memory, Incrementer |
| `@1` | Instruction Decode, Register Read, Comparator, ALU |
| `@2` | Register File Write |

### Working Principle

1. The processor fetches an instruction.
2. The instruction moves to the decoding stage.
3. Source register values are read.
4. The ALU performs the required operation.
5. The final result is written into the register file.

The `>>1` operator shifts signals between pipeline instances to maintain correct timing and alignment.

### Importance

Waterfall diagrams help visualize instruction execution, identify dependencies, understand pipeline timing, and analyze processor performance.
<img width="1297" height="605" alt="Screenshot 2026-12-31 205108" src="https://github.com/user-attachments/assets/7298ec7b-3608-4dd5-a0aa-b96ac3872145" />

## 3. RISC-V Waterfall Diagram and Hazards

### Introduction

The RISC-V waterfall diagram illustrates instruction execution through a five-stage pipeline.

It represents the flow of instructions from program counter calculation to register writeback.

### Five Pipeline Stages

| Stage | Name | Description |
|---|---|---|
| P | Next PC | Calculates the next instruction address |
| D | Fetch / Decode | Fetches and decodes the instruction |
| R | Register Read | Reads source register values |
| E | Execute | Performs ALU operations |
| W | Register Write | Stores the result in the destination register |

### Example Program

```asm
loop: add  a4, a3, a4
      addi a3, a3, 1
      blt  a3, a2, loop
```

**Explanation:**

- `add`: Adds the values in registers `a3` and `a4`.
- `addi`: Increments the value of register `a3` by 1.
- `blt`: Branches back to `loop` if `a3` is less than `a2`.
<img width="1285" height="541" alt="Screenshot 2026-12-31 205132" src="https://github.com/user-attachments/assets/8b646d59-73f7-42ff-9d7b-2b9561d66b59" />

### Pipeline Hazards

A pipeline hazard occurs when an instruction cannot execute in its expected pipeline cycle because of a dependency or change in program flow.

**Types of hazards:**

1. **Data Hazard:** Occurs when an instruction depends on the result of a previous instruction.
2. **Control Hazard:** Occurs when a branch or jump changes the normal instruction flow.
3. **Structural Hazard:** Occurs when multiple instructions require the same hardware resource simultaneously.

### Hazard Handling

- Data forwarding and register bypassing help resolve data dependencies.
- Valid signal control helps prevent incorrect instructions from executing.
- Branch redirection changes the PC to the correct target address.

## 4. Lab: 3-Cycle `$valid`

### Introduction

The `$valid` signal indicates whether the instruction present in a pipeline stage is valid and should be processed.

It is useful for controlling instruction execution and preventing invalid instructions from affecting processor results.
<img width="1262" height="691" alt="Screenshot 2026-12-31 205200" src="https://github.com/user-attachments/assets/8371468e-8631-43bf-bf23-77c022d59d9d" />

### Objectives

- Generate the initial valid signal.
- Propagate validity across pipeline stages.
- Control instruction execution during reset.
- Verify the signal using waveforms.

### Implementation

The lab introduces `$start` and `$valid` signals across stages `@0` to `@3`.

**Logic:**

```verilog
$valid = $reset ? 1'b0 :
         $start ? 1'b1 :
         >>3$valid;
```

### Lab Steps

1. Create `$start` to generate the first valid pulse.
2. Create `$valid` and assign zero during reset.
3. Set `$valid` to one when `$start` is active.
4. Otherwise, propagate the previous valid signal.
5. Verify the waveform in Makerchip.

### Expected Waveform Signals

- `@0$reset`
- `@0$start`
- `@0$valid`

## 5. Register File Bypass

### Introduction

Register file bypassing, also called data forwarding, is a technique used to handle data dependencies between instructions.

Normally, an instruction reads its operands from the register file. However, the required result might still be in the pipeline and may not have been written back yet.

Bypassing forwards the available result directly to the dependent instruction.

### Working Principle

1. An instruction generates a result in the ALU.
2. A following instruction requires that result.
3. The bypass logic checks whether the required register value is available from an earlier pipeline instruction.
4. A multiplexer selects either the register file value or the forwarded value.
5. The selected operand is supplied to the ALU.
<img width="1242" height="687" alt="Screenshot 2026-12-31 205318" src="https://github.com/user-attachments/assets/a297e175-eceb-4c77-ab72-e247aba80b27" />

### Important Concepts

- Register file read and write alignment.
- Forwarding paths.
- Multiplexer-based operand selection.
- Data dependency handling.
- `>>3` signal alignment.

### Advantages

- Reduces data hazards.
- Avoids unnecessary pipeline stalls.
- Improves instruction execution efficiency.
- Maintains correct operand values.

## 6. Lab: 3-Cycle RISC-V

### Introduction

This lab develops a three-cycle RISC-V processor by dividing the processor logic into separate pipeline stages.

It integrates instruction fetching, decoding, register reading, ALU operations, and register writeback.

### Important Signals

- `>>3$br_tgt_pc`: Branch target program counter.
- `>>3$valid_taken_br`: Indicates a valid taken branch.
- `>>3$inc_pc`: Incremented program counter.
- `>>3$valid`: Propagates instruction validity.

### Register File Integration

The register file is instantiated using:

```verilog
m4+rf(@2, @3)
```

This configuration indicates register file read and write stages with the required pipeline alignment.

Because the previous two instructions do not update the register file in this lab arrangement, `>>1`, `>>2`, and `>>3` can be functionally equivalent for the discussed alignment.

### Lab Steps

1. Divide the processor into pipeline stages.
2. Add the required stage markers.
3. Move the existing logic into the appropriate stages.
4. Integrate the register file using `m4+rf(@2, @3)`.
5. Debug and verify the design.

### Expected Outcome

A working three-cycle RISC-V processor with instruction processing and pipeline control.

## 7. Lab: Branches

### Introduction

Branch instructions change the normal sequential execution of a program based on a condition.

For example, `BEQ` branches when two registers are equal, while `BLT` branches when one register is less than another.
<img width="1237" height="655" alt="Screenshot 2026-12-31 205451" src="https://github.com/user-attachments/assets/58070315-82c0-4b3d-b98c-15e05761dc94" />

### Common Branch Instructions

| Instruction | Function |
|---|---|
| BEQ | Branch if equal |
| BNE | Branch if not equal |
| BLT | Branch if less than (signed) |
| BGE | Branch if greater than or equal (signed) |
| BLTU | Branch if less than (unsigned) |
| BGEU | Branch if greater than or equal (unsigned) |

### Working Principle

1. The processor decodes the branch instruction.
2. The required register values are read.
3. The comparator evaluates the branch condition.
4. If the condition is true, the branch target address is selected.
5. Otherwise, sequential instruction execution continues.

### Valid Signal and Branch Handling

When a branch is taken, instructions already fetched from the sequential path may become invalid.

These instructions must be squashed or flushed to prevent incorrect execution.

### Lab Steps

1. Replace the `@1 $valid` assignment with the `@3 $valid` assignment.
2. Update validity based on the absence of a valid `$taken_br` in the previous two instructions.
3. Increment PC every cycle instead of every three cycles.
4. Maintain the existing three-cycle branch PC redirection.
5. Debug and save the design outside Makerchip.

## 8. Lab: Complete Instruction Decode

### Introduction

Instruction decoding is the process of identifying the operation represented by a machine instruction.

The RISC-V instruction decoder examines the opcode, `funct3`, and `funct7` fields to identify the instruction and generate the appropriate control signals.

This lab implements RV32I base instruction decoding, excluding `FENCE`, `ECALL`, and `EBREAK`.
<img width="1265" height="675" alt="Screenshot 2026-12-31 205505" src="https://github.com/user-attachments/assets/62f5a402-480e-4201-bc8e-28d28176b8b2" />

### Main Instruction Fields

| Field | Description |
|---|---|
| Opcode | Identifies the instruction category |
| `rd` | Destination register |
| `rs1` | First source register |
| `rs2` | Second source register |
| `funct3` | Identifies the operation type |
| `funct7` | Provides additional operation information |
| Immediate | Constant value used by instructions |

### Instruction Categories

- **R-Type:** Register-to-register operations.
- **I-Type:** Immediate arithmetic and load operations.
- **S-Type:** Store operations.
- **B-Type:** Conditional branch operations.
- **U-Type:** Upper immediate operations.
- **J-Type:** Jump operations.

### Instruction Decode Logic

Example:

```verilog
$dec_bits[10:0] = {$funct7[5], $funct3, $opcode};
$is_beq = $dec_bits ==? 11'bx_000_1100011;
```

Here, the instruction fields are combined and compared with a predefined pattern to identify the BEQ instruction.

### RV32I Instruction Decode Table

#### Upper, Branch, Jump, Store, Load and Immediate Instructions

| Instruction | Opcode | funct3 |
|---|---|---|
| LUI | `0110111` | — |
| AUIPC | `0010111` | — |
| JAL | `1101111` | — |
| JALR | `1100111` | `000` |
| BEQ | `1100011` | `000` |
| BNE | `1100011` | `001` |
| BLT | `1100011` | `100` |
| BGE | `1100011` | `101` |
| BLTU | `1100011` | `110` |
| BGEU | `1100011` | `111` |
| LB | `0000011` | `000` |
| LH | `0000011` | `001` |
| LW | `0000011` | `010` |
| LBU | `0000011` | `100` |
| LHU | `0000011` | `101` |
| SB | `0100011` | `000` |
| SH | `0100011` | `001` |
| SW | `0100011` | `010` |
| ADDI | `0010011` | `000` |
| SLTI | `0010011` | `010` |

#### Immediate ALU and R-Type Instructions

| Instruction | funct7[5] | funct3 | Opcode |
|---|---|---|---|
| SLTIU | — | `011` | `0010011` |
| XORI | — | `100` | `0010011` |
| ORI | — | `110` | `0010011` |
| ANDI | — | `111` | `0010011` |
| SLLI | `0` | `001` | `0010011` |
| SRLI | `0` | `101` | `0010011` |
| SRAI | `1` | `101` | `0010011` |
| ADD | `0` | `000` | `0110011` |
| SUB | `1` | `000` | `0110011` |
| SLL | `0` | `001` | `0110011` |
| SLT | `0` | `010` | `0110011` |
| SLTU | `0` | `011` | `0110011` |
| XOR | `0` | `100` | `0110011` |
| SRL | `0` | `101` | `0110011` |
| SRA | `1` | `101` | `0110011` |
| OR | `0` | `110` | `0110011` |
| AND | `0` | `111` | `0110011` |

### Lab Steps

1. Implement the remaining RV32I instruction decoding logic, excluding load instructions initially.
2. Generate individual control signals for each instruction.
3. Generate `$is_load` using the load opcode.
4. Verify instruction decoding.
5. Save the completed design.

## 9. Lab: Complete ALU

### Introduction

The Arithmetic Logic Unit (ALU) is an important component of the processor. It performs arithmetic, logical, comparison, and shift operations based on the decoded instruction.

In this lab, the ALU is extended to support the required RV32I operations.

### ALU Operations

#### Arithmetic Operations

| Instruction | Operation |
|---|---|
| ADD | Adds two register values |
| SUB | Subtracts two register values |
| ADDI | Adds an immediate value |
| AUIPC | Adds PC and immediate |

#### Logical Operations

| Instruction | Operation |
|---|---|
| AND | Bitwise AND |
| OR | Bitwise OR |
| XOR | Bitwise XOR |
| ANDI | Immediate AND |
| ORI | Immediate OR |
| XORI | Immediate XOR |

#### Shift Operations

| Instruction | Operation |
|---|---|
| SLL | Logical left shift |
| SRL | Logical right shift |
| SRA | Arithmetic right shift |
| SLLI | Immediate left shift |
| SRLI | Immediate right shift |
| SRAI | Immediate arithmetic right shift |

#### Comparison Operations

| Instruction | Operation |
|---|---|
| SLT | Set if less than (signed) |
| SLTU | Set if less than (unsigned) |
| SLTI | Immediate signed comparison |
| SLTIU | Immediate unsigned comparison |

### ALU Result Expressions

| Instruction | Expression |
|---|---|
| ANDI | `$src1_value & $imm;` |
| ORI | `$src1_value \| $imm;` |
| XORI | `$src1_value ^ $imm;` |
| ADDI | `$src1_value + $imm;` |
| SLLI | `$src1_value << $imm[5:0];` |
| SRLI | `$src1_value >> $imm[5:0];` |
| AND | `$src1_value & $src2_value;` |
| OR | `$src1_value \| $src2_value;` |
| XOR | `$src1_value ^ $src2_value;` |
| ADD | `$src1_value + $src2_value;` |
| SUB | `$src1_value - $src2_value;` |
| SLL | `$src1_value << $src2_value[4:0];` |
| SRL | `$src1_value >> $src2_value[4:0];` |
| SLTU | `$src1_value < $src2_value;` |
| SLTIU | `$src1_value < $imm;` |
| LUI | `{$imm[31:12], 12'b0};` |
| AUIPC | `$pc + $imm;` |
| JAL | `$pc + 4;` |
| JALR | `$pc + 4;` |
| SRAI | `{{32{$src1_value[31]}}, $src1_value} >> $imm[4:0];` |
| SLT | `($src1_value[31] == $src2_value[31]) ? $sltu_rslt : {31'b0, $src1_value[31]};` |
| SLTI | `($src1_value[31] == $imm[31]) ? $sltiu_rslt : {31'b0, $src1_value[31]};` |
| SRA | `{{32{$src1_value[31]}}, $src1_value} >> $src2_value[4:0];` |

### Important Concepts

- Signed and unsigned comparisons.
- Logical versus arithmetic shifts.
- Immediate generation.
- ALU operand selection.
- Result generation.
- Intermediate signals `$sltu_rslt` and `$sltiu_rslt`.

### Lab Steps

1. Implement the arithmetic operations.
2. Add logical and shift operations.
3. Implement comparison operations.
4. Generate the correct result for each instruction.
5. Verify ALU outputs through simulation.

## 10. Lab: Load Data

### Introduction

Data memory is used to store and retrieve data during program execution.

In RISC-V, load instructions transfer data from memory into registers, while store instructions transfer register data into memory.

This lab integrates a small data memory module (`dmem`) into the processor pipeline.
<img width="1241" height="602" alt="Screenshot 2026-12-31 205712" src="https://github.com/user-attachments/assets/814d56c4-d1c0-4971-8d58-f475f05fc065" />

### Data Memory Specifications

- Memory type: Mini 1-R/W memory.
- Number of entries: 16.
- Data width: 32 bits.
- Memory integration stage: `@4`.
- Load data alignment stage: `@5`.

### Memory Interface Signals

| Signal | Description |
|---|---|
| `$reset` | Reset signal |
| `$dmem_wr_en` | Memory write enable |
| `$dmem_addr[3:0]` | Memory address |
| `$dmem_wr_data[31:0]` | Data written into memory |
| `$dmem_rd_en` | Memory read enable |
| `$dmem_rd_index[5:0]` | Read index |
| `$dmem_rd_data` | Data read from memory |

### Load Instructions

| Instruction | Description |
|---|---|
| LB | Load byte |
| LH | Load halfword |
| LW | Load word |
| LBU | Load byte unsigned |
| LHU | Load halfword unsigned |

### Store Instructions

| Instruction | Description |
|---|---|
| SB | Store byte |
| SH | Store halfword |
| SW | Store word |

### Working Principle

1. The processor generates the memory address.
2. The memory read or write enable is activated.
3. For a store instruction, register data is written into memory.
4. For a load instruction, data is retrieved from memory.
5. The loaded data is aligned with the appropriate pipeline stage and written into the destination register.

### Lab Steps

1. Uncomment the data memory module:

   ```verilog
   //m4+dmem(@4).
   ```

2. Connect the reset and memory control signals.
3. Connect the address, read, and write data signals.
4. Use address bits `[5:2]` as specified by the lab interface.
5. Verify memory read and write operations.

## 11. Lab: Jumps

### Introduction

Jump instructions are used to change the normal sequential flow of program execution.

RISC-V provides two main jump instructions: JAL (Jump and Link) and JALR (Jump and Link Register).

Both instructions save the return address in a destination register and transfer control to a new program address.
<img width="1222" height="627" alt="Screenshot 2026-12-31 210110" src="https://github.com/user-attachments/assets/3ea90fa1-81d6-4957-a3d4-2f58316acfd0" />

### Jump Instructions

| Instruction | Description |
|---|---|
| JAL | Jump to a PC-relative target address and save the return address |
| JALR | Jump to an address calculated using a source register and immediate |
<img width="1227" height="650" alt="Screenshot 2026-12-31 210124" src="https://github.com/user-attachments/assets/3fdb5b1b-df80-4689-849b-b184f757849a" />

### Working Principle

**JAL:**

- Calculates the target address using the current PC and immediate.
- Stores `PC + 4` in the destination register.
- Updates the PC to the jump target.

**JALR:**

- Calculates the target using the source register and immediate.
- Clears the least significant bit of the calculated target address.
- Stores `PC + 4` in the destination register.
- Updates the PC to the calculated target.

### Important Signals

- `$is_jump`: Identifies JAL and JALR instructions.
- `$jalr_tgt_pc`: Stores the calculated JALR target address.
- `$br_tgt_pc`: Stores the PC-relative branch or jump target.
- `$valid`: Controls valid instruction execution.

### Lab Steps

1. Define `$is_jump` to identify JAL and JALR.
2. Generate invalid cycles similar to branch handling.
3. Calculate `$jalr_tgt_pc` using `SRC1 + IMM`.
4. Select the appropriate PC target for JAL and JALR.
5. Verify jump operations and return address generation.

### Expected Outcome

Successful integration of jump instructions into the pipelined RISC-V processor.

---

## Overall Learning Outcomes

After completing all 11 sections, the following concepts are covered:

1. RISC-V processor architecture and pipelining.
2. Pipeline stages and instruction execution.
3. Waterfall diagrams and pipeline timing.
4. Data, control, and structural hazards.
5. Valid signal generation and propagation.
6. Register file bypassing and data forwarding.
7. Three-cycle RISC-V processor implementation.
8. RV32I instruction decoding.
9. Arithmetic and logical ALU operations.
10. Data memory integration and load/store instructions.
11. Conditional branches and jump instructions.

## Conclusion

This project provides practical exposure to pipelined processor design using TL-Verilog and Makerchip IDE. Starting from basic pipelining concepts, it gradually develops a RISC-V processor with instruction decoding, ALU operations, register file bypassing, memory access, branch handling, and jump functionality.

The exercises help understand how modern processors execute multiple instructions efficiently using pipeline stages, control signals, and hazard-handling techniques.

**Technologies:** TL-Verilog | Makerchip IDE | RISC-V | RV32I | Processor Design
