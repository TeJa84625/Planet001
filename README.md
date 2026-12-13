<div align="center">

# Planet001
### Open-Source Smart Astronomical, Weather, and Ambient LED Ring Clock

[![Firmware](https://img.shields.io/badge/Firmware-v2.2.0-38bdf8?style=for-the-badge)](https://github.com/TeJa84625/Planet001/releases)
[![Platform](https://img.shields.io/badge/Platform-ESP32%20%7C%20WS2812B-22c55e?style=for-the-badge)](#quick-start-guide)
[![Flash Usage](https://img.shields.io/badge/Flash-84%25%20(1.11MB)-a855f7?style=for-the-badge)](#memory-and-performance-benchmarks)
[![License](https://img.shields.io/badge/License-MIT%20%2B%20Attribution-f59e0b?style=for-the-badge)](LICENSE)

*A celestial timepiece that displays real-time sunrises, sunsets, lunar phases, local weather, Pomodoro focus timers, and ambient lighting on any 3D-printed WS2812B LED ring.*

[Live Calculator & Docs](https://teja84625.github.io/Planet001/) • [Hardware & Wiring](hardware/WIRING_AND_BOM.md) • [Firmware Releases](releases/) • [Sponsor Project](#sponsor-and-support)

</div>

---

## Overview

**Planet001** turns an **ESP32** microcontroller and an addressable **WS2812B LED ring** (12 to 300 LEDs) into a standalone smart wall or desk clock. Unlike conventional LED clocks that rely on hardcoded pixel counts, Planet001 includes an **interactive 3-step visual calibration wizard** inside its built-in web dashboard. It adapts automatically to any ring size, mounting orientation, or wiring direction, and stores your hardware configuration permanently in Non-Volatile Storage (NVS) across Cloud Over-the-Air (OTA) firmware updates.

---

## Visual Modes and Capabilities

| Mode | Visual Behavior | Data Source |
| :--- | :--- | :--- |
| **Analog Ring Clock** | Smooth hour, minute, and second indicators with customizable RGB colors and subtle quarter-hour markers (`12`, `3`, `6`, `9`). | NTP (`pool.ntp.org`) with local RTC fallback |
| **Live Planet (Sun & Moon)** | Animates **sunrise** (warm yellow-to-orange expansion), **sunset** (amber fade to night), and **real-time lunar phase and illumination** (`Waxing/Waning Crescent`, `Quarter`, `Gibbous`, `Full Moon`) across the night sky arc. | U.S. Naval Observatory (USNO) Astronomical API |
| **Live Weather & Temperature** | Maps local temperature (`0°C–45°C`) onto a color-shifted thermal arc (cool cyan to warm amber/red), overlaid with animated blue rain droplets or white lightning flashes during precipitation. | Open-Meteo Forecast API |
| **Pomodoro Focus Timer** | Automated **25-minute deep work** countdown arc (orange-red) followed by a **5-minute recovery** arc (spring green). | Internal monotonic timer |
| **Rainbow & Ambient** | Adjustable-speed full-ring rainbow wave, **12 BPM breathing mode**, and solid custom colors (`Red`, `Green`, `Blue`, `White`, `FloralWhite`, or any hex picker value). | FastLED HSV & `beatsin8` engine |
| **Procedural Effects** | Six non-blocking noise and particle shaders: **Northern Aurora**, **Cozy Fireplace**, **Meteor Shower**, **Comet Chase**, **Color Loop**, and **Twinkling Stars**. | FastLED 8-bit Perlin noise (`inoise8`) |
| **Countdown & Alarms** | Custom 1–180 minute countdown ring with a completion strobe, plus up to **10 persistent alarms** featuring a gradual warm-amber wake-up pulse. | ESP32 NVS Flash (`Preferences`) |

### Supported Enclosure and Ring Designs
Planet001's geometry engine (`numLeds`, `topLed`, `direction`) supports multiple physical builds without requiring code changes:
1. **Desktop Halo Clock (60–76 LEDs):** Compact desk stand with a frosted PLA diffuser ring and rear USB-C or 5V barrel power entry.
2. **Wall-Mounted Planetary Ring (90–144 LEDs):** Large-format architectural wall ring with 3D-printed segmented diffuser channels and a concealed ESP32 housing.
3. **Custom Strip-in-Channel Builds (12–300 LEDs):** Any circular or curved aluminum or 3D-printed channel calibrated in under 15 seconds via the browser wizard.

---

## System Architecture

```text
┌──────────────────────────────────────────────────────────────────────┐
│                         PLANET001 ESP32 CORE                         │
├────────────────────┬─────────────────────────┬───────────────────────┤
│   Network & UI     │   Astronomy & Weather   │    LED Render Loop    │
│ • Captive Portal   │ • NTP Time Sync         │ • FastLED Non-Blocking│
│ • mDNS (.local)    │ • USNO Sun/Moon API     │ • 3-Step Calibrator   │
│ • PROGMEM Web App  │ • Open-Meteo Weather    │ • NVS Ring Geometry   │
│ • GitHub Cloud OTA │ • 10 Persistent Alarms  │ • Physical Buttons    │
└─────────┬──────────┴────────────┬────────────┴───────────┬───────────┘
          │                       │                        │
          ▼                       ▼                        ▼
   [http://planet001.local](http://planet001.local)   HTTPS JSON APIs          GPIO 5 (WS2812B)
