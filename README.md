# Wallas Remote 4410 Reverse Engineering

> *Note: The `.kvdat` signal analysis, UART protocol decoding, and this documentation were created with AI assistance (Antigravity).*

Reverse-engineered UART serial protocol between the **Wallas control panel / heater** and the **Wallas Remote 4410** module, decoded from KingstVIS logic analyzer captures in [`captures/`](captures/) (primarily [`clean_full_cycle_4mhz.kvdat`](captures/clean_full_cycle_4mhz.kvdat), 4 MHz sample rate, 616 s capture, zero framing errors) and cross-referenced with the web UI screenshots in [`captures/web_ui/`](captures/web_ui/).

## Serial Parameters

| Parameter | Value |
|---|---|
| Baud rate | **115,200** baud (measured ~115,020 baud, ~0.16% RC clock offset) |
| Data format | **8N1** (8 data bits, no parity, 1 stop bit) |
| Polarity | **Standard (non-inverted)** — idle HIGH, start bit LOW |
| Line ending | **CR** (`\r`, `0x0D`) |
| Character encoding | Plain ASCII |

> **Voltage warning:** Measure the idle HIGH voltage on `TXU` and `RXI` with a multimeter before wiring a 3.3 V microcontroller (e.g., ESP32). If the lines run at 5 V, use a level shifter.

## Pinout / Signal Direction

In [`captures/clean_full_cycle_4mhz.kvdat`](captures/clean_full_cycle_4mhz.kvdat):

| Line | Logic Analyzer Ch | Direction | Description |
|---|---|---|---|
| `TXU` | Ch0 | Remote (4410) → Panel/Heater | Commands sent from the remote |
| `RXI` | Ch1 | Panel/Heater → Remote | Command ACKs and periodic status reports |

To replace the 4410 remote with a custom microcontroller:
- **MCU TX** → wire connected to **`TXU`**
- **MCU RX** ← wire connected to **`RXI`**
- **GND** ↔ **GND** (tie directly to logic ground to avoid switching noise)

## Commands (`TXU`: Remote → Panel/Heater)

Plain ASCII commands terminated with CR (`\r`, `0x0D`):

| Command | Hex | Description |
|---|---|---|
| `START\r` | `53 54 41 52 54 0D` | Turn heater ON |
| `STOP\r` | `53 54 4F 50 0D` | Turn heater OFF |
| `TEMP=21\r` | `54 45 4D 50 3D 32 31 0D` | Set target temperature to 21 °C |

## Responses & Status (`RXI`: Panel/Heater → Remote)

### 1. Immediate Command ACK

Sent ~1.2–1.9 ms after each `START\r`, `STOP\r`, or `TEMP=xx\r` command:

```text
AT+WALLAS=0\r
```

Hex: `41 54 2B 57 41 4C 4C 41 53 3D 30 0D`

### 2. Periodic Status Report

Sent every ~20 s (measured ~19.968 s):

```text
AT+WALLAS=<state>,<run_req>,<set_temp>,<ambient_temp>\r
```

| Field | Values Observed | Description |
|---|---|---|
| `<state>` | `1`, `2`, `3`, `4` | Actual heater state: **`1`** = Off, **`2`** = Starting (ignition), **`3`** = Heating (running), **`4`** = Cooling |
| `<run_req>` | `0`, `1` | Requested run state: **`0`** = Stop requested, **`1`** = Start requested (updates immediately after `START\r` / `STOP\r`, before `<state>` catches up) |
| `<set_temp>` | `05`, `21` | Target temperature in °C (2-digit zero-padded) |
| `<ambient_temp>` | `23`, `24` | Ambient / sensor temperature in °C (shifted `24` → `23` in earlier captures as it cooled; stayed `23` across `4` → `1` transition, confirming it is not a checksum) |

> **Handled locally by the 4410 (not on UART):**
> - **Battery voltage:** The supply voltage displayed in the web UI (`12.8V` / `13.0V`) is **not** included in this serial frame; it is measured locally by the 4410 unit from its 12 V power input.
> - **Relays (`RELAY 1`):** Relay state and control are **not** sent over the UART link either; relays are handled locally on the 4410 board.

## Example Exchange (from `captures/clean_full_cycle_4mhz.kvdat`)

