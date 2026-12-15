# Dedicated Firmware Binaries (`releases/`)

This folder is the **single dedicated home** for compiled `.bin` firmware builds and the Cloud OTA manifest (`releases/version.json`).

## Standard Naming Convention
```text
Planet001-v<MAJOR>.<MINOR>.<PATCH>.bin
```
Example: `Planet001-v2.3.0.bin`

## Manual Export & GitHub Release Workflow
1. **Arduino IDE:**
   - Open `Planet001/Planet001.ino`.
   - Select **Tools → Partition Scheme → `Minimal SPIFFS (1.9MB APP with OTA / 190KB SPIFFS)`**.
   - Click **Sketch → Export Compiled Binary**.
   - Copy the generated `.bin` into `releases/Planet001-v2.3.0.bin`.
2. **PlatformIO:**
   - Run `pio run` and copy `.pio/build/esp32dev/firmware.bin` to `releases/Planet001-v2.3.0.bin`.
3. **Publish GitHub Release:**
   - Update `releases/version.json` with the matching version and `url`.
   - Create a GitHub Release tagged `v2.3.0` on `https://github.com/TeJa84625/Planet001/releases` and attach `releases/Planet001-v2.3.0.bin`.
