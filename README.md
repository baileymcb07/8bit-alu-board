# 8-Bit ALU Circuit Board

An 8-bit arithmetic logic unit (ALU) built from 74HC-series logic chips on a custom circuit board designed in KiCad. It adds, subtracts, ANDs, and ORs two 8-bit numbers set on switches, and shows the answer on LEDs. An Arduino Uno tests every input combination automatically.

## Progress

- [x] **1-bit full adder on a breadboard** (December 2026): built from a 74HC86 (XOR), 74HC08 (AND), and 74HC32 (OR), and verified against all 8 truth-table cases
- [ ] KiCad schematic and PCB layout for the full 8-bit ALU
- [ ] Board assembly and Arduino Uno test harness
- [ ] Verilog version of the ALU with a simulation testbench

## 1-bit full adder

The adder takes three bits (A, B, and Carry-in) and outputs a Sum bit and a Carry-out bit.

- Sum = A XOR B XOR Carry-in
- Carry-out = (A AND B) OR (Carry-in AND (A XOR B))

<img width="668" height="714" alt="Breadboard 1-bit full adder" src="https://github.com/user-attachments/assets/797f3c9b-4b7d-43c7-b18c-94487f9cc743" />

[Watch the demo video](https://youtube.com/shorts/u8ZpCn-fMZY?feature=share)

| A | B | Carry-in | Sum | Carry-out |
|---|---|---|---|---|
| 0 | 0 | 0 | 0 | 0 |
| 0 | 0 | 1 | 1 | 0 |
| 0 | 1 | 0 | 1 | 0 |
| 0 | 1 | 1 | 0 | 1 |
| 1 | 0 | 0 | 1 | 0 |
| 1 | 0 | 1 | 0 | 1 |
| 1 | 1 | 0 | 0 | 1 |
| 1 | 1 | 1 | 1 | 1 |

All 8 cases passed on the breadboard.

## Planned ALU operations

| Select | Operation |
|---|---|
| 00 | A + B |
| 01 | A − B (two's complement) |
| 10 | A AND B |
| 11 | A OR B |
