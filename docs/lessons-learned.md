# Lessons Learned

What went wrong while building this robot, how we solved it, and what we would do differently. Use it to avoid our mistakes.

**Looking for something specific?**

- [What went wrong](#1-what-went-wrong)
- [Choose your own batteries](#2-choose-your-own-batteries)
- [Reduce motor noise](#3-reduce-motor-noise)
- [What could be better](#4-what-could-be-better)

## 1. What went wrong

| Problem | What we did | Our advice |
|---|---|---|
| The motors were weak, because the **L298N** driver lost up to about 3 V | Switched to the ZK-5AD | Use a MOSFET driver from the start |
| The **LiPo cells** broke while we moved them | Switched to 18650 cells | Never glue or heat a battery |
| The **first 3D print** was weak and not practical | Made several new versions | Measure all parts first, and leave room for wires and connectors |
| Finished wiring had to be **unsoldered**, because the wires had to go through holes in the body | Soldered it again | Put the wires through the body before you solder them |
| We had **never used threaded inserts** and did not write down which size we took | Used what we had and what fitted | Choose one screw size first, and test it in a small print. See the [assembly guide](assembly.md#2-screws-and-tools) |
| Loose wires took too much space | Moved everything to a perfboard | Test on a breadboard first, and solder last |
| The CYD **lost its connection** when the motors suddenly needed a lot of power | Added a 1000 µF capacitor, which helped but did not solve it | See [Reduce motor noise](#3-reduce-motor-noise) |
| Our **first plan was too big**: two robots with lasers and distance sensors | Focused on balancing and the face | Make one robot balance first, then add extras |

### From LiPo to 18650

Our first version used:

| Qty | Part | Purpose |
|---|---|---|
| 4 | 1-cell (1S) LiPo, 3.7 V, 1800 mAh | Power |
| 4 | TP4056 charging module | One for each cell |
| 1 | Step-down converter, 6 V | Motors, from two cells in series |
| 2 | Step-up converter, 5 V | ESP32-S3 and CYD, from one cell each |

A TP4056 charges **one** 3.7 V cell, so every cell needed its own module. The 3D model has a small shelf inside the body for these four modules, with four slots for their USB ports.

The cells were glued in place. When we moved them to a new body, we used a heat gun to loosen them. They started to smoke and could not be used again.

> [!WARNING]
> **Never heat a battery, and do not glue it in place.** Use a holder, a strap or hook-and-loop tape, so you can remove it safely.

We then switched to 18650 cells with a built-in USB-C port. They have more capacity (2500 mAh) and need no TP4056 modules, so we no longer needed the shelf and removed it. We do **not** have a file of that version, so the 3D model in this repository **still has the shelf**. That is useful if you choose TP4056 modules. If you use 18650 cells, you can leave it or remove it yourself in a CAD program.

## 2. Choose your own batteries

The [wiring guide](../hardware/wiring/wiring.md) describes our final version with 18650 cells. **You are free to choose something else**, as long as the voltages and safety rules below are met.

| Option | Good | Keep in mind |
|---|---|---|
| **18650 with USB-C** (our final choice) | No charging modules | Heavier, and harder to find |
| **Normal 18650** | Easy to find | Needs a separate charger |
| **1S LiPo with TP4056** (our first version) | Light and flat | Easily damaged, and one module per cell |

### Fewer cells is also possible

We used four cells, but you can use fewer. We did not test these setups:

| Cells | Setup | Keep in mind |
|---|---|---|
| **4** | Two for the motors, two for the electronics | What we used. Longest running time |
| **3** | Two in series for the motors, one with a 5 V step-up converter for both boards | The step-up converter must be able to power both boards |
| **2** | Two in series, with a 5 V and a 6 V step-down converter | Lightest and cheapest, but motor peaks reach the electronics more easily |

Whatever you choose:

- The ESP32-S3 and CYD each need **5 V** on their 5V or VIN pin.
- The motor driver gets **6 V** in our robot.
- Connect all grounds together.
- Check that the cells and converters can deliver the current peaks of both motors.
- Batteries change the weight and balance, so do the [calibration](calibration.md) again.

### If you use TP4056 modules

- Use **one module per cell**. Never connect one to two cells in series.
- Choose the version **with battery protection**. It has separate `OUT+` and `OUT-` pads.
- Many modules charge at 1 A. Check that your cell allows this, especially a small one.
- Put a switch **between** two cells in series and turn it **off before charging**. With the switch on, charging can short a cell.
- Turn the robot off while charging, and stay nearby.
- Never use a cell that is swollen, dented or damaged.

## 3. Reduce motor noise

When our motors suddenly needed a lot of power, the CYD **lost its connection** and we had to restart. We did not find the exact cause. These are the two most likely ones:

- **Electrical noise:** motor wires carry fast, strong current changes and act like small antennas close to the ESP32-S3.
- **Voltage dips:** a current peak briefly lowers the voltage, and the ESP32-S3 restarts.

The steps below help against one or both. Start with twisting, because it is free.

### Step 1: Twist the power wires

Twist the **two wires of the same circuit** around each other. Their currents flow in opposite directions, so their magnetic fields largely cancel out.

| Twist together | Do not twist together |
|---|---|
| The two wires of the **left** motor | Left motor wires with right motor wires |
| The two wires of the **right** motor | Motor wires with signal wires |
| **+** and **-** from a battery pack | **+** wires of different circuits |
| **+** and **-** from a converter to its load | SDA with SCL |

1. Disconnect the batteries.
2. Cut both wires to the same length, as short as possible.
3. Hold one end and twist evenly, about one full turn per centimetre. A drill on low speed works well for long wires.
4. Twist all the way to the connectors, and leave only a short untwisted end.
5. Check with a multimeter that the two wires do not touch each other.

### Step 2: Keep distance

- Keep motor and battery wires away from the ESP32-S3 antenna.
- Keep them away from the MPU6050 and its SDA and SCL wires.
- If wires must cross, let them cross at a right angle.

### Step 3: Add capacitors

- Place the **1000 µF** capacitor directly at the H-bridge power input. This made the problem smaller for us, but did not solve it completely.
- Solder a **100 nF** ceramic capacitor across the two terminals of each motor. We did not test this, but it is a common way to reduce motor noise.

### Step 4: Shield the motor wires

We recommend shielding if you still have problems. We have not tested it on our robot.

1. Use shielded cable, or wrap the twisted motor wires in copper or aluminium foil tape.
2. Connect the shield to **GND at one end only**, near the H-bridge.
3. Cover the shield with heat shrink or tape, so it cannot short anything.

> [!IMPORTANT]
> **Never cover the antenna** of the ESP32-S3 or CYD with foil or metal. That blocks the wireless connection.

### Find out what is wrong

Look at the ESP32-S3 in the serial monitor while the motors work hard. Power it from USB with **switch 1 off** and **switch 2 on**.

| What you see | Likely cause | What helps |
|---|---|---|
| The start-up messages appear again | The ESP32-S3 restarted | Capacitors, better ground wiring, a stronger power supply |
| `CYD niet bereikbaar`, but no restart | The wireless connection is disturbed | Twisting, distance, shielding |
| The problem is gone on USB power | The 5 V battery supply dips | Check the 5 V converter and the battery |

## 4. What could be better

Ideas for the next version. We have not built these yet.

| Improvement | Why |
|---|---|
| **Wheel encoders** | The robot now guesses its speed from the motor command. Real measurements help it stay in one place |
| **Better motors** | TT motors have play in their gears and do not turn at low power, which makes smooth balancing harder |
| **Twisted and shielded motor wires** | Fewer connection problems and restarts |
| **Capacitors and good grounding from the start** | Easier than fixing noise afterwards |
| **A fuse for each battery pack** | Protects against fire after a short circuit. We had none available |
| **A custom PCB** | Shorter wires, fewer soldering mistakes and more space |
| **Start ESP-NOW before sending** | The very first message after start-up is now lost. The next one follows after 50 ms |
| **Pair the boards automatically** | You now have to enter the CYD's MAC address by hand |
