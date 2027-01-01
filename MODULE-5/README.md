## Module 5: Pipelined RISC-V Processor Implementation

### 1. Introduction to RISC-V Pipelining

This module focuses on converting the basic RISC-V processor into a pipelined processor. Pipelining allows multiple instructions to be processed simultaneously by dividing instruction execution into smaller stages.

The processor is organized into the following stages:

1. **PC (Program Counter):** Holds the address of the current instruction.
2. **Fetch and Decode:** Fetches the instruction from instruction memory and identifies the operation.
3. **Register Read:** Reads the required source registers.
4. **ALU Execute:** Performs arithmetic, logical, and address calculations.
5. **Write-back:** Writes the result into the destination register.

The `>>1` alignment operator is used to delay signals by one cycle, ensuring that data and control signals belonging to the same instruction remain synchronized.

### 2. Understanding the Waterfall Logic Diagram

The waterfall diagram represents how multiple instructions move through different pipeline stages over successive clock cycles.

It uses timing positions such as `@0`, `@1`, `@2`, and so on, to show how instructions overlap during execution.

The diagram helps understand:
- How instructions move between pipeline stages.
- How signals are delayed and aligned.
- How multiple instructions remain active simultaneously.
- Where data and control hazards can occur.

### 3. Pipeline Stage Alignment

Correct signal alignment is essential in a pipelined processor.

Control signals, destination register addresses (`$rd`), and execution results must be delayed by the same number of cycles as their corresponding instructions.

If these signals are not aligned correctly, the processor may write a result into the wrong destination register.

The `>>1`, `>>2`, and other delay operators help maintain proper timing between pipeline stages.

### 4. Pipeline Hazards

A pipeline hazard occurs when an instruction cannot proceed normally because of a dependency or a change in program flow.

The two major hazards discussed in this module are:

**Data Hazards**

A data hazard occurs when an instruction needs a result that has not yet been written into the register file by an earlier instruction.

**Control Hazards**

A control hazard occurs when a branch or jump changes the program execution path. Instructions already fetched from the sequential path may become invalid and must be removed from the pipeline.

### 5. Understanding Hazards Using a Loop

The following three-instruction loop demonstrates register dependencies:

```asm
loop:
    add  a4, a3, a4
    addi a3, a3, 1
    blt  a3, a2, loop
```

The instructions create the following dependencies:

- `addi` updates register `a3`.
- `blt` requires the updated value of `a3` to evaluate the branch condition.
- `add` updates register `a4`, which may be required by a later instruction.

When the branch is taken, instructions fetched along the sequential path must be invalidated.

### 6. Three-Cycle Pipeline and Validity

During the initial pipeline implementation, instructions are separated using a three-cycle delay (`>>3`).

An explicit `$valid` signal is introduced to identify whether a pipeline instruction contains valid information.

- `$start` generates a one-cycle pulse immediately after reset is deasserted.
- `$valid` is asserted when `$start` occurs.
- The validity signal is repeated using `>>3$valid` during the initial pipeline setup.

The `$valid` signal prevents empty or flushed pipeline stages from modifying the processor's architectural state.

**Validity checks include:**
- Disabling register-file writes when `!$valid`.
- Preventing invalid branches from redirecting the PC.
- Defining `$valid_taken_br = $valid && $taken_br`.

The RTL is then divided into explicit stage scopes (`@0` through `@4`) to organize the pipeline logic.

### 7. Achieving Approximately 1 IPC

IPC stands for *Instructions Per Cycle*.

The objective of pipelining is to achieve approximately one completed instruction per clock cycle after the pipeline is filled.

To achieve this, the processor moves from the initial three-cycle instruction spacing to fetching a new instruction every cycle.

However, data and control hazards must still be handled correctly.

### 8. Register File Bypassing

Register file bypassing, also known as data forwarding, helps resolve data hazards without waiting for a result to be written back into the register file.

Instead of reading an outdated register value, the processor directly forwards the previous instruction's ALU result to the dependent instruction.

The bypass logic checks:

- Whether the previous instruction performed a valid register write.
- Whether the destination register matches the current source register.
- Whether the destination register is not `x0`.

If a match occurs, the forwarded `$result` is selected. Otherwise, the normal register-file output is used.

This logic is applied to both `$src1_value` and `$src2_value`.

### 9. Branch Handling in a Pipeline

When a branch instruction is taken, younger instructions may already have entered the pipeline.

These instructions belong to the wrong execution path and must be squashed.

The processor uses the validity signal to identify and invalidate these instructions.

The updated branch logic includes:

```verilog
@3
$valid = !(>>1$valid_taken_br || >>2$valid_taken_br);
```

This ensures that instructions following a valid taken branch are not executed incorrectly.

The branch target is selected using the delayed `$br_tgt_pc` signal.

### 10. Complete Instruction Decode

The instruction decoder is extended to support the remaining RV32I base instructions.

The decoder identifies instruction types and generates the required control signals.

