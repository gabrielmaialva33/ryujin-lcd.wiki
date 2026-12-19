# Safety

These rules protect the hardware. They are deliberate, and contributions must keep them.

| Never | Why |
|---|---|
| Send a pump or fan duty command | The first one takes the pump off the motherboard header and runs it at maximum until it is set again ([liquidctl#923](https://github.com/liquidctl/liquidctl/issues/923)) |
| Add a raw or passthrough command | Unknown command ids may reach the firmware's `FormatDisk` or chip-write functions |
| Sweep command ids to discover features | Same reason. Only ids seen in captures of Armoury Crate are used |
| Play an empty slot | It can reset the panel. `show` checks the storage table first, even with `--force` |
| Overwrite a used slot without asking | The CLI needs `--force`; the app asks for confirmation |
| Trust a reply alone for storage work | The firmware loses replies and events; only the storage event or a fresh storage table counts |

## Practical advice

- Keep liquidctl, OpenRGB and similar tools off the cooler during an upload.
- Do not unplug or suspend during an upload. If it happens anyway, see the pending-slot section of
  [[Storage and uploads]].
- Pump and fan curves belong in your BIOS or motherboard fan control, not here.
