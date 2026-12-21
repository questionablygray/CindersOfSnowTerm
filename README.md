# TalulahTerm

A minimal dark stylized terminal setup for **Kitty**, **Alacritty** (Windows / cross-platform port), **Starship**, and **Fastfetch** inspired by *Arknights* — Talulah / 7.5th Anniversary (*Время, в путь!* / *Cinders of Snow*).

![TalulahTerm Preview — Kitty, Starship, and Fastfetch](assets/preview.png)

## What's Included

- **Kitty (`kitty.conf` + `talulah.conf`)**: **Talulah2 Evolved** dark stylized palette (`#0d0d0d` soot, `#d1c9ab` parchment, crimson/ember/icon-gold accents), borderless Wayland frame (`hide_window_decorations yes`), `0.92` smoked-glass transparency, beam cursor with ember trail, top angled ember powerline tabs (`01 · title`), `Zed Mono` + `Symbols Nerd Font Mono` `symbol_map`, and a crisp 2K full-height Snowfield right-edge overlay (`assets/talulah_snowfield.png`, `alpha 0.10`).
- **Alacritty (`alacritty/alacritty.toml` + `alacritty/talulah.toml`)**: Port of the full **Talulah2 Evolved** palette and UI chrome (beam cursor, vi-mode/search/hint/footer accents, `0.92` opacity, full dark titlebar, `builtin_box_drawing`, `ZedMono Nerd Font`) ready for Alacritty `0.14+` on Windows or Linux.
- **Starship (`starship.toml`)**: Single-line inline banners — Deep Rust directory, Wartime Olive git (`│` divider + spaced gold counters), inline Charred Crimson exit status & soot duration, Kitty GPU-native `▓▒░` Ash Dither transitions, and ember/crimson `›` prompt glyph.
- **Fastfetch (`fastfetch.jsonc`)**: Inline `kitty-direct` **Pure Birch & Ember** Reunion emblem (`assets/reunion_emblem.png`, `14 × 11` cells), Ember & Gold clean hairline header, 12 aligned editorial text fields, discrete GPU filter, and live bright ANSI `●` palette circles.

---

## Prerequisites on a New Machine

### 1. CLI Tools (Fedora)
```bash
sudo dnf install kitty starship fastfetch
```

### 2. Fonts
Install both into `~/.local/share/fonts/` and refresh the font cache (`fc-cache -fv`):
- **[Zed Mono](https://github.com/zed-industries/zed-fonts/releases)** (unpatched core TTF weights: Regular, Bold, Italic, BoldItalic, Medium, Semibold)
- **[Symbols Nerd Font Mono](https://github.com/ryanoasis/nerd-fonts/releases)** (`NerdFontsSymbolsOnly.tar.xz` — mapped automatically via `symbol_map` in `kitty.conf`)

---

## Quick Install

Clone the repo and run from inside the `TalulahTerm` directory:

```bash
# Kitty + Snowfield overlay
mkdir -p ~/.config/kitty/assets
cp kitty.conf talulah.conf ~/.config/kitty/
cp assets/talulah_snowfield.png ~/.config/kitty/assets/

# Starship prompt
mkdir -p ~/.config
cp starship.toml ~/.config/starship.toml
grep -q 'starship init bash' ~/.bashrc || echo 'eval "$(starship init bash)"' >> ~/.bashrc

# Fastfetch + Reunion emblem
mkdir -p ~/.config/fastfetch
cp fastfetch.jsonc ~/.config/fastfetch/config.jsonc
cp assets/reunion_emblem.png ~/.config/fastfetch/reunion_emblem.png
```

Then reload your shell (`source ~/.bashrc`) and open a fresh Kitty window!

### Windows (Alacritty)

1. Install **[ZedMono Nerd Font](https://github.com/ryanoasis/nerd-fonts/releases)** (`ZedMono.zip` — right-click the TTFs → **Install**, which works per-user on Windows 10/11 without admin rights). Alacritty on Windows has no `symbol_map`, so the pre-patched Nerd Font gives you icons out of the box.
2. From inside the cloned `TalulahTerm` directory in PowerShell:

```powershell
# Alacritty + Talulah2 Evolved theme
New-Item -ItemType Directory -Force "$env:APPDATA\alacritty" | Out-Null
Copy-Item alacritty\alacritty.toml, alacritty\talulah.toml "$env:APPDATA\alacritty\"

# Optional: Starship prompt (works identically on Windows PowerShell / pwsh)
New-Item -ItemType Directory -Force "$HOME\.config" | Out-Null
Copy-Item starship.toml "$HOME\.config\starship.toml"
```

Because `live_config_reload = true` is enabled, editing `font.size` (default `13.0` for 4K @ 150%) updates open Alacritty windows instantly!

---

## Safe Local Preview (Without Touching `~/.config/`)

Run from inside the cloned repo directory:

```bash
# Preview Kitty
KITTY_CONFIG_DIRECTORY="$PWD" kitty

# Preview Starship
STARSHIP_CONFIG="$PWD/starship.toml" bash --rcfile <(cat ~/.bashrc; echo 'eval "$(starship init bash)"')

# Preview Fastfetch
fastfetch --config "$PWD/fastfetch.jsonc" --kitty-direct "$PWD/assets/reunion_emblem.png"
```

---

## Notes for Other Machines

- **Borderless Kitty on GNOME**: `hide_window_decorations yes` strips GNOME Wayland's square CSD header. Hold **`Super` + Left-Drag** to move windows, **`Super` + Up/Left/Right** to maximize/tile, and **`Ctrl+Shift+A` → `1`/`M`/`L`/`D`** to adjust opacity on the fly.
- **Display scaling**: `kitty.conf` defaults to `font_size 15.0` (tuned for a `2560 × 1440` monitor). On a `1080p` laptop screen, `12.0`–`13.0` is usually a comfortable fit.
- **Integrated-only GPUs (laptops)**: `fastfetch.jsonc` filters out integrated GPUs (`"hideType": "integrated"`) on dual-GPU desktops. Remove that line if you want an integrated GPU displayed on a laptop.
