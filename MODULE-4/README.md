# RISC-V Processor Design Using TL-Verilog and Makerchip

## RISC-V Based MYTH Workshop

## 1. Introduction

This module focuses on understanding the internal architecture of a RISC-V processor and learning how its major components work together to execute instructions.

A processor follows a sequence of operations to execute a program:

1. **Instruction Fetch:** Retrieves an instruction from instruction memory.
2. **Instruction Decode:** Identifies the instruction and its required operation.
3. **Register Read:** Fetches the required operands from the register file.
4. **Execution:** Performs arithmetic, logical, or comparison operations using the ALU.
5. **Memory Access:** Reads or writes data when required.
6. **Write Back:** Stores the execution result in the destination register.

The workshop follows a step-by-step approach to building a RISC-V processor using **Transaction-Level Verilog (TL-Verilog)** and the **Makerchip IDE**.

It starts with basic processor components such as the Program Counter and instruction memory, then gradually introduces instruction decoding, register-file operations, arithmetic execution, branching, and pipelining.

The later stages focus on handling pipeline hazards, forwarding, instruction validity, memory operations, and jump instructions.

The overall goal is to understand how a processor is designed and how individual hardware components work together to execute instructions correctly.

---

## 2. Learning Objectives

The main objectives of this module are:

- Understand the fundamentals of RISC-V architecture and the RV32I instruction set.
- Learn the working principles of the Program Counter and instruction memory.
- Understand instruction formats and instruction decoding.
- Design and connect the register file and Arithmetic Logic Unit.
- Implement arithmetic and logical operations.
- Understand branch instructions and program-counter redirection.
- Explore pipelined processor architecture.
- Understand data hazards and control hazards.
- Learn register-file bypassing and data forwarding.
- Implement memory read and write operations.
- Verify processor functionality through simulation and test programs.

---

## 3. Important RISC-V Architecture Concepts

Before implementing the processor, it is important to understand the major components and terminology used in RISC-V architecture.

| Component | Description |
|---|---|
| ISA | Defines the instructions and behaviour supported by a processor. |
| RV32I | 32-bit base integer instruction set of RISC-V. |
| PC | Holds the address of the instruction being executed or fetched. |
| IMem | Stores the processor instructions. |
| DMem | Stores data used by load and store instructions. |
| Decoder | Identifies instructions and generates control signals. |
| RF | Stores general-purpose processor registers. |
| ALU | Performs arithmetic, logical, and comparison operations. |
| Immediate | Constant value encoded within an instruction. |
| Pipeline | Allows multiple instructions to execute across different stages simultaneously. |
| Hazard | A condition that affects the normal execution of instructions in a pipeline. |
| Forwarding | Transfers results directly between pipeline stages to avoid unnecessary waiting. |
| Valid | Indicates whether a pipeline stage contains a valid instruction. |
| IPC | Instructions Per Cycle; measures processor execution throughput. |

### 3.1 Basic RISC-V Processor Architecture

A RISC-V processor consists of several interconnected hardware blocks. Each block performs a specific task during instruction execution.

**Major hardware components:**

- **Program Counter (PC):** Maintains the address of the next instruction.
- **Instruction Memory (IMem):** Provides the instruction corresponding to the PC address.
- **Instruction Decoder:** Extracts instruction fields and generates control signals.
- **Register File (RF):** Stores processor registers and supplies operands.
- **Arithmetic Logic Unit (ALU):** Performs the required calculations and logical operations.
- **Data Memory (DMem):** Handles data storage and retrieval.
- **Branch Logic:** Determines whether a branch should be taken and calculates the target address.
- **Write-Back Unit:** Selects the final result and writes it into the destination register.

<details>
<summary>Processor implementation flow</summary>

```text
       Program Counter
              |
              v
      Instruction Memory
              |
              v
      Instruction Decoder
              |
              v
         Register File
              |
              v
             ALU
              |
       +------+------+
       |             |
       v             v
   Data Memory    Branch Logic
       |             |
       +------+------+
              |
              v
          Write Back
              |
              v
         Register File
```

</details>

### 3.2 Processor Implementation Approach

The processor is developed incrementally so that each component can be implemented and verified before moving to the next stage.

The general construction sequence is:

1. Implement the Program Counter.
2. Connect instruction memory.
3. Decode the fetched instruction.
4. Read source operands from the register file.
5. Perform operations using the ALU.
6. Write execution results back to the register file.
7. Implement branch instructions and PC redirection.
8. Add data memory and additional instruction support.
9. Introduce pipelining and handle processor hazards.

This approach makes the design easier to understand, debug, and improve.

---

## 4. Processor Implementation and Practical Labs

### 4.1 RISC-V Shell Code

