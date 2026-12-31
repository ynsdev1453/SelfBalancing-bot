# Assembly Guide

How to put the 3D-printed robot together, which screws you need and where the wires go.

Test the electronics on your desk first, with the [wiring](../hardware/wiring/wiring.md) and [flashing](flashing.md) guides. Repairs are much harder once everything is inside the body.

> [!NOTE]
> **We do not know exactly which inserts and screws we used.** This was our first time working with inserts, so we took what we had and used what fitted. The sizes in this guide are a recommendation, based on measurements of the 3D files. Test one insert and one screw of each length in your own print before you use them all.

## 1. Print the parts

![All printed parts and how many you need](../media/images/assembly-parts.png)

| File | Quantity | Part |
|---|---|---|
| `body_onderkantV2.STL` | 1 | Body |
| `body bovenkant_V2.STL` | 1 | Lid |
| `Been1_1_1.STL` and `been2_1_1.STL` | 1 of each | Inner half of each leg, with a small window for the wires |
| `been1_2.STL` and `been2_2.STL` | 1 of each | Outer half of each leg |
| `Been1&2_1.STL` | **2** | Wide link, 90 mm between the holes |
| `been1&2_2.STL` | **2** | Narrow link, 65 mm between the holes |

The `Been1` and `been2` halves have the same shape, so you cannot mix up left and right.

## 2. Screws and tools

We recommend **M4**, because it fits the holes in the 3D files: 4.5 mm where a screw passes through, and 6 mm where a threaded insert goes. Other sizes can work too, as long as the insert sits tight and the screw matches it.

| Qty | Part | Where |
|---|---|---|
| 14 | M4 heat-set insert, **4 mm long**, for a 6 mm hole | See step 1 |
| 6 | M4 × 18 screw | Closing the legs, 3 per leg. M4 × 16 also fits, but holds less |
| 4 | M4 × 20 screw | Wide links |
| 4 | M4 × 16 screw | Narrow links |
| 6 | M4 washer, 1 mm thick | See the table in step 4 |

Choose screws with a **low, round head** (button head), so they stay clear of the wheels.

**Tools:** hex key, soldering iron, tweezers, cable ties, and hook-and-loop tape or double-sided foam tape.

> [!WARNING]
> **Never use a screw that is too long.** The holes are closed at the end, so a long screw pushes the insert out or cracks the print. If a screw stops before its head touches the part, use a shorter one or add a washer.

## 3. Assembly

### Step 1: Press in the inserts

Do this first, **far away from the batteries and electronics**.

| Part | Inserts | Where |
|---|---|---|
| Body | 4 | Outside, 2 on the left and 2 on the right |
| Each **inner** leg half | 3 | On the open side, where the two halves meet |
| Each **outer** leg half | 2 | On the closed outside, at the end without the motor |

1. Heat the soldering iron to about 220 °C for PLA, or slightly higher for PETG.
2. Put the insert on the hole and press it in slowly and straight.
3. Stop when it is level with the surface. It must not stick out.
4. Let it cool down, then test it with a screw.

### Step 2: Prepare the motors

