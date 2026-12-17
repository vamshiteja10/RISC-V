# Module 2 – Understanding ABI and the Fundamentals of Verification

## Overview

Module 2 focused on understanding the Application Binary Interface (ABI) and its role in connecting software with processor hardware. The session covered RISC-V register conventions, memory organization, instruction formats, function calling conventions, and the interaction between C programs and assembly language.

Practical exercises were performed using the RISC-V GNU toolchain and Spike simulator in GitHub Codespaces. These activities helped develop a better understanding of how different software components work together and how RISC-V programs can be compiled, linked, executed, and tested.

## Table of Contents

1. [Application Binary Interface (ABI)](#1-application-binary-interface-abi)
2. [Practical Implementation Using ABI Function Calls](#2-practical-implementation-using-abi-function-calls)
3. [Introduction to Basic Verification](#3-introduction-to-basic-verification)
4. [Tools Used](#4-tools-used)
5. [Learning Outcomes](#5-learning-outcomes)
6. [Conclusion](#6-conclusion)

## 1. Application Binary Interface (ABI)

### 1.1 Understanding API, ABI and ISA

The Application Binary Interface (ABI) defines the rules that allow separately compiled software components to communicate and work together.

It specifies how functions receive arguments, return values, use processor registers, manage memory, and handle the stack during execution.

API, ABI, ISA, and RTL represent different levels of interaction between software and hardware.

| Term | Description |
|---|---|
| API | Provides a source-level interface for accessing functions and libraries. |
| ABI | Defines binary-level rules that allow compiled programs to communicate. |
| ISA | Specifies the instructions supported by a processor and its architectural behavior. |
| RTL | Describes hardware functionality using register transfers and digital logic. |

An operating system can also provide a system-call ABI, which allows applications to request services from the operating system kernel. This is different from the normal function-calling convention.

In simple terms, the ISA defines what instructions a processor supports, while the ABI defines how software uses those instructions to communicate with other compiled components.

### 1.2 Memory Organization and Register Structure

The RV64I architecture contains 32 general-purpose integer registers, numbered from `x0` to `x31`.

Each register is 64 bits wide, represented by:

```text
XLEN = 64
```

An important feature of RISC-V is that register `x0` always contains zero. The processor uses load and store instructions to transfer data between memory and registers.

**Basic data sizes:**

| Data Unit | Bits | Bytes |
|---|---:|---:|
| Byte | 8 | 1 |
| Halfword | 16 | 2 |
| Word | 32 | 4 |
| Doubleword | 64 | 8 |

RISC-V uses byte-addressable memory, meaning every byte has its own memory address. Larger data values occupy multiple consecutive memory locations.

**Example of a 64-bit load instruction:**

```assembly
ld x8, 16(x23)
```

Explanation:

- `ld` – Loads a 64-bit doubleword from memory.
- `x8` – Destination register where the loaded value is stored.
- `x23` – Base address register.
- `16` – Offset added to the base address.

For example, if `x23 = 0`, the calculated memory address is 16. The processor reads eight consecutive bytes, from address 16 through address 23.

RISC-V uses little-endian byte ordering in the standard environment discussed here. This means the least significant byte is stored at the lowest memory address.

For an array containing 64-bit elements, the address of an element at index `i` is calculated as:

```text
Address = Base Address + 8 * i
```

Therefore, an offset of 16 bytes accesses the third element when array indexing starts from zero.

The zero address in this example is only illustrative. Actual programs must access valid memory locations.

### 1.3 Load, Add and Store Operations

RISC-V follows a load-store architecture. This means arithmetic operations are performed using register values, while memory is accessed through separate load and store instructions.

Consider the following instruction sequence:

```assembly
ld  x8, 16(x23)
add x8, x24, x8
sd  x8, 8(x23)
```

The instructions execute in the following order:

1. The `ld` instruction reads a 64-bit value from memory.
2. The `add` instruction adds the loaded value to the contents of register `x24`.
3. The `sd` instruction stores the resulting value into memory at the address `x23 + 8`.

**Instruction details:**

| Instruction | Format | Operation |
|---|---|---|
| `ld` | I-type | Reads a 64-bit value from memory |
| `add` | R-type | Adds two register values modulo \(2^{64}\) |
| `sd` | S-type | Stores a 64-bit register value into memory |

**RISC-V Instruction Encoding**

The base RV64I instructions discussed in this module use a 32-bit instruction encoding, even though the processor's integer registers are 64 bits wide.

Different instruction formats contain different fields depending on the operation.

| Format | Bits 31–25 | Bits 24–20 | Bits 19–15 | Bits 14–12 | Bits 11–7 | Bits 6–0 |
|---|---|---|---|---|---|---|
| R-type | funct7 | rs2 | rs1 | funct3 | rd | opcode |
| I-type | imm[11:5] | imm[4:0] | rs1 | funct3 | rd | opcode |
| S-type | imm[11:5] | rs2 | rs1 | funct3 | imm[4:0] | opcode |

The three formats are used for different purposes:

- **I-type:** Contains a 12-bit immediate value and is used by instructions such as load operations.
- **R-type:** Uses two source registers and one destination register for arithmetic operations.
- **S-type:** Uses two source registers and a split immediate field for store operations.

The opcode and function fields help the processor identify the instruction and generate the required control signals.

**Important instruction encoding fields:**

| Instruction | Opcode | funct3 | funct7 |
|---|---|---|---|
| `ld` | `0000011` | `011` | — |
| `add` | `0110011` | `000` | `0000000` |
| `sd` | `0100011` | `011` | — |

These fields help the processor control register operations, ALU functions, immediate generation, and memory access.

### 1.4 RISC-V ABI Register Mapping

RISC-V assigns standard ABI names to its 32 architectural registers. These names represent the conventional purpose of each register and do not indicate additional physical registers.

**Register mapping:**

| Register | ABI Name | Usage | Preserved Across Calls? |
|---|---|---|---|
| x0 | zero | Constant zero | Immutable |
| x1 | ra | Return address | No |
| x2 | sp | Stack pointer | Yes |
| x3 | gp | Global pointer | Fixed / Unallocatable |
| x4 | tp | Thread pointer | Fixed / Unallocatable |
| x5–x7 | t0–t2 | Temporary registers | No |
| x8 | s0/fp | Saved register / optional frame pointer | Yes |
| x9 | s1 | Saved register | Yes |
| x10–x11 | a0–a1 | Function arguments and return values | No |
| x12–x17 | a2–a7 | Function arguments | No |
| x18–x27 | s2–s11 | Saved registers | Yes |
| x28–x31 | t3–t6 | Temporary registers | No |

**Understanding register preservation**

The RISC-V calling convention divides registers into two important groups:

**1. Caller-saved registers**

These registers can be modified by a function being called. If the calling function needs to retain their original values, it must save them before making the call.

**2. Callee-saved registers**

If a called function modifies these registers, it must restore their original values before returning to the calling function.

An important point is that `t3` through `t6` are also caller-saved temporary registers.

Under the standard LP64 calling convention, the stack pointer must be aligned to a 16-byte boundary when a procedure is entered and must remain aligned during execution.

## 2. Practical Implementation Using ABI Function Calls

### 2.1 Implementing a Summation Algorithm Using Assembly

The practical session introduced the use of assembly language to perform calculations within a C application.

The objective was to calculate the sum of natural numbers from 1 to 9.

**Mathematical expression:**

\[
S = \sum_{i=1}^{9} i
\]

\[
S = \frac{9(9+1)}{2} = 45
\]

A loop-based approach can perform this calculation using the following steps:

1. Initialize an accumulator with zero.
2. Set the counter to the first natural number.
3. Add the current counter value to the accumulator.
4. Increment the counter.
5. Repeat until all numbers from 1 to 9 have been processed.
6. Return or display the final result.

This explains the algorithm conceptually. The exact assembly implementation was not visible in the available lab screenshot.

### 2.2 Connecting C Programs with Assembly Functions

C and assembly language can be combined within a single application.

In this approach, the C program handles the main application logic, while an assembly routine performs the required low-level operations.

The RISC-V integer calling convention uses the following registers:

- `a0–a7`: Used to pass up to eight integer arguments.
- `a0`: Normally stores a single integer return value.
- `ra`: Holds the return address during a conventional function call.

**Communication between C and assembly:**

```text
       Main C Program
              |
              |
       Arguments in a0, a1, ...
              |
              v
       Assembly Function
              |
              |
         Result in a0
              |
              v
       Main C Program
```

For successful integration, the function declaration in C must match the assembly function's symbol name and calling convention.

The assembly function must also follow ABI rules, including preserving callee-saved registers and restoring the stack pointer if it creates a stack frame.

The practical experiment used two source files:

| File Name | Purpose |
|---|---|
| `1to9_custom.c` | Contains the main C application |
| `load.S` | Contains the assembly routine linked with the C program |

The `.S` extension indicates assembly source code that is processed by the C preprocessor before being assembled.

### 2.3 Cross-Compilation, Linking and Spike Simulation

The next step involved compiling and linking the C and assembly source files into a single RISC-V executable.

**Compilation command:**

```bash
riscv64-unknown-elf-gcc -Ofast -mabi=lp64 -march=rv64i -o 1to9_custom.o 1to9_custom.c load.S
```

**Explanation of the command options:**

| Option | Purpose |
|---|---|
| `riscv64-unknown-elf-gcc` | RISC-V GNU cross-compiler driver |
| `-Ofast` | Enables aggressive compiler optimizations |
| `-mabi=lp64` | Selects the LP64 integer ABI |
| `-march=rv64i` | Specifies the RV64I base integer instruction set |
| `-o 1to9_custom.o` | Specifies the output filename |

The compiler driver processes the C source file, assembles the assembly source file, and links the generated object files with the required runtime components.

Although the output filename ends with `.o`, it is a linked executable because the `-c` option was not used.

**Running the program using Spike**

After compilation, the generated executable was run using the Spike RISC-V ISA simulator.

```bash
spike pk 1to9_custom.o
```

**Observed output:**

```text
bbl loader
Sum of number from 1 to 9 is 45
```

The program produced the expected result of 45.

This confirms that the C and assembly application executed successfully for the tested input.

**Inspecting the executable using Objdump**

The generated executable can be examined using the RISC-V disassembler.

```bash
riscv64-unknown-elf-objdump -d 1to9_custom.o | less
```

The command performs the following operations:

- `riscv64-unknown-elf-objdump` – Starts the RISC-V executable inspection tool.
- `-d` – Disassembles executable sections.
- `1to9_custom.o` – Specifies the generated executable.
- `| less` – Displays the output in a scrollable terminal view.

Disassembly is useful for studying function calls, register usage, arithmetic operations, branch instructions, and return operations.

The available screenshot confirms that the disassembly command was executed, but does not display the complete instruction listing. Therefore, no particular instruction sequence or register trace is claimed as an observed result of this experiment.

## 3. Introduction to Basic Verification

### 3.1 Functional Verification at the ISA Level

The Spike simulation performed during the practical session provides an initial functional check of the compiled RISC-V application.

The overall execution process can be represented as follows:

```text
       C and Assembly Source Files
                   |
                   v
        RISC-V Compilation and Linking
                   |
                   v
          RISC-V ELF Executable
                   |
                   v
          Spike Functional Simulation
                   |
                   v
       Compare Actual Output with
              Expected Output
```

The test result is summarized below:

| Test | Expected Output | Observed Output | Result |
|---|---:|---:|---|
| Sum from 1 to 9 | 45 | 45 | Pass |

The matching output demonstrates correct execution for this particular test case.

However, one successful test does not establish complete verification of the application or processor. Additional test cases are needed to check different inputs and execution conditions.

### 3.2 Connection Between ISA Simulation and RTL Verification

Spike is an instruction set simulator that models the architectural behavior of RISC-V instructions.

RTL simulation is different because it evaluates a particular hardware design. It examines clock-driven state changes, datapath operations, control logic, and other implementation-specific behavior.

A processor verification environment can use an ISA simulator as a reference model. The same program can be executed on both the reference model and the RTL processor, and their architectural results can be compared.

Such comparisons may include:

- Register updates.
- Memory read and write operations.
- Program counter changes.
- Instruction execution results.

The RTL verification environment must support the executable's instruction set, memory map, and runtime requirements.

**Different levels of processor verification:**

| Verification Level | Purpose |
|---|---|
| ISA Simulation | Checks the architectural behavior of instructions and programs |
| RTL Simulation | Evaluates the behavior of a specific hardware implementation |
| Gate-Level Simulation | Checks the synthesized gate-level netlist through simulation |
| Static Timing Analysis | Evaluates timing constraints without requiring functional simulation stimulus |

**Practical progress:** The available lab evidence confirms successful C and assembly compilation, linking, and Spike simulation. A separate RTL processor verification experiment is not demonstrated by the supplied material and is therefore not marked as completed.

## 4. Tools Used

The following tools were used during the Module 2 practical exercises:

| Tool | Purpose |
|---|---|
| GitHub Codespaces | Provides the Linux-based development environment |
| RISC-V GNU GCC | Compiles C and assembly programs for RISC-V |
| RISC-V GNU Objdump | Converts executable machine instructions into assembly listings |
| Spike | Simulates RISC-V instruction set behavior |
| RISC-V Proxy Kernel (`pk`) | Provides runtime support for application execution |
| GitHub | Maintains source code and project documentation |

## 5. Learning Outcomes

By the end of Module 2, I gained practical knowledge and understanding of the following concepts:

- Learned the differences between API, ABI, ISA, and RTL.
- Understood RV64 integer register organization and memory addressing.
- Studied byte, halfword, word, and doubleword data sizes.
- Learned base-plus-offset addressing and 64-bit load/store operations.
- Examined RISC-V I-type, R-type, and S-type instruction formats.
- Understood ABI register names and their responsibilities.
- Studied function argument passing, return values, and caller/callee register preservation.
- Practiced combining C source files with assembly routines.
- Used the RISC-V GNU toolchain to compile and link a mixed-language application.
- Executed the generated program using the Spike simulator.
- Confirmed the expected summation result through functional simulation.
- Understood how ISA-level simulation differs from RTL and gate-level verification.

## 6. Conclusion

Module 2 provided a better understanding of how software communicates with processor hardware through the Application Binary Interface.

The session covered important concepts such as RISC-V register conventions, memory organization, instruction encoding, and function-calling rules.

The practical C and assembly integration experiment demonstrated how multiple source files can be compiled and linked into a single RISC-V executable. Running the generated program through Spike produced the expected summation result of 45.

These activities helped strengthen my understanding of assembly programming, ABI-compliant software development, and functional verification.

Overall, Module 2 established an important foundation for exploring processor architecture, software-hardware interaction, and further RTL verification activities.

## Acknowledgement

This documentation is based on the VSDIAT RISC-V Chip Design Training. The theoretical concepts are associated with the training material provided by VLSI System Design (VSD).

The practical experiments were performed and documented using the GitHub Codespaces environment.
