# Day 2: Logic gates, how 1s and 0s make decisions

## Warm-up (Day 1 recall)
1. What goes into physical design, and what comes out? (use: netlist, layout, GDSII)
2. In RTL, what is transferred, between what, and when?

## 1. Bits and binary
- A wire carries one of two states: high voltage = **1**, low voltage = **0**. One such value is a **bit**.
- Two states are easy for a transistor (on/off) and hard for noise to confuse. That is why chips use binary.
- n bits can hold 2^n different values. 8 bits = 1 **byte** = 256 values.
- Counting: 0, 1, 10, 11, 100, 101 ... (1 + 1 = 10 in binary, "one-zero")

## 2. The basic gates
A **logic gate** is a small circuit that takes bits in and gives one bit out.

| A | B | AND | OR | NAND | NOR | XOR |
|---|---|---|---|---|---|---|
| 0 | 0 | 0 | 0 | 1 | 1 | 0 |
| 0 | 1 | 0 | 1 | 1 | 0 | 1 |
| 1 | 0 | 0 | 1 | 1 | 0 | 1 |
| 1 | 1 | 1 | 1 | 0 | 0 | 0 |

- **NOT**: flips the bit (0 becomes 1, 1 becomes 0). Only one input.
- **AND**: 1 only if both inputs are 1.
- **OR**: 1 if at least one input is 1.
- **NAND**: AND followed by NOT. **NOR**: OR followed by NOT.
- **XOR**: 1 if the inputs are different.
- A table listing every input combination and its output is a **truth table**.

## 3. NAND is universal
Any logic at all can be built from NAND gates alone. NAND and NOR are also the simplest gates to build out of transistors, so real chips use a lot of them.

## 4. Combining gates: the half adder
Add two bits A and B:
- **Sum** = A XOR B
- **Carry** = A AND B

| A | B | Sum | Carry |
|---|---|---|---|
| 0 | 0 | 0 | 0 |
| 0 | 1 | 1 | 0 |
| 1 | 0 | 1 | 0 |
| 1 | 1 | 0 | 1 |

(1 + 1 = 10: sum 0, carry 1.) Chain adders together and you can add big numbers. Every processor does this.

## 5. Combinational logic
Logic whose output depends only on its inputs right now. It has no memory. The half adder is combinational. Memory (flip-flops) comes later.

## 6. Why this matters for physical design
- Every gate in a design becomes a **standard cell**, one of the "buildings" from Day 1.
- A **netlist** is just a list of gates and how they connect. The half adder as a mini netlist:

```
XOR  u1 (A, B -> SUM)
AND  u2 (A, B -> CARRY)
```

- A real chip's netlist has millions of lines like this. Physical design places each one.

## Do something (15 min)
1. Fill in the truth tables for AND, OR and XOR on paper from memory.
2. Add 3 + 2 in binary by hand (011 + 010). Check: 101.
3. Draw the half adder with its two gates.

## Words learned
Bit · binary · byte · logic gate · NOT · AND · OR · NAND · NOR · XOR · truth table · universal gate · half adder · combinational logic

## Revision questions
1. What are the output of AND, OR and XOR when A = 1 and B = 0?
2. Why do chips use binary?
3. What is a half adder made of, and what does it output?
4. What does "combinational" mean?
5. When a design becomes a netlist, what do the gates become physically?
