# Sensor page and daemon

`ryujin run` keeps a sensor page with up to three lines on the panel: always, or only while the machine is hot.
It reads `~/.config/ryujin/config.toml` (or `$XDG_CONFIG_HOME/ryujin/config.toml`). Every key is optional, and
`ryujin config` prints the default:

```toml
mode = "auto"        # "auto": idle screen, sensors while hot · "sensors": always the sensors
interval = 2         # seconds between readings, 1 to 60
# idle_gif = 0       # stored GIF for the idle screen; the ROG animation without it

lines = [
    { label = "CPU", sensor = "cpu" },
    { label = "Water", sensor = "water" },
    { label = "Pump", sensor = "pump" },
]

[hot]
cpu = 75.0
water = 45.0
margin = 5.0
hold = 10
```

The desktop app's **Sensor page** edits the same file with a preview (see [[Desktop app]]).

## Sensors

| Name | Reading | Source |
|---|---|---|
| `cpu` | CPU temperature | hwmon `coretemp` (Intel) or `k10temp` (AMD) |
| `gpu` | GPU temperature | NVML (NVIDIA driver) |
| `water` | Coolant temperature | The cooler |
| `cpu_load` | CPU load, % | `/proc/stat` |
| `gpu_load` | GPU load, % | NVML |
| `ram` | Memory in use, % | `/proc/meminfo` |
| `pump` | Pump speed, rpm | The cooler |
| `fan` | Pump-fan speed, rpm | The cooler |
| `driver/tempN`, `driver/fanN` | Any hwmon input, e.g. `nct6798/fan2` | hwmon |

Join up to four sensors on one line with `+`, for example `cpu+cpu_load` shows `70 °C 12%`. A reading that is not
available shows `--`; without the NVIDIA driver that is the case for `gpu` and `gpu_load`.

## Limits

- One to three lines.
- Labels are plain ASCII, up to 18 characters: the panel's font has no accents there.
- `interval` goes from 1 to 60 seconds. `idle_gif` goes from 0 to 15.
- `[hot]` values are plain numbers, and `margin` is not negative.

A file that breaks one of these is rejected with a message saying which.

## How `auto` decides

- The machine turns **hot** when the CPU **or** the water stays at or above its limit for `hold` seconds.
- It turns **cool** again when both stay `margin` degrees below their limits for `hold` seconds.
- A short spike does not flip the screen. A missing reading keeps the last verdict only while hot.
- While cool the panel starts on `idle_gif`, or the ROG animation if that slot is empty or its upload did not
  finish.
- A screen you put up while cool (from the app, or `ryujin show`, `rog` or `clock`) stays. After a hot spell it
  comes back: the ROG animation, a GIF that is still playable, or the clock in 24-hour format (the cooler does not
  report the format). A picture, whose slot the cooler does not report, and a deleted or incomplete GIF give way
  to `idle_gif` or the ROG animation. Changing `idle_gif` or restarting `ryujin run` resets the choice.

## Behaviour worth knowing

- Only lines whose values changed are sent, so the page updates in place without flicker.
- It asks the panel what it shows about every 30 seconds and whenever it switches to or from the readings.
  While readings are due (hot, or `sensors` mode) it puts them back if another program changed the screen;
  while cool it keeps the new screen, except stale sensor lines.
- If the cooler disappears (unplug, suspend), it retries every 5 seconds.
- On stop it tries to leave the idle screen on.
- It reads the file again whenever it changes, so edits apply within one round without a restart. A file that
  does not parse is reported in the log (`journalctl --user -u ryujin`) and the previous settings stay.
  `ryujin run --mode` still wins over the file's `mode`.
