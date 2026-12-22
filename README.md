# Raspberry Pi Embedded Systems Labs

Hi, I'm Suhani, an Applied Artificial Intelligence student at VILNIUS TECH.

This repository documents practical embedded-systems exercises using a Raspberry Pi 4 and Python. The projects cover GPIO control, PWM motor actuation, ultrasonic distance measurement, I²C sensor communication, ADC-based analog input and real-time hardware interaction.

The repository includes source code, hardware setup photographs and captured output from the laboratory exercises.

## Projects at a glance

| Lab | Project | Hardware and software | Evidence |
|---|---|---|---|
| 01 | LED running-light sequence | Raspberry Pi 4, LEDs, resistors, GPIO, Python | Circuit photographs and Python script |
| 02 | Servo motor control with PWM | Raspberry Pi 4, micro servo, GPIO.PWM | Setup photographs and control script |
| 03 | Ultrasonic distance measurement | HC-SR04, GPIO, Python | Sensor setup, hand test, terminal readings |
| 04 | Motion sensing with MPU6050 | MPU6050, I²C, Python, smbus2 | Hardware photographs and sensor output |
| 05 | Joystick-controlled servo | Joystick, ADS1115 ADC, servo, I²C, PWM | Setup/output photographs and Python script |

## Project details

### Lab 01 – LED running-light sequence

Configured three LEDs on Raspberry Pi GPIO pins and programmed a repeating sequence using Python and RPi.GPIO.

[Open Lab 01 documentation and code](01_led_sequence/README.md)

### Lab 02 – Servo motor control with PWM

Generated a 50 Hz PWM signal and mapped duty-cycle values to servo positions for a repeating movement sequence.

[Open Lab 02 documentation and code](02_servo_motor/README.md)

### Lab 03 – Ultrasonic distance measurement

Interfaced an HC-SR04 sensor with Raspberry Pi GPIO, measured echo pulse duration and converted the time-of-flight measurement into distance in centimetres.

[Open Lab 03 documentation, code and test evidence](03_ultrasonic_sensor/README.md)

### Lab 04 – MPU6050 accelerometer and gyroscope

Used I²C communication to read three-axis acceleration and angular velocity. The Python program calibrates gyroscope offsets and combines accelerometer and gyroscope measurements with a complementary filter to estimate roll and pitch.

[Open Lab 04 documentation and code](04_accelerometer/README.md)

### Lab 05 – Joystick-controlled servo

Read the joystick's analog X-axis through an ADS1115 ADC and used the value to control a servo through a 50 Hz PWM output.

[Open Lab 05 documentation and code](05_joystick/README.md)

## Skills and tools represented

- **Embedded hardware:** Raspberry Pi 4, GPIO, breadboard prototyping and sensor wiring
- **Python programming:** Hardware control, timing, data acquisition and exception handling
- **Actuation:** PWM signal generation and servo positioning
- **Sensors:** HC-SR04 ultrasonic ranging and MPU6050 motion sensing
- **Communication and interfaces:** I²C, ADS1115 analog-to-digital conversion and digital GPIO
- **Signal processing:** Gyroscope offset calibration and complementary-filter orientation estimation

## Technical notes and limitations

The code and documentation are educational laboratory examples. Some scripts would benefit from additional robustness before use in a production or safety-critical system. For example, the HC-SR04 echo loops should have timeouts, hardware voltage levels must be checked before connecting sensor outputs to Raspberry Pi GPIO, and servo power should be supplied appropriately with a shared ground.

The joystick script calibrates the centre voltage and applies a centre deadzone, but its angle mapping currently uses the raw ADC voltage rather than mapping the calibrated left/right range around the measured centre. This is described as implemented rather than overstating the calibration.

The MPU6050 filter estimates roll and pitch; it does not provide a complete absolute orientation solution or magnetometer-based heading.

## About

**Suhani Tyagi**  
Applied Artificial Intelligence, VILNIUS TECH

[GitHub](https://github.com/suhanityagirobotics) · [LinkedIn](https://www.linkedin.com/in/suhanityagi06/)

---

*This repository is a record of practical embedded-systems learning, hardware interfacing and Python-based experimentation.*
