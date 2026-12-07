# Logic-gate calculator and computer

Digital circuits built in Logisim 2.7.1 from basic logic gates only. There are no built-in adders, registers, counters or flip-flops: memory, arithmetic and control are all built up from AND, OR and NOT gates.

## Circuits

| File | What it is |
| --- | --- |
| `testing.circ` | A 16-bit decimal calculator with number buttons and 15 seven-segment displays. It adds, subtracts and multiplies (shift-and-add), and converts between binary and decimal, dividing by ten via a fixed-point multiply. |
| `templeOS2.circ` | A programmable computer: 8-byte memories built from gate-level bit latches, a program counter, a 4-bit instruction decoder and an adder. Timing is handled by chains of gate delays rather than a clock. |
| `Bugputer.circ` | An earlier computer: byte registers, an 8-byte memory with address decoding, and an 8-bit counter. |
| `meecrosoft.circ` | Experiments with keyboard input and a text terminal (TTY), plus an instruction decoder and program counter. |
| `testing clocks.circ` | Clock and counter tests driving a dot-matrix display. |

Subcircuit names record their propagation delay in simulation ticks, such as `Byte (15-Tick)`, which I used to line up timing by hand.

## Opening the circuits

1. Install [Logisim 2.7.1](http://www.cburch.com/logisim/) or [Logisim Evolution](https://github.com/logisim-evolution/logisim-evolution).
2. Open a `.circ` file and select the `main` circuit.
3. Use the poke tool to press buttons and toggle inputs. Make sure **Simulate → Simulation Enabled** is on.
