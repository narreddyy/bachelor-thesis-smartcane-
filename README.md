# SmartCane+

**A Modular Device for Transforming Traditional Canes into Advanced Mobility Aids for the Elderly**

Bachelor of Science thesis in Electrical Engineering,
**Blekinge Institute of Technology (BTH)**, Karlskrona, Sweden.
Department of Mathematics and Natural Sciences.

📄 **Thesis**: [`thesis.pdf`](thesis.pdf)

| | |
|---|---|
| **Authors** | Narreddy Nishwanth Reddy, Lakshmi Venkata Siva Rama Chakri Thummalapalli |
| **Advisor** | Irina Gertsovich, University Lecturer, Dept. of Mathematics and Natural Sciences, BTH |
| **Scope** | 10 weeks full-time study |

## Overview

Elderly cane users often misplace their cane, and visually impaired users
risk having it taken without noticing. SmartCane+ is a small add-on module
that clips onto an ordinary cane and warns the user's phone when the cane
is left behind.

It deliberately uses **no extra sensors**: just a microcontroller's
Bluetooth Low Energy (BLE) radio and a phone app, to keep it cheap and
simple enough for elderly users to adopt.

## How it works

```
LiPo battery ──► Microcontroller on the cane (BLE) ◄──── Bluetooth ────► Phone app (MIT App Inventor)
                                                                           │
                                     RSSI below threshold ────────────────► 10 s vibration alert
                                     Connection lost      ────────────────► vibration + notification
```

1. The app scans for nearby Bluetooth devices and connects to the cane.
2. It continuously reads the **RSSI** (received signal strength) of the link.
3. When the RSSI crosses a user-set threshold (the cane is moving out of
   range), the phone vibrates for 10 seconds.
4. If the connection drops entirely, the phone vibrates and shows a
   notification.

## Hardware

| Component | Role |
|---|---|
| **Olimex ESP32-C3 DevKit** | Main controller: RISC-V up to 160 MHz, Wi-Fi + BLE, USB-C |
| **Arduino Nano 33 IoT** | Comparison board: SAMD21 Cortex-M0+, Wi-Fi + BLE |
| **Rechargeable LiPo battery** | Powers the module on the cane |

## Software

- **MIT App Inventor** app (Android) with a Bluetooth LE extension: scan,
  connect, live RSSI display, user-adjustable RSSI threshold, vibration and
  notification alerts.
- MIT App Inventor was chosen over **Android Studio** (more effort and skill
  needed) and **Blynk** (subscription cost, no Bluetooth support in Blynk IoT).
- BLE was chosen over RFID (short range, costly active tags), GPS (high
  power, poor indoors) and Wi-Fi positioning (needs infrastructure).

## Experiments

Both microcontrollers were tested with a budget phone (**OPPO A16k**) and a
flagship (**Samsung S22 Ultra**), in an **open** space (no obstructions) and
a **closed** space (indoors, walls and furniture), with 10 trials each.

**Distance at which the alert triggered (RSSI threshold 50):**

| Phone | Setup | Mean (m) | Mean deviation (m) |
|---|---|:---:|:---:|
| OPPO A16k | Open, ESP32-C3 | 0.455 | 0.033 |
| OPPO A16k | Closed, ESP32-C3 | 0.446 | 0.051 |
| OPPO A16k | Open, Nano 33 IoT | 0.301 | 0.029 |
| OPPO A16k | Closed, Nano 33 IoT | 0.345 | 0.081 |
| S22 Ultra | Open, ESP32-C3 | 0.448 | 0.036 |
| S22 Ultra | Closed, ESP32-C3 | 0.449 | 0.051 |
| S22 Ultra | Open, Nano 33 IoT | 0.381 | 0.023 |
| S22 Ultra | Closed, Nano 33 IoT | 0.350 | 0.078 |

**RSSI at 1 m (magnitude, dBm):**

| Phone | Setup | Mean | Mean deviation |
|---|---|:---:|:---:|
| OPPO A16k | Open, ESP32-C3 | 63.2 | 2.88 |
| OPPO A16k | Closed, ESP32-C3 | 63.3 | 2.13 |
| OPPO A16k | Open, Nano 33 IoT | 63.6 | 3.12 |
| OPPO A16k | Closed, Nano 33 IoT | 65.7 | 3.61 |
| S22 Ultra | Open, ESP32-C3 | 62.2 | 3.24 |
| S22 Ultra | Closed, ESP32-C3 | 63.5 | 2.0 |
| S22 Ultra | Open, Nano 33 IoT | 63.6 | 2.84 |
| S22 Ultra | Closed, Nano 33 IoT | 64.0 | 3.0 |

Full per-trial data is in Chapter 7 of the thesis.

## Key findings

- **Closed spaces add variability**: walls and furniture reflect and block
  the signal, so readings scatter more indoors.
- **The phone matters less than expected**: the S22 Ultra was generally a
  little more consistent than the OPPO A16k, but both worked.
- **ESP32-C3 chosen** over the Nano 33 IoT for the final design: it gave
  more consistent RSSI readings and so more reliable proximity detection.

## Limitations

- BLE range is about 10–20 m and shrinks with obstructions and interference.
- Continuous Bluetooth use drains the battery.
- MIT App Inventor apps run on Android only, and alerts do not fire while
  the app is in the background.
- RSSI-only distance estimation is less accurate than ultrasound- or
  UWB-based methods.

## Future work

- 3D-printed case holding the board and battery, with a charging-port opening
- GPS for outdoor tracking; UWB or Wi-Fi for indoor positioning
- Emergency alerts (e.g. the cane has not moved for a long time) and
  obstacle detection
- A native Android Studio app with background monitoring, richer
  notifications and cane battery-level alerts

## Repository contents

| File | Description |
|---|---|
| [`thesis.pdf`](thesis.pdf) | Full thesis report |
| `README.md` | This summary |

## Acknowledgments

Thanks to our advisor, Irina Gertsovich, for her guidance and support
throughout this thesis.
