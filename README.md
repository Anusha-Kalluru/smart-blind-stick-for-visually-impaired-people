# Smart Blind Stick for Visually Impaired

## Overview

The **Smart Blind Stick** is an assistive technology project built using Arduino. It is designed to help visually impaired individuals navigate their surroundings safely by detecting obstacles in their path. The system utilizes an ultrasonic sensor to measure distance and alerts the user via a buzzer and an LED when an obstacle is within a critical range (10 cm or closer).

## Features

- **Real-time Obstacle Detection:** Uses an ultrasonic sensor to continuously scan the environment.
- **Auditory and Visual Alerts:** Triggers a buzzer and an LED to alert the user when an obstacle is detected within the safety threshold.
- **Serial Monitor Tracking:** Outputs the calculated distance in centimeters to the serial monitor for debugging and tracking.
- **Lightweight & Simple:** Easy to assemble and requires minimal components.

## Hardware Requirements

To build this project, you will need the following components:

- 1x Arduino (e.g., Arduino Uno)
- 1x HC-SR04 Ultrasonic Sensor
- 1x Buzzer (Active or Passive, typically 5V)
- 1x LED (Any color)
- 1x Resistor (220Ω or 330Ω) for the LED
- Jumper Wires
- Breadboard
- Power source (e.g., 9V battery or power bank)

## Pin Configuration (Circuit Connections)

Connect the components to the Arduino as follows:

### Ultrasonic Sensor (HC-SR04)
| Sensor Pin | Arduino Pin |
| ---------- | ----------- |
| VCC        | 5V          |
| Trig       | Pin 9       |
| Echo       | Pin 10      |
| GND        | GND         |

### Alerts
| Component | Arduino Pin |
| --------- | ----------- |
| Buzzer    | Pin 11      |
| LED       | Pin 13      |

*Note: Ensure the longer leg (anode) of the LED is connected to Pin 13 (with a resistor in series if needed, though Pin 13 on many boards has a built-in resistor) and the shorter leg (cathode) is connected to GND. Connect the negative terminal of the buzzer to GND.*

## How It Works

1. **Pulse Generation:** The Arduino sends a 10-microsecond `HIGH` pulse to the `trigPin` of the ultrasonic sensor, causing it to emit an ultrasonic sound wave.
2. **Echo Reception:** The sound wave bounces off an object and is received by the `echoPin`. The Arduino calculates the time taken for the wave to return (`duration`).
3. **Distance Calculation:** The duration is converted into distance using the formula: `Distance = (Duration * 0.034) / 2` (since the speed of sound is ~340 m/s or 0.034 cm/µs, and the sound travels back and forth).
4. **Alert Trigger:** If the calculated distance is less than or equal to **10 cm**, the system enters an alert state, turning `HIGH` both the buzzer and the LED to warn the user.

## Setup and Installation

1. **Assemble the Circuit:** Connect all hardware components according to the pin configuration above.
2. **Install the IDE:** Download and install the [Arduino IDE](https://www.arduino.cc/en/software).
3. **Open the Project:** Open the `Smart_Blind_Stick.ino` file in the Arduino IDE.
4. **Select Board and Port:** Go to `Tools > Board` and select your Arduino board. Go to `Tools > Port` and select the port your Arduino is connected to.
5. **Upload Code:** Click the **Upload** button to compile and upload the code to your Arduino board.
6. **Monitor Output:** Open the Serial Monitor (`Tools > Serial Monitor`), set the baud rate to `9600`, and observe the distance readings in real-time.

## Project Files

- `Smart_Blind_Stick.ino`: The main Arduino sketch containing the logic for the smart blind stick.
- `SMART BLIND STICK FOR VISUALLY IMPAIRED.pptx`: Presentation file containing project details and slides.

## License

This project is open-source and free to use or modify.
