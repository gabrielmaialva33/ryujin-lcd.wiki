# Protocol overview

The full write-up is [`docs/protocol.md`](https://github.com/gabrielmaialva33/ryujin-lcd/blob/main/docs/protocol.md). It was copied from
[ryujin-iii-lcd-linux](https://github.com/zaclanzon/ryujin-iii-lcd-linux), which decoded a USB capture of
Armoury Crate. Its last section was measured with this project on firmware 0108, and corrects the text above it
where they differ.

## Transport

The cooler is a composite USB device:

| Interface | Endpoints | Used for |
|---|---|---|
| 0, vendor class | bulk OUT `0x01`, IN `0x81` | File data only, in 4096-byte writes. IN never delivers anything |
| 1, HID | interrupt OUT `0x02`, IN `0x82` | Every command, reply and event |

- A command is one 65-byte output report: report id `0xEC`, then 64 bytes.
- Each command gets one 64-byte input report `EC <cmd> …`. Some read commands answer with another id.
- Events use report id `0xEE` and appear during file operations.
- The kernel hwmon driver on the same interface polls the cooler too. Its replies must be skipped.

## Commands used by ryujin-lcd

| Id | Meaning |
|---|---|
| `11` | Set the device clock |
| `51` | Show a stored item, or select a mode |
| `52`, `53` | Hardware-monitor page: layout and lines |
| `5C` / `DC` | Display status: brightness, standby |
| `5D` | Slideshow list |
| `71` / `F1` | Refresh and read the storage table |
| `72` | Select a slot |
| `73` | Begin write, end write, delete |
| `7F` | Announce the file size |

## Firmware quirks measured here (0108)

- A short last block often loses its event, so files are padded to a multiple of 4096 bytes and the padded size is
  announced.
- While a GIF plays, the storage refresh loses its reply or event about a third of the time. Uploads and deletes
  switch to a text page first.
- When an event is ready within milliseconds, the cooler may send it twice and drop the reply. Storage work waits
  for the event.
- A screen change is acknowledged before the panel switches, so the program reads the screen back until it
  matches.
