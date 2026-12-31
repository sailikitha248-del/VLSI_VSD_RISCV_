# Digital Logic with TL-Verilog and Makerchip

## 1. Introduction to Makerchip IDE

**Makerchip** is a browser-based Integrated Development Environment (IDE) developed by **Redwood EDA, LLC**. It is used to design, compile, simulate, and debug digital logic circuits using Verilog, SystemVerilog, and Transaction-Level Verilog (TL-Verilog).

Makerchip provides an integrated environment for digital hardware design without requiring complicated local installations. It supports logic design, pipeline development, waveform analysis, circuit visualization, and debugging.

**Official Website:** https://www.makerchip.com/  
**Makerchip IDE:** https://www.makerchip.com/ide/  
**VS Code Extension:** https://marketplace.visualstudio.com/items?itemName=RedwoodEDA.makerchip

### 1.1 Main Features

- Browser-based hardware design environment.
- Supports Verilog and TL-Verilog.
- Real-time compilation and simulation.
- Automatic circuit diagram generation.
- Integrated waveform viewer.
- Visual debugging using VIZ.
- Pipeline and sequential circuit design.
- Integration with Tiny Tapeout and Virtual FPGA Lab.
- Supports learning and developing RISC-V processors.

---

## 2. Makerchip IDE Workspace

The Makerchip workspace is divided into two main areas.

### 2.1 Left Pane

The left pane contains three important sections:

**1. Editor**
- Used to write TL-Verilog, Verilog, and SystemVerilog code.
- Provides syntax highlighting.
- Allows users to modify and compile hardware designs.

**2. NAV-TLV**
- Displays the expanded TL-Verilog source.
- Helps understand how TL-Verilog is translated into Verilog or SystemVerilog.
- Shows pipeline stages and generated signals.

**3. LOG**
- Displays compilation messages.
- Shows errors and warnings.
- Provides simulation information and debugging details.

### 2.2 Right Pane

The right pane contains three important sections:

**1. Diagram**
- Displays the automatically generated circuit structure.
- Shows logic blocks, registers, pipelines, and signal connections.
- Helps understand the hardware architecture.

**2. Waveform**
- Displays signal transitions over clock cycles.
- Helps analyze sequential circuit behavior.
- Shows changes in inputs, outputs, reset, and validity signals.

**3. VIZ (Visual Debug)**
- Provides interactive visual representations of hardware.
- Can display processor operations, pipelines, calculators, and other digital systems.
- Helps understand complex circuit behavior.

### 2.3 Default Makerchip Template

The following is a basic M4-style Makerchip template:

```tlv
\m4_TLV_version 1d: tl-x.org
\SV
   m4_makerchip_module
\TLV
   $reset = *reset;

   // Add TL-Verilog logic here.

   *passed = *cyc_cnt > 40;
   *failed = 1'b0;
\SV
endmodule
```

A typical M5-based project may use:

```tlv
\m5_TLV_version 1d: tl-x.org
\m5
   use(m5-1.0)
\SV
   m5_makerchip_module
\TLV
   $reset = *reset;

   // Add TL-Verilog logic here.

   *passed = *cyc_cnt > 40;
   *failed = 1'b0;
\SV
endmodule
```

**Important template signals:**

| Signal | Description |
|---|---|
| `*reset` | Top-level reset signal |
| `$reset` | Internal reset signal |
| `*cyc_cnt` | Simulation cycle counter |
| `*passed` | Indicates successful simulation completion |
| `*failed` | Indicates simulation failure |

The statement `*passed = *cyc_cnt > 40;` ends the simulation after the specified cycle count.

**Formatting rule:** Use consistent three-space indentation for TL-Verilog hierarchy, pipelines, stages, and validity scopes. Do not use tabs.

---

# 3. Digital Logic Fundamentals

Digital electronics is based on binary values:

- Logic 0 represents LOW.
- Logic 1 represents HIGH.

Logic gates are the basic building blocks of digital circuits.

## 3.1 Logic Gates and Truth Tables

### NOT Gate

The NOT gate produces the complement of its input.

Boolean expression:

`Y = ~A`

| A | Y |
|---|---|
| 0 | 1 |
| 1 | 0 |

### AND Gate

The AND gate produces 1 only when both inputs are 1.

Boolean expression:

`Y = A & B`

| A | B | Y |
|---|---|---|
| 0 | 0 | 0 |
| 0 | 1 | 0 |
| 1 | 0 | 0 |
| 1 | 1 | 1 |

### OR Gate

The OR gate produces 1 when at least one input is 1.

Boolean expression:

`Y = A | B`

| A | B | Y |
|---|---|---|
| 0 | 0 | 0 |
| 0 | 1 | 1 |
| 1 | 0 | 1 |
| 1 | 1 | 1 |

### XOR Gate

The XOR gate produces 1 when the inputs are different.

Boolean expression:

`Y = A ^ B`

| A | B | Y |
|---|---|---|
| 0 | 0 | 0 |
| 0 | 1 | 1 |
| 1 | 0 | 1 |
| 1 | 1 | 0 |

### NAND Gate

