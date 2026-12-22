# Lab 03 – Ultrasonic Distance Measurement

This exercise interfaces an HC-SR04 ultrasonic sensor with a Raspberry Pi 4. The Python program triggers the sensor, measures the ECHO pulse duration and estimates the distance to an object.

## What the system does

The script prints a distance measurement in centimetres once per second. The repository includes photographs of the setup, a hand-detection test and example terminal readings.

## Hardware

- Raspberry Pi 4 Model B
- HC-SR04 ultrasonic sensor
- Breadboard and jumper wires

A servo is visible in the setup photographs, but the committed distance-measurement script does not control it.

## GPIO connections

| HC-SR04 | Raspberry Pi |
|---|---|
| VCC | 5 V |
| GND | Ground |
| TRIG | GPIO 23 (BCM) |
| ECHO | GPIO 24 (BCM), through a suitable voltage divider/level shifter |

**Electrical note:** HC-SR04 ECHO is a 5 V signal, while Raspberry Pi GPIO is 3.3 V tolerant. Do not connect ECHO directly to a Pi GPIO pin. Use a correctly designed voltage divider or logic-level shifter.

## Measurement principle

1. The Pi sends a 10 µs trigger pulse.
2. The sensor emits an ultrasonic burst.
3. The ECHO signal remains HIGH for the round-trip travel time.
4. The script estimates distance using the speed of sound:

```
distance (cm) = echo duration (s) × 34300 / 2
```

The division by two accounts for the sound travelling to the object and back.

## Run

```bash
python3 distancesensor.py
```

The script uses GPIO 23 as TRIG and GPIO 24 as ECHO. It currently waits for ECHO transitions without a timeout; adding bounded waits is an important robustness improvement before relying on the script in unattended operation.

## Example output recorded in the lab

```
Distance: 117.42 cm
Distance: 95.74 cm
Distance: 41.77 cm
Distance: 5.18 cm
```

These are example readings documented for the exercise, not a calibrated accuracy specification.

## Concepts practised

- Digital sensor interfacing
- Trigger/echo pulse timing
- Time-of-flight distance calculation
- Translating sensor signals into physical measurements
- Identifying electrical and software limitations

## Evidence

![Ultrasonic sensor setup](ultrasonic_setup.jpg)

![Hand test](ultrasonic_hand_test.jpg)

![Example distance readings](ultrasonic_readings.jpg)
