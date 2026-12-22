# Lab 01 – LED Running-Light Sequence

This exercise uses Raspberry Pi GPIO outputs to control three LEDs in a repeating running-light pattern. The code is written in Python with the RPi.GPIO library.

## What the system does

The program turns the LEDs on one at a time, holds each for 0.5 seconds and then turns it off before moving to the next LED. The sequence repeats until the program is interrupted.

## Hardware

- Raspberry Pi 4 Model B
- Three LEDs
- Three 220–330 Ω current-limiting resistors
- Breadboard and jumper wires

## GPIO connections

| LED | Raspberry Pi GPIO (BCM) |
|---|---:|
| LED 1 | GPIO 14 |
| LED 2 | GPIO 15 |
| LED 3 | GPIO 18 |

Each LED is connected in series with a current-limiting resistor. Confirm the wiring and pin numbering before powering the circuit.

## Code

The main script is [led_sequence.py](led_sequence.py). It configures BCM pin numbering, sets each LED pin as an output and uses a loop to sequence the outputs.

## Run

```bash
python3 led_sequence.py
```

Press Ctrl + C to stop the loop. The script calls GPIO.cleanup() when interrupted.

## Concepts practised

- GPIO output configuration and digital HIGH/LOW states
- BCM pin numbering
- Sequential control and timing with Python
- Current-limiting resistors
- Cleaning up GPIO resources on shutdown

## Evidence

![LED circuit setup](led_setup.png)

![LED sequence state 1](led_lit_1.png)

![LED sequence state 2](led_lit_2.png)
