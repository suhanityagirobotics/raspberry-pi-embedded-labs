# Lab 05 – Joystick-Controlled Servo with ADS1115

This exercise uses a joystick module and an ADS1115 analog-to-digital converter (ADC) to control a servo motor from a Raspberry Pi. The Raspberry Pi reads the joystick's X-axis voltage over I²C and produces a PWM signal for the servo.

## What the system does

The program samples the joystick X-axis through ADS1115 channel A0, measures a centre voltage during startup and commands a servo angle based on the input voltage. A deadzone around the measured centre holds the servo at 90° when the joystick is near its calibrated centre.

## Hardware

- Raspberry Pi
- Joystick module
- ADS1115 ADC
- Servo motor
- Breadboard and jumper wires
- External 5 V servo supply

## Connections

### ADS1115 to Raspberry Pi

| ADS1115 | Raspberry Pi |
|---|---|
| VDD | 3.3 V (physical pin 1) |
| GND | Ground (physical pin 6) |
| SDA | GPIO 2 / SDA (physical pin 3) |
| SCL | GPIO 3 / SCL (physical pin 5) |

### Joystick to ADS1115

| Joystick | Connection |
|---|---|
| VCC | 3.3 V |
| GND | Ground |
| VRx | ADS1115 A0 |
| VRy | ADS1115 A1 (not read by this script) |
| SW | Not used |

### Servo to Raspberry Pi

| Servo lead | Connection |
|---|---|
| Signal | GPIO 18 (BCM) |
| Power | External 5 V supply |
| Ground | Common ground with Raspberry Pi |

The external servo supply ground and Raspberry Pi ground must be connected. Do not power the servo from a GPIO pin.

## How the program works

1. Opens an I²C connection and configures the ADS1115.
2. Reads 50 joystick-voltage samples to estimate the centre.
3. Reads the X-axis voltage continuously.
4. Holds the servo at 90° while the voltage is within the configured ±0.15 V deadzone around the measured centre.
5. Otherwise maps the input voltage across the configured 0–3.3 V range to a 0–180° command.
6. Generates a 50 Hz PWM signal on GPIO 18.

**Implementation note:** The current code uses the measured centre for the deadzone, but maps the active voltage range using the fixed 0–3.3 V scale. A future refinement could calibrate separate left and right endpoints around the measured centre for more symmetric control.

## Setup

Enable I²C with sudo raspi-config under Interface Options → I2C.

Install the required system packages and Python libraries:

```bash
sudo apt update
sudo apt install -y i2c-tools python3-venv python3-rpi.gpio
python3 -m venv --system-site-packages .venv
source .venv/bin/activate
pip install -r requirements.txt
```

Check that the ADS1115 is visible:

```bash
i2cdetect -y 1
```

The ADS1115 commonly appears at address 0x48.

## Run

```bash
python joystick_servo.py
```

Keep the joystick centred during the initial calibration, then move it left and right to change the servo command. Press Ctrl + C to stop; the script stops PWM and cleans up GPIO.

## Concepts practised

- Analog input through an external ADC
- I²C communication
- Joystick calibration and deadzone handling
- Mapping sensor values to actuator commands
- PWM servo control
- Combining sensor input and motor output in a real-time loop

## Evidence

![Joystick module](joystick_module.jpg)

![Joystick and servo setup](joystick_setup.jpg)

![Joystick control output](joystick_output.jpg)
