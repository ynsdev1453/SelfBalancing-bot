# Self-Balancing Robot

A two-wheeled robot that keeps itself upright, shows a face on a small screen, and turns being pushed over into a game. It runs on two ESP32 boards with ESP-IDF and FreeRTOS.

<img src="media/images/demo.gif" alt="The robot balancing on a carpet with a smiling face on its screen" width="270">

[Watch the full video](media/videos/demo.mp4)

> [!NOTE]
> **This started as a school project.** Two students built it as a game assignment for an embedded software course. The assignment was in Dutch, so the code, comments and log messages are in Dutch. This documentation is in English. See the [Dutch words in the code](#dutch-words-in-the-code) below.

## How it works

| Board | What it does |
|---|---|
| **ESP32-S3 SuperMini** | Reads the MPU6050 200 times per second, runs the PID controller and drives the motors |
| **CYD** (Cheap Yellow Display) | Shows the face and the score |

The ESP32-S3 sends its status to the CYD over ESP-NOW, so there is no data cable between them.

**The game:** push the robot. If it tips more than 30°, it has fallen and you score a point. Put it upright and hold it still for a second, and it starts balancing again. Tap the screen to reset the score.

## Build your own

Follow these guides in order:

| Step | Guide | What you do |
|---|---|---|
| 1 | [Components](hardware/components/components.md) | Get the parts, or pick an alternative |
| 2 | [Wiring](hardware/wiring/wiring.md) | Build the electronics, up to and including step 10 |
| 3 | [Flashing](docs/flashing.md) | Install ESP-IDF **v5.4** and pair both boards |
| 4 | [Assembly](docs/assembly.md) | Put the 3D-printed robot together and run the wires |
| 5 | [Calibration](docs/calibration.md) | Measure your own sensor and motors, and tune the balance |

**Read [Lessons learned](docs/lessons-learned.md) before you buy parts.** It explains what went wrong for us, which batteries you can choose and how to prevent motor noise.

The 3D-print files are in [`3d-design/robot-design`](3d-design/robot-design).

> [!IMPORTANT]
> The values in the code belong to **our** robot. At minimum, set your own `CYD_MAC` ([flashing](docs/flashing.md)) and `GY_OFFSET` ([calibration](docs/calibration.md)).

> [!WARNING]
> This robot uses Li-ion cells without a fuse. Read the [safety rules](hardware/wiring/wiring.md#3-safety-rules) before you connect anything.

## Quick start

For people who already use ESP-IDF v5.4:

```bash
git clone https://github.com/ynsdev1453/SelfBalancing-bot.git
cd SelfBalancing-bot/firmware_robot_v7/firmware

# 1. CYD: flash it and write down the MAC address it prints
cd cyd
idf.py -p PORT flash monitor

# 2. Put that address in CYD_MAC, in both copies of Bericht.hpp

# 3. ESP32-S3
cd ../esp32s3
idf.py -p PORT flash monitor
```

ESP-IDF v5.5 and newer do **not** work without a code change. See [Flashing](docs/flashing.md#which-version).

## Repository layout

```text
3d-design/robot-design/       STL files and assembly drawing
docs/                         Flashing, assembly, calibration and lessons learned
firmware_robot_v7/firmware/
  cyd/                        Firmware for the screen
  esp32s3/                    Firmware for balancing
hardware/                     Parts list and wiring guide
media/                        Photos and video
testing-value/test_s3_meting/ Measurement program for calibration
```

## Dutch words in the code

| Dutch | English |
|---|---|
| Balansverlies | Loss of balance (fallen) |
| Bericht | Message |
| Fout | Error |
| Gezicht / Expressie | Face / expression |
| Kalibreren | Calibrate |
| Meting | Measurement |
| Motoruitgang | Motor output |
| Nulpunt | Zero point (upright position) |
| Ontwerpparameters | Design parameters (all settings) |
| Regelperiode | Control period |
| Snelheid | Speed |
| Startwaarde | Start value |
| Valteller | Fall counter |
| Versturen / Ontvangen | Send / receive |
| Vooruit / Achteruit | Forward / backward |
| Voorover / Achterover | Leaning forward / backward |

## Known issues

- The ESP32-S3 sometimes restarts when the motors accelerate or stop suddenly. A 1000 µF capacitor on the H-bridge input helps, but does not fully solve it. See [Reduce motor noise](docs/lessons-learned.md#3-reduce-motor-noise).
- The robot has no wheel encoders. It estimates its speed from the motor command, so it can slowly drift.

More ideas for improvement are in [Lessons learned](docs/lessons-learned.md#4-what-could-be-better).

## Credits

- The display driver wrapper is based on example code from our course.
- The 3D model was designed with help from a mechanical engineering student.
