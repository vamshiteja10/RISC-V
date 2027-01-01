# Day 3: Digital Logic Design with TL-Verilog and Makerchip

## RISC-V Based MYTH Workshop

## Overview

Day 3 of the RISC-V Based MYTH Workshop focused on understanding digital logic design using **Transaction-Level Verilog (TL-Verilog)** and the **Makerchip IDE**.

The session covered the fundamentals of digital circuits and gradually moved towards sequential logic, pipelining, timing optimization, and low-power design techniques.

Through practical exercises and simulations, I explored how basic logic gates can be combined to build complex hardware systems and how TL-Verilog simplifies the process of describing and implementing digital circuits.

The main objective was to understand how digital hardware works at different levels and gain practical experience in designing and verifying circuits.

## Learning Objectives

By the end of this session, I gained an understanding of:

- Basic logic gates and Boolean operations.
- Half adders, full adders, and ripple-carry adders.
- Multiplexers and priority-based selection logic.
- Combinational and sequential circuit design.
- D-flip-flops, clock signals, and feedback mechanisms.
- Finite State Machines (FSMs).
- Pipeline architecture and timing optimization.
- Retiming and automatic register insertion.
- Transaction validity and clock-gating techniques.
- Implementing arithmetic circuits and calculators using TL-Verilog.

---

## 1. Combinational Logic Design Using TL-Verilog

Combinational logic circuits are digital circuits whose outputs depend entirely on their current inputs. They do not store previous values or require a clock signal.

This section introduced the basic building blocks of digital systems and their implementation using TL-Verilog.

### 1.1 Logic Gates and Boolean Operations

Logic gates are the fundamental components of digital electronics. They perform logical operations on binary inputs and produce binary outputs.

The seven basic logic gates covered were:

| Logic Gate | Operation |
|---|---|
| AND | Output is 1 when all inputs are 1. |
| OR | Output is 1 when at least one input is 1. |
| NOT | Produces the complement of the input. |
| NAND | Inverted AND operation. |
| NOR | Inverted OR operation. |
| XOR | Output is 1 when inputs are different. |
| XNOR | Output is 1 when inputs are equal. |

NAND and NOR gates are known as universal gates because any digital logic circuit can be implemented using either of them.

### 1.2 Full Adder and Ripple-Carry Adder

A full adder is a combinational circuit that adds three single-bit inputs:

- A
- B
- Carry Input (Cin)

It produces two outputs: Sum and Carry Output (Cout).

**Boolean Expressions:**

```text
Sum = A XOR B XOR Cin

Cout = (A AND B) OR ((A XOR B) AND Cin)
```

A ripple-carry adder is constructed by connecting multiple full adders in series. The carry output of one stage becomes the carry input of the next stage.

Although this structure is simple, its main limitation is propagation delay because the carry must travel through each stage before the final result is available.

### 1.3 Boolean Operators in Verilog

The session also covered how Boolean operations are represented in Verilog and TL-Verilog.

| Operator | Function |
|---|---|
| `~` | Bitwise NOT |
| `&` | Bitwise AND |
| `|` | Bitwise OR |
| `^` | Bitwise XOR |
| `!` | Logical NOT |
| `&&` | Logical AND |
| `||` | Logical OR |

Bitwise operators work on individual bits, whereas logical operators evaluate the overall truth value of their operands.

### 1.4 Multiplexers

A Multiplexer (MUX) is a digital circuit that selects one input from multiple inputs and forwards it to a single output.

A 2-to-1 multiplexer has two data inputs, one select line, and one output.

**Boolean Expression:**

```text
f = (s AND X1) OR (NOT s AND X2)
```

In TL-Verilog, a multiplexer can be implemented using the ternary operator:

```verilog
$f = $s ? $X1 : $X2;
```

Nested ternary operators can also be used to implement priority-based selection logic, where the first satisfied condition determines the output.

### 1.5 Combinational Logic Labs in Makerchip

Practical exercises were performed using the Makerchip IDE to understand how TL-Verilog describes combinational circuits.

The exercises included:

- Implementing basic logic gates.
- Designing inverter circuits.
- Performing arithmetic operations.
- Working with multi-bit vectors.
- Implementing vector multiplexers.
- Building a simple arithmetic calculator.

**Vector Arithmetic**

Multi-bit signals can be declared using bit ranges.

For example:

```verilog
$out[4:0] = $in1[3:0] + $in2[3:0];
```

A 5-bit output is used to preserve the carry generated when adding two 4-bit numbers.

**Combinational Calculator**

A simple 32-bit calculator was implemented to perform four arithmetic operations:

- Addition
- Subtraction
- Multiplication
- Division

A 2-bit opcode was used to select the required operation and send its result to the output through a multiplexer.

---

## 2. Sequential Logic and State Machines

Unlike combinational circuits, sequential circuits have memory. Their outputs depend on both the current inputs and previously stored values.

This section introduced clock-based operation and the use of flip-flops to maintain circuit states.

### 2.1 Clocking and D-Flip-Flops

A D-Flip-Flop is a sequential circuit that stores one bit of information.

