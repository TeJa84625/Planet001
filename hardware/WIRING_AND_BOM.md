# Hardware Wiring, Enclosure & Bill of Materials

## 1. Bill of Materials (BOM)
| Component | Specification | Quantity | Notes |
| :--- | :--- | :---: | :--- |
| Microcontroller | ESP32 DevKit V1 (ESP32-WROOM-32, 4 MB Flash) | 1 | Must have at least 4 MB flash for dual OTA partitions |
| Addressable LED Ring | WS2812B 5V RGB Strip or Ring (12–300 LEDs) | 1 | Common sizes: 60, 72, 76, 90, 144 LEDs |
| Data Line Resistor | 330 Ω – 470 Ω (1/4W) | 1 | Prevents voltage ringing on first pixel |
| Decoupling Capacitor | 1000 µF (6.3V or 16V Electrolytic) | 1 | Absorbs inrush current spikes |
| Momentary Push Button | Tactile switch (optional) | 1 | Connects GPIO 4 to GND for physical mode cycling |
| Power Supply | 5V DC Regulated Adapter | 1 | 2A for ≤76 LEDs; 4A–5A for 90–144 LEDs |

## 2. Schematic Diagram
```text
  5V PSU (+) ──────┬───────────────────────► WS2812B 5V (VCC) & ESP32 VIN
                   │
                [1000µF]  (Observe + / - polarity!)
                   │
  5V PSU (-) ──────┴──────┬────────────────► WS2812B GND
                          │
                     ESP32 GND
                     ESP32 GPIO 5 ──[330Ω]─► WS2812B DIN
                     ESP32 GPIO 4 ──[BTN]──► GND (Optional Mode Button)
```

## 3. Finding Your Device IP & Local mDNS
- **mDNS Hostname:** Open `http://planet001.local` (requires Bonjour/mDNS support on Windows 10/11, macOS, iOS, or Android 12+).
- **Finding the IP Address:** If your router blocks multicast mDNS, open your router's DHCP client list and look for the hostname **`planet001`**, or connect via USB Serial Monitor (`115200 baud`) at boot where Planet001 prints its assigned IP address. Once opened, the IP is always displayed in the Web UI footer.
