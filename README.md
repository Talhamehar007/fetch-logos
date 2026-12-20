<div align="center">

<h1>fetch-logos (macOS + Linux Fork)</h1>

<h3>Animated Fastfetch logos for <strong>macOS (Apple Silicon & Intel) · Omarchy · Arch Linux · CachyOS · NixOS</strong></h3>

<p>
  <strong>Fork of <a href="https://github.com/HANCORE-linux/fetch-logos">HANCORE-linux/fetch-logos</a></strong> —
  extending the original Linux animated logo engine with first-class <strong>macOS</strong> support, auto-scaled tall-config layouts, and custom separator decrypt animations.
</p>

<br>

![macOS Preview](assets/macos-preview.png)

<br>

![fetch-logos](assets/header.png)

<br>

### In action

![Demo](assets/demo.gif)

</div>

---

## What This Fork Adds

Built on top of the original [`HANCORE-linux/fetch-logos`](https://github.com/HANCORE-linux/fetch-logos) while preserving all upstream Linux distros and invariants:

- **First-class macOS support (`macos`):** Auto-detects Darwin (`Apple Silicon` & `Intel`) in both `bin/pixelmark` and `install.sh` (pure Bash `OSTYPE`, zero `awk`/`which`/`uname` dependencies).
- **Native macOS Fastfetch config ([`config/macos.jsonc`](config/macos.jsonc)):** Uses Fastfetch 2.x native macOS modules (`cpu`, `gpu`, `memory`, `disk`, `wm`, `terminal`, `packages`, `uptime`, `display`), BSD `stat -f %B` install age, `sw_vers`, and `diskutil` physical drive summary.
- **Apple Pixel Mark & `MACOS` Wordmarks:** Adds a 256×256 grayscale Apple silhouette ([`assets/marks/macos.png`](assets/marks/macos.png)), 30×30 terminal half-block Apple mark, `"M"` glyph in `PIXEL_FONT` for `MACOS` banners, and `fastfetch macos` / `fastfetch apple` aliases.
- **Auto-Scaling & Vertical Centering for Tall Custom Configs:** Automatically scales animated logos up to `24` rows (`~480px`) and vertically centers them beside tall user-customized Fastfetch configs (30+ lines), clamped safely to terminal width, with an optional `PIXELMARK_LOGO_ROWS` override.
- **Custom Separator Decrypt Animation:** Animates values, progress bars (`━─`), and color dots (`●`) on custom configs using `▸ ` or `: ` separators — so you can keep your existing custom `~/.config/fastfetch/config.jsonc` and still get full animated logos + text decrypt.

---

## Requirements

- **macOS** (Apple Silicon or Intel via Homebrew) or **GNU/Linux** (`Omarchy`, `Arch Linux`, `CachyOS`, `NixOS`)
- `fastfetch` (>= 2.x), `python3` (>= 3.8), and `imagemagick` (6 or 7, built with Sixel coder)
- **Graphics protocols:**
  - **Kitty graphics protocol** (recommended on macOS): auto-enabled in **Ghostty** and **Kitty**
  - **Sixel graphics:** auto-enabled in **WezTerm**, **iTerm2** (via VT DA1 probe), `foot`, `konsole`, `mlterm`, `contour`, `mintty`, and Windows Terminal
  - Other terminals (e.g. macOS Terminal.app, `alacritty`, or `tmux`) fall back cleanly to the ASCII/Unicode pixel mark

```bash
# macOS (Homebrew)
brew install fastfetch python imagemagick

# Arch Linux / CachyOS
sudo pacman -S fastfetch python imagemagick

# NixOS
nix profile add nixpkgs#fastfetch nixpkgs#python3 nixpkgs#imagemagick
```

---

## Quick Install

```bash
git clone https://github.com/Talhamehar007/fetch-logos.git ~/.local/share/fetch-logos-repo
~/.local/share/fetch-logos-repo/install.sh
```

Then reload your shell (or open a new Ghostty/Kitty tab):

```bash
source ~/.zshrc   # or ~/.bashrc
fastfetch
```

### How the Installer Works
- Installs strictly in user-space (`~/.local/share/fetch-logos`, `~/.cache/fetch-logos`, `~/.config/fastfetch/config.jsonc`, `~/.config/fish/functions/fastfetch.fish`, and a marked block in `~/.zshrc` / `~/.bashrc`).
- Never touches `/usr/share/omarchy`, `/etc/fastfetch`, or symlinked dotfiles (Home Manager / GNU Stow safe).
- Automatically backs up any existing `~/.config/fastfetch/config.jsonc` to `~/.config/fastfetch/config.jsonc.pre-fetch-logos.bak` before replacing it, rolls back atomically on failure, and **preserves locally modified configs** on future reinstalls/updates unless `--force` is passed.

### Keeping Your Own Custom Fastfetch Config
Already have a custom `~/.config/fastfetch/config.jsonc` you love? Restore it anytime after installing:

```bash
cp ~/.config/fastfetch/config.jsonc.pre-fetch-logos.bak ~/.config/fastfetch/config.jsonc
```

`fetch-logos` will automatically scale and center the animated logo beside your custom layout and animate `▸ ` / `: ` values.

---

## Customizing Logo Colors on macOS (`palette.toml`)

On Omarchy Linux, logos adapt automatically to the active Omarchy theme. On **macOS** (and Arch/CachyOS/NixOS), create `~/.config/fastfetch/palette.toml` to tint all 21 logos to match your terminal:

```toml
background = "#0d1117"
foreground = "#d8e6f3"
bright_foreground = "#f0f6fc"
muted = "#5c6b7a"
bright_cyan = "#38bdf8"
cyan = "#22d3ee"
accent = "#60a5fa"
blue = "#3b82f6"
bright_blue = "#c084fc"
magenta = "#a855f7"
orange = "#fb923c"
red = "#f43f5e"
bright_red = "#fb7185"
```

---

## Usage

```bash
fastfetch           # run active animated logo
fastfetch -list     # interactive 2-column picker with live preview (↑/↓/←/→, Enter)
fastfetch toggle    # cycle through all 21 logos
fastfetch hand      # Hand of Code
fastfetch ghost     # Ghost Grid
fastfetch noir      # Noir Operator
fastfetch giant     # City Giant (with Apple / distro chest emblem)
fastfetch reaper    # Cyber Reaper
fastfetch samurai   # Cyber Samurai
fastfetch wolf      # Cyber Wolf
fastfetch dragon    # BBS Dragon
fastfetch crt       # Retro CRT
fastfetch ufo       # Alien UFO
fastfetch marine    # Space Marine
fastfetch sentinel  # MHD Sentinel
fastfetch cyberpunk # Neuromancer Operator
fastfetch eye       # Cyber-Circuit Eye
fastfetch occult    # Dark Occult Eye
fastfetch phoenix   # Cyber Phoenix (800×800 hi-res)
fastfetch astro     # Void Astronaut (800×800 hi-res)
fastfetch kraken    # Abyssal Kraken (800×800 hi-res)
fastfetch anubis    # Cyber Anubis (800×800 hi-res)
fastfetch anime     # Cyber Anime Girl (800×800 hi-res, pure artwork, no text)
fastfetch macos     # Apple / OS pixel mark (aliases: apple, mark, omarchy)
fastfetch default   # Stock fastfetch default (without uninstalling)
```

### Environment Overrides
- `PIXELMARK_DISTRO=macos|omarchy|arch|cachyos|nixos` — override detected OS/distro
- `PIXELMARK_LOGO_ROWS=N` — override animated logo height in terminal rows (default `15.3`, auto-scales up to `24` for tall custom configs)
- `PIXELMARK_HIRES=0|1` — toggle 2× Retina HiDPI rendering in Kitty/Ghostty (default `1`, up to `960px` mapped to exact cell dimensions)
- `PIXELMARK_KITTY=0|1` — force-disable or force-enable Kitty graphics protocol rendering
- `PIXELMARK_SIXEL=0|1` — force-disable or force-enable Sixel rendering (e.g. inside `tmux`)
- `PIXELMARK_CELL=WxH` — override terminal cell pixel size (e.g. `9x18`) when the TTY does not report pixel dimensions

---

## Update

```bash
~/.local/share/fetch-logos-repo/update.sh --check   # preview incoming commits & diffstat first
~/.local/share/fetch-logos-repo/update.sh           # preview, prompt for confirmation, and apply update
~/.local/share/fetch-logos-repo/update.sh --yes     # non-interactive update (keeps your OS & edited config)
```

Optional integrity flags:
- `--verify-signatures` — verify GPG/SSH signature on the incoming commit or tag before merging
- `--tag <tag>` — update only to a specific release tag

## Uninstall

Restore your previous config and Fish function (or fall back to your system/built-in default):

```bash
~/.local/share/fetch-logos-repo/uninstall.sh
```

Force back to system/built-in default:

```bash
~/.local/share/fetch-logos-repo/uninstall.sh --default
```

---

## Credits & License

- **Upstream project:** [`HANCORE-linux/fetch-logos`](https://github.com/HANCORE-linux/fetch-logos) — original animated logo engine, pixel-art assets, and Linux installer.
- **This fork:** [`Talhamehar007/fetch-logos`](https://github.com/Talhamehar007/fetch-logos) — macOS port, Apple mark, auto-scaling tall-config layout, and custom separator decrypt support.
- **License:** [MIT License](LICENSE)
