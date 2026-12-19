# Storage and uploads

## Slots

The cooler has **16 GIF slots** and **16 picture slots**, numbered 0 to 15, sharing about 32 MB.
`ryujin status` and the app's sidebar show what is used and how much is free. The cooler only reports which slots
are used, not how large each file is.

## Conversion

| Input | Result |
|---|---|
| GIF | Animated GIF, 320 × 240, looping forever |
| PNG, JPEG, WebP, BMP | JPEG, 320 × 240 |

- Cropped to 4:3 from the centre, then scaled to the panel.
- Transparency becomes black.
- Inputs up to 256 MB and 8192 pixels per side. A converted GIF must fit in the cooler.
- Data is padded with zeros to a multiple of 4096 bytes before it is sent. On firmware 0108 the cooler loses the
  acknowledgement of a short last block, and GIF and JPEG decoders ignore what follows the picture.

## What an upload does

1. Convert the file, before taking the lock on the cooler.
2. If a GIF is playing, switch to a short "Storage busy" text page. Storage commands get lost while a GIF plays.
3. Record the slot in `~/.local/state/ryujin/pending`, and forget any old copy of that slot.
4. Begin the write, send the data over USB bulk, and close the write.
5. Read the storage table back and check that the slot is used.
6. Remove the slot from `pending`, keep a copy of the file, and show it (unless `--no-show`).

Every step that changes storage counts as confirmed only by its event from the cooler, never by the reply alone.

## When an upload fails or is cancelled

- If the cooler confirms both the close and the delete, the partial file is removed. The error says so.
- Otherwise the slot may hold a partial file. It stays listed in `pending`, and neither `show` nor `ryujin run`
  plays it, because playing a broken file can upset the panel.
- To fix a pending slot: upload again with `--force`, delete it, or check it with `ryujin show gif 4 --force`.
  After that `--force`, the slot is trusted again.
- Afterwards the previous GIF comes back if it is still playable; otherwise the ROG animation.

## Copies and thumbnails

The cooler cannot send a file back: its bulk IN endpoint never delivers data. So the program keeps a copy of every
file it stores verified, in `~/.local/state/ryujin/copies` (`gif-N.gif`, `jpg-N.jpg`). Armoury Crate does the
same on Windows.

- A copy is removed before a write starts, after a verified delete, and when the slot turns out empty.
- Failing to write a copy never fails an upload.
- Files stored by Armoury Crate or before copies existed have no thumbnail. In the app, **Pick its original…**
  attaches the original file to the slot without sending anything.

## Deleting

`ryujin delete gif 9` checks the refreshed storage table, not the acknowledgement. The slot on screen cannot be
deleted from the app; show something else first.
