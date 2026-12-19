# Hardware support

| Model | USB id | Status |
|---|---|---|
| ROG Ryujin III 360 | `0b05:1aa2` | **Tested**, firmware `AURJ2-S750-0108` |
| ROG Ryujin III White Edition | `0b05:1ada` | Accepted, untested |
| ROG Ryujin III EVA Edition | `0b05:1ade` | Accepted, untested |
| ROG Ryujin III Extreme | — | Not supported: different panel and endpoints |
| ROG Ryujin II | `0b05:1988` | Not supported. Notes from a user report are in the protocol document |

`protocol::model_name` in the code and [`contrib/60-ryujin.rules`](https://github.com/gabrielmaialva33/ryujin-lcd/blob/main/contrib/60-ryujin.rules) list the
same product ids.

If you own a White or EVA edition, please open an issue with the output of `ryujin status`, saying whether
uploads and `show` work.

## Panel

- 3.5", 320 × 240, landscape. Portrait was never tested.
- Brightness 0 to 100.
- What was last selected keeps playing after the program exits, and after a reboot.

## Not available on this cooler, as far as is known

- **Reading a file back.** The bulk IN endpoint never delivers data.
- **Firmware updates.** None was ever captured, and none is attempted.
- **Hardware-monitor colours, themes and portrait mode.** These bytes are not understood yet, so they are not sent.