The NAND gate is the complement of the AND gate.

Boolean expression:

`Y = ~(A & B)`

| A | B | Y |
|---|---|---|
| 0 | 0 | 1 |
| 0 | 1 | 1 |
| 1 | 0 | 1 |
| 1 | 1 | 0 |

### NOR Gate

The NOR gate is the complement of the OR gate.

Boolean expression:

`Y = ~(A | B)`

| A | B | Y |
|---|---|---|
| 0 | 0 | 1 |
| 0 | 1 | 0 |
| 1 | 0 | 0 |
| 1 | 1 | 0 |

### XNOR Gate

The XNOR gate produces 1 when both inputs are equal.

Boolean expression:

`Y = ~(A ^ B)`

| A | B | Y |
|---|---|---|
| 0 | 0 | 1 |
| 0 | 1 | 0 |
| 1 | 0 | 0 |
| 1 | 1 | 1 |

---
<img width="1347" height="598" alt="Screenshot 2026-12-30 191427" src="https://github.com/user-attachments/assets/a6e85dae-3250-476f-93b8-7db50b2dd159" />

## 3.2 Boolean Operators and Verilog Syntax

Boolean algebra is used to describe the behavior of digital logic circuits.

| Operation | Boolean Expression | Verilog Syntax |
|---|---|---|
| NOT | A̅ | `~A` |
| AND | A · B | `A & B` |
| OR | A + B | `A \| B` |
| XOR | A ⊕ B | `A ^ B` |
| NAND | (A · B)̅ | `~(A & B)` |
| NOR | (A + B)̅ | `~(A \| B)` |
| XNOR | (A ⊕ B)̅ | `~(A ^ B)` |

**Important difference:**

- `&`, `|`, and `~` are bitwise operators.
- `&&`, `||`, and `!` are logical operators.
- Bitwise operators operate on individual bits.
- Logical operators evaluate expressions as true or false.

---
<img width="916" height="615" alt="Screenshot 2026-12-30 191649" src="https://github.com/user-attachments/assets/b35ee0b8-3514-4266-bfa2-367c162ec2e1" />

## 3.3 Values and Literals in Verilog

Verilog uses a specific format to represent constants.

General format:

`<bit_width>'<base><value>`

The base can be:

- `b` – Binary
- `d` – Decimal
- `h` – Hexadecimal
- `o` – Octal

### Examples

| Literal | Meaning |
|---|---|
| `4'b1010` | 4-bit binary number 1010 |
| `8'd25` | 8-bit decimal number 25 |
| `16'hF0` | 16-bit hexadecimal value F0 |
| `4'o17` | 4-bit octal value 17 |
| `'0` | All bits are zero |
| `'1` | All bits are one |
| `'x` | Unknown or don't-care value, depending on context |
| `5'b00XX1` | Five-bit value containing unknown bits |
| `32'd1` | 32-bit decimal value 1 |

### Makerchip Simulator Considerations

- Verilator-based simulation commonly uses two-state behavior for simulated values.
- Unknown and high-impedance values may not behave like they do in a four-state simulator.
- Width mismatches can cause extension or truncation.
- Explicitly specify signal widths to avoid unexpected results.
- Use proper signedness when performing arithmetic operations.

---

# 4. Combinational Circuits

A combinational circuit is a digital circuit whose output depends only on its present inputs.

It does not store previous input values.

Examples:
- Adders
- Subtractors
- Multiplexers
- Encoders
- Decoders
- Comparators
<img width="933" height="626" alt="Screenshot 2026-12-30 191550" src="https://github.com/user-attachments/assets/9d2141ef-db67-4e00-b94a-fe0fce4d3ed0" />

## 4.1 Half Adder

A half adder adds two single-bit binary numbers.

Inputs:
- A
- B

Outputs:
- Sum (S)
- Carry (C)

Equations:

`S = A ^ B`

`C = A & B`

Truth table:

| A | B | Sum | Carry |
|---|---|---|---|
| 0 | 0 | 0 | 0 |
| 0 | 1 | 1 | 0 |
| 1 | 0 | 1 | 0 |
| 1 | 1 | 0 | 1 |

## 4.2 Full Adder

A full adder adds three binary inputs: A, B, and Carry-In.

It produces two outputs:

- Sum (S)
- Carry-Out (Cout)

Logic equations:

`S = A ^ B ^ Cin`

`Cout = (A & B) | ((A ^ B) & Cin)`

### Truth Table

| A | B | Cin | Sum | Cout |
|---|---|---|---|---|
| 0 | 0 | 0 | 0 | 0 |
| 0 | 0 | 1 | 1 | 0 |
| 0 | 1 | 0 | 1 | 0 |
| 0 | 1 | 1 | 0 | 1 |
| 1 | 0 | 0 | 1 | 0 |
| 1 | 0 | 1 | 0 | 1 |
| 1 | 1 | 0 | 0 | 1 |
| 1 | 1 | 1 | 1 | 1 |

### Example Calculation

Consider:

`A = 1, B = 1, Cin = 1`

Step 1: First XOR operation.

`1 ^ 1 = 0`

