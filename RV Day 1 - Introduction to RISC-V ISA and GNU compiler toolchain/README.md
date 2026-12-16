# RISC-V Instruction Set Architecture (ISA)

## Overview

RISC-V is an open and modular **Reduced Instruction Set Computer
(RISC)** architecture. Its Instruction Set Architecture (ISA) defines
the instructions that software can use to communicate with the processor
hardware.

An ISA acts as an **abstract interface between software and hardware**.
A program written in a high-level language is translated into machine
instructions that the processor can execute.

These notes introduce the RISC-V instruction flow, basic integer
operations, RV64I concepts, number representation, and example C
programs.

## 1. RISC-V ISA and Program Execution

### What is an ISA?

An Instruction Set Architecture specifies the instructions and
programmer-visible features supported by a processor. It is the
interface between the software running on a computer and the underlying
hardware.

The notes refer to a RISC-V implementation using a **PicoRV32 CPU
core**. The ISA is the architectural interface; a CPU core is a hardware
implementation of an instruction set.
<img width="1912" height="1078" alt="Screenshot 2026-12-16 183708" src="https://github.com/user-attachments/assets/c868b4db-e0d0-4c74-9f5c-fa6cab1ed2a4" />

### Program execution flow

A typical program follows this path:

1.  A program is written in a high-level language such as C, C++, Visual
    Basic or Java.
2.  A compiler translates the source program into lower-level
    instructions.
3.  The operating system and executable format provide the environment
    needed to load and run the program.
4.  Assembly instructions are converted into machine code by an
    assembler.
5.  The processor hardware executes the machine-code instructions.

``` text
High-level source program
(C / C++ / Java, etc.)
          |
          v
       Compiler
          |
          v
 Assembly instructions
          |
          v
       Assembler
          |
          v
    Machine code
   (binary instructions)
          |
          v
    Processor hardware
```

The processor operates on machine-code instructions represented as
binary values (0s and 1s).

### Role of the operating system

The operating system provides services that help programs run,
including:

-   Handling input/output (I/O) operations.
-   Allocating and managing memory.
-   Providing low-level system functions.

## 2. Integer Addition in C

The following C program reads two integers, adds them, and displays the
sum.

``` c
#include <stdio.h>

int main()
{
    int num1, num2;
    register int sum;

    printf("\nEnter Number 1: ");
    scanf("%d", &num1);

    printf("\nEnter Number 2: ");
    scanf("%d", &num2);

    sum = num1 + num2;

    printf("\nSum of numbers: %d", sum);
    printf("\n");

    return 0;
}
```

### Explanation

-   `num1` and `num2` store the two input integers.
-   `scanf()` reads the values entered by the user.
-   The expression `num1 + num2` performs integer addition.
-   The result is stored in `sum`.
-   `printf()` displays the result.

The `register` keyword is shown as in the notes. Modern compilers may
ignore this storage-class hint and choose registers automatically.

## 3. Integer Multiplication and Division in C

This program reads two integers and calculates their product and
quotient.

``` c
#include <stdio.h>

int main()
{
    int n1, n2;
    int mul, div;

    printf("\nEnter the Number 1: ");
    scanf("%d", &n1);

    printf("\nEnter the Number 2: ");
    scanf("%d", &n2);

    mul = n1 * n2;

    printf("\nInteger multiplication of numbers: %d", mul);

    if (n2 != 0)
    {
        div = n1 / n2;
        printf("\nInteger division of numbers: %d", div);
    }
    else
    {
        printf("\nDivision by zero is not possible.");
    }

    printf("\n");
    return 0;
}
```

### Explanation

-   `n1` and `n2` are the input integers.
-   `mul = n1 * n2` performs integer multiplication.
-   `div = n1 / n2` performs integer division when the divisor is
    non-zero.
-   For integer operands, C division discards the fractional part.

## 4. Sum of Numbers from 1 to N

The following program calculates the sum of all integers from 1 to a
user-specified number `n`.

``` c
#include <stdio.h>

int main()
{
    int i, n, sum = 0;

    printf("Enter the value of N: ");
    scanf("%d", &n);

    for (i = 1; i <= n; i++)
    {
        sum += i;
    }

    printf("Sum of numbers from 1 to %d is %d\n", n, sum);

    return 0;
}
```

### Logic

The loop starts at 1 and continues until `i` reaches `n`. On every
iteration, the current value of `i` is added to `sum`.

The mathematical expression is:

