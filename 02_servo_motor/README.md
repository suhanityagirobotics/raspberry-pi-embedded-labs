# Lab 02 – Servo Motor Control with PWM

This exercise controls a micro servo from a Raspberry Pi 4 using a 50 Hz PWM signal generated with Python and RPi.GPIO.

## What the system does

The script commands the servo through 90°, 180° and 0° positions in a repeating sequence. It waits one second after each command to allow the servo to move.

## Hardware

- Raspberry Pi 4 Model B
- Micro servo motor
- Jumper wires

## Connections

| Servo lead | Connection |
|---|---|
| Signal | GPIO 15 (BCM) |
| Power | 5 V supply |
| Ground | Ground |

Use a suitable 5 V supply for the servo and connect its ground to Raspberry Pi ground. Avoid drawing motor current from a Raspberry Pi GPIO pin.

## PWM principle

The program creates a 50 Hz PWM signal and uses the following duty-cycle mapping:

```python
duty = 2 + (angle / 18)
```

| Commanded angle | Duty cycle in script |
|---:|---:|
| 0° | 2% |
| 90° | 7% |
| 180° | 12% |

The exact usable pulse range can vary by servo model. Check the servo's specifications and avoid forcing it against its mechanical limits.

## Run

```bash
python3 servo_control.py
```

The script stops PWM and cleans up the GPIO pins when interrupted with Ctrl + C.

## Concepts practised

- PWM frequency and duty cycle
- Mapping a requested angle to a control signal
- GPIO output configuration
- Timing and repeated actuation
- Safe shutdown and GPIO cleanup

## Evidence

![Servo setup](servo_setup_1.jpg)

![Raspberry Pi and servo](servo_setup_2.jpg)

![Servo wiring](servo_setup_3.jpg)
