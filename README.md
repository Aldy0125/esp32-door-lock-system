# ESP32 Smart Door Lock System

ESP32 Smart Door Lock System is a password-based door lock project using ESP32, 4x4 keypad, LCD I2C, and servo motor. This project allows users to lock and unlock a door by entering a password through the keypad.

## Features

- Password-based door lock system
- 4x4 keypad input
- LCD I2C display for system status
- Servo motor as the door lock actuator
- Password reset input using `#`
- Lock and unlock confirmation using `*`
- Simulation support using Wokwi

## Components

| Component | Description |
|---|---|
| ESP32 DevKit | Main microcontroller |
| 4x4 Membrane Keypad | Password input |
| LCD 16x2 I2C | Displays lock status and messages |
| Servo Motor | Simulates door lock movement |
| Jumper Wires | Circuit connection |

## Libraries Used

- ESP32Servo
- LiquidCrystal I2C
- Keypad
- Password

## Pin Configuration

| Device | ESP32 Pin |
|---|---|
| Servo PWM | GPIO 15 |
| LCD SDA | GPIO 21 |
| LCD SCL | GPIO 22 |
| Keypad R1 | GPIO 23 |
| Keypad R2 | GPIO 19 |
| Keypad R3 | GPIO 18 |
| Keypad R4 | GPIO 5 |
| Keypad C1 | GPIO 17 |
| Keypad C2 | GPIO 16 |
| Keypad C3 | GPIO 4 |
| Keypad C4 | GPIO 2 |

## How It Works

This project works by using a keypad as the password input device. The user enters the password through the keypad, and the input will be shown as `*` on the LCD to keep it hidden.

After entering the password, the user presses `*` to confirm. If the password is correct, the ESP32 will control the servo motor to lock or unlock the door. The LCD will display a message such as `Password Correct`, `LOCKED`, or `UNLOCKED`.

If the password is incorrect, the LCD will display `Wrong Password` and the system will ask the user to try again. The `#` button is used to reset the password input.

## Default Password

```text
1234