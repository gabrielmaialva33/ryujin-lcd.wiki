# ryujin-lcd

Put your own GIFs and pictures, the clock, the ROG animation and live sensors on the 320 × 240 LCD of the
**ASUS ROG Ryujin III**, from Linux and without Armoury Crate.

The project has two programs that share one Rust library:

| | What it is | Start here |
|---|---|---|
| `ryujin` | Command line tool and the `ryujin run` daemon that keeps the sensor page and idle screen going | [[Command line]] |
| `ryujin-app` | Desktop window with a live drawing of the panel, a slot gallery and a tray icon | [[Desktop app]] |

> [!IMPORTANT]
> ryujin-lcd **never sets the pump or fan speed**. Cooling stays with your motherboard; this project only drives
> the screen. See [[Safety]].

## Where to go

- **New here?** [[Installation]] takes you from a fresh clone to a working cooler, app and tray icon.
- **Using it:** [[Desktop app]] · [[Command line]] · [[Sensor page and daemon]]
- **Files on the cooler:** [[Storage and uploads]] explains slots, conversion and what happens when an upload fails.
- **Something wrong?** [[Troubleshooting]]
- **Which coolers?** [[Hardware support]]
- **How it talks to the cooler:** [[Protocol overview]], with the full write-up in
  [`docs/protocol.md`](https://github.com/gabrielmaialva33/ryujin-lcd/blob/main/docs/protocol.md).
- **Changing the code:** [[Development]]

## Status

| | |
|---|---|
| Tested on | ROG Ryujin III 360 (`0b05:1aa2`), firmware `AURJ2-S750-0108` |
| Accepted, untested | Ryujin III White (`1ada`) and EVA (`1ade`) editions |
| Not supported | Ryujin III Extreme, Ryujin II |
| Platform | Linux, Wayland or X11 for the app |
| License | MIT |

The protocol was decoded by Zac Lanzon in
[ryujin-iii-lcd-linux](https://github.com/zaclanzon/ryujin-iii-lcd-linux). ASUS, ROG, Ryujin and Armoury Crate
are trademarks of ASUSTeK Computer Inc.; this is an independent project, not affiliated with or endorsed by ASUS.
