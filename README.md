# LED Controller

![C++](https://img.shields.io/badge/C++-00599C?style=flat-square&logo=cplusplus&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Arduino](https://img.shields.io/badge/Arduino-00878F?style=flat-square&logo=arduino&logoColor=white)
![ESP8266](https://img.shields.io/badge/ESP8266-E7352C?style=flat-square&logo=espressif&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-blue?style=flat-square)

Control NeoPixel LED strips over WiFi with an ESP8266 and a Python desktop app.

> [!NOTE]
> Finished side project from 2025. Tested on a NodeMCU v2.

---

## About

An ESP8266 runs a small web server that drives an addressable LED strip. A desktop app finds the controller in the local network and lets you set colors, control single LEDs and start animations. I built it to combine hardware and software in one project: firmware in C++, a REST style interface and a GUI in Python.

*Built to learn, not to compete. Mature LED firmware like WLED already exists and is the better choice for real use. This project is not meant to replace it.*

---

## Features

- Automatic discovery of controllers in the local network
- Static colors for the whole strip (RGB or hex color picker)
- Control of every single LED
- Animations: rainbow, pulse, chasing, strobe, raindrop, fireplace
- Last state is saved on the ESP8266 and restored after a power cut

---

## Tech

C++ (Arduino, PlatformIO) · Adafruit NeoPixel · ArduinoJson · Python · CustomTkinter · requests

---

## Getting Started

### 1. Flash the firmware

1. Open `esp_firmware/` in VS Code with the PlatformIO extension (or `src/main.cpp` in the Arduino IDE with the Adafruit NeoPixel and ArduinoJson libraries)
2. Set your settings at the top of `src/main.cpp`

   ```cpp
   const char* ssid = "";      // WiFi name
   const char* password = "";  // WiFi password
   #define LED_PIN 2           // data pin of the strip
   #define NUM_LEDS 60         // number of LEDs
   ```

3. Upload it to the board (`nodemcuv2` in `platformio.ini`)

### 2. Start the desktop app

→ Download `main.exe` from the [Releases](../../releases) page and run it (Windows)

Or from source:

```bash
cd desktop_app
pip install customtkinter requests
python main.py
```

> [!WARNING]
> Long LED strips need their own power supply. Do not power many LEDs through the board.

---

## Project Structure

```
esp_firmware/       PlatformIO project for the ESP8266 (web server, animations)
desktop_app/        Python GUI
  ArduinoBackend/   network scan and HTTP calls to the controller
  GUI/              tabs for devices, colors, single LEDs and animations
```

---

## Status

| Area | State | Note |
|---|---|---|
| Firmware with web server and animations | ✓ Done | ESP8266 |
| Desktop app | ✓ Done | Windows build in Releases |
| Development | ✓ Finished | No new features planned |

---

## License

[MIT](LICENSE) © 2025 MrXMrQ
