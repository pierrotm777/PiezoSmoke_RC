# PiezoSmoke RC — V7.6b

An ATtiny85-based controller for an ultrasonic piezo mist generator in RC model boats and aircraft. The mist output varies with the receiver's PWM signal. Three optional RGB LEDs illuminate the mist.

The firmware includes a single-wire serial configuration console, EEPROM storage, RC endpoint calibration and automatic shutdown on loss of the RC signal.

## 1. Hardware and firmware

- ATtiny85, **internal 8 MHz clock**, 5 V logic.
- AO3400 MOSFET and a suitable piezo autotransformer/driver circuit.
- Three optional addressable RGB LEDs (NeoPixel-compatible).
- Local `SoftSerialLight` serial driver, derived from RC Navy SoftSerial.
- Arduino libraries: FastPwmPin, elapsedMillis, RC Navy Rcul, TinyPinChange, SoftRcPulseIn, Adafruit NeoPixel and EEPROM.

Open the complete V7.6b sketch folder in Arduino IDE. Keep `Console_Cmd.ino`, `SoftSerialLight.cpp` and `SoftSerialLight.h` alongside the main sketch. Select ATtiny85 with the internal 8 MHz clock; configure the clock fuses accordingly before uploading the firmware.

### Pin assignment

| Function | Arduino pin | ATtiny85 port | Physical pin (DIP-8) |
| --- | ---: | --- | ---: |
| RC signal / single-wire TTL console | 2 | PB2 | 7 |
| Piezo MOSFET control | 1 | PB1 | 6 |
| Calibration jumper (active LOW) | 3 | PB3 | 2 |
| Status LED | 0 | PB0 | 5 |
| RGB LED data | 4 | PB4 | 3 |
| VCC | — | — | 8 |
| GND | — | — | 4 |

The jumper selects **RC calibration at power-up**, not BOAT or PLANE mode. The operating mode is stored in EEPROM.

## 2. Connecting the serial console

The RC input is shared with the single-wire console. They must not be used simultaneously.

Use a 5 V TTL FTDI adapter and the project's single-wire diode interface (1N4148, 1 kΩ series resistor and 10 kΩ pull-up). Do not directly join the FTDI push-pull TX output and the ATtiny85 signal pin.

| Single-wire adapter connection | Module |
| --- | --- |
| TX/RX signal | RC signal, PB2 (physical pin 7) |
| GND | GND |
| 5 V logic supply | 5 V, using a single power source |

**Disconnect the RC receiver before connecting the serial adapter.** Do not connect two independent 5 V supplies together or power the piezo driver from the FTDI adapter. Keep the piezo power stage disconnected during configuration and initial tests.

### Terminal settings

Use a serial terminal such as Arduino Serial Monitor with the following settings:

| Setting | Value |
| --- | --- |
| Baud rate | **19200** |
| Data bits | 8 |
| Parity | None |
| Stop bits | 1 |
| Line ending | **CRLF** (Both NL & CR) |
| Flow control | None |

Send each command separately and wait for its response before sending the next one.

## 3. Opening the console

1. Leave the calibration jumper **open**.
2. Connect the single-wire FTDI interface and open the serial terminal.
3. Switch on or reset the ATtiny85.
4. Within the first **5 seconds**, send an empty line by pressing Enter. The terminal must send both CR and LF, in that order.
5. The firmware version and help menu appear:

```text
PiezoSmoke_RC_V7.6b
H Help
? Show
M 1B/2P
I Idle%
P Max%
R RGB 0/1
L Light 0-150
C 0Br/1Or/2Wh/3Cy
S Save
D Default
X Exit
```

If no empty CRLF is received during the initial 5-second window, the firmware automatically releases the serial pin and starts normal RC operation.

Once opened, the console remains active until you send `X` or until approximately 60 seconds pass without a complete command. The piezo remains disabled while the console is active.