It captures the input value at the active clock edge and maintains that value until the next active clock edge.

Important concepts covered:

- **Clock Signal:** Synchronizes the operation of sequential circuits.
- **Rising Edge:** The transition of a clock signal from 0 to 1.
- **D-Flip-Flop:** Stores one bit of data.
- **Reset:** Initializes the circuit to a known state.

### 2.2 Finite State Machines (FSMs)

A Finite State Machine is a model used to represent systems that operate through a defined number of states.

A synchronous FSM mainly consists of:

1. State Register – Stores the current state.
2. Next-State Logic – Determines the next state.
3. Output Logic – Generates outputs based on the current state and inputs.

The state changes according to the clock signal.

### 2.3 Fibonacci Series Generator

A Fibonacci generator was implemented using sequential logic.

The Fibonacci sequence is generated by adding the previous two values:

```text
Fn = Fn-1 + Fn-2
```

Example:

```text
1, 1, 2, 3, 5, 8, 13, 21, ...
```

D-flip-flops were used to store previous values, while an adder calculated the next number.

**Relative Cycle Operators in TL-Verilog**

TL-Verilog simplifies sequential design using relative cycle operators.

| Operator | Meaning |
|---|---|
| `>>1` | Refers to the value from one cycle earlier. |
| `>>2` | Refers to the value from two cycles earlier. |

Example:

```verilog
$num[31:0] = $reset ? 1 : (>>1$num + >>2$num);
```

The reset initializes the sequence, and the previous two values are used to calculate the next Fibonacci number.

### 2.4 Free-Running Counter

A 32-bit counter was designed using a feedback mechanism.

```verilog
$cnt[31:0] = $reset ? 0 : (>>1$cnt + 1);
```

During reset, the counter is initialized to zero. After reset is released, the counter increments by one during every clock cycle.

### 2.5 Sequential Calculator

The combinational calculator was extended to create a sequential calculator.

In this design, the previous output is stored and reused as the first input for the next arithmetic operation.

The main operations remained addition, subtraction, multiplication, and division.

A reset mechanism was also added to initialize the output to zero and ensure predictable circuit operation.

---

## 3. Pipelined Logic and Timing Optimization

Pipelining is a technique used to improve the performance of digital circuits by dividing a large computation into smaller stages.

Instead of completing an entire operation in one clock cycle, the work is distributed across multiple stages.

### 3.1 Understanding Pipeline Architecture

The Pythagorean theorem was used to understand the concept of pipelining.

```text
c = sqrt(a² + b²)
```

A direct implementation requires multiple operations, including multiplication, addition, and square-root calculation.

Performing all these operations in a single clock cycle can create a long critical path and reduce the maximum operating frequency.

**Three-Stage Pipeline**

The computation was divided into three stages:

| Pipeline Stage | Operation |
|---|---|
| Stage 1 (@1) | Calculate a² and b². |
| Stage 2 (@2) | Add the two squared values. |
| Stage 3 (@3) | Calculate the square root. |

This approach reduces the amount of combinational logic handled in each stage.

**Advantages of Pipelining:**

- Improves operating frequency.
- Reduces the critical path delay per stage.
- Increases processing throughput.
- Allows multiple operations to be processed simultaneously.

Although pipelining introduces additional latency, it improves the overall processing rate.

### 3.2 Pipeline Implementation in TL-Verilog

One of the important features of TL-Verilog is its ability to describe pipeline stages without manually declaring every flip-flop.

Example:

```verilog
|calc
   @1
      $aa_sq[31:0] = $aa * $aa;
      $bb_sq[31:0] = $bb * $bb;

   @2
      $cc_sq[31:0] = $aa_sq + $bb_sq;

   @3
      $cc[31:0] = sqrt($cc_sq);
```

Here:

- `|calc` defines the pipeline.
- `@1`, `@2`, and `@3` represent different pipeline stages.
- Signals automatically move between stages through compiler-inferred registers.

### 3.3 SystemVerilog and TL-Verilog Comparison

Traditional SystemVerilog requires designers to manually manage pipeline registers and intermediate signals.

TL-Verilog simplifies this process by allowing designers to specify the logical stage of each operation.

This makes the code easier to read, maintain, and modify.

### 3.4 Retiming

Retiming is a technique used to improve timing performance by moving registers across combinational logic without changing the intended functional behavior.

In TL-Verilog, changing pipeline stage annotations makes it easier to reorganize the timing of a design.

This reduces the need for extensive manual register modifications and helps avoid common pipeline-related errors.

### 3.5 Pipeline Simulation and Calculator Labs

The Makerchip simulator was used to observe how data moves through different pipeline stages.

The practical exercises included:

- Simulating the Pythagoras pipeline.
- Understanding pipeline latency.
- Observing signal transitions in waveforms.
- Implementing Fibonacci logic inside a pipeline.
- Integrating a counter and calculator.
- Designing a two-cycle calculator pipeline.

**Two-Cycle Calculator**

The calculator was divided into two pipeline stages:

- Stage 1: Performs arithmetic calculations.
- Stage 2: Selects the required result using the opcode.

The previous output was retrieved using the `>>2` operator to maintain the correct feedback timing.

A valid signal was also introduced to control when new calculations should be performed.

---

## 4. Validity and Low-Power Clock Gating

This section introduced transaction validity and its importance in efficient pipeline operation.

In practical digital systems, every clock cycle does not necessarily contain useful data. Processing invalid data wastes hardware resources and increases unnecessary switching activity.

TL-Verilog provides validity-based constructs to handle such situations efficiently.

### 4.1 Transaction Validity

The `?$valid` construct is used to identify cycles containing valid data.

It allows a block of logic to operate only when the validity condition is satisfied.

**Main Benefits:**

1. **Easy Debugging:** Invalid cycles can be identified clearly in Makerchip waveforms.
2. **Simpler Design:** Reduces the need for manually adding validity checks throughout the design.
3. **Error Detection:** Helps identify situations where invalid data is used incorrectly.
4. **Power Optimization:** Supports automatic clock-gating implementation.

### 4.2 Dynamic Power and Clock Gating

Dynamic power consumption is an important consideration in digital circuit design.

A commonly used expression for dynamic power is:

```text
Pdynamic = α × C × V² × f
```

Where:

- α = Switching activity factor.
- C = Load capacitance.
- V = Supply voltage.
- f = Clock frequency.

Clock gating reduces unnecessary switching by preventing inactive registers from receiving clock pulses when they do not need to update.

TL-Verilog uses validity information to support automatic clock-gating generation.

This helps reduce unnecessary dynamic power consumption in sequential circuits.

### 4.3 Total Distance Calculation Using Validity

A practical lab combined the Pythagoras pipeline with transaction validity.

The circuit calculated distance values and maintained a running total using an accumulator.

The design included:

- Random input generation.
- Validity-based processing.
- A three-stage Pythagoras pipeline.
- A 64-bit accumulator.
- Reset handling.

The accumulator updated only when valid data was available. During invalid cycles, it retained its previous value.

### 4.4 Two-Cycle Calculator with Validity

The two-cycle calculator was further modified to include validity-based control.

The following condition was used:

```verilog
$valid_or_reset = $valid || $reset;
```

This allowed the design to handle both reset and valid calculation cycles.

The validity signal controlled the execution of arithmetic operations and helped prevent unnecessary activity during invalid cycles.

### 4.5 Calculator with Single-Value Memory

The final practical exercise extended the calculator by adding an internal memory register.

The opcode width was increased from 2 bits to 3 bits to support additional operations.

**Supported Operations**

| Opcode | Operation |
|---|---|
| `000` | Addition |
| `001` | Subtraction |
| `010` | Multiplication |
| `011` | Division |
| `100` | Memory Recall |
| `101` | Memory Store |

The memory register stores the previous calculator output when the Store operation is selected.

The Recall operation retrieves the stored value and sends it to the calculator output.

This exercise demonstrated how memory functionality can be integrated into a pipelined calculator using TL-Verilog.

---

## 5. Summary and Key Learnings

The third day of the workshop provided practical knowledge of digital logic design, sequential circuits, pipeline architecture, and power optimization using TL-Verilog.

The major concepts learned are summarized below:

| Design Type | Main Concepts | Key Benefit |
|---|---|---|
| Combinational Logic | Logic gates, adders, multiplexers | Performs operations without storing data. |
| Sequential Logic | Flip-flops, counters, FSMs | Stores and updates data across clock cycles. |
| Pipelined Logic | Pipeline stages and retiming | Improves processing throughput and timing. |
| Validity-Based Logic | Valid signals and clock gating | Reduces unnecessary switching activity. |

### Key Takeaways

- Understood the working principles of fundamental digital logic gates.
- Learned how to implement arithmetic operations using TL-Verilog.
- Explored the differences between combinational and sequential circuits.
- Gained practical experience with D-flip-flops and feedback mechanisms.
- Understood how pipeline stages improve processing performance.
- Learned how TL-Verilog simplifies pipeline design and retiming.
- Explored transaction validity and its role in efficient hardware design.
- Understood how clock gating helps reduce dynamic power consumption.
- Implemented a calculator with sequential feedback and internal memory.

## Conclusion

Day 3 helped build a strong foundation in digital logic design and introduced more advanced concepts used in modern processor architectures.

Working with TL-Verilog and Makerchip made it easier to understand how hardware operations are described, simulated, and organized into pipeline stages.

The practical exercises, especially the sequential calculator, Pythagoras pipeline, and validity-based memory design, provided valuable hands-on experience.

Overall, this session improved my understanding of digital hardware design and showed how efficient coding techniques can contribute to better-performing and power-efficient digital systems.

---

**Tools and Technologies Used**

- TL-Verilog
- Makerchip IDE
- SystemVerilog
- Verilator
- Digital Logic Design
- Waveform Simulation

**Workshop:** RISC-V Based MYTH Workshop

**Module:** Day 3 – Digital Logic Design with TL-Verilog and Makerchip