\[ 1 + 2 + 3 + `\cdots `{=tex}+ N = `\frac{N(N+1)}{2}`{=tex} \]

### Compiling and running with GCC

Save the program as `sum1ton.c`, then compile and execute it:

``` bash
gcc sum1ton.c -o sum1ton
./sum1ton
```

You can use the same GCC pattern for the other C programs by replacing
the source filename and output executable name.
<img width="1002" height="537" alt="Screenshot 2026-12-16 190028" src="https://github.com/user-attachments/assets/0382e468-dd81-47fd-a8b6-cdea50a73da5" />
<img width="1328" height="715" alt="Screenshot 2026-12-16 192208" src="https://github.com/user-attachments/assets/094204ec-dc04-47d2-a6d5-76e7732c7d80" />

## 5. Pseudo-Instructions and Base Integer Instructions

RISC-V assembly includes real instructions defined by the ISA and
**pseudo-instructions** provided by the assembler for programming
convenience.

A pseudo-instruction is an assembly-language shorthand. The assembler
expands it into one or more actual instructions supported by the
processor.

Examples commonly encountered in RISC-V assembly include:

  Pseudo-instruction   Purpose
  -------------------- -------------------------------------------
  `li`                 Load an immediate value into a register
  `mv`                 Copy a value from one register to another
  `ret`                Return from a function

The exact expansion depends on the instruction and operands.
<img width="1906" height="1078" alt="Screenshot 2026-12-16 184149" src="https://github.com/user-attachments/assets/9a9d4844-db29-48c6-8ba2-d21e0f5e466d" />

### RV64I base integer instruction set

**RV64I** is the 64-bit base integer instruction set of RISC-V. It
provides fundamental integer operations, including arithmetic, logical,
control-flow, and memory-access instructions.

Examples of instruction mnemonics visible in the notes and disassembly
include:

-   `lui` -- load upper immediate.
-   `addi` -- add an immediate value.
-   `add` -- integer addition.
-   `sub` -- integer subtraction.
-   `lw` / `ld` -- load a word / doubleword.
-   `sw` / `sd` -- store a word / doubleword.
-   `auipc` -- add upper immediate to the program counter.
-   `jal` / `jalr` -- jump and link operations.

A disassembly listing commonly shows an instruction address, its
machine-code encoding, and the corresponding assembly mnemonic and
operands.

## 6. Data Sizes: Byte, Word and Doubleword

The notes describe the following data sizes:

  Data unit                   Size
  ------------ -------------------
  Byte                      8 bits
  Word           4 bytes (32 bits)
  Doubleword     8 bytes (64 bits)

In RV64, a doubleword is 64 bits, matching the architecture's register
width. A word is 32 bits.

A 64-bit doubleword can be viewed as eight groups of 8 bits (eight
bytes). The most significant bit (MSB) is the leftmost bit in the usual
binary representation, and the least significant bit (LSB) is the
rightmost bit.

## 7. Unsigned and Signed Integer Representation

### Unsigned 64-bit numbers

An unsigned 64-bit integer uses all 64 bits to represent non-negative
values.

Its range is:

\[ 0 `\text{ to }`{=tex} (2\^{64}-1) \]

The maximum unsigned 64-bit value is:

``` text
18,446,744,073,709,551,615
```

### Signed 64-bit numbers

In two's-complement representation, a signed 64-bit integer has the
range:

\[ -2\^{63} `\text{ to }`{=tex} (2\^{63}-1) \]

The most significant bit indicates the sign in the two's-complement
representation:

-   MSB `0`: non-negative number.
-   MSB `1`: negative number.

The most negative signed 64-bit value is:

\[ -2\^{63} = -9,223,372,036,854,775,808 \]

### Two's-complement representation of negative numbers

Negative integers are represented using **two's complement**. To obtain
the two's-complement representation of a negative value:

1.  Write the positive magnitude in binary using the required bit width.
2.  Invert every bit (0 becomes 1 and 1 becomes 0).
3.  Add 1 to the result.

For example, in 8 bits:

``` text
+2       = 00000010
Invert   = 11111101
Add 1    = 11111110

Therefore, -2 = 11111110 (8-bit two's complement)
```

For a 64-bit representation, the same process is applied across all 64
bits.

### Interpreting a binary number

Each bit position represents a power of two. Starting from the right,
the bit weights are:

``` text
... 2^5  2^4  2^3  2^2  2^1  2^0
```

The value of an unsigned binary number is the sum of the powers of two
for which the corresponding bit is 1.

