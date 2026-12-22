![Project 03: 3-bit ALU](media/cover.jpg)

# 3-Bit Sign-Magnitude ALU

**An arithmetic logic unit built from 74HC logic chips on four breadboards.**

A 3-bit arithmetic logic unit that **adds, subtracts, multiplies, compares and complements** signed numbers. We built it from 74HC logic chips on four breadboards and simulated it in Logisim. The result appears on two seven-segment displays, one for the sign and one for the digit, and a red LED lights up on overflow.

## At a glance

| | |
|---|---|
| **Operations** | A + B, A − B, A × B, compare A and B, NOT A |
| **Inputs** | two 3-bit sign-magnitude numbers (−3 to +3) and a 3-bit operation select |
| **Output** | 5-bit result on a sign display and a digit display, plus an overflow LED |
| **Hardware** | 74HC logic (XOR, AND, OR, NOR, NOT, 151 and 153 multiplexers), 7447 decoder, four breadboards |
| **Verified** | all 512 input combinations correct in Logisim, six test cases on the real board |
| **Tools** | Logisim-evolution, Karnaugh maps, breadboard prototyping |

Team project for **CSE121 Introduction to Logic Design** (Fall 2026, Major Task), Faculty of Engineering, Ain Shams University. Team 8.

| Team member | Student code |
|---|---|
| **Adham Waleid Elgharabawy** | **25P0427** |
| Hamza Tamer Nazmy | 25P0241 |
| Aly Mohamed Abdelhamid | 25P0233 |

### On the real board

![The six hardware test cases](media/hardware_tests.gif)

---

## What it does

Each input is 3 bits in sign-magnitude form (1 sign bit + 2 size bits), so A and B each range from **−3 to +3**. Three select bits choose the operation:

| S2 S1 S0 | Operation | Example | Display |
|---|---|---|---|
| 000 | A + B | +3 + +2 | 5, overflow LED on |
| 001 | A − B | +1 − +3 | −2 |
| 010 | A × B | −2 × +3 | −6 |
| 011 | Compare A, B | −2 vs +1 | −1 (B is bigger) |
| 100 | NOT A (1's complement) | NOT 010 | 101 = −1 |

The output is a 5-bit result (sign + 4-bit size). It goes through a **7447 BCD decoder** to a **5161BS common-anode display** for the digit, and a second display shows the minus sign.

## How it works

![Block diagram](images/design/block_diagram.png)

The main design ideas:

- **One adder does three jobs.** Subtracting is adding −B, so a single XOR on B's sign turns the adder into a subtractor. Compare reuses that subtraction: if A − B is 0 the answer is 0, otherwise it is ±1 with the sign of A − B.
- **Sizes are added, signs are handled separately.** A sign-difference signal decides whether the 2-bit sizes are added or subtracted. When B's size is bigger, a small **Fix** block turns the 2's complement result back into a size and flips the sign.
- **The multiplier is a 2×2 array** of AND gates and two half adders. P3 (the 8s bit) turned out to be identical to the internal carry, which saves one gate.
- **Multiplexers choose the output.** Each output bit has its own 74HC151 or 74HC153, all driven by S2 S1 S0. For the top two bits, a 74HC153 is selected by S1 S0, and S2 drives its enable pin so codes 100–111 give 0.
- **No "−0".** A zero detector drives the enable pin of the sign multiplexer, so a zero result never shows a minus sign.

Every block was designed from its truth table and minimized with Karnaugh maps. For example, the Fix block's Size1 output and the product bits:

| Size1 (Fix block) | P1 (multiplier) | P3 = carry |
|---|---|---|
| ![](images/design/kmap_size1.png) | ![](images/design/kmap_p1.png) | ![](images/design/kmap_p3.png) |

## Simulation (Logisim)

The full circuit and every subcircuit are in [`logisim/alu.circ`](logisim/alu.circ) (Logisim-evolution). **All 512 input combinations** (2⁹) gave the correct result, sign and overflow flag.

![Main circuit in Logisim](images/logisim/main_circuit.png)

Timing diagrams recorded in Logisim. Each 5 µs block is one test case:

![Add](images/waveforms/add.png)
![Multiply](images/waveforms/mul.png)

More: [subtract](images/waveforms/sub.png) · [compare](images/waveforms/cmp.png) · [NOT A](images/waveforms/not.png) · [all subcircuits](images/logisim/)

## Hardware

- **Chips:** 74HC86 (XOR), 74HC08 (AND), 74HC32 (OR), 74HC02 (NOR), 74HC04 (NOT), 3 × 74HC151, 1 × 74HC153, 7447 decoder
- **Display:** two 5161BS common-anode seven-segment displays with a current-limiting resistor per segment, plus a red overflow LED
- **Inputs:** DIP switches with pull-down resistors
- **Supply:** single regulated 5 V supply across four breadboards (from the 7447's 4.75–5.25 V range)

![The full hardware build on four breadboards](images/hardware/full_build.png)

Test cases on the real board (the sign display is in the middle, the digit display on the right):

| | |
|---|---|
| ![](images/hardware/test_add_2_plus_1.jpg) **+2 + +1 = 3** | ![](images/hardware/test_add_3_plus_2_overflow.jpg) **+3 + +2 = 5** (overflow) |
| ![](images/hardware/test_sub_1_minus_3.jpg) **+1 − +3 = −2** | ![](images/hardware/test_mul_neg2_times_3.jpg) **−2 × +3 = −6** |
| ![](images/hardware/test_compare_equal.jpg) **compare +2, +2 = 0** | ![](images/hardware/test_not_a.jpg) **NOT +2 = −1** |

## My part

- Designed and built the **NOT A**, **output multiplexers**, **zero detect** and **display** blocks
- Built and tested the circuit in **Logisim**, including the timing diagrams
- Wrote and revised the project report together with the team

## Report

**[Read the full report (PDF)](docs/CSE121_ALU_Report.pdf)**: requirements, datasheet checks, block-by-block design with truth tables and K-maps, Logisim simulation and hardware tests.

## Files

```
docs/CSE121_ALU_Report.pdf   full report (24 pages)
media/                       cover image and hardware test animation
logisim/alu.circ             Logisim-evolution circuit (main + subcircuits)
images/design/               block diagram, K-maps
images/logisim/              main circuit and subcircuit screenshots
images/waveforms/            Logisim timing diagrams
images/hardware/             breadboard photos and test cases
```

**Tools:** Logisim-evolution · 74HC-series logic · breadboard prototyping · Karnaugh-map minimization

---

More of my projects: [adham-elgharabawy.github.io](https://adham-elgharabawy.github.io)
