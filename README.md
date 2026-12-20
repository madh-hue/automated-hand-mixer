# Automated Hand Mixer Using Arduino Uno

### An Embedded Systems and Automation Project

## Project Overview

The Automated Hand Mixer is an Arduino Uno-based automation system designed to perform mixing operations with minimal manual intervention. It uses a DC motor controlled through an L298N motor driver to automate the mixing mechanism.

The system operates for a predefined duration of 30 minutes and automatically reverses the motor direction at regular 5-second intervals. This provides alternating rotational movement throughout the mixing cycle.

## Project Objectives

- Automate the conventional manual mixing process.
- Implement bidirectional DC motor control.
- Reduce continuous manual intervention.
- Develop a simple and cost-effective embedded automation system.
- Understand practical applications of microcontrollers and motor drivers.

## Key Features

- Automated operation without continuous user control.
- Bidirectional motor rotation with direction reversal every 5 seconds.
- Timed operation for 30 minutes.
- PWM-based motor speed control.
- Arduino Uno-based embedded control.

## Hardware Components

| Component | Purpose |
|---|---|
| Arduino Uno | Main control unit |
| L298N Motor Driver | Motor direction and speed control |
| DC Motor | Drives the mixing mechanism |
| Plastic Fan Blades | Mixing mechanism |
| Lithium Battery | Power source |
| Connecting Wires | Electrical connections |

## Software and Technologies

- Arduino IDE
- Embedded C/C++
- Arduino Uno
- Pulse Width Modulation (PWM)
- DC Motor Control

## Working Principle

1. The Arduino Uno initializes the motor driver.
2. The DC motor starts rotating in the forward direction.
3. After every 5 seconds, the Arduino changes the motor direction.
4. The motor continues alternating between forward and reverse rotation.
5. This operation continues for 30 minutes.
6. After the specified duration, the motor automatically stops.

## Pin Configuration

| Arduino Pin | L298N Connection |
|---|---|
| D10 | ENA |
| D8 | IN1 |
| D9 | IN2 |
| GND | GND |

## Project Specifications

| Parameter | Specification |
|---|---|
| Microcontroller | Arduino Uno |
| Motor Driver | L298N |
| Motor Type | DC Motor |
| Operating Duration | 30# automated-hand-mixer