## 8. Finding the Maximum Unsigned 64-bit Integer in C

The notes demonstrate calculating the maximum value of an unsigned
64-bit integer using the expression (2\^{64}-1).

A reliable C program can use `ULLONG_MAX` from `<limits.h>`:

``` c
#include <stdio.h>
#include <limits.h>

int main()
{
    unsigned long long int max = ULLONG_MAX;

    printf("Highest number represented by unsigned long long int is %llu\n",
           max);

    return 0;
}
```

Expected value on a system where `unsigned long long` is 64 bits:

``` text
18446744073709551615
```

`%llu` is the `printf` format specifier for `unsigned long long`.

> **Note:** The expression `pow(2, 64) - 1` appears in the original
> demonstration. `pow()` uses floating-point arithmetic, which cannot
> represent every 64-bit integer exactly. `ULLONG_MAX` is the safer way
> to obtain the maximum value of the type.

## 9. RISC-V I-Type Instruction Format

RISC-V instructions use defined binary formats. The image notes show the
**I-type format**, used by instructions such as `addi`.

Example:

``` asm
addi a0, a0, 1
```

This adds the immediate value `1` to the value in source register `a0`
and writes the result to destination register `a0`.

### I-type fields

  Field           Width Purpose
  ----------- --------- ----------------------------------------
  Immediate     12 bits Constant value used by the instruction
  `rs1`          5 bits Source register
  `funct3`       3 bits Identifies the operation variant
  `rd`           5 bits Destination register
  Opcode         7 bits Identifies the instruction class

The 32-bit I-type instruction is arranged as follows:

``` text
 31             20 19      15 14    12 11       7 6          0
+-----------------+----------+--------+----------+------------+
|    immediate    |   rs1    | funct3 |    rd    |   opcode   |
+-----------------+----------+--------+----------+------------+
      12 bits       5 bits    3 bits    5 bits     7 bits
```

The instruction's fields are encoded into a 32-bit machine instruction.
The processor decodes those fields to determine the operation and its
operands.

## 10. Integer and Floating-Point Operations

The notes group arithmetic operations into these categories:

-   Integer addition.
-   Floating-point addition.
-   Integer multiplication and division.
-   Floating-point multiplication and division.

Integer operations work on integer values. Floating-point operations
work on values represented using floating-point formats. The required
instruction support depends on the RISC-V ISA extensions implemented by
the processor.
# 11. Data Sizes: Bit, Byte, Word and Doubleword

The reference notes explain the relationship between bit sizes and data
units.

  Unit                                              Size
  ---------------------------------- -------------------
  Bit                                     1 binary digit
  Byte                                            8 bits
  Word in the notes / RV64 context     4 bytes = 32 bits
  Doubleword                           8 bytes = 64 bits

A bit can have one of two values: `0` or `1`.

A byte contains 8 bits. A 32-bit word contains 4 bytes. A 64-bit
doubleword contains 8 bytes, or two 32-bit words.

### Visual representation of a doubleword

``` text
64-bit doubleword
+--------+--------+--------+--------+
| Byte 7 | Byte 6 | Byte 5 | Byte 4 |
+--------+--------+--------+--------+
| Byte 3 | Byte 2 | Byte 1 | Byte 0 |
+--------+--------+--------+--------+

Each byte = 8 bits
Total = 8 bytes = 64 bits
```

The most significant bit (MSB) is the leftmost bit in the conventional
written binary representation. The least significant bit (LSB) is the
rightmost bit.

### 32-bit and 64-bit groups

A 64-bit doubleword can be divided into two 32-bit halves:

``` text
+-------------------------------+-------------------------------+
|          Upper 32 bits        |          Lower 32 bits        |
+-------------------------------+-------------------------------+
                 64-bit doubleword
```

Each 32-bit half contains four bytes.

## 12. Unsigned Integer Representation

An unsigned integer represents zero and positive values. In a 64-bit
unsigned representation, all 64 bits are used for the number's
magnitude.

### Range of an unsigned 64-bit integer

\[ 0 `\text{ to }`{=tex} (2\^{64}-1) \]

The maximum value is:

``` text
18,446,744,073,709,551,615
```

The value of a binary number is calculated by adding the powers of two
corresponding to every bit that is `1`.

For example:

``` text
Binary:  00000101
Weights: 128 64 32 16 8 4 2 1
```

The set bits correspond to 4 and 1:

\[ (1 `\times 2`{=tex}\^2) + (1 `\times 2`{=tex}\^0) = 4 + 1 = 5 \]

