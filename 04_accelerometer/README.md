# Lab 04 – MPU6050 Motion Sensing over I²C

This exercise interfaces an MPU6050 six-axis motion sensor with a Raspberry Pi using the I²C bus. The Python program reads accelerometer and gyroscope data, calibrates gyroscope offsets and estimates roll and pitch using a complementary filter.

## What the system does

The MPU6050 combines a three-axis accelerometer and a three-axis gyroscope. The script reads both sensor groups and continuously reports:

- Acceleration along X, Y and Z in g
- Angular velocity along X, Y and Z in degrees per second
- Estimated roll and pitch angles

## Hardware

- Raspberry Pi
- MPU6050 accelerometer/gyroscope module
- Jumper wires
- USB power supply

## I²C connections

| MPU6050 | Raspberry Pi |
|---|---|
| VCC | 3.3 V (physical pin 1) |
| GND | Ground (physical pin 6) |
| SDA | GPIO 2 / SDA (physical pin 3) |
| SCL | GPIO 3 / SCL (physical pin 5) |

Check the exact breakout-board specifications before connecting power.

## How the program works

1. Opens I²C bus 1 and checks the sensor's WHO_AM_I register.
2. Wakes the sensor and configures sample rate, filter and measurement ranges.
3. Reads 14 bytes of sensor data and converts raw 16-bit values into signed values.
4. Converts accelerometer and gyroscope values using the configured sensitivity scales.
5. Collects 500 stationary gyroscope samples to estimate bias offsets.
6. Uses accelerometer tilt estimates and integrated gyroscope rates in a complementary filter.

The filter uses an alpha value of 0.98. It estimates roll and pitch; it does not calculate magnetometer-based heading.

## Setup

Enable I²C using:

```bash
sudo raspi-config
```

Select Interface Options → I2C → Enable, then restart if required.

Install system tools and Python support:

```bash
sudo apt update
sudo apt install -y i2c-tools python3-venv
python3 -m venv --system-site-packages .venv
source .venv/bin/activate
pip install -r requirements.txt
```

Check whether the device is visible:

```bash
i2cdetect -y 1
```

The MPU6050 commonly responds at address 0x68.

## Run

```bash
python MPU.py
```

Keep the module still during the initial gyroscope calibration.

## Technical considerations

- Calibration assumes the sensor remains stationary during the sampling period.
- Gyroscope integration can drift over time.
- The complementary filter combines short-term gyro response with accelerometer tilt information; acceleration caused by motion can affect the tilt estimate.
- The code closes the I²C bus in its shutdown path.

## Evidence

![MPU6050 hardware setup 1](accelerometer_setup_1.jpg)

![MPU6050 hardware setup 2](accelerometer_setup_2.jpg)

![Accelerometer and gyroscope output](accelerometer_output.jpg)
