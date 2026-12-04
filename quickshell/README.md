# Quickshell

This directory contains a Quickshell config for Hyprland with a top bar, launcher, wallpaper picker, clipboard overlay, keybind viewer, logout menu, and a Codex usage widget.

## Required runtime

Install these components for the config to work as written. Package names vary by distro; Arch examples are shown where useful.

| Component | Needed for | Notes |
| --- | --- | --- |
| Quickshell | All QML entrypoints | Requires the `Quickshell`, `Quickshell.Io`, `Quickshell.Wayland`, and `Quickshell.Hyprland` imports used by the config. |
| Qt Quick stack | All UI components | `QtQuick`, `QtQuick.Layouts`, `QtQuick.Controls`, and `Qt5Compat.GraphicalEffects` are imported by multiple modules. |
| Hyprland | Workspaces, IPC, window actions | The bar, launcher, wallpaper picker, logout menu, and clipboard overlay all rely on Hyprland integration. |
| PipeWire | Audio widget | Used through `Quickshell.Services.Pipewire` in `modules/bar/Volume.qml`. |
| UPower | Battery widget | Used through `Quickshell.Services.UPower` in `modules/bar/Battery.qml`. |
| NetworkManager | Wi-Fi widget | `nmcli` is called from `modules/bar/Wifi.qml`. |
| brightnessctl | Brightness widget | `modules/bar/Brightness.qml` calls `brightnessctl set ...`. |
| cliphist | Clipboard history | Required by `modules/clipboard/Clipboard.qml` and `scripts/cliphist-visual.sh`. |
| wl-clipboard | Clipboard copy | `wl-copy` is used when restoring a clipboard item. |
| jq | Keybind viewer | `modules/keybinds/Keybinds.qml` parses JSON through `jq`. |
| gawk | Clipboard preview helper | `scripts/cliphist-visual.sh` uses `gawk`. |
| ImageMagick | Wallpaper thumbnails | `convert` is used in `modules/launcher/Launcher.qml`. |
| awww / awww-daemon | Wallpaper application | `modules/wallpaper/Wallpaper.qml` and `modules/launcher/Launcher.qml` call `awww`. |
| quota-axi | Codex usage widget | `modules/bar/CodexUsage.qml` runs `quota-axi --json`. |
| systemd tools | Logout actions | `loginctl` and `systemctl` are used in `modules/logout/Logout.qml`. |
| Bash coreutils | Helper commands | `bash`, `sh`, `find`, `grep`, `sed`, `md5sum`, `mkdir`, `rm`, `head`, and `cat` are used by several modules. |

## Recommended fonts

- JetBrainsMono Nerd Font
- Any Nerd Font icon set that covers the glyphs used by the bar, clipboard, and logout icons

## Feature map

| Feature | File(s) | External dependency |
| --- | --- | --- |
| Top bar and workspaces | `widgets/Bar.qml`, `modules/bar/Workspace.qml` | Hyprland |
| Keyboard layout indicator | `modules/bar/KeyboardLayout.qml`, `~/.config/hypr/hyprland/design.lua`, `~/.config/hypr/hyprland/keybinds.lua` | Hyprland |
| Clock | `modules/bar/Time.qml`, `modules/bar/Date.qml` | None beyond Quickshell/Qt |
| Volume | `modules/bar/Volume.qml` | PipeWire |
| Battery | `modules/bar/Battery.qml` | UPower |
| Wi-Fi | `modules/bar/Wifi.qml` | NetworkManager (`nmcli`) |
| Brightness | `modules/bar/Brightness.qml` | `brightnessctl` and backlight sysfs |
| Logout menu | `modules/logout/*` | `systemctl`, `loginctl`, and `~/.config/hypr/scripts/lockscreen` |
| Wallpaper picker | `modules/wallpaper/*`, `modules/launcher/*` | `awww`, `awww-daemon`, ImageMagick |
| Launcher | `modules/launcher/*` | `.desktop` files, `md5sum`, `find`, `awk`, ImageMagick |
| Clipboard history | `modules/clipboard/*`, `scripts/cliphist-visual.sh` | `cliphist`, `wl-copy`, `gawk` |
| Keybind viewer | `modules/keybinds/*` | `~/.config/hypr/scripts/hint-hyprland.py`, `jq` |
| Codex usage panel | `modules/bar/CodexUsage*.qml` | `quota-axi` |

## Setup

1. Install Quickshell and the Qt/QML modules listed above.
2. Install the external CLI tools from the runtime table.
3. Make sure the Hyprland helper scripts exist at `~/.config/hypr/scripts/`:
   - `hint-hyprland.py`
   - `lockscreen`
   - `wlogout`
4. Ensure `~/.config/hypr/img/` exists and contains wallpapers if you want the wallpaper picker and launcher thumbnails to show content.
5. Install and authenticate `quota-axi` so `quota-axi --json` returns Codex quota data. The widget reads the `five_hour` and `weekly` windows.
6. Launch Quickshell with `shell.qml` as the entrypoint using your normal Quickshell startup method.

## Codex quota

The Codex widget is not hardcoded data. It shells out to:

```bash
quota-axi --json
```

The widget reads the `codex` provider's `five_hour` and `weekly` windows. `quota-axi` reports remaining percentages, which the widget converts to used percentages for its progress bars. If the command fails or Codex quota data is unavailable, the bar shows an error state. Install `quota-axi` and ensure it can access the Codex account credentials.

## Verification

- Start Quickshell and confirm the bar renders.
- Check that workspace buttons react to Hyprland workspaces.
- Press `Super+Space` and confirm the keyboard layout alternates between US and Latin American Spanish, with the bar indicator updating.
- Open the Codex usage popup and confirm it shows limits instead of an error.
- Test `nmcli`, `brightnessctl`, `cliphist`, and `awww` manually if a module stays empty.

## Troubleshooting

- Empty Wi-Fi widget: confirm `nmcli` works and NetworkManager is running.
- Empty battery widget: confirm the system exposes UPower and a display battery device.
- Empty volume widget: confirm PipeWire is running and Quickshell can read the default sink.
- Empty Codex widget: run `quota-axi --json` manually and check that the JSON contains a `codex` provider with `five_hour` and `weekly` windows.
- Clipboard overlay missing items: confirm `cliphist` has history and `wl-copy` is installed.
- Wallpaper picker empty: confirm images exist under `~/.config/hypr/img/`.

## Notes

- The config uses Hyprland-specific APIs, so it is not compositor-agnostic.
- Some helpers live outside this repository under `~/.config/hypr/scripts/` and must be provided separately.