1. Cut two wires of about 25 cm for each motor.
2. Solder them to the two motor terminals and cover the joints with heat shrink.
3. Tie the wires to the motor with a small cable tie, so nothing pulls on the terminals. They break off easily.
4. [Twist the two wires](lessons-learned.md#step-1-twist-the-power-wires) of each motor around each other.

### Step 3: Close the legs

![A leg with the motor between its two halves](../media/images/assembly-leg.png)

1. Place the motor in the **inner** half. The axle goes through the round hole, and the motor terminals are near the window.
2. Push the twisted wires out through the **window**.
3. Place the **outer** half on top. Check that no wire is trapped between the halves.
4. Close the leg from the outside with **3 M4 × 18 screws**. Tighten them evenly, not one at a time.
5. Turn the axle by hand. It should feel the same as before. If it is stiffer, loosen the screws and check the motor.

Repeat this for the other leg. **Do not put the wheels on yet**, because they cover some of the screws.

### Step 4: Attach the legs to the body

![Side view of a leg with all screw positions](../media/images/assembly-side.png)

The outer half of the leg, with the links and the wheel, faces **away** from the robot. The windows with the wires face each other.

| Link | To the body | To the leg |
|---|---|---|
| **Wide** (`Been1&2_1`) | Wide end, **front** hole: M4 × 20 **with** washer | Narrow end, hole **closest to the wheel**: M4 × 20, no washer |
| **Narrow** (`been1&2_2`) | **Rear** hole: M4 × 16 **with** washer | Hole **at the end** of the leg: M4 × 16 **with** washer |

1. Attach both links to the leg, but leave the screws slightly loose.
2. Attach both links to the body, also slightly loose.
3. Do the same on the other side.

### Step 5: Set the height

The legs can still move, and the screws hold them in position.

1. Put the robot on its side on a flat table.
2. Move the leg until the wheel axle is **straight below the front mounting hole** of the body, as in the picture.
3. Tighten all four screws of that leg.
4. Set the other leg to **exactly the same** position. The two axles must be in line, or the robot will stand crooked and turn.
5. Check that the legs do not move when you push on the body.

If the screws come loose over time, use a small drop of removable thread locker that is safe for your plastic.

### Step 6: Bring in the motor wires

![The body from above, with the wire holes](../media/images/assembly-body.png)

The bottom of the body has two rectangular holes of 7 × 10 mm, one on each side.

1. Run the wires from the window along the **inside** of the leg and up along the links.
2. Attach them with cable ties. Leave a small loop, so the wires are not tight and cannot touch the wheels.
3. Push them up through the hole on the **same side** of the body.

> [!TIP]
> Put the wires through the holes **before** you solder or connect them to the H-bridge. We did it the other way around and had to unsolder half of our work.

### Step 7: Place the electronics

**How we did it:** we put the perfboard in first and stacked everything else on top of it. In our first version, the TP4056 modules were on the shelf at the back, with their USB ports in the four small slots.

You can choose your own layout. Place everything loosely first, check that it fits, and only then fix it. Put something that does not conduct, such as foam or thick tape, between stacked parts, so they cannot short each other.

These places are our **advice**, not exactly how our robot was built:

| Part | Place | Why |
|---|---|---|
| **Perfboard** | First, at the bottom | It is the largest part, and everything connects to it |
| **Switches** | In the rectangular openings at the back. There are three, and you need two | Easy to reach |
| **CYD** | On the four pins behind the screen opening | See below |
| **MPU6050** | Flat and firmly fixed, **component side down**, X arrow pointing **away from the screen** | It must not be able to move at all |
| **ESP32-S3** | High in the body, antenna away from the motor wires | Better wireless connection |
| **ZK-5AD and 6 V converter** | Low in the body, near the wire holes | Keeps the motor wires short |
| **Batteries** | In the middle between left and right, and removable | Keeps the robot balanced |

- **CYD:** place it on the pins with the screen facing out. Plug in or solder its power wires first. Fix the board with a little hot glue on the pins, not on the screen.
- **MPU6050:** use screws or thin, strong tape. Do not use thick, soft foam, because the sensor then moves separately from the robot.
- **Batteries:** use hook-and-loop tape or a strap. [Never glue them](lessons-learned.md#from-lipo-to-18650). Leave them out until step 9.
- **Shelf and four small slots:** these are for TP4056 modules. With 18650 cells you do not need them. If the shelf is in the way, remove it in a CAD program before you print. We do not have a file without the shelf.

### Step 8: Connect and tidy the wires

1. Connect everything as described in the [wiring guide](../hardware/wiring/wiring.md).
2. Keep two separate groups:

| Group | Wires | Route |
|---|---|---|
| **Power and motors** | Batteries, switches, converters, H-bridge, motors | Low and along the back |
| **Signals** | MPU6050, and the four wires from the ESP32-S3 to the H-bridge | High and along the front |

3. Let the two groups cross only where they must, at a right angle.
4. Keep wires away from the edge of the body, so the lid can close.
5. Pull gently on every wire. Nothing should come loose.

### Step 9: Finish

1. Push the wheels onto the outside axles. Support the axle on the other side, so you do not push the motor out of place.
2. Turn both wheels by hand. They must not touch screw heads, legs or wires.
3. Do the [checks before powering on](../hardware/wiring/wiring.md#step-10-check-before-powering-on).
4. With both switches **off**, insert the batteries.
5. Press the lid onto the body. It has a groove that fits over the edge, so it needs no screws.

## 4. Final check

- [ ] All screws are tight, and the legs do not move
- [ ] Both wheels touch a flat table at the same time
- [ ] The wheels turn freely
- [ ] No wire can reach the wheels
- [ ] The MPU6050 is fixed firmly and points the right way
- [ ] The batteries cannot slide
- [ ] You can reach both switches

Next, do the [calibration](calibration.md). Do it again whenever you move the batteries or change the leg position, because the balance changes.

## Troubleshooting

| Problem | Solution |
|---|---|
| The two leg halves do not close | A wire is trapped, or the motor is not fully in its place |
| A motor turns heavily after closing | Loosen the three screws slightly |
| An insert turns or comes out | Heat it and press it in again, or use a new one with a little epoxy |
| The robot slowly sinks | Tighten the link screws |
| The robot drives in a curve | Check that both axles are in line |
| The robot always falls to the same side | Move the batteries slightly the other way, then calibrate again |
| The lid does not close | A wire is on the edge, or the groove needs some sanding |
