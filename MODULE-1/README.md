# Module 1 – RISC-V ISA Fundamentals and GNU Compiler Toolchain

## Overview

Module 1 focused on understanding the fundamentals of the RISC-V Instruction Set Architecture (ISA) and how software interacts with processor hardware. The session covered the RISC-V architecture, GNU compiler toolchain, instruction execution, Spike simulation, and 64-bit integer representation.

Along with the theoretical concepts, practical experiments were performed in a preconfigured Linux environment using GitHub Codespaces. These exercises helped connect the concepts learned in theory with actual compilation, execution, and debugging.

## 1. Introduction to RISC-V

### 1.1 What is RISC-V?

RISC-V is an open and modular Instruction Set Architecture (ISA) based on Reduced Instruction Set Computer principles.

An ISA defines the instructions a processor can understand, the registers available to programmers, and how those instructions behave during execution.

It acts as a communication interface between software and hardware. Unlike a specific processor design, RISC-V does not restrict how the internal hardware must be implemented.

The RV64I base integer instruction set supports 64-bit integer operations and follows a load-store architecture, where memory access is performed through dedicated load and store instructions.

### 1.2 From ISA to Physical Design

A processor goes through several stages before becoming a physical hardware implementation.

The major stages are:

1. **ISA:** Defines the instructions supported by the processor.
2. **Microarchitecture:** Describes how the processor internally executes those instructions.
3. **RTL Design:** Represents hardware functionality using Register Transfer Level descriptions.
4. **Logic Synthesis:** Converts RTL code into a network of logic gates.
5. **Standard Cell Mapping:** Maps the synthesized logic into cells available in a technology library.
6. **Physical Design:** Places the cells and connects them through routing.

RTL describes the behavior of digital hardware, while the synthesized netlist represents the circuit using interconnected logic cells. Physical design takes this further by determining the actual placement and connections.

PicoRV32 was introduced as an example of an RTL-based processor. It is a 32-bit processor, whereas the disassembly experiment in this session used an RV64 executable. These were separate examples used to understand different concepts.

RTL implementation and physical layout were discussed conceptually and were not performed as practical experiments in this module.

### 1.3 How C Code Becomes a Machine Executable

A C program passes through several stages before it can be executed by a processor.

```text
       C Source Code
             |
             v
        Preprocessor
             |
             v
          Compiler
             |
             v
       Assembly Code
             |
             v
         Assembler
             |
             v
         Object File
             |
             v
           Linker
             |
             v
        Executable File
```

Each stage has a specific responsibility:

- **Preprocessor:** Handles header files, macros, and preprocessing directives.
- **Compiler:** Converts C source code into assembly language.
- **Assembler:** Converts assembly instructions into machine-code object files.
- **Linker:** Combines object files and required libraries, resolves references, and generates the final executable.

System software also plays an important role by providing services such as memory management and input/output operations.

## 2. RISC-V Toolchain Experiments

### 2.1 Native C Program – Sum of Natural Numbers

The first practical exercise involved writing a C program to calculate the sum of natural numbers from 1 to N.

**Program:**

```c
#include <stdio.h>

int main()
{
    int i, sum = 0, n;

    printf("Enter n value : ");
    scanf("%d", &n);

    for (i = 1; i <= n; i++)
        sum = sum + i;

    printf("Sum from 1 to %d is %d \n", n, sum);

    return 0;
}
```

The program was compiled and executed using the native GCC compiler.

**Compilation and execution commands:**

```bash
gcc sum1ton.c -o sum1ton_result
./sum1ton_result
```

**Observed output:**

```text
Enter n value : 12
Sum from 1 to 12 is 78
```

The result can also be verified using the mathematical formula:

\[
S = \frac{N(N+1)}{2}
\]

For N = 12:

\[
S = \frac{12 \times 13}{2} = 78
\]

The output confirms that the program correctly calculates the sum.

### 2.2 Cross-Compilation Using RISC-V GCC

After running the program on the host system, the next experiment involved compiling it for the RISC-V architecture.

Cross-compilation means generating an executable for a different target architecture rather than the system on which the compiler is running.

**Command used:**

```bash
riscv64-unknown-elf-gcc -Ofast -mabi=lp64 -march=rv64i -o sum1ton.o sum1ton.c
```

**Explanation of the command options:**

| Option | Purpose |
|---|---|
| `riscv64-unknown-elf-gcc` | RISC-V cross-compiler |
| `-Ofast` | Enables aggressive compiler optimizations |
| `-mabi=lp64` | Selects the LP64 application binary interface |
| `-march=rv64i` | Targets the RV64I base integer instruction set |
| `-o sum1ton.o` | Specifies the output filename |

Under the LP64 data model, `int` uses 32 bits, while `long` and pointers use 64 bits.

Although the output filename ends with `.o`, the command generates a linked executable because the `-c` option is not used.

### 2.3 Executing the RISC-V Program Using Spike

Once the RISC-V executable was generated, Spike was used to run it.