Step 2: Calculate Sum.

`S = 0 ^ 1 = 1`

Step 3: Calculate Carry.

`Cout = (1 & 1) | (0 & 1)`

`Cout = 1 | 0 = 1`

Final result:

`Sum = 1`

`Carry = 1`

Therefore, 1 + 1 + 1 = 3, which is binary 11.
<img width="1062" height="657" alt="Screenshot 2026-12-30 191637" src="https://github.com/user-attachments/assets/a3b94049-f200-4da0-8343-ae68e0d6000c" />

## 4.3 Ripple Carry Adder

A Ripple Carry Adder is a multi-bit adder constructed by connecting multiple full adders.

- The first full adder receives the initial carry-in.
- The carry-out of one stage becomes the carry-in of the next stage.
- The final outputs represent the binary sum.

For a 4-bit adder:

`A[3:0] + B[3:0]`

The carry propagates through four full-adder stages.

**Advantages:**
- Simple architecture.
- Easy to design.
- Requires less hardware than many faster adder architectures.

**Disadvantage:**
- Carry propagation introduces delay as the number of bits increases.

---

# 5. Multiplexers (MUX) and Ternary Operators

A multiplexer is a combinational circuit that selects one input from multiple inputs and forwards it to a single output.

## 5.1 2-to-1 Multiplexer

A 2-to-1 MUX has:

- Two data inputs: X1 and X2.
- One select input: S.
- One output: F.

Boolean equation:

`F = (X1 & S) | (X2 & ~S)`

### Truth Table

| S | X1 | X2 | F |
|---|---|---|---|
| 0 | 0 | 0 | 0 |
| 0 | 0 | 1 | 1 |
| 0 | 1 | 0 | 0 |
| 0 | 1 | 1 | 1 |
| 1 | 0 | 0 | 0 |
| 1 | 0 | 1 | 0 |
| 1 | 1 | 0 | 1 |
| 1 | 1 | 1 | 1 |
<img width="1085" height="701" alt="Screenshot 2026-12-30 191808" src="https://github.com/user-attachments/assets/43a0f197-ffd2-4b2a-8e9a-9ef33eb00903" />

### TL-Verilog Implementation

```tlv
$f = $s ? $x1 : $x2;
```

Explanation:

- If S = 1, output F = X1.
- If S = 0, output F = X2.

## 5.2 Ternary Operator

The ternary operator is a conditional operator used to select between two expressions.

Syntax:

`condition ? expression1 : expression2`

Example:

```tlv
$f[7:0] = $sel ? $a[7:0] : $b[7:0];
```
<img width="1738" height="1055" alt="Screenshot 2026-12-30 191852" src="https://github.com/user-attachments/assets/4f0ac1aa-d233-460c-b66d-49b90c26bb4e" />

## 5.3 Priority Multiplexer

A priority MUX evaluates multiple conditions in order.

```tlv
$f[7:0] =
   $sel[0] ? $a[7:0] :
   $sel[1] ? $b[7:0] :
   $sel[2] ? $c[7:0] :
             $d[7:0];
```

Priority order:

1. `$sel[0]`
2. `$sel[1]`
3. `$sel[2]`
4. Default input `$d`

If multiple select conditions are high, the first true condition determines the output.

---

# 6. Sequential Logic

Sequential circuits contain memory elements and can store information.

Their outputs depend on:
- Present inputs.
- Previous states.
- Clock signals.

Examples:
- Flip-flops
- Counters
- Registers
- Shift registers
- Sequential calculators

### Difference Between Combinational and Sequential Circuits

| Combinational Circuit | Sequential Circuit |
|---|---|
| No memory | Contains memory |
| Depends on current inputs | Depends on current inputs and previous state |
| No clock required for basic operation | Usually clock-controlled |
| Example: Adder | Example: Counter |

## 6.1 Previous-Cycle Operators in TL-Verilog

TL-Verilog provides operators to access previous cycle values.

| Operator | Meaning |
|---|---|
| `>>1$signal` | Value from one cycle earlier |
| `>>2$signal` | Value from two cycles earlier |
| `>>3$signal` | Value from three cycles earlier |

These operators are useful for creating sequential logic and aligning pipeline signals.

---

# 7. Sequential Logic Labs

## Lab 1: Free-Running Counter

A free-running counter increments its value by one during every clock cycle.

When reset is asserted, the counter returns to zero.

### TL-Verilog Code

```tlv
\m5_TLV_version 1d: tl-x.org
\m5
   use(m5-1.0)
\SV
   m5_makerchip_module
\TLV
   $reset = *reset;

   $cnt[31:0] = $reset ? 32'b0 :
                (>>1$cnt + 32'd1);

   *passed = *cyc_cnt > 40;
   *failed = 1'b0;
\SV
endmodule
```

### Working

1. Reset initializes the counter to zero.
2. The previous counter value is accessed using `>>1$cnt`.
3. One is added to the previous value.
4. The counter increments every cycle.

Example:

