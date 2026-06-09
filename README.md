# simple-arduino-thermometre


A simple environment monitoring system built with Arduino Uno.

## Description
This project measures and displays room temperature using an LM35DZ 
temperature sensor on a 16x2 LCD screen. It features two buttons to 
turn the system on and off, and alerts the user when temperature 
exceeds 30°C.

## Components
- Arduino Uno
- LM35DZ Temperature Sensor
- LCD 16x2 with I2C module
- 2x Push buttons

## Wiring
| Component      | Arduino Pin |
|----------------|-------------|
| LM35 VCC       | 5V          |
| LM35 GND       | GND         |
| LM35 DATA      | A0          |
| LCD VCC        | 5V          |
| LCD GND        | GND         |
| LCD SDA        | A4          |
| LCD SCL        | A5          |
| Button ON      | Pin 2 + GND |
| Button OFF     | Pin 4 + GND |

## Features
- Displays real time temperature in Celsius
- Warning message when temperature exceeds 30°C
- ON button to start measuring
- OFF button to turn off display

## Libraries
- LiquidCrystal I2C by Frank de Brabander

- ## wiring
- <img width="1071" height="586" alt="image" src="https://github.com/user-attachments/assets/fd6e4668-3635-4844-bbe6-c8ee7a295e15" />


## Author
Made by ZEUS2x
