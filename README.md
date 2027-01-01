

# dotfiles

Minimalist configuration of my **Arch Linux + niri** desktop (Wayland). Managed with [chezmoi](https://www.chezmoi.io/).
  - No border lines
  - No focus ring
  - Waybar on demand
  - Minimal animation, minimal CPU/GPU usage
  - Highly developer oriented

---


## Preview

<!--
  To show a video on GitHub, use ONE of these:

  1) Easiest: edit this README on github.com, drag your .mp4 into the editor,
     and GitHub pastes a link that plays inline. Keep it under 10 MB.

  2) Link to a file kept in the repo (shows as a download link, not inline):
     [Watch the demo](media/demo.mp4)
-->
https://github.com/user-attachments/assets/84e668df-fc9c-43fe-978c-95f93a715fe0

[Watch the demo (media/demo.mp4)](media/demo.mp4)


---


## Setup

- **OS:** Arch Linux

- **Compositor:** [niri](https://github.com/niri-wm/niri) (scrollable-tiling, Wayland)

- **Displays:** laptop panel 2880x1800 @ 90 Hz (scale 2) on the right, external 4K monitor over HDMI (scale 2) on the left

- **Terminal:** Alacritty (Foot as a lightweight alternative)

- **Launcher:** Fuzzel

- **Bar:** Waybar - On demand show/hide

- **Wallpaper:** swaybg

- **On-screen display (volume/brightness):** SwayOSD

- **Idle and lock:** hypridle + hyprlock

- **Editors:** Neovim (LazyVim), Helix


---


## Layout

| Folder | What it configures |
|---|---|
| `niri/` | niri compositor: outputs, layout, animations, window rules, keybinds (`config.kdl`) |
| `alacritty/` | Alacritty terminal (`alacritty.toml`) plus colour themes: Catppuccin Mocha, Cyberdream, Cyberdream Muted, Kanagawa Wave |
| `foot/` | Foot terminal (`foot.ini`) |
| `fuzzel/` | Fuzzel application launcher (`fuzzel.ini`) |
| `waybar/` | Waybar bar: `config`, `style.css`, and a backup stylesheet (`style-backup.css`) |
| `swaybg/` | Wallpaper, loaded from the niri config as an include (`config.kdl`) |
| `swayosd/` | SwayOSD on-screen display settings (`config.toml`) |
| `hypr/` | Hyprland files: `hypridle.conf` and `hyprlock.conf` are used with niri for idle and lock; `hyprland.conf` is kept for reference |
| `media/` | Demo video and screenshots for this README (not copied to `~/.config`) |


---


## Key bindings (niri)

`Mod` is the Super key.

| Keys | Action |
|---|---|
| `Mod+T` | Open terminal (Alacritty) |
| `Mod+D` | Application launcher (Fuzzel) |
| `Mod+B` | Open browser (Zen) |
| `Mod+E` | File manager (Thunar) |
| `Mod+N` | Floating scratch notes window (Neovim) |
| `Mod+W` | Show or hide Waybar |
| `Mod+O` | Toggle overview |
| `Mod+Alt+L` | Lock screen (hyprlock) |
| `Mod+Shift+Q` | Power menu |
| `Mod+C` | Close window |
| `Mod+Alt+R` | Start or stop screen recording (wf-recorder) |
| `Mod+Alt+Shift+R` | Record a selected region |
| `Print` / `Ctrl+Print` / `Alt+Print` | Screenshot: region / screen / window |

Full list: open `niri/config.kdl` or press `Mod+Shift+/` in niri.


---


## Packages

Main packages these configs expect:

```bash
sudo pacman -S niri alacritty foot fuzzel waybar swaybg swayosd \
               hypridle hyprlock mako wf-recorder slurp playerctl \
               brightnessctl wlsunset xdg-desktop-portal-gnome \
               xwayland-satellite neovim helix
```

Some of these (for example Zen browser) come from the AUR.


---


## Install on a new machine

```bash
sudo pacman -S chezmoi git
chezmoi init --apply anilkvp/dotfiles
```

This clones the repo and copies every file into `~/.config`. Log out and back in, or reload niri with `niri msg action load-config-file`.

To check a config before applying it:

```bash
niri validate
```


---


## Updating

```bash
# after editing a live config file, copy the change into the repo
chezmoi re-add

# then commit and push
chezmoi cd
git add -A && git commit -m "Update configs" && git push
```

Useful commands:

- `chezmoi diff` shows what differs
- `chezmoi managed` shows what is tracked
- `chezmoi forget <path>` stops tracking a file or folder


---


## Notes

- `niri/config.kdl` includes `~/.config/swaybg/config.kdl` by absolute path. Change the path if your username is not `anil`.

- Output names in the niri config (`eDP-1`, `HDMI-A-1`) are specific to my laptop. Check yours with `niri msg outputs`.

- The night light coordinates in the niri config are for my location. Change them for yours.

- No secrets are stored in this repo.
