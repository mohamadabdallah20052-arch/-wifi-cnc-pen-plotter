---
name: hardware-test-checklist
description: "Step-by-step bring-up and test of the real Wi-Fi CNC pen plotter hardware (PIC16F876A + Wemos D1 Mini + 2x A4988 + SG90 + LCD1602/PCF8574). Use when Mohamad builds, powers, debugs or tests the real board or PCB, sets A4988 Vref, calibrates steps/mm or pen, or records test results for the report."
---

# Hardware test checklist - Wi-Fi CNC pen plotter

Guide Mohamad through bringing up the **real** board one stage at a time.
Never skip ahead: each stage must pass before the next one is powered.

## How to work
- Reply in **Arabic script, Lebanese dialect**; part names, pins, commands and code stay in English.
- **Keep the A4988.** Never suggest another driver.
- Give **one stage at a time**: what to connect, what to measure, the expected value, then wait for his result.
- Ask for real numbers (volts, ohms, mm). Never mark a step as passed without his measurement.
- If he says "5alas", "abel ma tkamel" or anything like stop, stop and wait.
- When a test fails, go to the matching row in "Troubleshooting" before guessing.
- At the end of each session, add the results to `docs/test-log.md` in the repo (create it if missing) using the table format at the bottom, and say what is still untested.

## Reference values (from the firmware)
| Item | Value |
|---|---|
| Crystal | 20 MHz (HS) |
| UART | 115200 8N1, PIC replies `ok` after every line, prints `PIC plotter ready` at boot |
| STEPS_PER_MM | 80 |
| Feeds | DEFAULT 1500, MAX 3000, HOME 600 mm/min |
| Servo | PEN_UP_US 1000, PEN_DOWN_US 1500, 20 ms period on RC2 |
| LCD | PCF8574 at 0x27 (A0-A2 to +5V), soft I2C on RB1 (SCL) / RB2 (SDA), 4.7k pull-ups |
| Wi-Fi | AP `CNC-Plotter` / `12345678`, page http://192.168.4.1 |

### PIC pin map
RC0/RC1 X_STEP/X_DIR, RC3/RC4 Y_STEP/Y_DIR, RC5 ENABLE (0 = on), RC2 servo,
RC6/RC7 TX/RX, RB0 E-STOP, RB1/RB2 SCL/SDA, RA0/RA1/RA2 X_LIMIT/Y_LIMIT/START-PAUSE (active low, 10k pull-ups).

## Safety rules (repeat them when relevant)
- **Never connect or disconnect a stepper motor while VMOT is powered**: it kills the A4988.
- Put a **100 uF (or more) electrolytic** across VMOT/GND close to each A4988.
- Check polarity of 12 V before every first power-up.
- Keep the E-STOP within reach from stage 7 onward.

---

## Stage 0 - Board check with NO power and NO chips
1. Look at the PCB under light: solder bridges, broken tracks, cold joints.
2. Multimeter continuity: +12V to GND, +5V to GND -> must **not** beep (check ohms too).
3. Check every PIC socket pin against the pin map above (beep test from socket to header/part).
4. Check the A4988 sockets: VMOT to +12V, VDD to +5V, both GND pins to GND.
5. **Real A4988 module: RST must be tied to SLP** (or RST to VDD). In Proteus these pins are not modelled, so the schematic can look fine while the real driver stays asleep.
6. MS1, MS2, MS3: decide the microstep mode and note it. All LOW = full step. STEPS_PER_MM 80 assumes the mode used when it was chosen; it will be re-calibrated in stage 9.

Pass: no shorts, all pins match.

## Stage 1 - Power rails (chips still out)
1. Connect 12 V. Measure +12V rail and +5V rail.
2. Expected: 12 V +-0.5, 5 V between 4.8 and 5.2 V.
3. Check the 5 V regulator is not hot after 1 minute.

Pass: both rails correct, nothing hot.

## Stage 2 - PIC alone
1. Power off. Insert the PIC (programmed with the latest `cnc_pic.X.production.hex`). Drivers, Wemos and servo still out.
2. Power on. MCLR pin = ~5 V.
3. Connect a USB-TTL adapter (5 V logic or with care) to RC6 (PIC TX) at 115200: expect `PIC plotter ready`.
4. Send `M114` -> expect `X:.. Y:..` and `ok`.

Pass: boot message and `ok` received.

## Stage 3 - LCD
1. Connect the LCD + PCF8574 module.
2. Turn the contrast pot until text appears.
3. Line 2 shows position and pen state (it updates every 8 lines, so it can lag).

Pass: readable text.

## Stage 4 - Buttons and limit switches
1. Press START-PAUSE (RA2): LCD/serial should react (pause toggles).
2. Press each limit switch and measure the pin: 5 V released, ~0 V pressed.
3. E-STOP (RB0): send a slow move, press E-STOP, motion stops until MCLR reset.

Pass: every input reads correctly.

