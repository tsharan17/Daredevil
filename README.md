<div align="center">

<img src="docs/images/banner.svg" alt="Daredevil" width="100%">

# Daredevil

## ***"Feel what your eyes cannot see"***

**A standalone wearable that turns distance into vibration, on the side where the obstacle is.**<br>
Three ultrasonic sensors, three motors, one ESP32. No screen, no sound, no training.

[![license: MIT](https://img.shields.io/badge/license-MIT-blue)](LICENSE)
![platform: ESP32](https://img.shields.io/badge/platform-ESP32-e7352c?logo=espressif&logoColor=white)
![sensing: 3 x ultrasonic](https://img.shields.io/badge/sensing-3%20x%20ultrasonic-1f6feb)
![range: alerts under 120 cm](https://img.shields.io/badge/range-alerts%20under%20120%20cm-orange)
![simulation: MATLAB and Simulink](https://img.shields.io/badge/simulation-MATLAB%20and%20Simulink-e16737)
![awards: 1st, 2nd and 3rd prizes](https://img.shields.io/badge/awards-1st%2C%202nd%20and%203rd%20prizes-d4a017)

**[Design thinking](#design-thinking)** · **[How it works](#how-it-works)** · **[Run it yourself](#run-it-yourself)**

<table>
  <tr>
    <td align="center" width="25%"><h3>📡 Sense</h3><sub>Three directions, one after another</sub></td>
    <td align="center" width="25%"><h3>🧭 Map</h3><sub>Each sensor drives the motor on the same side</sub></td>
    <td align="center" width="25%"><h3>📳 Pulse</h3><sub>Closer means faster, then constant</sub></td>
    <td align="center" width="25%"><h3>🔋 Wear</h3><sub>Battery powered and fully standalone</sub></td>
  </tr>
</table>

> **The innovation is not the sensor.** It is turning distance into something the body understands without thinking.

</div>

---

## Contents

[Achievements](#achievements) · [The problem](#the-problem) · [Design thinking](#design-thinking) · [How it works](#how-it-works) · [Wiring](#wiring) · [Run it yourself](#run-it-yourself) · [Repository map](#repository-map) · [What is and is not verified](#what-is-and-is-not-verified) · [Where it could help](#where-it-could-help) · [What is next](#what-is-next) · [Team](#team) · [Tech stack](#tech-stack) · [Licence](#licence)

## Achievements

🥇 **1st prize**, National Science Day Expo, VNR VJIET (2026), for innovation, business model and SDG alignment<br>
🥈 **2nd prize**, Project Expo at Emerge, VNR VJIET (2026), for the upgraded wearable<br>
🥉 **3rd prize**, Innovathon 24-hour hardware hackathon, VNR VJIET (2026)

## The problem

> [!IMPORTANT]
> People notice little outside their field of view, and threats often come from there. Displays and beeps
> ask for attention at the moment you have least to spare.

**The question behind the design:** how can distance become an instinct?

## Design thinking

| Principle | What it means here |
|---|---|
| 🧭 **Direction maps to the body** | The left sensor drives the left motor. Nothing to decode |
| 📳 **A simple language of touch** | Nearer is more urgent; nothing nearby is silence |
| 🧠 **Low mental load** | No screens, no numbers, no constant alerts |

| Challenge | Decision |
|---|---|
| Blind zones | Sensors facing three directions |
| Overload | Touch instead of sight or sound |
| GPIO pins cannot drive motors | ULN2003 driver stage |
| Portability | Battery, charger and boost converter |
| Room to grow | ESP32, with wireless and spare processing |

## How it works

```mermaid
flowchart LR
    S1([Front sensor]) --> E
    S2([Left sensor]) --> E
    S3([Right sensor]) --> E
    E[ESP32<br/>average of 2 readings,<br/>ignore changes under 5 cm] --> Z{Distance}
    Z -->|120 cm or more| O([Silent])
    Z -->|under 120 cm| P([Pulsing])
    Z -->|25 cm or less| C([Constant])
    P --> U[ULN2003] --> M([Motor on<br/>the same side])
    C --> U
```

| Distance | Vibration |
|---|---|
| 120 cm or more | None |
| 80 to 120 cm | Slow pulse, toggles about every 800 ms |
| 50 to 80 cm | Medium pulse, about every 400 ms |
| 25 to 50 cm | Fast pulse, about every 150 ms |
| 25 cm or less | Constant |

Urgency is carried by **pulse speed**, not by motor strength. Pulse timing is approximate because reading the sensors takes time in the same loop.

## Wiring

| Direction | Trigger | Echo | Motor (through the ULN2003) |
|---|---|---|---|
| Front | GPIO 5 | GPIO 18 | GPIO 25 → IN1 |
| Left | GPIO 17 | GPIO 16 | GPIO 26 → IN2 |
| Right | GPIO 4 | GPIO 2 | GPIO 27 → IN3 |

**Power:** battery → charging module → boost converter → 5 V rail for the sensors, motors and ESP32 VIN. **All grounds must be connected together.**

The complete tables are in **[firmware/pin_connections.md](firmware/pin_connections.md)**.

> [!WARNING]
> Ultrasonic modules powered from 5 V can output 5 V on ECHO, and ESP32 pins are rated for 3.3 V. Use a voltage divider or a 3.3 V module.

> [!NOTE]
> Channel 1 is the **front** in the firmware, while the wiring guide calls its motor *rear*. It is the same channel: mount it to face
> the direction you want covered. The guide also lists direction LEDs on GPIO 21, 22 and 23, which the current firmware does not drive.

## Run it yourself

1. Wire the circuit.
2. Open `firmware/daredevil_esp32_code/daredevil_esp32_code.ino` in the Arduino IDE. No extra libraries are needed.
3. Select **ESP32 Dev Module** and upload.
4. Open the Serial Monitor at **115200** to see `F: L: R:` distances in centimetres.
5. Move a hand toward each sensor and feel the pulse speed up.

**Simulation:** run `simulations/daredevil_matlab.m` in MATLAB for six figures (haptic output, field of view, noise filtering, reaction
time, battery life and a radar view), or open `simulations/daredevil_simulink.slx`.

## Repository map

| Path | What is in it |
|---|---|
| `firmware/daredevil_esp32_code/` | ESP32 firmware |
| `firmware/pin_connections.md` | Wiring tables |
| `simulations/daredevil_matlab.m` | Presentation figures |
| `simulations/daredevil_simulink.slx` | Simulink model |

## What is and is not verified

| Piece | Status |
|---|---|
| Firmware | Implements everything in the tables above |
| Battery life | The simulation draws an assumed 4 to 5 hour curve; not measured |
| Rain, dust and fog | Illustrated with synthetic noise only. The MATLAB median filter is not in the firmware |
| Coverage | Three directions, not a full circle |
| User trials | None documented here |

> [!CAUTION]
> A prototype. Do not rely on it as your only means of avoiding obstacles.

## Where it could help

Assistive navigation · blind-zone awareness in defence · robot collision avoidance · industrial safety · navigation research

## What is next

- [ ] Detect approaching objects from the change in distance
- [ ] Motion sensor (IMU)
- [ ] Wireless telemetry
- [ ] LiDAR for finer distance
- [ ] Threat classification and adaptive behaviour

## Team

**T. Sharan, Anshul Bohini, Nithya Hasini, Advaitya Vora**: a bunch of engineers at Team Ketos.

## Tech stack

ESP32 · Arduino C++ · Ultrasonic sensors · ULN2003 · MATLAB · Simulink

## Licence

[MIT](LICENSE).
