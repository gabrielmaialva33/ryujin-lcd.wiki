# Desktop app

`ryujin-app` is a native window (eframe/egui) for everything the CLI does, plus a live drawing of the panel.
Install it with [[Installation]], then open **Ryujin LCD** from your launcher.

## Layout

The sidebar has two pages, **Display** (Ctrl+1) and **Sensor page** (Ctrl+2). It also shows the model,
firmware, free storage and whether `ryujin run` is active.

On both pages, the **left column** shows:

- a drawing of the panel at its real size (320 × 240), as the cooler reports it, or a preview of what you picked;
- **Brightness**, applied as soon as you let go of the slider;
- **Coolant** temperature with a gauge marking the water limit, plus pump and pump-fan speed.

## Display: preview, then apply

Changing the screen takes the cooler one to three seconds, and an upload much longer. So picking something
only changes the **preview** on the drawing, and nothing reaches the cooler until you press **Apply**.

| Mode | What you pick |
|---|---|
| **Animation** | The ROG animation built into the cooler |
| **Your files** | A stored GIF or picture, or a new file to upload |
| **Clock** | 24-hour or 12-hour; the cooler takes the time from this computer when you apply |
| **Sensors** | The sensor page; `ryujin run` must be active to keep its readings current |

- **Apply** (Ctrl+Enter) is enabled only when the preview differs from the panel.
- **Revert** (Esc) drops the preview and goes back to what the panel shows.
- The line next to the buttons says what Apply will do, for example "Replaces GIF slot 4 and shows the new file."

## Your files

- **GIFs / Pictures** switches between the 16 GIF slots and the 16 picture slots.
- Thumbnails come from copies the program keeps of every file it stores (see [[Storage and uploads]]). The cooler
  cannot send files back, so a slot filled by Armoury Crate or an older version has no picture. Use
  **Pick its original…** to show it; that sends nothing to the cooler.
- The selected slot has an outline and a check mark. The slot on screen is labelled **On screen**.
- **Delete…** asks for confirmation. It is disabled for the slot on screen: show something else first.

### Uploading

1. Drop a file on the window, or press **Upload file…** (Ctrl+O). GIF, PNG, JPEG, WebP and BMP work.
2. The app converts it to 320 × 240 and shows it on the drawing. Nothing is stored yet.
3. It goes to the first free slot. Click another slot in the grid to change that. Replacing a used slot asks first.
4. **Store and show** stores it and puts it on the panel. **Store only** keeps the panel as it is.

During an upload the status bar shows its progress and a **Cancel** button. Cancelling, or closing the window,
stops the upload and removes the partial file. See [[Storage and uploads]].

## Sensor page

This page edits `~/.config/ryujin/config.toml`, the file `ryujin run` reads, with a preview of the page on the
left. Changes save by themselves a moment after you stop typing, and `ryujin run` picks them up within a few
seconds: there is nothing to restart. The form rewrites the file without comments; **Edit TOML** edits the file
itself, keeps them, and saves with **Save**. **Turn on** starts `ryujin run` now and with every session (it
installs and enables `ryujin.service` if needed); **Turn off** stops and disables it. Every setting is
described in [[Sensor page and daemon]].

## Tray icon

`ryujin-app --tray` puts an icon in the panel's tray. It reads the cooler every ten seconds, and skips a reading
while another program is using the cooler. Its tooltip and menu show:

- coolant temperature, pump and pump-fan speed;
- what is on the panel;
- **Open Ryujin LCD**, which opens the window or brings it forward, and **Quit**.

Clicking the icon also opens the window.

## Keyboard shortcuts

| Keys | Action |
|---|---|
| Ctrl+1 / Ctrl+2 | Display / Sensor page |
| Ctrl+O | Choose a file to upload |
| Ctrl+Enter | Apply the preview |
| Esc | Revert the preview |
| F5 or Ctrl+R | Read the cooler again |
| Tab / Shift+Tab | Move between controls, with a visible focus ring |

## Living with `ryujin run`

The app and `ryujin run` share the cooler through a lock. In `auto` mode the daemon checks the panel every
30 seconds or so and puts its idle screen or sensor page back. The app warns about this when the daemon is
active. To keep a screen you chose in the app, stop the daemon or set `idle_gif` to that GIF.
