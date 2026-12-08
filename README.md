# Arduino-Fire-Gas-Alarmm
# Arduino Fire and Gas Alarm System

A device that monitors temperature, flame and gas, and alerts immediately
with an LCD message and a buzzer.

## Idea
Fires and gas leaks start small and grow quickly. This is a simple, low-cost
device that detects danger early and alerts people nearby.

## Components
- Arduino Uno
- DHT11 temperature and humidity sensor
- KY-026 flame sensor (infrared)
- MQ gas sensor
- 16x2 LCD
- Buzzer
- Breadboard and jumper wires

## How it works
The Arduino reads the sensors every half second.
- If a flame is detected, the LCD shows FIRE and the buzzer sounds.
- If the gas reading passes the safety limit, the LCD shows GAS and the buzzer sounds.
- Otherwise the LCD shows Safe.

## Challenges and solutions
- LCD lit up with no characters: adjusted the contrast and connected the backlight pin.
- Temperature showed nan: fixed the DATA wire connection.
- Flame sensor gave false alarms: its signal is inverted, so the logic was corrected.
- Not enough current for all sensors: the 3.3V pin is limited, so the gas sensor was moved to 5V.

## Photos
![circuit]()

## Notes
This project was built with the help of AI tools. I studied the code to understand how it works.
