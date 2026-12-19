# Command line

```text
ryujin <COMMAND>
```

| Command | What it does |
|---|---|
| `ryujin status` | Model, firmware, coolant, pump, what is on screen and what is stored |
| `ryujin rog` | Show the built-in ROG animation |
| `ryujin show <gif\|jpg> <slot>` | Show a stored file. `--force` plays a slot whose upload did not finish |
| `ryujin clock [--h12]` | Show the clock, 24-hour by default |
| `ryujin upload <file>` | Convert, store and show a GIF or picture |
| `ryujin delete <gif\|jpg> <slot>` | Delete a stored file |
| `ryujin brightness <0-100>` | Set the backlight |
| `ryujin run [--mode auto\|sensors]` | Keep running: idle screen, sensor page while hot (see [[Sensor page and daemon]]) |
| `ryujin config` | Print the default configuration and where it goes |

Slots go from 0 to 15. `ryujin <command> --help` explains each command.

## Examples

```sh
ryujin status
ryujin upload cat.gif                     # first empty GIF slot, then shows it
ryujin upload photo.png --slot 2 --force  # replace picture slot 2
ryujin upload logo.png --no-show          # store without changing the screen
ryujin show gif 4
ryujin delete gif 9
ryujin clock --h12
ryujin brightness 60
ryujin run --mode sensors                 # always the sensor page
```

## Upload options

| Option | Meaning |
|---|---|
| `--slot <n>` | Slot to use; the first empty one by default |
| `--force` | Replace what is stored in `--slot` |
| `--no-show` | Store it without showing it |

GIFs stay animated. Everything else becomes a JPEG. Details are in [[Storage and uploads]].

## Sharing the cooler

- Every command holds an exclusive lock on the cooler's HID node, across users. A second command waits for it.
- `ryujin run` tries the lock each round and skips the round when busy, so one-off commands work while it runs.
  While the machine is cool, the screen a command puts up stays; while hot, or in `sensors` mode, the readings
  come back at the next panel check.
- Only one `ryujin run` runs per user.
- Ctrl-C, SIGTERM and SIGHUP cancel an upload cleanly. `delete` finishes first, so the screen comes back.
- liquidctl, OpenRGB and similar programs do **not** use this lock. Keep them off the cooler during an upload.
