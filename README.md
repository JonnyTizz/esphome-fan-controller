# ESPHome 3-Fan Speed Controller

Control up to three 12 V PWM fans at **three fixed speed levels** — Low, Medium and High — using a single push button on the device **and/or** a Home Assistant dashboard. No temperature sensor, no PID, no thermostat. Just pick a speed.

This is a simplified, speed-level fork of the original temperature/PID controller (see [Credits](#credits)). If instead you want a fan that automatically tracks a temperature target, use the original project.

## What it does

- **Three speed levels**: Low, Medium and High, defaulting to **25% / 65% / 100%** PWM. The level percentages are adjustable live from Home Assistant (so you can settle the "65% or 75%?" question with a slider, no re-flash needed).
- **One physical button** on the device:
  - **Short press** — turn on, then step **up** through the levels: `Low → Medium → High → Low → …`
  - **Long press (hold ≥ 1 s)** — turn **off**.
- **Home Assistant dashboard** control:
  - Tap **Off / Low / Medium / High** buttons, or use the dropdown.
  - A **gauge** and **history graph** of the current fan speed (%).
  - Optional **RPM graph** per fan (real tachometer feedback).
  - Sliders to tune what Low/Medium/High mean.
- **Remembers its state** across reboots (a power blip or the nightly auto-restart won't leave your fans off).
- Runs standalone on the ESP32 — the button keeps working even if Wi‑Fi/Home Assistant is down.

## How the control logic works

There is a single source of truth — a stored speed **level** (`0 = Off, 1 = Low, 2 = Medium, 3 = High`). The button, the Home Assistant dropdown, and the boot-time restore all just change that number and re-run one small script that:

1. drives the shared PWM output to the matching percentage,
2. publishes the percentage to a sensor (for the gauge + graph), and
3. syncs the Home Assistant dropdown so the dashboard always matches the button.

Because everything funnels through that one level, the physical button and the dashboard never fight each other or drift out of sync.

## Parts

| Part | Notes | Approx cost |
| --- | --- | --- |
| **ESP32** (NodeMCU‑32S or similar) | Any ESP32 dev board works | $1.50–$6 |
| **12 V 4‑pin PWM fans ×3** | Must be 4‑pin (PWM). 3‑pin fans are on/off only. Corsair/Noctua stop cleanly at 0%. | $8–$15 each |
| **12 V power adapter** | Size for your fans (e.g. 1–2 A). | $7 |
| **12 V DC female jack** | Screw-terminal barrel jack. | $1 |
| **LM2596 buck converter** | Steps 12 V down to 3.3 V for the ESP32. | ~$1 |
| **Momentary push button** | Any normally-open tactile/arcade button. | ~$1 |
| **Jumper wires** | To connect everything. | ~$1 |

You'll also need a **multimeter** to set the buck converter output, and optionally soldering gear / a 3D-printed case to go beyond a prototype.

> **Choosing fans:** use 4‑pin PWM fans. We drive them from the PWM pin and expect them to stop at 0%. Corsair and Noctua behave as expected. If yours keeps spinning at 0%, you can switch it with a MOSFET ([instructions](https://github.com/patrickcollins12/esphome-fan-controller/issues/17#issuecomment-1557136383)).

## Wiring

![wiring diagram](images/wiring-diagram.png)

*(Editable source: [`images/wiring-diagram.svg`](images/wiring-diagram.svg))*

### Logic / control wiring (ESP32)

| ESP32 pin | Connect to | Notes |
| --- | --- | --- |
| `GPIO13` | **PWM** pin of Fan 1 **+** Fan 2 **+** Fan 3 (all in parallel) | One PWM signal drives all three fans |
| `GPIO14` | One leg of the **push button**; the other leg → `GND` | Uses the ESP32 internal pull-up |
| `GPIO25` | **Tach** pin of Fan 1 | *Optional* RPM feedback |
| `GPIO26` | **Tach** pin of Fan 2 | *Optional* RPM feedback |
| `GPIO27` | **Tach** pin of Fan 3 | *Optional* RPM feedback |
| `3V3` | Buck converter **OUT+** (set to 3.3 V) | Powers the ESP32 |
| `GND` | Common ground (see below) | **Must** be joined to the 12 V ground |

### Power wiring (12 V)

| 12 V supply | Connect to |
| --- | --- |
| **+12 V** | Buck **IN+**, and the **+12 V** pin of all three fans |
| **GND (−)** | Buck **IN−**, ESP32 `GND`, the **GND** pin of all three fans, and one leg of the button |

### Standard 4-pin PC fan pinout

| Fan pin | Function | Typical wire colour |
| --- | --- | --- |
| 1 | GND | black |
| 2 | +12 V | yellow |
| 3 | Tach / sense | green |
| 4 | PWM / control | blue |

### Important notes

- ⚠️ **Join all grounds together** (12 V supply −, buck −, ESP32 GND, fan GND, button). If the 3.3 V and 12 V grounds aren't connected, the fans will keep spinning. This is the #1 build mistake.
- Set the buck converter output to **exactly 3.3 V** with a screwdriver **before** connecting the ESP32 — measure it with a multimeter.
- The **tach** wires are optional. They only give you RPM feedback and let you spot a stalled fan; the controller works fine without them.
- Prefer not to use a buck converter? Use two supplies instead: a 3.3 V (or 5 V into `VIN`) supply for the ESP32 and a 12 V supply for the fans — but still join their grounds.

## Install the firmware

### 1. Get this repo
```bash
git clone https://github.com/jonnytizz/esphome-fan-controller.git
cd esphome-fan-controller
```

### 2. Set your Wi‑Fi details
```bash
mv secrets-sample.yaml secrets.yaml
```
Edit `secrets.yaml` with your Wi‑Fi SSID and password. (`.gitignore` keeps it out of git.)

### 3. Check the pins
Open `console-fan.yaml` and confirm the GPIO pins match how you wired things (PWM, button, tach). Change `friendly_name` / `name` if you like.

### 4. Flash it
[Install ESPHome](https://esphome.io/guides/installing_esphome.html), then:
```bash
esphome run console-fan.yaml
```
After the first USB flash you can update over Wi‑Fi (OTA).

## Set up the Home Assistant dashboard

The device is auto-discovered by Home Assistant once it's on Wi‑Fi — add it from **Settings → Devices & Services**.

For the dashboard shown above, copy the contents of [`lovelace-dashboard.yaml`](lovelace-dashboard.yaml) into your dashboard via **⋮ → Edit Dashboard → ⋮ → Raw Configuration Editor**. It uses only built-in cards (no HACS/custom cards).

The dashboard gives you:
- **Off / Low / Medium / High** buttons and a dropdown (the "speed options").
- A **gauge** of the current speed and a **history graph** of speed % over time.
- A **per-fan RPM** graph (if you wired the tach pins).
- **Sliders** to change what Low / Medium / High actually mean.
- Device info (IP, Wi‑Fi strength, uptime) and a restart switch.

> Entity IDs in the dashboard assume the device `friendly_name` is **Console Fan**. If you rename it, update the `entity:` ids to match.

## Customizing

Everything is in `console-fan.yaml`:

- **Default speed levels** — change the `default_low / default_medium / default_high` substitutions at the top. (After first boot, the live HA sliders take over and are remembered in flash.)
- **Middle level 65% vs 75%?** — just drag the *Medium Speed* slider in Home Assistant; no re-flash needed.
- **Button step behaviour** — by default a short press wraps `High → Low`. To make it instead stay at High, change `if (next > 3) next = 1;` to `if (next > 3) next = 3;` in the button's `on_multi_click`.
- **Long-press duration** — change `ON for at least 1s` in the button config.
- **Start Off after a power cut** — set `restore_value: no` and `initial_value: '0'` on the `fan_level` global.
- **More/fewer fans** — one PWM pin can drive any number of fans in parallel; add or remove the per-fan tach `pulse_counter` sensors to match.
- **Min/max power** — if a fan stalls at low duty, raise `min_power` on the `ledc` output; cap loudness with `max_power`.

## Credits

This is a speed-level adaptation of Patrick Collins' excellent [esphome-fan-controller](https://github.com/patrickcollins12/esphome-fan-controller), which uses a DHT11 temperature sensor and a PID thermostat to hold a target temperature. If you want automatic temperature-based cooling, start there.
