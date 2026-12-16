RISC-V Architecture, Application Binary Interface (ABI) and RTL Design

## Table of Contents

1. [Introduction](#1-introduction)
2. [Application Programming Interface (API)](#2-application-programming-interface-api)
3. [Application Binary Interface (ABI)](#3-application-binary-interface-abi)
4. [Components of ABI](#4-components-of-abi)
5. [ABI and Registers](#5-abi-and-registers)
6. [RISC-V Data Types and Basic Operations](#6-risc-v-data-types-and-basic-operations)
7. [RISC-V Instruction Set Architecture (ISA)](#7-risc-v-instruction-set-architecture-isa)
8. [RISC-V Instruction Formats](#8-risc-v-instruction-formats)
9. [Load and Store Instructions](#9-load-and-store-instructions)
10. [Register Transfer Level (RTL)](#10-register-transfer-level-rtl)
11. [Relationship Between ISA, ABI and RTL](#11-relationship-between-isa-abi-and-rtl)
12. [C Program to Assembly Language Conversion](#12-c-program-to-assembly-language-conversion)
13. [Lab Experiment: Rewriting a C Program Using Assembly Language](#13-lab-experiment-rewriting-a-c-program-using-assembly-language)
14. [Execution Steps of the RISC-V Program](#14-execution-steps-of-the-risc-v-program)
15. [Execution Flow](#15-execution-flow)
16. [PicoRV32 Processor](#16-picorv32-processor)
17. [Overall RISC-V Design Flow](#17overall-risc-v-design-flow)
18. [Important RISC-V Commands](#18-important-risc-v-commands)
19. [Example Assembly Program](#19-example-assembly-program)
20. [Conclusion](#20-conclusion)

---

## 1. Introduction

RISC-V is an open-standard Instruction Set Architecture (ISA) based on Reduced Instruction Set Computer (RISC) principles. It defines the instructions that a processor can execute.

It provides a simple and flexible architecture for processor design, software development and hardware implementation.

**Main features:**
- Open-standard instruction set architecture.
- Simple and modular instruction design.
- Supports different processor implementations.
- Suitable for educational, research and commercial applications.

## 2. Application Programming Interface (API)

API stands for Application Programming Interface. It allows different software applications and libraries to communicate with each other.

**Functions of API:**
- Provides functions and services to application programs.
- Helps developers use existing software libraries.
- Defines how software components interact.
- Simplifies software development.

**Examples:** Java APIs, C standard libraries and C++ libraries.

## 3. Application Binary Interface (ABI)

ABI stands for Application Binary Interface. It defines the rules that allow compiled programs, libraries and the operating system to work together.

It acts as an interface between application programs and the system.

**Main functions of ABI:**
- Defines register usage.
- Specifies function calling conventions.
- Defines how arguments are passed to functions.
- Specifies how return values are transferred.
- Defines stack and memory usage.
- Provides conventions for system calls.
<img width="1288" height="562" alt="Screenshot 2026-12-16 203956" src="https://github.com/user-attachments/assets/7c17bff9-7f18-4f54-a6a2-7645ebd0bf16" />

## 4. Components of ABI

The main components involved in the software-to-hardware environment include:

| Component | Description |
|---|---|
| Application Program | Software written by the programmer, such as an email application. |
| Standard Libraries | Provide predefined functions used by applications, such as C standard libraries. |
| Operating System | Manages system resources and provides services to applications. |
| System Calls | Allow applications to request services from the operating system. |
| ISA | Defines the instructions executed by the processor, such as RISC-V, ARM and x86. |
| Hardware | Executes instructions using processor circuits and memory. |

## 5. ABI and Registers

Registers are small, fast storage locations inside the processor.

RISC-V has 32 general-purpose integer registers. Their width depends on the architecture:
- RV32: 32-bit registers.
- RV64: 64-bit registers.

### RISC-V Register Table

| Register | ABI Name | Usage |
|---|---|---|
| x0 | zero | Always contains zero |
| x1 | ra | Return address |
| x2 | sp | Stack pointer |
| x3 | gp | Global pointer |
| x4 | tp | Thread pointer |
| x5–x7 | t0–t2 | Temporary registers |
| x8 | s0/fp | Saved register / Frame pointer |
| x9 | s1 | Saved register |
| x10–x11 | a0–a1 | Function arguments and return values |
| x12–x17 | a2–a7 | Function arguments |
| x18–x27 | s2–s11 | Saved registers |
| x28–x31 | t3–t6 | Temporary registers |

### Caller-Saved and Callee-Saved Registers

- **Caller-saved registers:** The calling function must preserve values if they are needed after a function call.
- **Callee-saved registers:** The called function must restore these registers before returning if it modifies them.

## 6. RISC-V Data Types and Basic Operations

RISC-V supports operations on integer and floating-point data.

### Basic Data Sizes

| Data Size | Description |
|---|---|
| 8 bits | 1 byte |
| 32 bits | 1 word |
| 64 bits | 1 doubleword |

### Basic Operations

- Integer addition and subtraction.
- Floating-point addition and subtraction.
- Integer multiplication and division.
- Floating-point multiplication and division.

The available operations depend on the implemented RISC-V instruction extensions.

## 7. RISC-V Instruction Set Architecture (ISA)

ISA defines the set of instructions supported by a processor. It acts as an interface between software and hardware.

### Common RISC-V Instructions

| Instruction | Function |
|---|---|
| add | Adds two registers |
| sub | Subtracts two registers |
| addi | Adds an immediate value |
| ld | Loads a doubleword from memory |
| sd | Stores a doubleword into memory |
| mul | Multiplies two registers |
| div | Divides two registers |
| beq | Branches if two registers are equal |

*Note: `ld` and `sd` are RV64 instructions. RV32 uses instructions such as `lw` and `sw` for word-sized memory operations.*

## 8. RISC-V Instruction Formats

RISC-V instructions use different formats depending on the operation.

| Format | Purpose | Main Fields |
|---|---|---|
| R-Type | Register-to-register operations such as addition and subtraction | funct7, rs2, rs1, funct3, rd, opcode |
| I-Type | Immediate operations and load instructions | immediate, rs1, funct3, rd, opcode |
| S-Type | Store instructions | immediate, rs2, rs1, funct3, opcode |
| B-Type | Conditional branch instructions | Immediate and register fields |
| U-Type | Upper immediate instructions | Immediate, rd, opcode |
| J-Type | Jump instructions | Immediate, rd, opcode |

These formats define how instruction information is arranged in the machine code.

## 9. Load and Store Instructions

Load and store instructions transfer data between processor registers and memory.

**Examples:**

```asm
ld x8, 16(x23)
sd x8, 8(x23)
```

- `ld x8, 16(x23)` – Loads a 64-bit value from the memory address calculated using x23 + 16 into x8.
- `sd x8, 8(x23)` – Stores the 64-bit value in x8 at the memory address calculated using x23 + 8.

These instructions are important for accessing arrays, variables and other memory locations.

## 10. Register Transfer Level (RTL)

RTL stands for Register Transfer Level. It describes the operation of digital hardware in terms of data transfers between registers and the operations performed on that data.

RTL is used to represent processor functionality before hardware implementation.

### Importance of RTL

- Describes data movement between registers.
- Represents arithmetic and logical operations.
- Defines processor control operations.
- Helps in designing and verifying digital circuits.
- Provides a description that can be used for logic synthesis.

RTL is commonly written using hardware description languages such as Verilog, SystemVerilog and VHDL.


### Example RTL Code

```verilog
module adder (
    input  [3:0] a,
    input  [3:0] b,
    output [4:0] sum
);

assign sum = a + b;

endmodule
```

This Verilog module describes a simple adder that adds two 4-bit inputs and produces a 5-bit output.

## 11. Relationship Between ISA, ABI and RTL

- **ISA:** Defines what instructions a processor can execute.
- **ABI:** Defines how compiled software communicates with libraries and the operating system.
- **RTL:** Describes how processor hardware performs the operations required by its instruction set.

Together, these concepts connect software applications with processor hardware.

## 12. C Program to Assembly Language Conversion

A C program can be converted into RISC-V assembly language using a compiler.

### Conversion Process

1. Write the program in C language.
2. Compile the C program using a RISC-V compiler.
3. Generate RISC-V assembly instructions.
4. Use registers to store operands and intermediate results.
5. Assemble and link the program.
6. Execute the instructions using a compatible processor or simulator.


## 13. Lab Experiment: Rewriting a C Program Using Assembly Language

### Aim

To rewrite a C program using RISC-V assembly language and understand the interaction between software and processor hardware.

### C Program

```c
#include <stdio.h>

extern int load(int x, int y);

int main() {
    int result = 0;
    int count = 9;

    result = load(0, count + 1);

    printf("Sum of numbers from 1 to %d is %d\n",
           count, result);

    return 0;
}
```
<img width="1130" height="626" alt="Screenshot 2026-12-16 205847" src="https://github.com/user-attachments/assets/a2a317f5-4800-470b-bfde-f860be091d92" />
### Explanation

- `#include <stdio.h>` includes the standard input/output library.
- `extern int load(int x, int y);` declares an external function implemented separately.
- `result = 0` initializes the result variable.
- `count = 9` sets the upper limit.
- `load(0, count + 1)` calls the assembly function with arguments 0 and 10.
- `printf()` displays the calculated sum.

The assembly function performs the summation, while the C program handles function calling and output.

### Example Assembly Implementation

```asm
.global load

load:
    li t0, 1
    li a0, 0

loop:
    bge t0, a1, done
    add a0, a0, t0
    addi t0, t0, 1
    j loop

done:
    ret
```

**Explanation:**
- `li t0, 1` initializes the counter to 1.
- `li a0, 0` initializes the sum to zero.
- `bge t0, a1, done` checks whether the counter has reached the limit.
- `add a0, a0, t0` adds the counter to the sum.
- `addi t0, t0, 1` increments the counter.
- `j loop` repeats the loop.
- `ret` returns the result in register `a0`.

For the given input, the expected result is:

\[
1+2+3+4+5+6+7+8+9=45
\]

**Output:**

```text
Sum of numbers from 1 to 9 is 45
```
<img width="920" height="705" alt="Screenshot 2026-12-16 204911" src="https://github.com/user-attachments/assets/9658d3ca-f544-4a89-998d-1ff04beaa963" />
## 14. Execution Steps of the RISC-V Program

1. **Write the C Program:** Create a C program to perform a specific operation, such as calculating the sum of numbers from 1 to 9.
2. **Compilation:** The compiler translates the C program into RISC-V assembly instructions.
3. **Assembly Code Generation:** The program is represented using instructions such as `add`, `addi`, `ld` and `sd`.
4. **Instruction Fetch:** The processor fetches instructions from memory using the Program Counter (PC).
5. **Instruction Decode:** The control unit identifies the instruction and determines the required operation and registers.
6. **Register Read:** The processor reads the required operands from registers.
7. **Instruction Execution:** The ALU performs arithmetic or logical operations.
8. **Memory Access:** Load and store instructions access memory when required.
9. **Write Back:** The calculated result is stored in the destination register.
10. **Program Completion:** The program finishes execution and displays the final result.

## 15. Execution Flow

```text
Start
  |
  v
Write C Program
  |
  v
Compile C Program
  |
  v
Generate Assembly Code
  |
  v
Fetch Instruction
  |
  v
Decode Instruction
  |
  v
Read Registers
  |
  v
Execute Operation
  |
  v
Memory Access
  |
  v
Write Back Result
  |
  v
Display Output
  |
  v
End
```

## 16. PicoRV32 Processor

PicoRV32 is a small, configurable 32-bit RISC-V processor core written in Verilog HDL.

It implements the RISC-V instruction set architecture and is suitable for FPGA and ASIC-based designs.

### Features of PicoRV32

- Based on the RISC-V architecture.
- Written in Verilog HDL.
- Small hardware footprint.
- Configurable processor features.
- Supports processor simulation and verification.
- Suitable for FPGA and hardware implementation.

### Applications

- Embedded systems.
- FPGA-based processor designs.
- Educational projects.
- RISC-V architecture research.
- Digital hardware development.

**Note:** PicoRV32 is a 32-bit processor core. Therefore, RV64-specific instructions such as `ld` and `sd` from the earlier RV64 examples do not apply directly to PicoRV32.

<img width="802" height="550" alt="Screenshot 2026-12-16 211116" src="https://github.com/user-attachments/assets/f6466d9f-a21c-4052-b655-d3137f6ecc24" />

### Simulation of PicoRV32

For PicoRV32 simulation, the processor Verilog source, testbench and any required memory or supporting modules must be included.

An example compilation command is:

```bash
iverilog -g2012 -o sim picorv32.v testbench.v
```

Run the simulation:

```bash
vvp sim
```

View the waveform:

```bash
gtkwave dump.vcd
```


## 17. Overall RISC-V Design Flow

The software and hardware design processes are related, but they are not the same sequence.

### Software Execution Flow

```text
C Program
    |
    v
Compiler
    |
    v
Assembly Language
    |
    v
Machine Instructions
    |
    v
Processor Execution
    |
    v
Final Output
```

The ISA defines the machine instructions, while the ABI specifies the conventions used by compiled programs.

### Hardware Design Flow

```text
Processor Specification
    |
    v
ISA Implementation
    |
    v
RTL Design (Verilog)
    |
    v
Testbench Development
    |
    v
Simulation and Verification
    |
    v
Logic Synthesis
    |
    v
Processor Hardware
```

RTL describes the hardware implementation, while simulation and verification help check its functionality before hardware implementation.

## 18. Important RISC-V Commands

### 18.1 RISC-V Compiler Commands

These commands are used to compile C programs for RISC-V architecture.

**Compile a C program:**

```bash
riscv64-unknown-elf-gcc -o program program.c
```

**Generate assembly code:**

```bash
riscv64-unknown-elf-gcc -S program.c -o program.s
```

**Generate an object file:**

```bash
riscv64-unknown-elf-gcc -c program.c -o program.o
```

**Generate assembly with optimization disabled:**

```bash
riscv64-unknown-elf-gcc -S -O0 program.c -o program.s
```

### 18.2 Assembly and Linking Commands

**Assemble an assembly file:**

```bash
riscv64-unknown-elf-as program.s -o assembly.o
```

**Compile and link C and assembly files:**

```bash
riscv64-unknown-elf-gcc -O0 -c main.c -o main.o
riscv64-unknown-elf-gcc -c load.s -o load.o
riscv64-unknown-elf-gcc main.o load.o -o program
```

### 18.3 Execute a RISC-V Program

For a Linux-targeted RISC-V executable using QEMU:

```bash
qemu-riscv64 ./program
```

For a Linux-targeted RISC-V executable using Spike and its proxy kernel:

```bash
spike pk program
```

The appropriate compiler, simulator and execution command depend on the target environment and installed toolchain.

### 18.4 View Assembly Instructions

```bash
riscv64-unknown-elf-objdump -d program
```

Displays the disassembled machine instructions.

### 18.5 View Object File Information

```bash
riscv64-unknown-elf-readelf -h program
```

Displays information about the ELF executable or object file.

### 18.6 Common RISC-V Assembly Instructions

| Instruction | Description |
|---|---|
| add | Adds two registers |
| sub | Subtracts two registers |
| addi | Adds an immediate value |
| mul | Multiplies two registers |
| div | Divides two registers |
| ld | Loads a doubleword (RV64) |
| sd | Stores a doubleword (RV64) |
| lw | Loads a word |
| sw | Stores a word |
| beq | Branch if equal |
| bne | Branch if not equal |
| jal | Jump and link |
| jalr | Jump and link register |

*Note: The `riscv64-unknown-elf-` prefix is an example. Use the compiler prefix and commands matching your installed RISC-V toolchain. Bare-metal and Linux-targeted programs also require different execution environments.*

## 19. Example Assembly Program

```asm
.global add_numbers

add_numbers:
    add a0, a0, a1
    ret
```

### Explanation

- `.global add_numbers` makes the function available to other files.
- `add a0, a0, a1` adds the two arguments.
- `ret` returns control to the calling function.

The result is returned through register `a0` according to the RISC-V ABI.

## 20. Conclusion

RISC-V provides an open and flexible architecture for processor development. API and ABI help software components communicate, while ISA defines the instructions supported by the processor. Registers and instruction formats help in understanding program execution.

RTL describes the internal hardware operations required to execute instructions. PicoRV32 provides an example of a RISC-V processor implementation using Verilog HDL. Testbenches and simulation help verify the processor's functionality before hardware implementation.

The C-to-Assembly conversion experiment demonstrates how a high-level program can be implemented using RISC-V assembly language and executed by processor hardware.

**Overall, the study of RISC-V, ABI, RTL, PicoRV32, testbenches and simulation provides an understanding of both software execution and hardware design.**