After exiting, stop sending serial data. Switch off the module, disconnect the FTDI adapter and reconnect the RC receiver before normal operation.

## 4. Available commands

Commands consist of a letter followed, where required, by a decimal value. For example, type `M 1` and press Enter. Command letters are case-insensitive.

| Command | Allowed value | Factory default | Description |
| --- | --- | --- | --- |
| `H` | — | — | Display firmware version and help |
| `?` | — | — | Display current settings and calibrated RC endpoints |
| `M 1` | 1 | 1 | Select BOAT mode (forward/reverse around neutral) |
| `M 2` | 2 | — | Select PLANE mode (linear throttle) |
| `I 25` | 0–30 | 30 | BOAT idle burst power, in percent |
| `P 85` | 0–100 | 100 | Maximum burst power, in percent |
| `R 1` | 0 or 1 | 1 | Disable/enable RGB LEDs |
| `L 100` | 0–150 | 150 | RGB brightness |
| `C 1` | 0–3 | 3 | RGB color selection |
| `S` | — | — | Save the current configuration to EEPROM |
| `D` | — | — | Restore all factory defaults in RAM |
| `X` | — | — | Exit the console and apply the current RAM settings |

The idle power must be less than or equal to maximum power. For example, if you want to set maximum power to 20%, reduce idle power to 20% or less first.

`I` and `P` control the duty cycle of the mist bursts, not the high-frequency MOSFET duty cycle or the output voltage.

### RGB colors

| Value | Command | Color |
| ---: | --- | --- |
| 0 | `C 0` | Orange-brown |
| 1 | `C 1` | Orange |
| 2 | `C 2` | White |
| 3 | `C 3` | Cycle through all three colors every 2 seconds |

The RGB commands are only available if `USE_RGB` is enabled in the firmware.

### Console responses

- `OK`: the command was accepted.
- `ERR`: an invalid command or out-of-range value was rejected.
- `RUN`: the console is closing and normal operating mode will start.

## 5. Example console session

The following example configures a boat with 25% idle power, 85% maximum power and orange illumination at brightness 100. The `>` markers identify commands typed by the user; do not type the markers themselves. Each command ends with CRLF.

```text
> M 1
OK
> I 25
OK
> P 85
OK
> R 1
OK
> L 100
OK
> C 1
OK
> ?
M 1 Boat
I 25 Idle power (%)
P 85 Max power (%)
R 1 RGB ON
L 100 Brightness
C 1 Orange
-- Read only --
F 100 kHz Freq
B 20 ms Burst
Z +/-50 us Deadband
T 5 s Stop delay
  1000 RC min (us)
  2000 RC max (us)
> S
OK
> X
RUN
```

The example shows the default RC endpoints. After calibration, the last two lines display the actual stored endpoints.

To configure an aircraft instead, use `M 2`, adjust `P` as required, save with `S` and exit with `X`.

### Saving and restoring settings

Configuration changes take effect in RAM immediately, but the piezo only runs after exiting the console.

- `S` commits the current settings to EEPROM, so they survive a power cycle.
- `X` exits without automatically saving.
- `D` restores all factory default values in RAM, **including RC endpoints**. Send `S` afterward if you want to make those defaults permanent.
- A successful hardware RC calibration saves the configuration automatically.

V7.6b uses the same 16-byte EEPROM structure as V7.6. Settings from V7.5 and earlier use a different structure and are not migrated; factory defaults are loaded instead. The EEPROM record is validated with a version marker and CRC8.

## 6. BOAT and PLANE operating modes

| Stick position | BOAT (`M 1`) | PLANE (`M 2`) |
| --- | --- | --- |
| Calibrated minimum | Maximum configured power | OFF |
| 1500 µs (nominal center) | Idle, then OFF after 5 seconds | Intermediate power |
| Calibrated maximum | Maximum configured power | Maximum configured power |

