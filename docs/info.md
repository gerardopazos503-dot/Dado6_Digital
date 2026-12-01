<!---

This file is used to generate your project datasheet. Please fill in the information below and delete any unused
sections.

You can also include images in this folder and reference them in the markdown. Each image must be less than
512 kb in size, and the combined size of all images must be less than 1 MB.
-->

## How it works

This project implements a digital six-sided dice using a push button, an 8-bit Linear Feedback Shift Register (LFSR), and seven LED outputs.
When the button (ui_in[0]) is pressed, the input signal is synchronized and debounced. The LFSR generates a pseudo-random sequence, and a value from 1 to 6 is selected to represent the dice result.
A combinational decoder activates the corresponding LED pattern to display the selected face.
The design uses a 10 MHz input clock and an internal button debounce interval of 100,000 clock cycles (10 ms).
The global reset (rst_n) is active low and initializes the dice controller.

## How to test

1.Configure the input clock to 10 MHz.
2.Apply the global reset (rst_n = 0), then release it.
3.Press the button connected to ui_in[0].
4.Observe the seven LED outputs (uo_out[6:0]) to see the generated dice face.
Each button press generates a new pseudo-random result between 1 and 6.

## External hardware

Seven individual LEDs arranged in the pattern of a standard six-sided dice are required.
Each LED must have an appropriate current-limiting resistor and comply with the electrical limits of the chip's GPIO outputs.
