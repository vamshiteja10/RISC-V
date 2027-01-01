# 2-Stage Arithmetic Pipeline using TL-Verilog (Makerchip)

**ASSESSMENT @2**  
**Date:** 19 December 2026  
**Roll Number:** 24EG104B63  
**Numeric Student ID:** 10463  
**Pipeline Name:** `|calc`

## 1. Overview

This project implements a two-stage pipelined arithmetic design using TL-Verilog (TLV) in the Makerchip IDE.

The pipeline accepts one set of input operands every clock cycle and computes the arithmetic expression:

\[
Y=(A+B+C)\times D
\]

The design uses two pipeline stages, `@0` and `@1`.

- **Stage @0:** Loads the input operands and asserts the input-valid signal.
- **Stage @1:** Calculates the intermediate sum and final product, and propagates the valid signal.

## 2. Input Operand Calculation from Roll Number

**Roll Number:** 24EG104B63  
**Numeric Student ID:** 10463

The digits are:

| Digit | Value |
|---|---:|
| d1 | 1 |
| d2 | 0 |
| d3 | 4 |
| d4 | 6 |
| d5 | 3 |

The input operands are calculated as follows:

**A:**

\[
A=10\times d1+d2=10\times1+0=10
\]

**B:**

\[
B=d3=4
\]

**C:**

\[
C=10\times d4+d5=10\times6+3=63
\]

**D:**

\[
D=d1+d2+d3+d4+d5
\]

\[
D=1+0+4+6+3=14
\]

### Expected arithmetic result

Intermediate addition:

\[
Z=A+B+C=10+4+63=77
\]

Final multiplication:

\[
Y=Z\times D=77\times14=1078
\]

Therefore:

- **Z = 77 (0x4D)**
- **Y = 1078 (0x0436)**

## 3. Complete TL-Verilog Source Code

Paste the following code into the Makerchip editor:

```verilog
\m5_TLV_version 1d: tl-x.org
\m5

\SV
m5_makerchip_module

\TLV
   // Connect reset
   $reset = *reset;

   // Roll Number: 24EG104B63
   // Numeric Student ID: 10463
   // d1=1, d2=0, d3=4, d4=6, d5=3

   // Arithmetic expression:
   // Y = (A + B + C) * D

   |calc
      @0
         // FIRST PIPELINE STAGE
         // Input operands

         $A[7:0] = 10;
         $B[7:0] = 4;
         $C[7:0] = 63;
         $D[7:0] = 14;

         // Accept input every cycle
         $valid_in = 1'b1;

      @1
         // SECOND PIPELINE STAGE
         // Intermediate addition
         $Z[7:0] = $A + $B + $C;

         // Final multiplication
         $Y[15:0] = $Z * $D;

         // Valid output
         $valid_out = $valid_in;

   // Simulation completion
   *passed = *cyc_cnt > 40;
   *failed = 1'b0;

\SV
endmodule
```

## 4. Pipeline Architecture

| Pipeline Stage | Operation | Signals |
|---|---|---|
| @0 | Load input operands and assert input-valid | `$A`, `$B`, `$C`, `$D`, `$valid_in` |
| @1 | Calculate sum, multiply by D, and propagate valid | `$Z`, `$Y`, `$valid_out` |

The pipeline accepts one input set per cycle. The intermediate sum is 77, and the final multiplication result is 1078.

## 5. Simulation Results

The following values are expected in the Makerchip waveform viewer:

| Signal | Stage | Decimal | Hexadecimal |
|---|---|---:|---|
| `$A` | @0 | 10 | 0x0A |
| `$B` | @0 | 4 | 0x04 |
| `$C` | @0 | 63 | 0x3F |
| `$D` | @0 | 14 | 0x0E |
| `$Z` | @1 | 77 | 0x4D |
| `$Y` | @1 | 1078 | 0x0436 |

The simulation completion condition is:

```verilog
*passed = *cyc_cnt > 40;
*failed = 1'b0;
```

## 6. Makerchip Screenshots

### 6.1 Code and Simulation Overview

The screenshot below shows the TL-Verilog source code and the corresponding Makerchip simulation signals.

<img width="937" height="967" alt="CODE" src="https://github.com/user-attachments/assets/95cc0515-d4dd-4b99-a773-3252e24da441" />


### 6.2 Simulation Waveform

The waveform shows the input operands and calculated outputs. The expected values are:

- `$Z = 0x4D`
- `$Y = 0x0436`

<img width="1900" height="946" alt="WAVEFORM" src="https://github.com/user-attachments/assets/14fc14ee-eed2-497f-aed5-9c677615de53" />


### 6.3 Pipeline Diagram

The Makerchip diagram shows the `/top` module containing the `|calc` pipeline, with input signals at stage `@0` and arithmetic/output logic at stage `@1`.

<img width="1913" height="967" alt="BLOCK DIAGRAM" src="https://github.com/user-attachments/assets/9c87b628-b2da-436d-be36-f6136044b6f2" />


## 7. Conclusion

The two-stage arithmetic pipeline was implemented using TL-Verilog in the Makerchip IDE for roll number **24EG104B63**.

The input operands were calculated from the numeric student ID 10463.

The design computes:

\[
Y=(10+4+63)\times14
\]

\[
\boxed{Y=1078}
\]

The expected intermediate result is **Z = 77 (0x4D)**, and the expected final result is **Y = 1078 (0x0436)**.

The simulation waveform and pipeline diagram provide the verification and architectural views of the implementation.