| Clock Cycle | Counter |
|---|---|
| Reset | 0 |
| 1 | 1 |
| 2 | 2 |
| 3 | 3 |
| 4 | 4 |
| 5 | 5 |
<img width="1128" height="662" alt="Screenshot 2026-12-31 101551" src="https://github.com/user-attachments/assets/241f70ab-b49f-4c8e-b642-8e1b81343518" />

## Lab 2: Fibonacci Sequence Generator

The Fibonacci sequence is generated by adding the previous two values.

Sequence:

`1, 1, 2, 3, 5, 8, 13, 21, ...`

Mathematical equation:

`F(n) = F(n-1) + F(n-2)`

### TL-Verilog Code

```tlv
\m5_TLV_version 1d: tl-x.org
\m5
   use(m5-1.0)
\SV
   m5_makerchip_module
\TLV
   $reset = *reset;

   $num[31:0] = $reset ? 32'd1 :
                (>>1$num + >>2$num);

   *passed = *cyc_cnt > 40;
   *failed = 1'b0;
\SV
endmodule
```

### Working

1. Reset initializes the sequence.
2. The previous value is obtained using `>>1$num`.
3. The second previous value is obtained using `>>2$num`.
4. Both values are added to generate the next value.

Note: A complete Fibonacci implementation must initialize the first two values appropriately. The simple expression above demonstrates the previous-cycle addition principle; startup and reset handling should be verified in simulation.

---
<img width="1118" height="527" alt="image" src="https://github.com/user-attachments/assets/3c3b3d4a-b335-4cbc-9382-75761c987de3" />

# 8. Sequential Calculator

A sequential calculator performs arithmetic operations and remembers its previous output.

The previous output is used as the first operand for the next calculation.

### Operations

| Operation Code | Operation |
|---|---|
| `2'd0` | Addition |
| `2'd1` | Subtraction |
| `2'd2` | Multiplication |
| `2'd3` | Division |

### TL-Verilog Code

```tlv
\m5_TLV_version 1d: tl-x.org
\m5
   use(m5-1.0)
\SV
   m5_makerchip_module
\TLV
   $reset = *reset;

   $val1[31:0] = >>1$out;
   $val2[31:0] = {28'b0, $val2_rand[3:0]};

   $sum[31:0]  = $val1 + $val2;
   $diff[31:0] = $val1 - $val2;
   $prod[31:0] = $val1 * $val2;

   $quot[31:0] = ($val2 != 0) ?
                 ($val1 / $val2) : 32'b0;

   $out[31:0] =
      $reset        ? 32'b0 :
      ($op == 2'd0) ? $sum :
      ($op == 2'd1) ? $diff :
      ($op == 2'd2) ? $prod :
                      $quot;

   *passed = *cyc_cnt > 40;
   *failed = 1'b0;
\SV
endmodule
```

### Working

1. `$val1` receives the previous output.
2. `$val2` receives a zero-extended 4-bit operand.
3. Four arithmetic operations are calculated.
4. `$op` selects the required operation.
5. The output is reset to zero when reset is asserted.
6. The output is fed back into the next calculation.

The division-by-zero check prevents an invalid arithmetic operation.

---

# 9. Timing-Abstract Pipelining in TL-Verilog

Pipelining is a technique used to divide a complex computation into smaller stages.

Each stage performs a portion of the overall computation.

### Advantages

- Improves operating frequency.
- Reduces the amount of logic in an individual stage.
- Allows multiple transactions to be processed in different stages.
- Helps organize complex hardware.
- Improves timing management.

## 9.1 Pipeline Syntax

TL-Verilog uses:

- `|pipe` to define a pipeline.
- `@0`, `@1`, `@2`, etc. to identify pipeline stages.
- `$signal` to define pipeline signals.

Example:

```tlv
|calc
   @1
      $a[7:0] = 8'd10;
   @2
      $b[7:0] = $a + 8'd5;
   @3
      $c[7:0] = $b * 8'd2;
```

The compiler automatically manages the required staging and alignment of signals.

## 9.2 Pythagorean Theorem Pipeline

The Pythagorean theorem is:

`c = sqrt(a² + b²)`

This calculation is divided into three stages.

**Stage 1:** Calculate the squares.

`aa_sq = aa × aa`

`bb_sq = bb × bb`

**Stage 2:** Add both squares.

`cc_sq = aa_sq + bb_sq`

**Stage 3:** Calculate the square root.

`cc = sqrt(cc_sq)`

### TL-Verilog Code

```tlv
\m5_TLV_version 1d: tl-x.org
\m5
   use(m5-1.0)
\SV
   `include "sqrt32.v"
   m5_makerchip_module
\TLV
   |calc
      @1
         $aa_sq[7:0] = $aa[3:0] * $aa[3:0];
         $bb_sq[7:0] = $bb[3:0] * $bb[3:0];

      @2
         $cc_sq[8:0] = $aa_sq + $bb_sq;

      @3
         $cc[4:0] = sqrt($cc_sq);

   *passed = *cyc_cnt > 40;
   *failed = 1'b0;