In BOAT mode, the neutral deadband is ±50 µs around 1500 µs. After returning to neutral from an active position, mist output continues at idle power for 5 seconds, then stops. If the controller is already stopped at neutral, it stays off.

In PLANE mode, power varies proportionally between the calibrated minimum and maximum. The BOAT idle setting and neutral stop delay do not apply.

## 7. RC endpoint calibration

The calibration jumper replaces the old hardware mode selector. The receiver must be connected and the serial adapter disconnected.

1. Switch off the module.
2. Close the calibration jumper (PB3 to GND).
3. Switch on the transmitter, receiver and module.
4. The status LED flashes and the piezo remains disabled. The serial console is bypassed.
5. Move the throttle stick to both extremes, holding it briefly at each position.
6. Return the stick to neutral in BOAT mode or minimum in PLANE mode.
7. Open the jumper. If both endpoints are valid and the RC signal is still present, calibration is saved automatically to EEPROM, then normal operation resumes.

Calibration does not overwrite existing endpoints if either endpoint is missing, outside the permitted ranges, or if the last valid pulse was received more than 100 ms before the jumper was opened.

The permitted learned minimum is 900–1300 µs, and the maximum is 1700–2100 µs. The center in BOAT mode remains fixed at 1500 µs.

For example, the following endpoints are shown in the console after a successful calibration:

```text
  1032 RC min (us)
  1968 RC max (us)
```

| Parameter | Example value |
| --- | --- |
| Learned control range | 1032–1968 µs |
| Signal acceptance range (±20 µs margin) | 1012–1988 µs |
| Nominal BOAT center | 1500 µs |

A pulse within the 20 µs margin is clamped to the calibrated endpoint. A pulse outside the accepted range stops the piezo. If no valid RC pulse is received for 100 ms, failsafe also stops the piezo.

Check the saved endpoints with `?` during a later console session. A noisy RC signal may affect the measured extremes; recalibrate using a stable signal if required.

## 8. Advanced test settings

For electrical safety, the frequency, burst period, neutral deadband and stop delay are **read-only in the standard firmware**.

They are only editable if the firmware is explicitly rebuilt with `CONSOLE_TEST_MODE` set to `1`. The table below describes the experimental commands; they are not recommended for routine configuration.

| Command | Setting | Default | Firmware test range |
| --- | --- | ---: | --- |
| `F 100` | Piezo frequency | 100 kHz | 90–110 kHz |
| `B 20` | Burst period | 20 ms | 10–50 ms |
| `Z 50` | Neutral deadband half-width | 50 µs | 20–150 µs |
| `T 5` | BOAT neutral stop delay | 5 s | 0–30 s |

The high-frequency MOSFET duty cycle remains fixed at 30%. The permitted software ranges are not a guarantee of safe electrical operation. Experimental settings must only be evaluated on a supervised bench with appropriate voltage/current measurements, temperature monitoring and sufficient water supply.

The standard firmware forces the compile-time settings for these four parameters, even if an experimental configuration was previously saved in EEPROM.

## 9. Troubleshooting

| Symptom | Check |
| --- | --- |
| No console response | Jumper open, receiver disconnected, TTL interface connected, 19200 baud, empty CRLF sent within 5 seconds |
| Garbled text | ATtiny85 clock actually configured for 8 MHz; 19200 baud, 8N1, common ground |
| `ERR` when changing a value | Check the allowed range, especially idle power ≤ maximum power; test-only commands are locked in the standard build |
| Settings lost after power-off | Send `S` and confirm `OK` before exiting |
| Calibrated endpoints unchanged | Repeat calibration with a stable RC signal, move to both extremes and open the jumper while valid pulses are still being received |
| Mist stops outside calibrated endpoints | Check the actual receiver pulse widths and the ±20 µs acceptance margin; recalibrate if necessary |

**V7.6b build status:** approximately 91% Flash usage on the ATtiny85 in the reported Arduino IDE compilation. Hardware validation of SoftSerialLight communication and the calibration procedure is still required.
