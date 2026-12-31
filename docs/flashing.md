# Flashing Guide

How to build the firmware and put it on both boards.

## Which version

| Item | Version |
|---|---|
| **ESP-IDF** | **v5.4** |
| Firmware | v7 (`firmware_robot_v7`) |
| `esp_lcd_ili9341` (display driver) | 1.0.0, downloaded automatically |

**Do not use ESP-IDF v5.5 or newer.** From v5.5, the ESP-NOW send callback has a different parameter, so `EspNowZender.cpp` no longer compiles. See Espressif's [v5.5 Wi-Fi migration guide](https://docs.espressif.com/projects/esp-idf/en/v5.5/esp32/migration-guides/release-5.x/5.5/wifi.html).

This is an ESP-IDF project. It does not work in the Arduino IDE.

## 1. Install ESP-IDF v5.4

Follow Espressif's [Get Started guide for v5.4](https://docs.espressif.com/projects/esp-idf/en/v5.4/esp32s3/get-started/). You need support for two chips: **esp32** and **esp32s3**.

**Windows, or if you use VS Code:** install the ESP-IDF extension or the Windows installer, and choose version **v5.4**. Run the commands below in the ESP-IDF terminal.

**Linux and macOS:** install the prerequisites from Espressif's guide first, then run:

```bash
mkdir -p ~/esp && cd ~/esp
git clone -b v5.4 --recursive https://github.com/espressif/esp-idf.git
cd esp-idf
./install.sh esp32,esp32s3
. ./export.sh
```

Run `. ~/esp/esp-idf/export.sh` again in every new terminal.

Check the version:

```bash
idf.py --version
```

It should print `ESP-IDF v5.4`.

## 2. Before you plug in USB

- Turn **both switches off**. Never connect USB while the 5 V battery supply is on.
- Use a USB cable that carries data. Some cables can only charge.
- Connect one board at a time, so you know which port is which.

Find the port and use it instead of `PORT` in the commands below:

| System | Port looks like | How to find it |
|---|---|---|
| Windows | `COM5` | Device Manager, under Ports |
| Linux | `/dev/ttyACM0` or `/dev/ttyUSB0` | `ls /dev/tty*` |
| macOS | `/dev/cu.usbmodem...` or `/dev/cu.usbserial...` | `ls /dev/cu.*` |

## 3. Flash the CYD

The CYD goes first, because you need its MAC address.

```bash
cd firmware_robot_v7/firmware/cyd
idf.py -p PORT flash monitor
```

The first build takes a few minutes and needs internet, because it downloads the display driver.

Look for this line in the monitor and write down the address:

```text
ESP-NOW ontvangt op kanaal 1 (MAC CYD AA:BB:CC:DD:EE:FF)
```

Press `Ctrl + ]` to close the monitor.

**Good to know:**

- If your CYD has both a micro-USB and a USB-C port, use the **micro-USB** port for flashing.
- The screen shows the connection-lost face for now. That is correct.
- For the 2.4 inch CYD, change `DISPLAY28` to `DISPLAY24` in `components/ili9341_display/Ili9341Display.hpp`.

## 4. Enter your MAC address

Open **both** copies of `Bericht.hpp`:

- `firmware_robot_v7/firmware/esp32s3/components/protocol/Bericht.hpp`
- `firmware_robot_v7/firmware/cyd/components/protocol/Bericht.hpp`

Change `CYD_MAC` to your address. `AA:BB:CC:DD:EE:FF` becomes:

```cpp
constexpr uint8_t CYD_MAC[6] = {0xAA, 0xBB, 0xCC, 0xDD, 0xEE, 0xFF};
```

Only the ESP32-S3 uses this address, but keep both files the same.

## 5. Flash the ESP32-S3

```bash
cd firmware_robot_v7/firmware/esp32s3
idf.py -p PORT flash monitor
```

When the CYD is also powered, the monitor shows:

```text
CYD bereikbaar
```

This means the CYD is reachable, and the face on the screen changes.

**If the board is not found:** hold **BOOT**, press and release **RESET**, then release **BOOT**. Flash again, and press **RESET** once when it is done.

## 6. Next step

Put the robot together with the [assembly guide](assembly.md). Then do the [calibration](calibration.md) before you let the robot balance. The values in the code belong to our sensor and motors.

## Troubleshooting

| Problem | Solution |
|---|---|
| Error about `esp_now_register_send_cb` or `esp_now_send_cb_t` | You are using ESP-IDF v5.5 or newer. Switch to v5.4 |
| `idf.py` is not recognized | Open the ESP-IDF terminal, or run `export.sh` again |
| No port appears | Try another cable. The CYD may need a driver for its USB chip, often a CH340 |
| `Permission denied` on Linux | Add yourself to the `dialout` group and log in again |
| Build fails after changing the ESP-IDF version | Run `idf.py fullclean`, delete `sdkconfig`, then build again |
| Changes in `sdkconfig.defaults` do nothing | Delete `sdkconfig` and build again |
| The image on the CYD is mirrored or upside down | Your display is a different revision. Change the `esp_lcd_panel_mirror` line in `Ili9341Display.cpp` |
| Monitor shows `CYD niet bereikbaar` | The CYD is off, or `CYD_MAC` is wrong |
| Monitor shows `MPU6050 instellen mislukt` | Check SDA, SCL and the 3.3 V supply in the [wiring guide](../hardware/wiring/wiring.md) |