### Why the range ends at 2\^64 - 1

There are 64 bit positions, and each bit can be either 0 or 1.
Therefore, the total number of different bit patterns is:

\[ 2\^{64} \]

Since counting begins at zero, the maximum unsigned value is:

\[ 2\^{64}-1 \]

## 13. Signed Integer Representation and Two's Complement

Signed integers can represent both positive and negative values. RISC-V
uses two's-complement representation for signed integer values.

### Positive and negative numbers

For a conventional signed two's-complement representation:

-   A positive number has MSB `0`.
-   A negative number has MSB `1`.

### Range of a signed 64-bit integer

\[ -2\^{63} `\text{ to }`{=tex} (2\^{63}-1) \]

The maximum positive signed 64-bit value is:

``` text
9,223,372,036,854,775,807
```

The minimum negative signed 64-bit value is:

``` text
-9,223,372,036,854,775,808
```

### Two's-complement representation

The two's-complement representation of a negative number is obtained by:

1.  Writing the positive value in binary using the required bit width.
2.  Inverting every bit.
3.  Adding 1 to the inverted result.

### Example: Representing -2 using 8 bits

``` text
Positive 2:  00000010
Invert bits: 11111101
Add 1:       11111110
```

Therefore:

``` text
-2 = 11111110  (8-bit two's complement)
```

### Example: Representing -2 using 64 bits

The 64-bit representation contains 62 leading `1` bits followed by `10`:

``` text
11111111 11111111 11111111 11111111
11111111 11111111 11111111 11111110
```

This is the two's-complement representation of `-2`.

### Important signed 64-bit boundary values

  Decimal value          64-bit representation
  ---------------------- -----------------------
  0                      `000...000`
  1                      `000...001`
  -1                     `111...111`
  -2                     `111...110`
  Minimum signed value   `1000...000`

For the minimum signed value:

\[ -2\^{63} = -9,223,372,036,854,775,808 \]

The MSB is `1` and all remaining bits are `0`.

