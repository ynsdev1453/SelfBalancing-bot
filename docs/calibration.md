# Calibration Guide

Every sensor, motor and robot is slightly different. `test_s3_meting` is a small program for the ESP32-S3 that measures **your** robot. You then put the results in the firmware.

It uses the same sensor, filter, motor and PID code as the robot, so what you measure is what the robot really does.

## Which values to change

All of them are in one file:

`firmware_robot_v7/firmware/esp32s3/components/core/Ontwerpparameters.hpp`

The test and the robot firmware **share this file**. Change a value once, then flash again.

| Value | What it is | Measured by the test? | When to change it |
|---|---|---|---|
| `GY_OFFSET` | What the gyroscope reads when it is not moving | **Yes, step 1** | Always, and again for every new MPU6050 |
| `MOTOR_STARTWAARDE` | Lowest motor output (0 to 1000) that makes the wheels turn | By hand, see [below](#motor-start-value) | With other motors, wheels, driver or motor voltage |
| `PID_KP`, `PID_KI`, `PID_KD` | How strongly the robot corrects | No, but step 6 shows the effect | If it does not balance well |
| `SNELHEID_KP`, `SNELHEID_KI` | Keeps the robot from driving away | No, but step 6 shows the effect | If it drives away |

You do **not** have to enter the upright angle. The robot measures that itself at every start, during the first 2 seconds.

## 1. Prepare

1. Finish the [wiring](../hardware/wiring/wiring.md) up to and including step 10, and install [ESP-IDF v5.4](flashing.md).
2. In `testing-value/test_s3_meting/main/main.cpp`, turn on all steps:

   ```cpp
   constexpr bool ALLEEN_BALANSTEST = false;
   ```

   With `true`, the test only runs steps 1 and 6. That is useful later, while tuning.

3. **Leave switch 1 off.** The ESP32-S3 gets its power from USB during the whole test.
4. **Leave switch 2 off** until the test tells you to turn it on.
5. Use a long, light USB cable, so it does not pull on the robot.

## 2. Run the test

```bash
cd testing-value/test_s3_meting
idf.py -p PORT flash monitor
```

The instructions on screen are in Dutch. This is what they ask:

| Step | Switch 2 | What you do | What it checks |
|---|---|---|---|
| **1** | Off | Hold the robot upright at its balance point, as still as you can, for about 10 seconds | Gyroscope offset and noise |
| **2** | Off | Slowly tilt about 20° **forward** (towards the screen) and back, then 20° backward and back | Direction of the sensor |
| **3** | Off | Hold it upright and let go at `LOS!`. Catch it before it hits the floor. Three times | How fast it falls |
| **4** | **Turn on** | Hold it with the wheels **off the ground** and watch them | Direction of the motors |
| **5** | On | Wheels still free. Tilt it slightly forward, then backward | Sensor and motors together |
| **6** | On | Put it on the floor and let go at `LOS!`. Three tries of up to 60 seconds | Real balancing |

Press **RESET** on the ESP32-S3 to start again from step 1. Turn switch 2 off first.

At the end, the test prints a summary between these two lines. Copy it and save it in a text file:

```text
----------------- KOPIEER VANAF HIER -----------------
...
----------------- TOT HIER -----------------
```

The summary is lost when you unplug or reset the board.

## 3. Process the results

Go through these in order. **Fix one thing, flash the test again, then continue.** The numbers below are examples.

### 3.1 Is the sensor working?

```text
acc rechtop       ax +0.021  ay -0.013  az -0.998 g
hoek rechtop      -178.8 graden (alleen accelerometer)
leesfouten        0
```

| Line | Should be | If not |
|---|---|---|
| `az` | About **-1**, because the sensor hangs upside down | About `+1`: the sensor is the right way up. About `0`: it is mounted on its side |
| `ay` | Close to 0 | The sensor is not level, or its axes are turned |
| `hoek rechtop` | Close to `+180` **or** `-180`. Both mean the same | See `az` |
| `leesfouten` (read errors) | **0** | Check the SDA, SCL, 3.3 V and GND wires |

> [!WARNING]
> If `ax`, `ay` and `az` are **all exactly 0**, the sensor was not read at all. Do not use any value from that run. The test still prints a `GY_OFFSET`, but it is not a real measurement.

### 3.2 Set GY_OFFSET

```text
gy rest-offset    +0.42 graden/s  ->  GY_OFFSET -2.72
gy ruis           0.08 graden/s (max |gy| 0.31)
```

1. Check that `max |gy|` is low, about 2 or less. If it is higher, you moved the robot. Do step 1 again, or run it once with the robot lying still on a table. The gyroscope offset does not depend on the angle, but the balance point does, so hold it upright again in the next run.
2. Copy the value **after the arrow** to `Ontwerpparameters.hpp`:

   ```cpp
   constexpr float GY_OFFSET = -2.72f;
   ```

   The test already did the calculation: old offset + remaining offset, so -3.14 + 0.42 = -2.72. Do **not** enter the `+0.42`.

3. Flash the test again. `gy rest-offset` should now be close to **0**.

This value matters because every 1°/s of error makes the calculated angle about 1° wrong. With an error above 10°/s, the robot thinks it is always moving and never finishes calibrating.

### 3.3 Check the directions

```text
kantelen          max +21.4  min -19.8  eerste uitslag +8.1
gyro vs acc       zelfde richting (642)
```

| Check | Should be | If not |
|---|---|---|
| `eerste uitslag` (first tilt, forward) | **Positive** | The sensor points the wrong way. Turn it half a turn, still upside down, so its X arrow points **away from** the screen |
| `gyro vs acc` | `zelfde richting` (same direction) | `TEGENGESTELD` (opposite): the sensor axes are turned. Check how it is mounted |
| Step 4: first turn (`VOORUIT`) | Both wheels turn **towards the screen side** | Turn switch 2 off and swap the two wires of the wheel that is wrong |
| Step 5: tilt forward | Wheels turn forward | Fix the sensor and step 4 first |

Do not continue until all four are correct. PID tuning cannot fix a wrong direction.

### 3.4 Fall test

```text
valtest           omega 7.2 /s uit 3 val(len), L = 0.189 m
```

This is **information only**. You do not enter it anywhere. A higher `omega` means the robot falls faster and is harder to balance. `L` is roughly how high the weight sits above the wheels. Placing the batteries higher makes the robot fall more slowly.

### Motor start value

The test does not measure this automatically. The motors do not turn at low power, so the firmware skips that range.

1. In `main.cpp` of the test, find these lines in step 4:

   ```cpp
   draai(motorDriver, 800, 1);
   draai(motorDriver, -800, 1);
   ```

2. Change both numbers to `500` and `-500`, flash, and look at step 4.
3. Go up in steps of 25 until **both** wheels start every time, in **both** directions.
4. Enter that number as `MOTOR_STARTWAARDE`. Ours is 627.
5. Change the numbers in `main.cpp` back to `800` and `-800`.

Do this with a charged battery. Too low, and the robot reacts late to small tilts. Too high, and it shakes around its balance point.

## 4. Tune the balance

Set `ALLEEN_BALANSTEST` back to `true`, so you only repeat steps 1 and 6. Then look at the lines per try:

```text
poging 1          bleef staan na 60.00 s, gem. u +35, vol 4%, wissels 6.1/s, max 7.2 gr
```

| Part | Meaning | Hint |
|---|---|---|
| `bleef staan` | It stayed up for the full 60 seconds | This is the goal |
| `VOOROVER` / `ACHTEROVER gevallen` | It fell forward / backward | Always the same side: hold it more precisely at the balance point in step 1 |
| `gem. u` | Average motor output | Far from 0: it keeps driving one way |
| `vol` | Share of the time at full power | High: motors too weak, battery low or values too high |
| `wissels` | Direction changes per second | Very high, with shaking: lower `PID_KP` or `PID_KD` |
| `max` | Largest tilt in degrees | The smaller, the calmer |

**Change one value at a time, by 10 to 20%, and compare three tries.** If you use the same motors and a similar body, start with our values. Otherwise, use this order:

1. **`PID_KP`**: raise it until the robot reacts quickly and starts to swing back and forth. Then lower it slightly.
2. **`PID_KD`**: raise it to calm the swinging. Too high gives fast shaking and noise.
3. **`PID_KI`**: raise it if the robot keeps leaning to one side. Too high gives slow, growing swings.
4. **`SNELHEID_KP`**, then **`SNELHEID_KI`**: raise them if it balances but drives away.

Our values: `KP 80`, `KI 200`, `KD 2`, `SNELHEID_KP 5`, `SNELHEID_KI 2`.

### Make a graph

Below the summary, the test prints a log with ten lines per second for each try:

```text
# poging 1: t(s) balans gy u
0.00 +0.4 -1.2 +664
```

The columns are time, tilt in degrees, rotation speed in degrees per second, and motor output. Paste them into a spreadsheet, split on spaces, and draw a line graph of tilt over time. Growing waves mean the correction is too strong. A line that slowly moves away from 0 means the balance point or speed control is off.

## 5. Put it on the robot

The values are already in the shared file, so you only need to flash the robot firmware:

```bash
cd firmware_robot_v7/firmware/esp32s3
idf.py -p PORT flash
```

Then turn off switch 2, unplug USB, and continue with [step 11 of the wiring guide](../hardware/wiring/wiring.md#step-11-first-power-on).

## Troubleshooting

| Problem | Solution |
|---|---|
| Build error: `EXTRA_COMPONENT_DIRS doesn't exist` | Keep `testing-value` and `firmware_robot_v7` next to each other, as in this repository |
| Robot keeps the sleepy start-up face | It never sees itself as still. Set `GY_OFFSET` again, and hold it still for 2 seconds |
| Good in the test, bad on battery | Check the 5 V and 6 V converters and the common ground |
| Worked before, now worse | Charge the batteries. Lower voltage means weaker motors |
