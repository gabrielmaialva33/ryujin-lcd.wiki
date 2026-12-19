# Installation

Everything installs into your home folder except the udev rule, which needs root once.

## 1. Requirements

- Linux with the cooler's internal USB cable connected to a motherboard USB header.
- [Rust](https://rustup.rs) **1.91** or newer for the CLI, **1.95** or newer for the desktop app.
- For the app: OpenGL, and Wayland or X11.
- Optional: the NVIDIA driver, for the `gpu` and `gpu_load` sensors.

## 2. Build and install the CLI

```sh
git clone https://github.com/gabrielmaialva33/ryujin-lcd.git
cd ryujin-lcd
cargo install --path . --root ~/.local
```

This puts `ryujin` in `~/.local/bin`. Make sure that folder is on your `PATH`.

## 3. Give your login access to the cooler

If the `liquidctl` package is installed, its udev rule already covers the cooler. Otherwise:

```sh
sudo install -m644 contrib/60-ryujin.rules /etc/udev/rules.d/
sudo udevadm control --reload && sudo udevadm trigger
```

The rule gives access to whoever is logged in at the machine (`uaccess`). Check it:

```sh
ryujin status
```

You should see the model, firmware, coolant temperature, pump speed, what is on screen and what is stored.

## 4. Keep the sensors running with your session (optional)

`ryujin run` keeps your screen while the machine is cool and switches to the sensor page while it is hot
(see [[Sensor page and daemon]]). With the desktop app you can skip this step: **Sensors → Apply** sets it up.

```sh
install -Dm644 contrib/ryujin.service ~/.config/systemd/user/ryujin.service
systemctl --user enable --now ryujin
```

The desktop app does the same when you apply **Sensors** or press **Turn on** on the Sensor page, with
`ExecStart` pointing at the `ryujin` it finds next to the app or on `PATH`.

## 5. Desktop app (optional)

```sh
cargo install --path app --root ~/.local
install -Dm644 contrib/ryujin-app.svg ~/.local/share/icons/hicolor/scalable/apps/ryujin-app.svg
desktop-file-install --dir ~/.local/share/applications \
  --set-key=Exec --set-value="$HOME/.local/bin/ryujin-app" contrib/ryujin-app.desktop
```

The app then shows up in your launcher (Rofi, GNOME, KDE…) as **Ryujin LCD**. The `Exec` line is made
absolute because `~/.local/bin` is often missing from the session's `PATH`.

## 6. Tray icon (optional)

The tray icon shows the coolant temperature and opens the window. It needs a StatusNotifier host, such as
Waybar's `tray` module, KDE Plasma, or GNOME with the AppIndicator extension.

```sh
install -Dm644 contrib/ryujin-tray.service ~/.config/systemd/user/ryujin-tray.service
systemctl --user enable --now ryujin-tray.service
```

## Updating

```sh
git pull
cargo install --path . --root ~/.local
cargo install --path app --root ~/.local
systemctl --user restart ryujin ryujin-tray   # only the ones you enabled
```

## Uninstalling

```sh
systemctl --user disable --now ryujin ryujin-tray
rm ~/.local/bin/ryujin ~/.local/bin/ryujin-app
rm ~/.config/systemd/user/ryujin.service ~/.config/systemd/user/ryujin-tray.service
rm ~/.local/share/applications/ryujin-app.desktop
rm ~/.local/share/icons/hicolor/scalable/apps/ryujin-app.svg
sudo rm /etc/udev/rules.d/60-ryujin.rules
```

Your configuration stays in `~/.config/ryujin`, and the upload records and file copies in
`~/.local/state/ryujin`. Delete those too for a clean slate. Files stored in the cooler stay there.
