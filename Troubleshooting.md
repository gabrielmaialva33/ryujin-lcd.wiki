# Troubleshooting

### "no ROG Ryujin III found" or "cannot open the USB device"

- Check the cooler's internal USB cable is connected to a motherboard USB header: `lsusb | grep 0b05`.
- Install the udev rule (see [[Installation]]), then run `sudo udevadm trigger` or unplug and replug the cooler.
  The rule grants access to the user logged in at the machine (`uaccess`), not to SSH sessions.
- Check the model is supported: [[Hardware support]].

### A command waits, or says the cooler is busy

Another `ryujin` command holds the lock. It is released when that command ends. `ryujin run` and the tray only
try the lock and skip a round when busy, so they never block you.

### The screen I picked goes away after a while

The readings take over while the machine is hot (the CPU or the coolant at its limit on the Sensor page), or all
the time when **Show** is **Always** (`mode = "sensors"`). Applying a screen in the app sets **Show** back to
**When hot**; from the command line, set `mode = "auto"`. After a hot spell your screen comes back, except a
picture, which gives way to `idle_gif`: store it as a GIF if it must come back. To stop the readings entirely,
**Turn off** on the Sensor page, or `systemctl --user disable --now ryujin`.

### Slots show no thumbnail

The cooler cannot send its files back. Thumbnails exist only for files this program stored (see
[[Storage and uploads]]). For other slots, use **Pick its original…** in the app.

### A slot is marked unfinished or pending

An upload was interrupted before it was verified. Upload again with `--force`, delete the slot, or play it once
with `ryujin show <gif|jpg> <slot> --force` if you know it is fine.

### GPU lines show `--`

`gpu` and `gpu_load` need the NVIDIA driver (NVML). On AMD or Intel graphics use a hwmon input instead, such as
`amdgpu/temp1`. Look in `/sys/class/hwmon/*/name` for the driver name.

### The tray icon does not appear

- Your panel needs a StatusNotifier host: Waybar's `tray` module, KDE Plasma, or GNOME with the AppIndicator
  extension.
- `systemctl --user status ryujin-tray` shows whether it runs. Its unit is wanted by `graphical-session.target`,
  so your desktop must start that target. GNOME and KDE do; on a bare compositor, use a session manager such as
  `uwsm`, or start `ryujin-app --tray` from your compositor's config.

### The app does not show up in the launcher

Run `desktop-file-install` as in [[Installation]], with an absolute `Exec`. Then `update-desktop-database
~/.local/share/applications` if your launcher caches entries.

### Something else uses the cooler

liquidctl, OpenRGB, Armoury Crate in a VM, or the kernel's `asus_rog_ryujin` hwmon driver may talk to the
cooler. The hwmon driver is harmless. The others must stay off it during uploads, because they do not use this
program's lock.

### The panel went black or reset

Never play an empty slot: the firmware can reset the panel. `ryujin` refuses to, even with `--force`. Run
`ryujin rog` to bring the panel back, and check [[Safety]].