The implementation includes:
- Arithmetic instructions.
- Logical instructions.
- Shift instructions.
- Comparison instructions.
- Branch instructions.
- Jump instructions.
- Load and store instructions.
- Upper-immediate instructions.

Loads are initially identified using a common opcode-based `$is_load` flag.

`BOGUS_USE` is retained for control flags that are decoded but are awaiting their corresponding ALU implementation.

### 11. Complete ALU Implementation

The ALU is extended to support the main RV32I arithmetic and logical operations.

**Arithmetic Operations**
- ADD, SUB
- ADDI

**Logical Operations**
- AND, OR, XOR
- ANDI, ORI, XORI

**Shift Operations**
- SLL, SRL, SRA
- SLLI, SRLI, SRAI

Shift operations use a five-bit shift amount.

**Comparison Operations**
- SLT, SLTU
- SLTI, SLTIU

**Upper Immediate and Jump Operations**
- LUI
- AUIPC
- JAL
- JALR

The ALU performs the required operation based on the decoded instruction.

### 12. Load and Store Instructions

Load and store instructions allow the processor to communicate with data memory.

**Load Instructions**

The processor reads data from memory and writes it into the destination register.

Supported instructions:
- LW – Load Word
- LH – Load Halfword
- LB – Load Byte
- LHU – Load Halfword Unsigned
- LBU – Load Byte Unsigned

**Store Instructions**

The processor writes register data into memory.

Supported instructions:
- SW – Store Word
- SH – Store Halfword
- SB – Store Byte

The effective memory address is calculated using:

```text
Effective Address = rs1 + Immediate
```

### 13. Load-Use Data Hazard

A load-use hazard occurs when an instruction immediately following a load requires the data being loaded.

Unlike an ALU result, load data arrives later from data memory. Therefore, the dependent instruction may not receive the required value at the correct time.

The workshop introduces a replay and redirect mechanism to handle this situation.

The processor:
- Identifies a valid load using `$valid_load`.
- Invalidates the two instructions in the load's pipeline shadow.
- Redirects the PC to `>>3$inc_pc`.
- Refetches the invalidated instructions when the load data is available.

### 14. Data Memory Interface

The workshop uses a 16-entry × 32-bit data memory module through:

```verilog
m4+dmem(@4)
```

The memory interface uses the following signals:

| Signal | Purpose |
|---|---|
| `$dmem_addr` | Selects the memory location |
| `$dmem_wr_en` | Enables memory writing |
| `$dmem_wr_data` | Provides data to be stored |
| `$dmem_rd_en` | Enables memory reading |
| `$dmem_rd_data` | Provides the memory read data |

The memory address is selected using:

```verilog
$dmem_addr[3:0] = $result[5:2];
```

The store operation writes `$src2_value` into memory when a valid store instruction is executed.

For load instructions, the returned data is used for register write-back after the required pipeline delay.

### 15. Testing Load and Store Operations

The existing assembly program calculates the sum of numbers from 1 to 9.

The program is extended to store the calculated result in memory and load it into register `x17`.

```asm
m4_asm(SW, r0, r10, 10000)
m4_asm(LW, r17, r0, 10000)
```

The testbench checks whether the loaded result is correct:

```verilog
cpu/xreg[17] == 45
```

A successful check confirms that the calculated result is stored and loaded correctly.

### 16. Jump Instructions

Jump instructions change the normal sequential execution flow of the processor.

The two jump instructions implemented are:

**JAL – Jump and Link**

- Jumps to the address `PC + Immediate`.
- Stores the return address in the destination register.

**JALR – Jump and Link Register**

- Jumps to the address calculated using `rs1 + Immediate`.
- Stores the return address in the destination register.

### 17. Implementing Jump Control

The processor identifies jump instructions using:

```verilog
$is_jump = $is_jal || $is_jalr;
```

The JALR target address is calculated as:

```verilog
$jalr_tgt_pc = $src1_value + $imm;
```

The PC selection logic chooses the appropriate target:

- JAL uses the branch target address.
- JALR uses the calculated register-based target address.

Instructions in the jump's pipeline shadow are invalidated to prevent incorrect execution.

---

### Key Learning Outcomes

By completing this module, the following concepts are covered:

- Understanding pipelined RISC-V processor architecture.
- Dividing instruction execution into pipeline stages.
- Understanding waterfall diagrams and instruction timing.
- Identifying and handling data and control hazards.
- Implementing validity signals and pipeline flushing.
- Achieving approximately one instruction per cycle.
- Implementing register-file bypassing.
- Decoding RV32I base instructions.
- Implementing arithmetic and logical ALU operations.
- Handling load and store instructions.
- Understanding load-use hazards and replay mechanisms.
- Implementing JAL and JALR jump instructions.

### Conclusion

This module explores the transition from a basic RISC-V processor to a pipelined processor. It covers instruction overlap, pipeline timing, hazard detection, data forwarding, memory operations, and jump handling.

The implementation provides a practical understanding of how pipeline stages work together to improve processor throughput while maintaining correct instruction execution.
