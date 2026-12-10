## How it works

This project implements a combinational 2-to-1 multiplexer
using one NOT gate, two AND gates, and one OR gate.
The select signal S determines which input is connected
to the output Y.

- When S = 0, Y follows I0.
- When S = 1, Y follows I1.

The circuit was designed and simulated using Wokwi
and targets the IHP SG13G2 CMOS technology.

## How to test

Assign the input and output signals as follows:

- ui_in[0]: I0
- ui_in[1]: I1
- ui_in[2]: S
- uo_out[0]: Y

Apply the eight possible input combinations and verify
the output according to the truth table.
No external clock or reset is required.

## External hardware

Three switches for the input signals and one LED
with a suitable current-limiting resistor for
monitoring the output.
