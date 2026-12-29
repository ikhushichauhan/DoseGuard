# DoseGuard – Smart Medicine Box

An IoT medicine box that reminds patients at dose time, checks whether medicine was removed, and alerts family on Telegram if a dose is missed.

> **Status:** Design stage. Code, wiring tests and accuracy results are still to be added.

## Features

- Morning, Noon and Night compartments
- Buzzer and LED reminders (the patient needs no smartphone)
- Compartment detection with limit switches
- Weight-change check with a 1 kg load cell
- Separate holder that detects liquid bottle handling
- Family alert after 10 minutes, escalation after 30 minutes
- Dose history in Google Sheets

## Hardware

- ESP32 development board (30-pin)
- 1 kg load cell + HX711
- 5 leaf switches
- Active buzzer, green and red LEDs, 2 × 220 Ω resistors
- Breadboard, jumper wires, pill box, bottle holder
- USB cable and phone charger

Estimated cost: about ₹1,000, excluding delivery, soldering and spare parts.

## Wiring (Final Pin Map)

| Component | ESP32 pin |
| --- | --- |
| HX711 DT | GPIO 16 |
| HX711 SCK | GPIO 4 |
| Morning switch | GPIO 32 |
| Noon switch | GPIO 33 |
| Night switch | GPIO 25 |
| Bottle switch | GPIO 26 |
| Outer lid switch | GPIO 27 |
| Buzzer | GPIO 14 |
| Green LED | GPIO 13 |
| Red LED | GPIO 23 |
| HX711 VCC | 3.3V |
| HX711 GND | GND |

Connect each switch's COM to GND and NO to its pin, and use `INPUT_PULLUP`. Use a 220 Ω resistor with each LED. Use a 3.3V-compatible active buzzer module (VCC to 3.3V, GND to GND, I/O to GPIO 14).

## Software

- Arduino IDE with the ESP32 board package
- Libraries: HX711, UniversalTelegramBot, ArduinoJson
- Telegram Bot API
- Google Sheets with Apps Script
- Wi-Fi time (NTP)

## How It Works

1. The ESP32 picks the next dose from a min-heap.
2. The buzzer and LED remind the patient.
3. Switches detect which compartment was opened.
4. After closing, the stable weight is compared with the saved baseline.
5. The result is logged and alerts are sent if needed.

## Setup

1. Wire the parts as shown above.
2. Install the Arduino IDE, ESP32 package and libraries.
3. Create a bot with Telegram BotFather and note the token and chat ID.
4. Create a Google Sheet and deploy an Apps Script web app.
5. Add your Wi-Fi details, token, chat ID and script URL to the code. Do not upload these to GitHub.
6. Calibrate the load cell with a known weight.
7. Upload the code and test each sensor.

## Limitations

- Confirms removal, not that medicine was swallowed
- Very light tablets may not be detected
- Does not measure liquid doses or confirm injections
- Needs Wi-Fi for alerts and correct time after a restart
- Not a certified medical device