The workshop begins with the RISC-V processor starting-point code available in the MYTH Workshop repository.

The starting code provides the basic structure required to develop and test the processor.

**It includes:**

- A simple RISC-V assembler using `m4_asm` macros.
- Instruction memory containing a sample program.
- Starter code for the register file and memory.
- CPU visualization utilities.

The initial test program calculates the sum of integers from 1 to 9.

Expected result:

\[
1+2+3+4+5+6+7+8+9=45
\]

The final result should be available in register `x10`.

The workshop also introduces **Test-Driven Development (TDD)**, where expected outputs are defined first and the hardware implementation is developed to satisfy those conditions.

### 4.2 Next Program Counter (Next PC)

The Program Counter is one of the most important components of a processor.

It holds the address of the instruction that needs to be fetched.

During normal sequential execution, the PC increases by 4 bytes because each RV32I instruction occupies 32 bits.

**Main operations:**

- Initialize the PC to zero during reset.
- Increment the PC by 4 after each instruction.
- Support PC redirection when branch and jump instructions are implemented.

Expected PC sequence:

```text
0 → 4 → 8 → 12 → 16 → 20 → ...
```

**Verification:** The PC values are observed in Makerchip simulation to confirm that the instruction addresses are generated correctly.

### 4.3 Instruction Fetch

Instruction fetching is the first stage of processor operation.

In this stage, the processor uses the PC address to retrieve the corresponding instruction from instruction memory.

The instruction memory interface includes:

| Signal | Function |
|---|---|
| `$imem_rd_en` | Enables instruction memory reading. |
| `$imem_rd_addr` | Specifies the instruction memory address. |
| `$imem_rd_data[31:0]` | Provides the fetched instruction. |
| `$instr[31:0]` | Holds the fetched instruction. |

The instruction address is generated using the required PC address bits:

```verilog
$imem_rd_addr = $pc[M4_IMEM_INDEX_CNT+1:2];
```

The fetched instruction is connected to:

```verilog
$instr[31:0] = $imem_rd_data[31:0];
```

This establishes the connection between the Program Counter and instruction memory.

### 4.4 Instruction Decoding

After fetching an instruction, the processor must identify what operation needs to be performed.

This task is handled by the instruction decoder.

The decoder extracts different fields from the 32-bit instruction and generates the necessary control signals.

Important instruction fields include:

- `opcode`
- `rd`
- `rs1`
- `rs2`
- `funct3`
- `funct7`
- `imm`

These fields help the processor determine the instruction type, source registers, destination register, and operation.

### 4.5 RISC-V Instruction Formats

The RV32I instruction set uses six basic instruction formats.

| Format | Purpose | Examples |
|---|---|---|
| R-Type | Register-to-register operations | ADD, SUB |
| I-Type | Immediate operations and loads | ADDI, LW |
| S-Type | Store operations | SW |
| B-Type | Conditional branching | BEQ, BNE |
| U-Type | Upper-immediate operations | LUI, AUIPC |
| J-Type | Unconditional jump | JAL |

The instruction format is identified using the relevant opcode bits.

The decoder generates individual flags to identify the instruction type and select the appropriate execution path.

### 4.6 Instruction Immediate Decoding

An immediate is a constant value stored within an instruction.

Different instruction formats store immediate values in different bit positions.

The decoder reconstructs these fields into a common 32-bit signed value.

The following immediate formats are handled:

- **I-Type:** Extracts and sign-extends the immediate from bits `[31:20]`.
- **S-Type:** Combines two separate instruction fields to generate the store offset.
- **B-Type:** Reconstructs the branch offset from different instruction bits.
- **U-Type:** Places the upper immediate in bits `[31:12]` and fills the lower bits with zeros.
- **J-Type:** Reconstructs the jump offset from the encoded instruction fields.

Sign extension preserves the correct signed value when an immediate is converted into a 32-bit number.

### 4.7 Register File Read

The Register File is responsible for storing and providing the processor's general-purpose register values.

RV32I contains 32 registers, each 32 bits wide.

The register file used in this processor provides:

- Two read ports.
- One write port.

The two read ports allow the processor to fetch two source operands simultaneously.

The decoder provides the source register addresses:

- `$rs1`
- `$rs2`

The register file returns their corresponding values:

- `$src1_value[31:0]`
- `$src2_value[31:0]`

The workshop uses the following macro to instantiate the register file:

```verilog
m4+rf(@1, @1)
```

For simulation and debugging, the initial register values are assigned according to their register indices.

For example:

```text
x0 = 0
x1 = 1
x2 = 2
x3 = 3
...
```

### 4.8 Arithmetic Logic Unit (ALU)

The Arithmetic Logic Unit performs the actual operations required by the processor.

