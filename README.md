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

## Planned Wiring

| Part | ESP32 pin |
| --- | --- |
| Outer lid switch | GPIO 27 |
| Morning / Noon / Night switches | GPIO 13 / 14 / 18 |
| Liquid bottle switch | GPIO 32 |
| Buzzer | GPIO 25 |
| Green / Red LED (through 220 Ω) | GPIO 26 / 33 |
| HX711 DT / SCK | GPIO 16 / 4 |
| HX711 VCC / GND | 3.3V / GND |

Connect each switch between its pin and GND, and use `INPUT_PULLUP`.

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