Spike is a functional instruction-set simulator that allows us to execute and observe RISC-V programs without requiring a physical RISC-V processor.

The proxy kernel (`pk`) provides the runtime support required by the application.

**Execution command:**

```bash
spike pk sum1ton.o
```

**Observed output:**

```text
bbl loader
Sum from 1 to 15 is 120
```

The result can be verified mathematically:

\[
S = \frac{15 \times 16}{2} = 120
\]

The simulator produced the expected result, confirming the functional execution of the RISC-V program for this input.

### 2.4 Examining Machine Instructions Using GNU Objdump

After executing the program, GNU Objdump was used to examine the machine instructions generated by the compiler.

**Command used:**

```bash
riscv64-unknown-elf-objdump -d sum1ton.o | less
```

Here:

- `objdump` displays information about the executable file.
- `-d` disassembles the executable sections.
- `less` allows us to navigate through the output page by page.

The ELF format displayed was `elf64-littleriscv`, indicating a 64-bit little-endian RISC-V executable.

**Part of the observed disassembly:**

```assembly
100b0: 00021537  lui  a0,0x21
100b4: ff010113  addi sp,sp,-16
100b8: 07800613  li   a2,120
100bc: 00f00593  li   a1,15
100c0: 18050513  addi a0,a0,384
100c4: 00113423  sd   ra,8(sp)
100c8: 340000ef  jal  ra,10408 <printf>
100cc: 00813083  ld   ra,8(sp)
100d0: 00000513  li   a0,0
100d4: 01010113  addi sp,sp,16
100d8: 00008067  ret
```

**Important instructions observed:**

| Instruction | Description |
|---|---|
| `lui` | Loads an upper immediate value into a register |
| `addi` | Adds an immediate value to a register |
| `li` | Loads an immediate value (pseudo-instruction) |
| `sd` | Stores a 64-bit doubleword |
| `ld` | Loads a 64-bit doubleword |
| `jal` | Jumps to an address and stores the return address |
| `ret` | Returns from a function |

One interesting observation was that the disassembled `main` function directly loads the values 15 and 120 instead of showing a summation loop.

This is consistent with compiler optimization, where a calculation involving fixed values can be evaluated during compilation itself. This process is known as **constant folding**.

The exact fixed-input source code was not visible in the supplied screenshots.

### 2.5 Understanding the LUI Instruction

The `LUI` instruction stands for Load Upper Immediate.

It is a U-type instruction used to load a 20-bit immediate value into the upper bits of a register.

**Instruction format:**

```assembly
lui rd, immediate
```

The U-type instruction format contains the following fields:

| Bit Position | Description |
|---|---|
| 31–12 | Immediate value |
| 11–7 | Destination register |
| 6–0 | Opcode (`0110111`) |

In RV64, the resulting 32-bit value is sign-extended to the full 64-bit register width.

**Example from the disassembly:**

```assembly
lui  a0,0x21
addi a0,a0,384
```

Step-by-step explanation:

1. The `lui` instruction loads `0x21` into the upper immediate position.
2. This produces the value `0x21000`.
3. The `addi` instruction adds 384 (equivalent to `0x180`).
4. The final result becomes `0x21180`.

Therefore, the resulting address is:

```text
0x21180
```

This address is used as the format-string address passed to the `printf` function.

### 2.6 Debugging RISC-V Programs Using Spike

Spike also provides a debugging mode that allows us to execute instructions step by step and inspect register values.

**Command to start debugging:**

```bash
spike -d pk sum1ton.o
```

After entering debug mode, the following commands were used:

```text
until pc 0 100b0
reg 0 a0
reg 0 a1
reg 0 a2
reg 0 sp
```

These commands perform the following operations:

- `until pc 0 100b0`: Runs hart 0 until the program counter reaches the specified address.
- `reg 0 a0`: Displays the value stored in register `a0`.
- `reg 0 a1`: Displays the value stored in register `a1`.
- `reg 0 a2`: Displays the value stored in register `a2`.
- `reg 0 sp`: Displays the stack pointer value.

Pressing Enter at the Spike prompt advances execution by one instruction.

**Observed register values:**

| Register | Before Stepping | After Stepping |
|---|---|---|
| `a0` | `0x1` | `0x21180` |
| `a1` | `0x7f7e9b58` | `0xf` |
| `a2` | `0x0` | `0x78` |
| `sp` | `0x7f7e9b50` | `0x7f7e9b40` |

After executing the instructions:

- `a0` contains the format-string address.
- `a1` contains the value 15.
- `a2` contains the calculated result 120.
- `sp` moves down by 16 bytes to allocate space for the stack frame.

This experiment helped demonstrate how instructions change register values during program execution.

Spike simulates architectural behavior. It does not represent the actual pipeline timing or physical timing of a processor.

## 3. Understanding 64-Bit Integer Representation

Another important topic covered in Module 1 was the representation of integer values in a 64-bit RISC-V architecture.

### 3.1 Basic Data Sizes

