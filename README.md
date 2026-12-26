# Dotfiles

My config files for Hyprland, Waybar and Ghostty.

## Contents

- `ghostty/.config/ghostty/config` – Ghostty terminal config
- `hypr/.config/hypr/hyprland.lua` – Hyprland window manager config (Lua)
- `waybar/.config/waybar/` – Waybar status bar (`config.jsonc` and `style.css`)

## Install

Copy or link the folders into your home directory, for example:

```sh
ln -s "$PWD/ghostty/.config/ghostty" ~/.config/ghostty
ln -s "$PWD/hypr/.config/hypr" ~/.config/hypr
ln -s "$PWD/waybar/.config/waybar" ~/.config/waybar
```

Or use [GNU Stow](https://www.gnu.org/software/stow/):

```sh
stow ghostty hypr waybar
```

## Notes

- Waybar needs the file `~/.cache/wal/colors-waybar.css`. It is created by
  pywal and is not part of this repo.
- The Hyprland config uses a few helper files that are not in this repo:
  `colors.conf`, `wofi.css`, `randwall.sh` and `setwall.sh`.
- Change the monitor names (`DP-1`, `DP-2`, `HDMI-A-1`) and the key bindings
  to match your own setup.