\SV
endmodule
```

The example assumes that the `sqrt32.v` function or module is available and that the input and output widths are appropriate.

---
<img width="1917" height="922" alt="Screenshot 2026-12-31 181206" src="https://github.com/user-attachments/assets/51547c02-9096-4851-a2dd-86d84a330b15" />

# 10. SystemVerilog vs TL-Verilog

Traditional SystemVerilog requires explicit declarations and register assignments for pipeline stages.

TL-Verilog simplifies pipeline implementation by allowing designers to specify the stage of each operation.

### SystemVerilog Example

```systemverilog
module pipeline(
   input logic clk,
   input logic [7:0] a,
   input logic [7:0] b,
   output logic [16:0] c
);

   logic [15:0] a_sq;
   logic [15:0] b_sq;
   logic [16:0] c_sq;

   always_ff @(posedge clk) begin
      a_sq <= a * a;
      b_sq <= b * b;
      c_sq <= a_sq + b_sq;
   end

   assign c = c_sq;

endmodule
```

### TL-Verilog Example

```tlv
|calc
   @1
      $a_sq[15:0] = $a * $a;
      $b_sq[15:0] = $b * $b;

   @2
      $c_sq[16:0] = $a_sq + $b_sq;
```

### Comparison

| SystemVerilog | TL-Verilog |
|---|---|
| Explicit register declarations | Automatic staging |
| Uses `always_ff` | Uses pipeline stages |
| Manual stage alignment | Automatic signal alignment |
| More repetitive code | More compact code |
| Manual retiming changes | Easier stage adjustments |

TL-Verilog can substantially reduce repetitive pipeline code. The actual reduction depends on the design.

---

# 11. Retiming in TL-Verilog

Retiming is the process of moving logic across pipeline stages to improve timing performance.

In traditional RTL, changing pipeline stages may require:
- Adding or removing registers.
- Updating signal declarations.
- Modifying clocked blocks.
- Realigning data signals.

In TL-Verilog, the designer can change stage assignments using `@stage` labels.

### Example

```tlv
|calc
   @0
      $a_sq[15:0] = $a * $a;

   @1
      $b_sq[15:0] = $b * $b;

   @2
      $c_sq[16:0] = $a_sq + $b_sq;
```

### Benefits

1. Simplifies pipeline modification.
2. Reduces manual register management.
3. Helps improve timing distribution.
4. Makes hardware design easier to maintain.
5. Helps explore different pipeline architectures.

**Important:** Moving operations between stages changes latency and requires proper alignment of related signals and transaction validity. The logical calculation should be preserved while the timing architecture is verified.

---

# 12. Validity in TL-Verilog (`?$valid`)

Validity is an important concept in Transaction-Level Verilog.

A valid signal indicates whether the data in a pipeline stage represents a meaningful transaction.

A transaction may be:
- Valid: Contains useful data.
- Invalid: Represents an empty pipeline stage or bubble.

### Syntax

```tlv
?$valid
   // Operations executed within valid scope.
```

### Benefits

1. Identifies meaningful transactions.
2. Prevents unnecessary updates during invalid cycles.
3. Helps manage pipeline bubbles.
4. Improves waveform debugging.
5. Supports power-aware design techniques.

Validity-based enables can reduce unnecessary switching. Actual clock gating and power savings depend on the generated implementation and synthesis flow.
<img width="1915" height="982" alt="Screenshot 2026-12-31 184313" src="https://github.com/user-attachments/assets/f9196ced-398d-4ea0-b3a4-9812077a6c2d" />

## 12.1 Random Stimulus Using `m5_rand`

The M5 macro library provides random stimulus generation.

Example:

```tlv
\m5_TLV_version 1d: tl-x.org
\m5
   use(m5-1.0)
\SV
   m5_makerchip_module
\TLV
   |calc
      @0
         $reset = *reset;

         m5_rand($valid, 0, 0);

         ?$valid
            m5_rand($aa, 3, 0);
            m5_rand($bb, 3, 0);

      ?$valid
         @1
            $aa_sq[7:0] = $aa[3:0] * $aa[3:0];
            $bb_sq[7:0] = $bb[3:0] * $bb[3:0];

         @2
            $cc_sq[8:0] = $aa_sq + $bb_sq;

         @3
            $cc[4:0] = sqrt($cc_sq);

   *passed = *cyc_cnt > 40;
   *failed = 1'b0;
\SV
endmodule
```

### Working

1. The valid signal determines whether a transaction is generated.
2. Random inputs are generated when validity is asserted.
3. The pipeline processes only valid transactions.
4. The square operations occur in stage 1.
5. Addition occurs in stage 2.
6. Square-root calculation occurs in stage 3.

The random stimulus and pipeline behavior should be checked against the selected M5 library version.

---
<img width="1917" height="977" alt="Screenshot 2026-12-31 183429" src="https://github.com/user-attachments/assets/4b278f06-aefb-4a99-afd4-29b04d72d76c" />

# 13. Two-Cycle Calculator with Validity

A two-cycle calculator divides arithmetic processing into multiple pipeline stages.

The calculator uses validity to identify active transactions.

### Important Concepts

**1. Two-Cycle Feedback**

The output from two cycles earlier is accessed using:

`>>2$out`

**2. Valid Signal**

A valid signal identifies cycles containing meaningful transactions.

**3. Valid-or-Reset**

The expression:

`$valid_or_reset = $valid || $reset`

combines validity and reset conditions.

### Illustrative TL-Verilog Code

```tlv
\m5_TLV_version 1d: tl-x.org
\m5
   use(m5-1.0)