### Signed and unsigned range comparison

  Representation                          Minimum       Maximum
  ---------------------------------- ------------ -------------
  Unsigned 64-bit                               0   (2\^{64}-1)
  Signed 64-bit (two's complement)     (-2\^{63})   (2\^{63}-1)

The same 64-bit pattern can represent different values depending on
whether it is interpreted as signed or unsigned.

## 14. Maximum Unsigned 64-Bit Number in C

The final screenshot shows a C program intended to calculate the highest
value represented by an unsigned long long integer.

### Program using the standard limit

``` c
#include <stdio.h>
#include <limits.h>

int main()
{
    unsigned long long int max = ULLONG_MAX;

    printf("Highest number represented by unsigned long long int is %llu\n",
           max);

    return 0;
}
```

### Expected output on a system with 64-bit `unsigned long long`

``` text
Highest number represented by unsigned long long int is 18446744073709551615
```

### Explanation

-   `unsigned long long int` declares an unsigned integer type.
-   `ULLONG_MAX` gives the maximum value of that type.
-   `%llu` is the format specifier used to print an `unsigned long long`
    value.
-   `return 0` indicates successful completion.

### About the `pow()` expression in the screenshot

The screenshot shows an approach similar to:

``` c
#include <stdio.h>
#include <math.h>

int main()
{
    unsigned long long int max =
        (unsigned long long int)(pow(2, 64) - 1);

    printf("Highest number represented by unsigned long long int is %llu\n",
           max);

    return 0;
}
```

This illustrates the mathematical expression (2\^{64}-1), but it is not
a reliable way to calculate the exact maximum integer. The `pow()`
function uses floating-point arithmetic, which cannot represent every
64-bit integer exactly. Prefer `ULLONG_MAX` for the actual C program.

15.GNU Compiler Collection (GCC)

Introduction to GCC

GCC stands for GNU Compiler Collection. It is an open-source compiler system developed by the GNU Project. It supports several programming languages, including C, C++, and Fortran.

GCC converts high-level programming languages into low-level machine instructions that can be understood and executed by a processor.

In RISC-V architecture, the RISC-V GCC cross-compiler is used to convert C programs into RISC-V assembly language and machine code.

Role of GCC in RISC-V Architecture

GCC plays an important role in the RISC-V software development process. It converts a C program into instructions compatible with the RISC-V processor architecture.

The compilation process involves the following stages:

- Preprocessing: Processes header files, macros, and preprocessor directives.
- Compilation: Converts the preprocessed C program into assembly language.
- Assembly: Converts assembly instructions into machine-code object files.
- Linking: Combines object files and required libraries to generate the final executable file.

GCC Compilation Flow

       C Source Program
           (program.c)
                |
                v
          Preprocessor
                |
                v
          Compiler (GCC)
                |
                v
        Assembly Code (.s)
                |
                v
          GNU Assembler
                |
                v
        Object File (.o)
                |
                v
           GNU Linker
                |
                v
       Executable File (.elf)
                |
                v
          RISC-V Processor

RISC-V GNU Compiler Toolchain

The RISC-V GNU toolchain provides the necessary tools to compile, assemble, link, and inspect programs for RISC-V processors.

Important tools include:

- riscv64-unknown-elf-gcc: Compiles C programs for RISC-V.
- riscv64-unknown-elf-as: Converts assembly language into machine code.
- riscv64-unknown-elf-ld: Links object files.
- riscv64-unknown-elf-objdump: Displays assembly instructions and machine-code information.
- riscv64-unknown-elf-gdb: Used for debugging RISC-V programs.

Installation of RISC-V GCC in Ubuntu

Update the Ubuntu package list:

sudo apt update

Install the RISC-V GCC compiler and binutils:

sudo apt install gcc-riscv64-unknown-elf binutils-riscv64-unknown-elf

Check the compiler version:

riscv64-unknown-elf-gcc --version

Compilation Commands

Compile a C program:

riscv64-unknown-elf-gcc -march=rv64i -mabi=lp64 program.c -o program.elf

Generate RISC-V assembly code:

riscv64-unknown-elf-gcc -S -march=rv64i -mabi=lp64 program.c

Generate an object file:

riscv64-unknown-elf-gcc -c -march=rv64i -mabi=lp64 program.c -o program.o

Display machine instructions:

riscv64-unknown-elf-objdump -d program.elf

Example: Integer Addition Using GCC

C program:

#include <stdio.h>

int main()
{
    int a = 10, b = 20;
    int sum = a + b;

    printf("Sum = %d\n", sum);

    return 0;
}

Compile the program:

riscv64-unknown-elf-gcc -S -march=rv64i -mabi=lp64 addition.c

The compiler generates RISC-V assembly instructions. An addition operation can be represented using the "add" instruction.

Example:

add a0, a1, a2

This instruction adds the values stored in registers "a1" and "a2" and stores the result in register "a0".

Advantages of GCC

- Open-source and freely available.
- Supports multiple programming languages.
- Generates optimized machine code.
- Supports cross-compilation for different processor architectures.
- Provides debugging and optimization options.
- Supports RISC-V instruction set architectures.

Applications of GCC in RISC-V

- Developing embedded systems.
- Compiling C programs for RISC-V processors.
- Generating assembly and machine code.
- Testing RISC-V instruction execution.
- Developing operating systems and low-level software.
- Analyzing processor instructions and architecture.

## 16. Categories of Arithmetic Operations

The presentation groups arithmetic operations into four categories:

1.  Integer addition.
2.  Floating-point addition.
3.  Integer multiplication and division.
4.  Floating-point multiplication and division.

### Integer operations

Integer operations work on whole-number values. The C examples in these
notes demonstrate:

-   Addition of two integers.
-   Multiplication of two integers.
-   Integer division.
-   Addition of a sequence of integers from 1 to N.

### Floating-point operations

Floating-point values represent numbers that can include a fractional
part. The presentation identifies floating-point addition and
floating-point multiplication/division as topics.

The supplied images do not show a complete floating-point C program or a
detailed floating-point instruction example, so none is assumed here.

## 17. Summary

-   RISC-V is an open and modular RISC instruction set architecture.
-   The ISA provides an abstract interface between software and
    processor hardware.
-   A compiler translates high-level source code into lower-level
    instructions, and an assembler produces machine code from assembly
    instructions.
-   The processor executes machine instructions represented in binary.
-   RV64I provides the base integer instruction set for a 64-bit RISC-V
    architecture.
-   Pseudo-instructions provide convenient assembly-language shortcuts.
-   A byte is 8 bits, a 32-bit word is 4 bytes, and a 64-bit doubleword
    is 8 bytes.
-   Unsigned 64-bit values range from 0 to (2\^{64}-1).
-   Signed 64-bit values use two's-complement representation and range
    from (-2\^{63}) to (2\^{63}-1).
-   The I-type format contains an immediate, source register, function
    field, destination register, and opcode.
