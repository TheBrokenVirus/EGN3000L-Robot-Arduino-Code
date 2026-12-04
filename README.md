# Krabby Patty Mobile

Arduino code for an object-following robot (Engineering Lab 3000L, Group 17, USF).

The robot follows an object using one ultrasonic sensor and two IR sensors. It can also be driven by phone over Bluetooth.

## Pins

| Part | Arduino pin |
|---|---|
| Ultrasonic TRIG, ECHO | 12, 13 |
| Left IR, right IR | 3, 2 |
| HC-06 Bluetooth TXD, RXD | 4, 5 |
| Left motor (H-bridge IN1, IN2) | 11, 10 |
| Right motor (H-bridge IN3, IN4) | 9, 8 |

## How it works

- Both IR sensors detect something: stop
- Left IR detects something: turn left
- Right IR detects something: turn right
- Ultrasonic sees something farther than 15 cm: drive forward
- Ultrasonic sees something within 15 cm, or nothing is detected: stop

## Upload

Open the `.ino` file in the Arduino IDE, select Arduino Uno, and click Upload. Open the Serial Monitor at 9600 baud to see the readings.