\SV
   m5_makerchip_module
\TLV
   |calc
      @0
         $reset = *reset;

      @1
         $val1[31:0] = >>2$out;
         $val2[31:0] = {28'b0, $rand2[3:0]};

         $valid = $reset ? 1'b0 :
                  ! (>>1$valid);

         $valid_or_reset = $valid || $reset;

      ?$valid_or_reset
         @1
            $sum[31:0]  = $val1 + $val2;
            $diff[31:0] = $val1 - $val2;
            $prod[31:0] = $val1 * $val2;

            $quot[31:0] = ($val2 != 0) ?
                          ($val1 / $val2) : 32'b0;

         @2
            $out[31:0] =
               $reset        ? 32'b0 :
               ($op == 2'd0) ? $sum :
               ($op == 2'd1) ? $diff :
               ($op == 2'd2) ? $prod :
                               $quot;

   *passed = *cyc_cnt > 40;
   *failed = 1'b0;
\SV
endmodule
```

This is an illustrative pipeline structure. The valid-generation logic, signal alignment, and reset behavior must be checked for the intended transaction rate before using it as a final lab implementation.

---

# 14. Calculator with Single-Value Memory (`mem` and `recall`)

This lab extends the calculator by adding a small internal memory that stores one 32-bit value.

The calculator can perform arithmetic operations, store a result, and recall the stored value.

### Operation Codes

| Operation Code | Function |
|---|---|
| `3'd0` | Addition |
| `3'd1` | Subtraction |
| `3'd2` | Multiplication |
| `3'd3` | Division |
| `3'd4` | Recall memory |
| `3'd5` | Store memory |

<img width="1600" height="802" alt="image" src="https://github.com/user-attachments/assets/33a4be17-6ad1-47d6-abcd-6eea3fe4d5ad" />

### Memory Operation

The memory signal stores a value when the store operation is selected.

- Reset clears memory.
- Store operation updates memory.
- Other operations retain the previous memory value.
- Recall operation selects the stored value.

### TL-Verilog Code Structure

```tlv
\m5_TLV_version 1d: tl-x.org
\m5
   use(m5-1.0)
\SV
   m5_makerchip_module
\TLV
   |calc
      @0
         $reset = *reset;

      @1
         $val1[31:0] = >>2$out;
         $val2[31:0] = {28'b0, $rand2[3:0]};

         $sum[31:0]  = $val1 + $val2;
         $diff[31:0] = $val1 - $val2;
         $prod[31:0] = $val1 * $val2;

         $quot[31:0] = ($val2 != 0) ?
                       ($val1 / $val2) : 32'b0;

      @2
         $mem[31:0] =
            $reset ? 32'b0 :
            (($op == 3'd5) ? $val1 : >>2$mem);

         $out[31:0] =
            $reset ? 32'b0 :
            ($op == 3'd0) ? $sum :
            ($op == 3'd1) ? $diff :
            ($op == 3'd2) ? $prod :
            ($op == 3'd3) ? $quot :
            ($op == 3'd4) ? >>2$mem :
                            >>2$out;

   *passed = *cyc_cnt > 40;
   *failed = 1'b0;
\SV
endmodule
```

This example demonstrates the memory MUX concept. A complete validity-controlled implementation must also align the operation code, memory write enable, and data with the correct transaction stage.

### Working

1. The calculator receives two operands.
2. Arithmetic operations are performed.
3. Operation code 5 stores the selected value.
4. Operation code 4 recalls the stored value.
5. The memory retains its previous value when no store operation occurs.
6. Reset clears the memory and output.

---

# 15. Hierarchy in TL-Verilog (`/scope`)

Hierarchy is used to organize complex hardware designs into smaller repeated structures.

Traditional Verilog commonly uses modules and generate loops to create repeated hardware.

TL-Verilog provides behavioral hierarchy using `/scope`.

### Applications

- Multi-core processors.
- Two-dimensional logic grids.
- Cellular automata.
- Repeated processing elements.
- Systolic arrays.
- Parallel hardware structures.
<img width="1063" height="480" alt="image" src="https://github.com/user-attachments/assets/6c9c69de-6141-4f6b-87e0-333e4b020e6a" />

### 15.1 Array Hierarchy

Example:

```tlv
|default
   /yy[7:0]
      /xx[7:0]
         @1
            $alive = 1'b0;
```

Explanation:

- `/yy[7:0]` creates eight row instances.
- `/xx[7:0]` creates eight column instances inside each row.
- Each instance contains its own `$alive` signal.

This describes an 8 × 8 hierarchical structure.

### 15.2 Wildcard Indexing

Wildcard indexing accesses signals across multiple instances.

Example:

```tlv
$row[7:0] = /xx[*]$alive;
```

It collects the `$alive` signals from all instances of `/xx` into a vector.

### 15.3 Current Instance Index

The `#xx` notation identifies the current index of an instance inside the `/xx` hierarchy.

Example:

```tlv
/xx[(#xx + 1) % 8]$alive
```

This accesses the next element with modular wrap-around.

### 15.4 Cross-Hierarchy References

TL-Verilog allows signals to be referenced across scopes using hierarchical paths.

An illustrative reference is:

```tlv
$reset = /top|reset>>1$reset;
```

This refers to a reset-related signal in another scope. Exact path syntax depends on the hierarchy and pipeline structure.

---

# 16. Lexical Re-Entrance

Lexical re-entrance allows the designer to return to an already declared pipeline or hierarchical scope and add more logic.

In traditional hardware description languages, organizing repeated logic across separate modules may require additional connections and declarations.

TL-Verilog allows the same scope to be revisited.

### Example

```tlv
|default
   /yy[7:0]
      /xx[7:0]
         @1
            $alive = 1'b0;

// Re-enter the same pipeline and hierarchy.

|default
   @1
      /yy[*]
         $row[7:0] = /xx[*]$alive;
```

### Advantages

1. Avoids unnecessary code duplication.
2. Supports modular hardware development.
3. Simplifies complex hierarchical structures.
4. Makes it easier to extend existing designs.
5. Supports reusable logic descriptions.

---

# 17. Alignment in TL-Verilog

Alignment is an important concept in pipelined hardware design.

When two or more signals are used together, they must represent the same transaction and correspond to the correct pipeline cycle.

For example, consider a distance calculation:

`total_distance = distance_1 + distance_2 + distance_3`

If the three distance values are generated in different pipeline stages, they must be aligned before addition.

### Why Alignment Is Required

- Prevents combining unrelated transactions.
- Maintains correct data flow.
- Ensures arithmetic operations use matching inputs.
- Helps avoid pipeline timing errors.
- Maintains transaction correctness.

### Example

```tlv
|calc
   @1
      $a[15:0] = $input_a;
      $b[15:0] = $input_b;

   @2
      $sum[16:0] = $a + $b;

   @3
      $result[16:0] = $sum;
```

The TL-Verilog compiler manages the required staging of pipeline signals.

**Important:** Alignment is not simply matching signal widths. It is matching the transaction and cycle associated with each signal.

---

# 18. State in TL-Verilog

State represents information that a hardware system must remember across clock cycles.

TL-Verilog distinguishes between architectural state and ordinary pipeline staging.

### 18.1 Architectural State

Architectural state represents information that is part of the behavior of the system.

Examples:
- Program counter.
- Processor registers.
- Memory contents.
- Accumulator values.
- Control registers.

### 18.2 Pipeline State

Pipeline state is used to hold intermediate results between processing stages.

Examples:
- Intermediate multiplication results.
- Partial sums.
- Temporary pipeline values.
- Validity information.

### Difference

| Architectural State | Pipeline State |
|---|---|
| Represents system-level information | Holds intermediate computation values |
| Often preserved across operations | Used for pipeline processing |
| Affects the functional behavior of the design | Supports timing and data movement |
| Example: CPU register file | Example: Intermediate pipeline register |

### Importance of State

1. Stores information.
2. Maintains the previous system condition.
3. Supports sequential operations.
4. Enables processor and controller design.
5. Helps implement memory and registers.

---

# 19. TL-Verilog Macros (M4 and M5)

Macros provide reusable code structures and help simplify hardware development.

Makerchip supports M4 and M5 macro libraries.

### 19.1 M4 Macros

M4 is a macro-processing system used to generate and expand source code.

It helps with:
- Reusable code.
- Parameterized structures.
- Repeated hardware descriptions.
- Source-code generation.

Example:

```tlv
\m4_TLV_version 1d: tl-x.org
\SV
   m4_makerchip_module
\TLV
   $reset = *reset;

   *passed = *cyc_cnt > 40;
   *failed = 1'b0;
\SV
endmodule
```

### 19.2 M5 Macros

M5 provides Makerchip-related macros and utilities used in TL-Verilog projects.

It supports:
- Random stimulus generation.
- Reusable hardware structures.
- Parameterized design.
- Simulation-related utilities.

Example:

```tlv
\m5_TLV_version 1d: tl-x.org
\m5
   use(m5-1.0)
\SV
   m5_makerchip_module
\TLV
   $reset = *reset;

   @0
      m5_rand($random_value, 7, 0);

   *passed = *cyc_cnt > 40;
   *failed = 1'b0;
\SV
endmodule
```

### 19.3 Benefits of Macros

1. Reduce repetitive code.
2. Improve code reusability.
3. Simplify parameterized designs.
4. Improve project organization.
5. Support faster hardware development.

The exact available macros depend on the installed or selected macro-library version.

---

# 20. Makerchip Interactive Tutorials

Makerchip provides built-in learning material under the **LEARN** menu.

These tutorials introduce digital design concepts step by step.

| Tutorial | Main Topic | What You Learn |
|---|---|---|
| Makerchip Tutorial | IDE Introduction | Editor, Diagram, Waveform, and basic workflow |
| Combo-Logic Tutorial | Combinational Logic | Logic gates, adders, and multiplexers |
| Seq-Logic Tutorial | Sequential Logic | Reset, clock cycles, and previous-cycle values |
| Pipeline Tutorial | Pipelining | Pipeline stages and timing abstraction |
| Validity Tutorial | Validity | Valid transactions and pipeline bubbles |
| Alignment Tutorial | Signal Alignment | Matching signals across pipeline stages |
| Hierarchy Tutorial | Hardware Hierarchy | Repeated hardware structures and scopes |
| State Tutorial | State | Architectural and pipeline state |
| TLV Macros Tutorial | Macros | Reusable code and parameterized structures |

Tutorial durations may vary depending on the version and learning material available.

---

# 21. Makerchip Integrations and Tools

Makerchip works with several tools and hardware design platforms.

| Tool | Description |
|---|---|
| SandPiper-SaaS | Compiles TL-Verilog into Verilog/SystemVerilog |
| Verilator | Open-source simulator used in Makerchip simulation flows |
| VS Code Extension | Supports local editing and development workflows |
| Tiny Tapeout | Supports open-source ASIC design and submission workflows |
| Virtual FPGA Lab | Provides an environment for learning FPGA concepts |
| FOSSEE eSim | Open-source electronic circuit simulation platform |

### Additional Learning Resources

- Makerchip: https://www.makerchip.com/
- Makerchip IDE: https://www.makerchip.com/ide/
- Makerchip Examples: https://github.com/stevehoover/makerchip_examples
- VS Code Extension: https://marketplace.visualstudio.com/items?itemName=RedwoodEDA.makerchip

---

# 22. How to Run a TL-Verilog Program in Makerchip

Follow these steps to compile and simulate a hardware design.

1. Open https://www.makerchip.com/ide/.
2. Open a new project or select an existing example.
3. Enter the TL-Verilog code in the Editor pane.
4. Check the indentation and syntax.
5. Press `Ctrl + Enter` or use the Compile/Simulate option.
6. Check the LOG pane for compilation errors.
7. Open the DIAGRAM pane to inspect the circuit.
8. Open the WAVEFORM pane to analyze signal transitions.
9. Use VIZ when the selected project provides a visualization.

### Debugging Tips

- Check missing semicolons.
- Verify signal names and bit widths.
- Check pipeline stage assignments.
- Verify reset conditions.
- Check previous-cycle operators.
- Confirm that signals are correctly aligned.
- Check division-by-zero conditions.
- Review compilation messages in LOG.
- Use waveforms to identify unexpected behavior.

---

# 23. Important TL-Verilog Syntax Reference

| Syntax | Purpose |
|---|---|
| `\m5_TLV_version` | Declares M5 TL-Verilog version |
| `\SV` | Starts embedded SystemVerilog section |
| `\TLV` | Starts TL-Verilog section |
| `m5_makerchip_module` | Makerchip module macro |
| `$signal` | Declares or references a TL-Verilog signal |
| `*reset` | Top-level reset signal |
| `*cyc_cnt` | Simulation cycle counter |
| `*passed` | Simulation completion indicator |
| `*failed` | Simulation failure indicator |
| `|calc` | Defines a pipeline |
| `@1`, `@2` | Defines pipeline stages |
| `>>1$signal` | Previous-cycle value |
| `>>2$signal` | Two-cycle-old value |
| `?$valid` | Validity-controlled scope |
| `/scope` | Defines hierarchy |
| `#scope` | Refers to the current hierarchy index |
| `m5_rand()` | Generates random stimulus using M5 utilities |

---

# 24. Applications of Makerchip and TL-Verilog

Makerchip and TL-Verilog are useful in different areas of digital hardware design.

1. **Digital Logic Design:** Implementing logic gates, adders, multiplexers, and comparators.
2. **Processor Design:** Designing CPU datapaths, registers, and control units.
3. **RISC-V Development:** Learning and implementing RISC-V processor architectures.
4. **Pipeline Design:** Developing multi-stage processing architectures.
5. **Sequential Circuits:** Implementing counters, registers, and calculators.
6. **ASIC Design:** Exploring digital hardware design and open-source ASIC workflows.
7. **FPGA Development:** Learning hardware architecture and prototyping concepts.
8. **Hardware Verification:** Using simulation and waveforms to identify design errors.

---

# 25. Conclusion

Makerchip is a useful hardware design and simulation platform for learning digital electronics, Verilog, and Transaction-Level Verilog. It provides an integrated environment for designing combinational and sequential circuits, developing pipelines, managing validity, implementing hierarchy, and debugging hardware through diagrams and waveforms.

TL-Verilog simplifies traditional RTL design by providing timing abstraction, automatic pipeline alignment, and reusable hardware structures. These features make it useful for learning modern digital design and exploring processor and ASIC development.

**Result:** Studied the Makerchip IDE, digital logic fundamentals, Verilog operators, combinational and sequential circuits, pipelining, validity, memory, hierarchy, alignment, state, and macros. Implemented and explored different TL-Verilog examples using the Makerchip simulation environment.

---
