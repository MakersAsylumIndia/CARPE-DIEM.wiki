## 💡 Solution Overview

🎯 Objective:
To develop a smart tennis racket system called SweetSense that uses piezoelectric vibration sensors and a microcontroller (XIAO ESP32C3) to:

Detect the vibration caused by impact.

Determine whether the hit was near the sweet spot (low vibration) or off-center (high vibration).

Display real-time feedback via serial monitor (or other interface).

Be low-cost, portable, and easy to install on any racket.IT IS AN ATTACHMENT MADE USING A 3D PRINTER WHICH CAN BE ONBOARDED ONTO THE RACKET.

🔍 Scope of the Project:
Use 1 or 2 piezo sensors (disc) to capture vibration data.

Measure vibration intensity using analog input.

Compare sensor data to calibrated thresholds to classify hit quality.

WE WOULD HAVE XIAO ESP32C3 BOARDS WHEREIN ONE WOULD BE THE SERVER ESP AND THE OTHER WOULD BE THE CLIENT ESP.CLIENT ESP IS CONNECTED TO THE RACKET ADN THE SERVER ESP IS CONNECTED TO THE LAPTOP.BOTH THESE ESP'S WOULD COMMUNICATE BETWEEN EACH OTHER VIA WIFI.

(Optional future scope: detect approximate hit location, use BLE, visualize data).

🛠️ Tools & Components:
Seeed XIAO ESP32C3 (Microcontroller)

Piezoelectric sensor(s) (Disc or Strip)

Resistors, wires, breadboard or PCB

Arduino IDE for coding and calibration

---

## 🛠️ Skills Applied

> _List the key skills you applied in this project:_
- Electronics
- Coding (Arduino/Python/etc.)
- CAD Design
- Fabrication
- 3D Printing
- Research

---