Initially, the ALU implementation focuses on basic addition operations.

**Supported operations at this stage:**

| Instruction | Operation |
|---|---|
| ADD | Adds two register values. |
| ADDI | Adds a register value and an immediate. |

The operations are represented as:

```verilog
// ADD
$src1_value + $src2_value

// ADDI
$src1_value + $imm
```

The instruction decoder determines which operation the ALU should perform.

### 4.9 Register File Write-Back

After the ALU completes an operation, the result must be stored in the destination register.

This process is called register write-back.

The write-back operation requires:

- Write enable signal.
- Destination register address (`$rd`).
- Result data (`$result`).

An important architectural rule in RISC-V is that register `x0` always contains zero.

Therefore, the processor must prevent write operations to `x0`.

The write enable is activated only when the instruction is valid and the destination register is not zero.

### 4.10 Register File Internal Structure

The register file is implemented using an indexed storage array.

Its internal structure consists of:

- Storage locations for register values.
- Address decoders for selecting the destination register.
- Write-enable logic for updating register contents.
- Multiplexers for selecting read data.

The processor uses 5-bit register addresses because 32 registers require 5 bits for selection.

This structure supports simultaneous operand reading and result writing.

---

## 5. Branch Instructions and Control Flow

Branch instructions allow the processor to change the normal sequence of instruction execution based on a condition.

Instead of always incrementing the PC by 4, the processor calculates a new target address when a branch condition is satisfied.

### 5.1 Branch Condition Evaluation

RV32I supports six conditional branch instructions.

| Instruction | Condition |
|---|---|
| BEQ | Branch if equal. |
| BNE | Branch if not equal. |
| BLT | Branch if less than (signed). |
| BGE | Branch if greater than or equal (signed). |
| BLTU | Branch if less than (unsigned). |
| BGEU | Branch if greater than or equal (unsigned). |

The ALU or branch comparison logic evaluates the two source operands and generates a branch-taken signal.

This signal indicates whether the processor should continue with sequential execution or redirect the PC.

### 5.2 Branch Target Address Calculation

When a branch condition is satisfied, the processor calculates the branch target address.

The target address is calculated as:

\[
PC_{\text{target}}=PC+\text{Immediate}
\]

If the branch is taken, the PC is updated with the calculated target address.

Otherwise, the processor continues to the next sequential instruction.

**PC selection:**

```text
Branch Taken?
     |
  +--+--+
 Yes    No
  |      |
  v      v
Target  PC + 4
  |      |
  +--+---+
     |
     v
   Next PC
```

### 5.3 Branch Implementation Milestone

After implementing branch comparison and PC redirection, the processor can execute the sample program that calculates the sum of integers from 1 to 9.

The expected result is:

\[
45
\]

This confirms that the processor can execute arithmetic instructions and conditional branches required by the test program.

### 5.4 Processor Testbench

A testbench is used to verify whether the processor produces the expected result.

The workshop includes an architectural pass condition that checks the value stored in register `x10`.

```verilog
cpu/xreg[10] == 45
```

When the expected result is obtained, the Makerchip simulation reports a successful test.

This provides a simple way to verify the processor's functionality.

---

## 6. Pipelined Processor Architecture

Pipelining is an important technique used in modern processors to improve instruction-processing throughput.

Instead of completing one instruction before starting another, pipelining allows multiple instructions to occupy different execution stages simultaneously.

For example, while one instruction is being executed, another instruction can be decoded and a third instruction can be fetched.

This improves processor efficiency and allows more instructions to be completed over time.

### 6.1 Basic Pipeline Stages

A typical RISC-V processor pipeline consists of five stages:

| Stage | Name | Function |
|---|---|---|
| IF | Instruction Fetch | Fetches the instruction from memory. |
| ID | Instruction Decode | Decodes the instruction and reads operands. |
| EX | Execute | Performs ALU operations and address calculations. |
| MEM | Memory Access | Performs data memory read or write operations. |
| WB | Write Back | Writes the result into the destination register. |

### 6.2 Advantages of Pipelining

- Improves instruction throughput.
- Allows multiple instructions to execute concurrently.
- Makes better use of processor hardware.
- Helps increase overall processor performance.

However, pipelining also introduces challenges such as data hazards, control hazards, and timing alignment issues.

These challenges must be handled to ensure correct instruction execution.

### 6.3 Pipeline Hazards

A pipeline hazard occurs when an instruction cannot proceed normally because of a dependency or change in program flow.

The major types are:

**1. Data Hazard**

Occurs when an instruction depends on the result of an earlier instruction that has not yet been written back.

**2. Control Hazard**

Occurs when the processor encounters a branch or jump instruction and the next instruction address is not yet known.

