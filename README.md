# ESP32-S3 Internet Radio

The **ESP32-S3 Internet Radio** is a compact desktop internet radio built around the **ESP32-S3** microcontroller. Instead of relying on traditional FM broadcasts, the device connects to a Wi-Fi network and streams radio stations directly from the internet, allowing access to thousands of stations worldwide with clear digital audio.

The project uses a **custom-designed PCB** created in **EasyEDA Pro**, combined with a **3D printed enclosure** designed in **Fusion 360**. Audio is decoded by the ESP32-S3 and transmitted over the I2S interface to a **MAX98357A digital amplifier**, which drives a **4Ω speaker**. A **0.96-inch SH1106 OLED display** shows station information, while a **rotary encoder** provides simple station selection and volume adjustment.

---

# Characteristics

- ESP32-S3 Wi-Fi Microcontroller
- Internet Radio Streaming
- MAX98357A I2S Digital Audio Amplifier
- 0.96" SH1106 I2C OLED Display
- Rotary Encoder Control
- Custom PCB Design
- 3D Printed Enclosure
- 5V DC Power Input

---

# Project Images

## Schematic

<p align="center">
<img width="1101" height="647" src="https://github.com/user-attachments/assets/9867eb2d-179a-438e-9adc-1fd5a8e0d49e"/>
</p>

---

## PCB Layout

<p align="center">
<img width="572" height="646" src="https://github.com/user-attachments/assets/825d9bb3-be4b-4e38-b4a6-13d400604fac"/>
</p>

---

## 3D PCB View

<p align="center">
<img width="907" height="722" src="https://github.com/user-attachments/assets/ab27e3e6-7127-4f0f-b808-865a848e467b"/>
</p>

---

# Bill of Materials (BOM)

| Qty | Component | Purchase Link | Approx. Cost |
|:---:|-----------|---------------|------------:|
| 1 | ESP32-S3 DevKit (N16R8 Recommended) | https://www.aliexpress.com/wholesale?SearchText=ESP32-S3+N16R8 | $10.00 |
| 1 | MAX98357A I2S Amplifier Module | https://www.aliexpress.com/wholesale?SearchText=MAX98357A | $2.20 |
| 1 | 0.96" SH1106 OLED Display | https://www.aliexpress.com/wholesale?SearchText=0.96+OLED+I2C | $2.50 |
| 1 | EC11 Rotary Encoder | https://www.aliexpress.com/wholesale?SearchText=EC11+Rotary+Encoder | $0.80 |
| 1 | 4Ω 3W Speaker | https://www.aliexpress.com/wholesale?SearchText=4ohm+3w+speaker | $1.50 |
| 1 | DC Barrel Jack | https://easyeda.com/component/search/DC005 | $0.20 |
| 1 | 2-Pin Screw Terminal | https://easyeda.com/component/search/Terminal%20Block | $0.15 |
| 3 | 2.54mm Pin Header | https://easyeda.com/component/search/Pin%20Header | $0.10 |
| 1 | Custom PCB | JLCPCB | $4.00 |

---

# PCB Manufacturing Cost

The PCB was manufactured using **JLCPCB**.

| Item | Price |
|------|------:|
| PCB Fabrication | **$4.00** |
| Production Time | **2 Days** |
| Shipping (DHL Express) | **$35.34** |
| **Total Cost** | **$39.34** |

> Prices may vary depending on PCB quantity, shipping method, and destination.

---

# Firmware

The firmware is written using the **Arduino Framework** for the ESP32-S3. It connects to a Wi-Fi network, streams internet radio stations, displays station information on the OLED screen, and allows user control through a rotary encoder.

## Features

- Automatic Wi-Fi connection
- Internet radio streaming
- SH1106 OLED user interface
- Rotary encoder volume control
- Push-button station switching
- Splash screen during startup
- Wi-Fi status screen
- Smooth station switching
- Serial monitor controls
- Adjustable volume
- Automatic display refresh

---

## Hardware Connections

| Device | ESP32-S3 GPIO |
|---------|--------------:|
| OLED SDA | GPIO 11 |
| OLED SCL | GPIO 10 |
| MAX98357A DIN | GPIO 14 |
| MAX98357A LRC | GPIO 15 |
| MAX98357A BCLK | GPIO 16 |
| Encoder CLK | GPIO 4 |
| Encoder DT | GPIO 5 |
| Encoder SW | GPIO 6 |

---

## Arduino IDE Board Settings

```
Board:
ESP32S3 Dev Module

Flash Size:
16MB

Partition Scheme:
16M Flash (2MB APP / 12.5MB FATFS)

PSRAM:
OPI PSRAM

USB CDC On Boot:
Enabled
```

---

## Required Libraries

Install the following libraries using the Arduino Library Manager.

- ESP32-audioI2S
- Adafruit GFX
- Adafruit SH110X

The following libraries are included with the ESP32 Arduino package.

- WiFi
- Wire

---

## Wi-Fi Configuration

Before uploading the firmware, edit the following lines inside the source code.

```cpp
#define WIFI_SSID "YOUR_WIFI_NAME"
#define WIFI_PASS "YOUR_WIFI_PASSWORD"
```

Replace them with your own Wi-Fi network credentials.

---

## Preset Radio Stations

The firmware includes six internet radio stations by default.

- BBC World Service
- Swiss Jazz
- Classic FM UK
- Studio Brussels
- Online Jazz
- Lo-Fi Hip Hop

Additional stations can easily be added by editing the `stations[]` array inside the firmware.

---

## Controls

### Rotary Encoder

Rotate clockwise

- Increase volume

Rotate counter-clockwise

- Decrease volume

Push button

- Switch to the next radio station

---

## Serial Monitor Controls

The Serial Monitor can also control the radio.

| Key | Function |
|------|----------|
| 0–5 | Select radio station |
| + | Increase volume |
| - | Decrease volume |

---

## Startup Sequence

When powered on, the firmware performs the following steps.

1. Initializes the OLED display
2. Displays the splash screen
3. Connects to the Wi-Fi network
4. Shows Wi-Fi information
5. Initializes the audio driver
6. Starts streaming the first radio station

---

## Audio Output

Audio is decoded by the ESP32-S3 using the **ESP32-audioI2S** library and transmitted digitally over the I2S interface to the **MAX98357A amplifier**, which drives a 4Ω speaker with clear digital sound.

---

# Tools Used

- EasyEDA Pro
- Arduino IDE
- Fusion 360
- JLCPCB

---

# Author

**Designed and developed by Sugam Pathak**

---

# License

This project is released as **Open Source**.

Feel free to modify, improve, and share the design.
