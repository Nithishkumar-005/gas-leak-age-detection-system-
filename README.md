Gas Leakage Detection and Alert System using Arduino

Project Description

The Gas Leakage Detection and Alert System is an Arduino-based safety monitoring prototype designed to detect changes in combustible gas levels using an MQ-2 gas sensor.

When the sensor reading crosses a predefined threshold, the system activates a buzzer and red LED to provide a warning. Under normal conditions, the green LED remains ON.

Objectives

- Detect combustible gas using an MQ-2 sensor.
- Monitor sensor readings using Arduino UNO.
- Provide an audible alert during high readings.
- Display system status through LED indicators.
- Demonstrate a low-cost gas monitoring prototype.

Components Required

- Arduino UNO
- MQ-2 Gas Sensor
- 5V Buzzer
- Red LED
- Green LED
- 220Ω Resistors
- Breadboard
- Jumper Wires

Circuit Connections

Component| Arduino Pin
MQ-2 VCC| 5V
MQ-2 GND| GND
MQ-2 AO| A0
Buzzer| D8
Red LED| D9
Green LED| D10

LEDs must be connected through suitable current-limiting resistors.

Working Principle

1. The MQ-2 sensor monitors combustible gas levels.
2. The Arduino reads the sensor's analog output.
3. The reading is compared with a predefined threshold.
4. If the reading crosses the threshold, the buzzer and red LED turn ON.
5. If the reading is below the threshold, the green LED indicates normal status.

Features

- Automatic gas-level monitoring
- Audible warning system
- LED status indication
- Simple Arduino programming
- Low-cost prototype

Applications

- Educational electronics projects
- Gas monitoring demonstrations
- Laboratory prototypes
- Basic safety-system learning

Future Improvements

- LCD display for sensor readings
- IoT-based gas monitoring
- Mobile notification system
- Data logging
- Properly calibrated gas concentration measurement

Software Used

- Arduino IDE
- Embedded C/C++

Safety Disclaimer

This is an educational prototype, not a certified gas safety device. MQ-2 readings are affected by calibration, temperature, humidity, and different gases. Do not rely on this project to protect people or property. Use certified gas detection equipment for real safety applications.

Author

Created as an Arduino-based electronics project for learning and demonstration.# gas-leak-age-detection-system-