The following table shows the commonly used data sizes:

| Data Type | Size in Bits | Size in Bytes |
|---|---:|---:|
| Byte | 8 | 1 |
| Halfword | 16 | 2 |
| Word | 32 | 4 |
| Doubleword | 64 | 8 |

In RV64 architecture, `XLEN = 64`, meaning the general-purpose integer registers are 64 bits wide.

### 3.2 Unsigned 64-Bit Integer

An unsigned integer can represent only non-negative values.

For an N-bit unsigned integer, the range is:

\[
0 \text{ to } 2^N-1
\]

For a 64-bit unsigned integer:

**Maximum value:**

```text
18446744073709551615
```

**Hexadecimal representation:**

```text
0xFFFFFFFFFFFFFFFF
```

This represents a binary number containing 64 ones.

### 3.3 Signed 64-Bit Integer

Signed integers can represent both positive and negative values.

RISC-V uses the two's-complement representation for signed integers.

The range of an N-bit signed integer is:

\[
-2^{N-1} \text{ to } 2^{N-1}-1
\]

For a signed 64-bit integer, the important boundary values are:

| Value | Decimal Representation | Hexadecimal Representation |
|---|---:|---|
| Maximum signed value | 9223372036854775807 | `0x7FFFFFFFFFFFFFFF` |
| Minimum signed value | -9223372036854775808 | `0x8000000000000000` |
| Negative one | -1 | `0xFFFFFFFFFFFFFFFF` |

Two's complement makes it possible to use the same binary adder hardware for signed and unsigned addition. However, the interpretation of results and overflow conditions differs.

### 3.4 Verifying 64-Bit Integer Limits

To understand the maximum and minimum values of 64-bit integers, separate C programs were compiled for the RISC-V architecture and executed using Spike.

**Unsigned integer program:**

```bash
riscv64-unknown-elf-gcc -Ofast -mabi=lp64 -march=rv64i -o unsignedHighest.o unsignedHighest.c
spike pk unsignedHighest.o
```

**Signed integer program:**

```bash
riscv64-unknown-elf-gcc -Ofast -mabi=lp64 -march=rv64i -o signedHighest.o signedHighest.c
spike pk signedHighest.o
```

**Observed results:**

| Data Type | Limit Checked | Observed Value |
|---|---|---:|
| `unsigned long long int` | Maximum | 18446744073709551615 |
| `signed long long int` | Maximum | 9223372036854775807 |
| `signed long long int` | Minimum | -9223372036854775808 |

The observed values match the theoretical limits of 64-bit signed and unsigned integers.

The original source code for these two test programs was not visible in the supplied material, so only the recorded compilation commands and results are included.

## 4. Tools and Technologies Used

The following tools were used during the Module 1 practical exercises:

| Tool | Purpose |
|---|---|
| GitHub Codespaces | Provided the Linux development environment |
| GCC | Compiled and executed native C programs |
| RISC-V GNU GCC | Cross-compiled programs for the RISC-V architecture |
| GNU Objdump | Examined the generated machine instructions |
| Spike | Simulated RISC-V instruction execution and debugging |
| Proxy Kernel (`pk`) | Provided runtime support for Spike execution |
| Vim | Used to create and edit source files |

## 5. Key Learning Outcomes

By the end of Module 1, I gained an understanding of the following concepts and practical activities:

- Understood the fundamentals of the RISC-V Instruction Set Architecture.
- Learned the relationship between ISA, microarchitecture, RTL, synthesis, and physical design.
- Understood how C source code is converted into machine instructions.
- Practiced compiling and executing C programs using native GCC.
- Learned how to cross-compile C programs for the RISC-V architecture.
- Executed RISC-V programs using the Spike simulator.
- Used GNU Objdump to examine generated assembly instructions.
- Understood the working of the `LUI` instruction and U-type instruction format.
- Practiced debugging using Spike and inspecting processor registers.
- Learned the difference between signed and unsigned integer representations.
- Verified the maximum and minimum values supported by 64-bit integers.

## 6. Conclusion

Module 1 provided a strong introduction to the RISC-V architecture and the tools used in its software development environment.

Through practical exercises, I learned how to write and compile C programs, generate RISC-V executables, simulate their execution using Spike, and inspect the resulting machine instructions.

The debugging exercise also provided a better understanding of register operations and how instructions affect processor state. Additionally, studying 64-bit integer representation helped strengthen my understanding of data handling in the RV64 architecture.

Overall, this module established the foundation for exploring more advanced RISC-V concepts, including ABI, assembly-language function calls, and processor verification in the upcoming modules.

## Acknowledgement

The theoretical concepts and illustrations covered in this module were based on the VLSI System Design (VSD) training material. The practical exercises were carried out and documented using GitHub Codespaces.

Any reuse or redistribution of original lecture illustrations should follow the applicable permissions.

---

[⬅️ Back to Main Repository](https://github.com/saibhaskarpuram-cmyk/RISC-V/blob/main/README.md)