## Stage 5 - A4988 Vref (motors NOT connected)
1. Read the sense resistors on the module (R050 = 0.05, R068 = 0.068, R100 = 0.1 ohm).
2. Formula: `Vref = I_max x 8 x R_sense`. Use about **70 % of the motor rated current**.
   - Example: motor 1.0 A, R100 -> I = 0.7 A -> Vref = 0.7 x 8 x 0.1 = 0.56 V.
3. Measure between the pot wiper (or Vref pin) and GND with VMOT and VDD on; turn slowly with a plastic screwdriver.
4. Write down the value for each driver.

Pass: both drivers at the calculated Vref.

## Stage 6 - Find motor coil pairs
1. Power off. Measure resistance between motor wires: pairs show a few ohms, non-pairs show open.
2. One pair -> 1A/1B, the other -> 2A/2B.

Pass: pairs identified and wired.

## Stage 7 - Motors (one axis at a time)
1. Power off, connect X motor only. Power on.
2. Send `M17`, then `G91`, `G1 X10 F600`. Motor should turn smoothly.
3. Wrong direction -> set `INVERT_X 1` (or swap one coil pair) and rebuild.
4. Buzzing without turning -> one coil pair reversed or not a pair; recheck stage 6.
5. After 2 minutes, driver heatsink should be warm, not too hot to touch. Too hot -> lower Vref.
6. Repeat for Y.

Pass: both axes move in the right direction, no missed steps at F1500.

## Stage 8 - Servo (pen)
1. Connect SG90. Send `M5` (up) and `M3` (down).
2. Adjust PEN_UP_US / PEN_DOWN_US so the pen just touches the paper when down.
3. If the PIC resets when the servo moves (brown-out, BOREN=ON), add **470 uF** across the servo supply and keep its wires short.

Pass: clean up/down, no resets.

## Stage 9 - Homing and calibration
1. Hand near E-STOP. Send `G28`: each axis moves toward its switch at HOME_FEED and stops.
2. Draw a 100 mm line: `G90`, `M3`, `G1 X100 F1000`, `M5`. Measure it with a ruler.
3. New value: `STEPS_PER_MM = 80 x 100 / measured_mm`. Rebuild, repeat until error < 0.5 mm.
4. Same for Y.

Pass: 100 mm lines within 0.5 mm.

## Stage 10 - Wemos and Wi-Fi
1. **Unplug the Wemos TX -> PIC RX wire** while uploading `cnc_wemos.ino` (board: LOLIN(WEMOS) D1 R2 & mini). Plug it back after.
2. Phone: join `CNC-Plotter` / `12345678`, open http://192.168.4.1.
3. Open http://192.168.4.1/status -> JSON. Manual section: jog, pen, home.
4. If the PIC never answers the Wemos: see "Wemos -> PIC RX level" below.

Pass: page works, manual jog moves the machine.

## Stage 11 - Full job
1. Draw a 50 x 50 mm square, then a short word, then an image (Outline and Shading).
2. Time each job and compare with the page's time estimate.
3. Test Pause, STOP and E-STOP during a job.

Pass: drawings correct and repeatable.

---

## Troubleshooting
| Symptom | Check first |
|---|---|
| No `PIC plotter ready` | 5 V on VDD, MCLR high, crystal 20 MHz + 2 caps (15-22 pF), right hex, config HS |
| Garbage on serial | Baud 115200, crystal really 20 MHz |
| Limit switch always "pressed" | Pull-up missing; RA pins must be digital (ADCON1 = 0x06/0x07 in firmware) |
| LCD blank / blocks only | Contrast pot, address 0x27, 4.7k pull-ups on RB1/RB2 |
| Motor buzzes, no turn | Coil pairs, Vref too low, RST/SLP not tied |
| Motor turns but misses steps | Feed too high, Vref too low, mechanical binding |
| Driver very hot | Vref too high, no heatsink |
| PIC resets on servo move | Servo supply cap (470 uF), separate 5 V for servo if needed |
| **Wemos -> PIC RX level** | Wemos TX is 3.3 V. PIC RC7 (USART RX) is a Schmitt-trigger input; its datasheet VIH is 0.8 x VDD = 4.0 V at 5 V, so 3.3 V is not guaranteed. If frames are lost, add a small level shifter (e.g. BSS138 module or NPN/2N7000 stage). PIC TX -> Wemos RX already goes through the R7 1k / R8 2k divider. |
| Page loads but jobs stall | `/status` `timeouts` count; check `ok` replies on the PIC TX line |

## Test log format (`docs/test-log.md`)
```
## YYYY-MM-DD - Stage N: <name>
| Test | Expected | Measured | Result |
|---|---|---|---|
| +5V rail | 4.8-5.2 V | 5.03 V | PASS |
Notes: ...
Still untested: ...
```
Only write measurements Mohamad gave. These results feed the "Testing and results" chapter of the report.