**3. Structural Hazard**

Occurs when multiple instructions require the same hardware resource at the same time.

The workshop introduces techniques such as bypassing, forwarding, and branch handling to manage these situations.

### 6.4 Register File Bypassing and Forwarding

Sometimes an instruction needs a result that has been calculated by an earlier instruction but has not yet been written into the register file.

Waiting for the normal write-back operation can introduce unnecessary delays.

Forwarding solves this problem by directly transferring the required result from an earlier pipeline stage to the dependent instruction.

This reduces data dependency delays and helps maintain efficient pipeline operation.

### 6.5 Load and Store Operations

RISC-V uses load and store instructions to transfer data between registers and memory.

- **Load:** Reads data from memory and places it into a register.
- **Store:** Writes data from a register into memory.

The data memory interface must be connected to the processor's address, data, and control signals.

Correct timing and forwarding are important when handling load instructions because the loaded value may not be available immediately for the next instruction.

### 6.6 Jump Instructions

Jump instructions modify the normal program execution sequence.

The RV32I base instruction set includes:

- `JAL` – Jump and Link.
- `JALR` – Jump and Link Register.

These instructions calculate a new PC value and save the return address in the destination register when required.

Jump handling must be coordinated with pipeline control so that instructions from the incorrect execution path do not produce unwanted results.

---

## 7. Important Technical Concepts

The following concepts are particularly important when designing a pipelined RISC-V processor.

| Concept | Purpose |
|---|---|
| Pipeline Validity | Identifies whether a pipeline stage contains a valid instruction. |
| Bypassing | Supplies recently calculated values directly to dependent instructions. |
| Forwarding | Reduces unnecessary waiting for register write-back. |
| Branch Handling | Controls changes in the program execution sequence. |
| Load Handling | Ensures memory-loaded data reaches dependent instructions correctly. |
| Jump Support | Allows the processor to execute jump instructions. |
| Hazard Detection | Identifies conditions that may affect pipeline execution. |
| Testbench Verification | Checks whether the processor produces the expected results. |

---

## 8. Simulation and Verification

Makerchip is used throughout the workshop to implement, compile, and simulate the processor.

Simulation helps observe how the PC, instruction memory, decoder, register file, ALU, and other components interact during execution.

The verification process includes:

1. Checking the Program Counter sequence.
2. Verifying instruction fetching.
3. Confirming correct instruction decoding.
4. Checking register-file read and write operations.
5. Verifying ALU results.
6. Testing branch conditions and PC redirection.
7. Observing pipeline execution.
8. Testing load and store operations.
9. Checking the final output using the processor testbench.

The sample program that calculates the sum of integers from 1 to 9 is used as an important verification example.

**Expected output:**

```text
Register x10 = 45
```

Additional memory and instruction tests help verify the processor's behaviour beyond the initial arithmetic example.

---

## 9. Key Learnings

This module provided practical experience in understanding the internal working of a RISC-V processor and implementing its major hardware components.

The main takeaways include:

- Understood the basic architecture of a RISC-V processor.
- Learned the role of the Program Counter and instruction memory.
- Explored the six RV32I instruction formats.
- Understood instruction decoding and immediate generation.
- Implemented register-file read and write operations.
- Learned how the ALU performs arithmetic operations.
- Understood conditional branching and PC redirection.
- Explored the fundamentals of pipelined processor architecture.
- Learned about data hazards and control hazards.
- Understood the importance of forwarding and bypassing.
- Explored load, store, and jump instruction handling.
- Gained experience in processor simulation and testbench verification.

---

## 10. Conclusion

This module provided a practical understanding of how a RISC-V processor is designed and how its internal components work together to execute instructions.

Starting from the Program Counter and instruction fetch, the implementation gradually progressed towards instruction decoding, register-file operations, ALU execution, branching, and pipelining.

The practical exercises helped connect theoretical processor architecture concepts with actual hardware implementation using TL-Verilog and Makerchip.

An important part of this learning experience was understanding how pipeline dependencies and control-flow changes affect processor execution and why techniques such as forwarding, bypassing, and hazard handling are necessary.

Overall, this module strengthened my understanding of processor architecture and provided valuable hands-on experience in developing and verifying a RISC-V processor.

---

## Tools and Technologies Used

- **TL-Verilog** – Hardware design and pipeline description.
- **Makerchip IDE** – RTL development and simulation.
- **RISC-V ISA** – Processor instruction-set architecture.
- **RV32I** – 32-bit base integer instruction set.
- **SystemVerilog** – Hardware description and verification concepts.
- **Verilator** – RTL simulation and verification support.

**Workshop:** RISC-V Based MYTH Workshop

**Module:** RISC-V Processor Design and Implementation