```text
  4.539s  TXU (Ch0): STOP\r
  4.541s  RXI (Ch1): AT+WALLAS=0\r            # ACK
 19.125s  RXI (Ch1): AT+WALLAS=3,0,05,24\r    # Heating, stop requested
 35.918s  TXU (Ch0): STOP\r
 35.920s  RXI (Ch1): AT+WALLAS=0\r            # ACK
 39.092s  RXI (Ch1): AT+WALLAS=4,0,05,24\r    # Cooling (every ~19.968 s)
    ...
398.521s  RXI (Ch1): AT+WALLAS=1,0,05,24\r    # Off
408.002s  TXU (Ch0): STOP\r
408.004s  RXI (Ch1): AT+WALLAS=0\r            # ACK
418.489s  RXI (Ch1): AT+WALLAS=1,0,05,24\r    # Off
419.399s  TXU (Ch0): START\r
419.401s  RXI (Ch1): AT+WALLAS=0\r            # ACK
438.458s  RXI (Ch1): AT+WALLAS=1,1,05,24\r    # Still Off, run_req flipped to 1
458.427s  RXI (Ch1): AT+WALLAS=2,1,05,24\r    # Starting (every ~19.968 s)
    ...
598.203s  RXI (Ch1): AT+WALLAS=3,1,05,24\r    # Heating
612.548s  TXU (Ch0): TEMP=21\r
612.550s  RXI (Ch1): AT+WALLAS=0\r            # ACK
```

## Open / Unverified Items

- **Single-digit setpoint command:** Verify whether temperatures below 10 °C are sent zero-padded (`TEMP=05\r`) or unpadded (`TEMP=5\r`).
- **Negative / single-digit ambient temperatures:** Format not yet observed. When writing a parser, split on `,` and parse integers dynamically rather than relying on fixed character offsets.
- **Additional modes & faults:** Error/fault codes, manual power or ventilation mode (if supported by the heater/panel), and any NACK/error responses to `AT+WALLAS=`.

## Capture Notes (Earlier `.kvdat` Files)

Besides [`clean_full_cycle_4mhz.kvdat`](captures/clean_full_cycle_4mhz.kvdat), `captures/legacy_noisy_100mhz/` contains eight earlier captures kept locally in chronological order for reference (excluded from Git via `.gitignore` because several files are 110–223 MB, ~868 MB total, exceeding GitHub's 100 MB per-file limit):

- `01_powering_on.kvdat` (off / powering on)
- `02_starting_05c.kvdat` (starting at 5 °C)
- `03_heating_05c.kvdat` (heating at 5 °C)
- `04_heating_21c.kvdat` (heating at 21 °C)
- `05_cooling_part1.kvdat` (cooling, part 1 — contains the noisy Ch0 command)
- `06_cooling_part2.kvdat` (cooling, part 2)
- `07_cooling_part3.kvdat` (cooling, part 3)
- `08_cooling_to_off.kvdat` (cooling transitioning to off — noise halved after load shut down)

These captures initially revealed the `AT+WALLAS=` frames as well as the `21` °C setpoint and the `24` → `23` °C ambient temperature drop, but suffered from two issues that prevented clean single-burst decoding:

- **Common-mode switching noise / grounding:** Heavy 20 kHz (50 µs period) switching noise with ~300 kHz ringing modulated at 100 Hz (rectified 50 Hz mains) appeared nearly identically on both Ch0 and Ch1 due to a poor/floating ground reference (likely from an AC-to-DC switching supply). This punched ~20–25 µs dropouts right through the UART bits and made the signals appear inverted / idle-LOW relative to the analyzer threshold. (In `08_cooling_to_off.kvdat`, the noise roughly halved once the heater load/blower shut down, making those bursts easier to read.)
- **Excessive sample rate & file size:** Recording at 100 MHz turned that continuous noise into ~220k edges/second per channel, inflating 10–100 s captures to ~21–223 MB each and leaving single-burst frames (including the ~450 µs Ch0 command in `05_cooling_part1.kvdat`) corrupted or ambiguous.

By contrast, [`clean_full_cycle_4mhz.kvdat`](captures/clean_full_cycle_4mhz.kvdat) used a proper logic ground and a 4 MHz sample rate, shrinking a 616 s (10+ minute) capture down to ~25 KB with clean, standard non-inverted 115,200 8N1 UART and zero framing errors (aside from minor 0.25–0.75 µs EMI spikes around `128 s`, `286 s`, and `401 s`).

