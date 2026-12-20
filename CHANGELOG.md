<!-- changelog-schema: 2 -->
# Detailed Changelog

## Table of Contents & Work Log Index

- **Total Separate Work Sessions Logged:** 5
- **Total Git Commits Created Across All Entries:** 5

| Entry # | Date & Time | Work / Change Title | Agent & Model | Commits Count & Hashes | Jump Link |
| :---: | :---: | :--- | :--- | :--- | :---: |
| Entry #5 | 2026-12-20T21:46:44Z | Add High-Res 800x800 Text-Free Cyber-Anime Girl Logo (fastfetch anime) | Antigravity (agy) (Gemini Neon (High)) | 1 Commit (`915a1da`) | [Jump to Entry #5](#entry-5) |
| Entry #4 | 2026-12-20T21:36:23Z | Fix O/Y Wordmark Residue on IM7, Add 2x Retina HiDPI Mode & 4 New 800x800 Logos | Antigravity (agy) (Gemini Neon (High)) | 1 Commit (`51c2d66`) | [Jump to Entry #4](#entry-4) |
| Entry #3 | 2026-12-01T19:52:28Z | Add macOS preview screenshot and rewrite README with upstream fork attribution and macOS guides | Antigravity (agy) (Gemini 4 Neon (High)) | 1 Commit (`8597e29`) | [Jump to Entry #3](#entry-3) |
| Entry #2 | 2026-12-01T19:49:09Z | Auto-scale and vertically center logos for tall configs and support custom separator decrypt | Antigravity (agy) (Gemini 4 Neon (High)) | 1 Commit (`154fd08`) | [Jump to Entry #2](#entry-2) |
| Entry #1 | 2026-12-01T19:44:21Z | Port fetch-logos to macOS with Apple pixelmark, native config, and test coverage | Antigravity (agy) (Gemini 4 Neon (High)) | 1 Commit (`38221ec`) | [Jump to Entry #1](#entry-1) |

---

<a id="entry-1"></a>
## [Entry #1] 2026-12-01T19:44:21Z — Port fetch-logos to macOS with Apple pixelmark, native config, and test coverage

- **Date & Exact Timestamp:** `2026-12-01T19:44:21Z`
- **Executed By Agent:** `Antigravity (agy)` | Model: `Gemini 4 Neon (High)`
- **Category:** `Added`
- **Status:** `committed`
- **Tier:** `full`
- **Commits Made in This Specific Work:** `1 Commit (`38221ec`)`
  - Commit `38221ec` (`2026-12-01T19:43:51Z`): `feat(macos): port fetch-logos with native macOS config, Apple pixelmark, and installer support`
- **Files Touched Summary:** `10 files changed, 231 insertions(+), 18 deletions(-)`

### 1. In-Depth Executive Summary of Work

Ported `fetch-logos` to macOS (Apple Silicon and Intel) while preserving every upstream Linux invariant in `AGENTS.md` (zero terminal-config scraping, zero `awk`/`which`/`uname` installer dependencies, transparent Kitty/Sixel frame rendering, and transactional user-space install/rollback). Previously, `fetch-logos` targeted only `omarchy`, `arch`, `cachyos`, and `nixos` and shelled out to GNU/Linux-only utilities (`stat -c %W`, `/proc/cpuinfo`, `nproc`, `free -b`, `df -B1 --output=...`, `lsblk`) inside its Fastfetch configs. This port adds native macOS OS detection, an Apple pixel-art silhouette mark (`assets/marks/macos.png` + 30x30 terminal bitmap), the `"M"` pixel-font glyph for `"MACOS"` wordmarks, a dedicated 16-line `config/macos.jsonc` using BSD utilities and Fastfetch 2.x native macOS modules, macOS support across `install.sh`, `update.sh`, and shell wrappers, and automated unit + render + lifecycle tests.

### 2. Exhaustive Change-by-Change & File Breakdown

- **`bin/pixelmark`** (`+37 / -1`):
  - **Functions / Classes / Symbols Modified:** `DISTRO_WORDS`, `DISTRO_MARKS`, `PIXEL_FONT`, `detect_distro()`, `set_logo_mode()`.
  - **Detailed Breakdown of Changes:** Added `"macos": "MACOS"` to `DISTRO_WORDS`; added 30x30 Apple silhouette bitmap `"macos"` to `DISTRO_MARKS`; added `"M"` 5x9 bitmap glyph to `PIXEL_FONT` so `"MACOS"` wordmarks render cleanly on all non-Omarchy logos; updated `detect_distro()` to return `"macos"` when `sys.platform == "darwin"`; added `"macos"` and `"apple"` as aliases for `"mark"` in `set_logo_mode()`.
  - **Reason & Technical Impact:** Enables automatic macOS detection, full 15-line half-block Apple pixel mark fallback, `"MACOS"` wordmarks across animated Kitty/Sixel modes, and Apple chest stamping on the `giant` logo.

- **`assets/marks/macos.png`** (`new binary file, 4,648 bytes`):
  - **Functions / Classes / Symbols Modified:** New 256x256 8-bit `GrayscaleAlpha` PNG asset.
  - **Detailed Breakdown of Changes:** Generated clean white-on-transparent Apple silhouette matching the exact dimensions, channel layout (`graya(0,0)` corner, `graya(255,1)` foreground), and 8-bit depth of `arch.png`, `cachyos.png`, and `nixos.png`.
  - **Reason & Technical Impact:** Used by `_ensure_preview_frame("mark", ...)` and `_stamp_giant_chest()` when rendering macOS logos via ImageMagick.

- **`config/macos.jsonc`** (`new file, +113 lines`):
  - **Functions / Classes / Symbols Modified:** New Fastfetch 2.x configuration matching the 16-line bracketed `[key] [value]` visual layout.
  - **Detailed Breakdown of Changes:** Configures `os` (`sw_vers -productVersion`), `age` (BSD `stat -f %B /var/db/.AppleSetupDone` falling back to `/Applications`), `kernel`, `wm`, `term`, `pkgs`, `up`, `colors` (top section `blue`), followed by native Fastfetch `cpu`, `gpu`, `memory` (60/80 thresholds), `disk` (`/` APFS usage), `drives` (single-line `diskutil list -plist physical` summary formatted as `size type`), and `display` (bottom section `green`).
  - **Reason & Technical Impact:** Replaces GNU/Linux-only shell commands with fast native macOS probes (`~0.6s` total) while keeping exact 16-line vertical alignment next to animated logos.

- **`install.sh` & `update.sh`** (`+12 / -6` and `+2 / -2`):
  - **Functions / Classes / Symbols Modified:** `usage()`, argument parser, `detect_distro()`, dependency messages.
  - **Detailed Breakdown of Changes:** Added `macos` to accepted distro arguments and saved-distro checks; added `[[ "${OSTYPE:-}" == darwin* ]] && echo "macos"` in `detect_distro()` (pure bash built-in, zero external command dependency); added Homebrew install hints (`brew install fastfetch python imagemagick`).
  - **Reason & Technical Impact:** Allows zero-argument `./install.sh` auto-detection on macOS while keeping minimal-PATH `awk`-free invariants intact.

- **`shell/fastfetch.sh` & `shell/fastfetch.fish`** (`+1 / -1` each):
  - **Functions / Classes / Symbols Modified:** `fastfetch()` mode dispatch case list.
  - **Detailed Breakdown of Changes:** Added `macos` and `apple` aliases alongside `mark`/`omarchy`.
  - **Reason & Technical Impact:** Lets macOS users run `fastfetch macos` or `fastfetch apple` directly.

- **`tests/test_suite.py`** (`+56 / -1`):
  - **Functions / Classes / Symbols Modified:** `test_all_four_distro_logos_output_15_lines`, `test_macos_pixel_font_aliases_and_preview_render`, `test_macos_install_and_uninstall_lifecycle`.
  - **Detailed Breakdown of Changes:** Extended 15-line logo test to include `macos`; added verification that `PIXEL_FONT` covers all characters in `"MACOS"`, `assets/marks/macos.png` exists, `macos`/`apple` aliases map to `mark`, ImageMagick Kitty preview frames render cleanly for `macos/{mark,hand,giant}`, and `install.sh macos` / `uninstall.sh` manage `config/macos.jsonc`, `distro`, and `.zshrc` hooks cleanly.
  - **Reason & Technical Impact:** Locks in regression coverage for macOS rendering and lifecycle behavior.

- **`README.md` & `AGENTS.md`** (`+8 / -5` and `+2 / -2`):
  - **Functions / Classes / Symbols Modified:** Supported OS/distro lists, Homebrew requirements, `PIXELMARK_DISTRO` documentation.
  - **Detailed Breakdown of Changes:** Documented macOS support, `brew install fastfetch python imagemagick`, and `macos`/`apple` aliases.
  - **Reason & Technical Impact:** Keeps user and contributor documentation aligned with supported platforms.

### 3. Verification & System Impact

- **Tests & Commands Run:**
  - `python3 -B -m unittest -v tests/test_suite.py` — `Ran 29 tests in 5.597s — OK` (including live ImageMagick Kitty-graphics preview rendering for `macos/mark`, `macos/hand`, and `macos/giant`, and full macOS install/uninstall lifecycle test).
  - `fastfetch --config config/macos.jsonc --logo none --pipe true` — `16` lines rendered in `0.616s` with accurate Apple M4 CPU/GPU cores, RAM, APFS root usage, physical drives, and 4K display output.
  - `./install.sh` — installed `macos` payload to `~/.local/share/fetch-logos`, preserved previous Fastfetch config at `~/.config/fastfetch/config.jsonc.pre-fetch-logos.bak`, hooked `~/.zshrc`, and verified `fastfetch --pipe true` rendered the 15-line Apple pixel mark aligned beside the 16-line system info block.
- **Breaking Changes / Side Effects:** None. All 4 Linux distros (`omarchy`, `arch`, `cachyos`, `nixos`) and all existing installer/theme invariants remain unchanged.

---

<a id="entry-2"></a>
## [Entry #2] 2026-12-01T19:49:09Z — Auto-scale and vertically center logos for tall configs and support custom separator decrypt

- **Date & Exact Timestamp:** `2026-12-01T19:49:09Z`
- **Executed By Agent:** `Antigravity (agy)` | Model: `Gemini 4 Neon (High)`
- **Category:** `Changed`
- **Status:** `committed`
- **Tier:** `full`
- **Commits Made in This Specific Work:** `1 Commit (`154fd08`)`
  - Commit `154fd08` (`2026-12-01T19:49:09Z`): `feat(pixelmark): auto-scale and vertically center logos for tall custom configs and decrypt separator lines`
- **Files Touched Summary:** `3 files changed, 122 insertions(+), 34 deletions(-)`

### 1. In-Depth Executive Summary of Work

Upgraded `bin/pixelmark` so tall custom Fastfetch configurations (such as 30-line multi-section boxed workstation layouts) render with proportionally larger, vertically centered animated Kitty/Sixel logos and full value decrypt animations instead of a fixed 15-row top-aligned logo and static right-hand text. Standard 16-line shipped configs keep their exact original geometry (`15.3` rows, `top_pad=1`). Also fixed test isolation in two existing theme tests so a user's real `~/.config/fastfetch/palette.toml` never leaks into unit tests.

### 2. Exhaustive Change-by-Change & File Breakdown

- **`bin/pixelmark`** (`+86 / -40`):
  - **Functions / Classes / Symbols Modified:** `_strip_ansi()`, `_split_decrypt_line()`, `_compute_logo_layout()`, `_sixel_decrypt()`.
  - **Detailed Breakdown of Changes:** Extracted `_compute_logo_layout()` to auto-scale logo height up to `24.0` rows when `len(raw_lines) > 18` (with `PIXELMARK_LOGO_ROWS` env override and terminal-width clamping) and vertically center the logo via `top_pad = max(1, (n_total - logo_rows) // 2)`. Added `_split_decrypt_line()` so configs using `▸ ` or `: ` separators without `G_JUMP` cursor codes animate their values, progress bars (`━─`), and color dots (`●`) cleanly while keeping box borders static. Added proportional `row_step` and `char_step` pacing so 30-line configs finish decrypting briskly in ~2s.
  - **Reason & Technical Impact:** Preserves full user-authored Fastfetch layouts (temps, bars, storage pools, LAN telemetry) with a ~57% larger, centered animated logo.

- **`tests/test_suite.py`** (`+35 / -10`):
  - **Functions / Classes / Symbols Modified:** `test_minimal_palette_toml_avoids_gray_bleed_and_parses_tolerant`, `test_legacy_quirky_colors_toml_syntax`, `test_tall_config_logo_scaling_and_separator_decrypt_split`.
  - **Detailed Breakdown of Changes:** Isolated `os.environ["HOME"]` to temp directories in the two `colors.toml` theme tests to prevent `~/.config/fastfetch/palette.toml` leakage; added unit coverage for short vs tall layout sizing, `PIXELMARK_LOGO_ROWS` override, and `▸ ` vs border line splitting.
  - **Reason & Technical Impact:** Ensures deterministic test runs regardless of developer `~/.config/fastfetch/palette.toml` state and locks in tall-config layout regressions.

- **`README.md`** (`+1 / -0`):
  - **Functions / Classes / Symbols Modified:** Environment overrides section.
  - **Detailed Breakdown of Changes:** Documented `PIXELMARK_LOGO_ROWS=N`.
  - **Reason & Technical Impact:** Exposes manual logo height tuning for custom configs.

### 3. Verification & System Impact

- **Tests & Commands Run:**
  - `python3 -B -m unittest -v tests/test_suite.py` — `Ran 30 tests in 5.486s — OK`.
  - Layout verification on 30-line custom macOS config — `img_px=480px (~24 rows), top_pad=3, text_col=55, total_rows=30`.
  - `./install.sh` — updated `~/.local/share/fetch-logos/bin/pixelmark` while preserving locally customized `~/.config/fastfetch/config.jsonc`.
- **Breaking Changes / Side Effects:** None. Standard 16-line distro configs retain identical 15-row geometry and timing.

---

<a id="entry-3"></a>
## [Entry #3] 2026-12-01T19:52:28Z — Add macOS preview screenshot and rewrite README with upstream fork attribution and macOS guides

- **Date & Exact Timestamp:** `2026-12-01T19:52:28Z`
- **Executed By Agent:** `Antigravity (agy)` | Model: `Gemini 4 Neon (High)`
- **Category:** `Changed`
- **Status:** `committed`
- **Tier:** `full`
- **Commits Made in This Specific Work:** `1 Commit (`8597e29`)`
  - Commit `8597e29` (`2026-12-01T19:52:28Z`): `docs(readme): credit upstream HANCORE-linux fork, add macOS install guide and showcase screenshot`
- **Files Touched Summary:** `2 files changed, 100 insertions(+), 24 deletions(-)`

### 1. In-Depth Executive Summary of Work

Rewrote `README.md` and added a visually verified macOS terminal showcase screenshot (`assets/macos-preview.png`) so the GitHub repository (`Talhamehar007/fetch-logos`) clearly attributes upstream `HANCORE-linux/fetch-logos`, highlights all macOS fork additions, and provides end-to-end Homebrew installation, custom `palette.toml` theming, and custom Fastfetch config preservation instructions.

### 2. Exhaustive Change-by-Change & File Breakdown

- **`assets/macos-preview.png`** (`new binary file, ~296 KB`):
  - **Functions / Classes / Symbols Modified:** New `1180x560` macOS Ghostty showcase PNG asset.
  - **Detailed Breakdown of Changes:** Rendered using `bin/pixelmark`'s real `_theme_remap`, `_draw_distro_wordmark("MACOS")`, and `_draw_red_eyes` on `assets/cyber-samurai.png` with the cyan/blue/magenta palette alongside sanitized `config/macos.jsonc` output (zero personal hostnames, IPs, or local paths).
  - **Reason & Technical Impact:** Gives GitHub visitors an immediate visual preview of the macOS Kitty-graphics rendering above the fold.

- **`README.md`** (`+100 / -24`):
  - **Functions / Classes / Symbols Modified:** Header, What This Fork Adds, Requirements, Quick Install, Keeping Custom Configs, Customizing Colors (`palette.toml`), Usage, Environment Overrides, Credits & License.
  - **Detailed Breakdown of Changes:** Added explicit fork credit to `https://github.com/HANCORE-linux/fetch-logos` at top and bottom, embedded `assets/macos-preview.png`, updated clone URL to `https://github.com/Talhamehar007/fetch-logos.git`, added macOS Homebrew install steps, documented restoring and keeping custom Fastfetch configs, added a ready-to-paste `~/.config/fastfetch/palette.toml` block, and documented `PIXELMARK_LOGO_ROWS`.
  - **Reason & Technical Impact:** Makes the fork self-documenting for macOS and Linux users while honoring upstream attribution.

### 3. Verification & System Impact

- **Tests & Commands Run:**
  - `python3 -B -m unittest -v tests/test_suite.py` — `Ran 30 tests in 6.722s — OK`.
  - Visual inspection of `assets/macos-preview.png` — verified clean alignment, color swatches, banner typography, and zero personal data.
- **Breaking Changes / Side Effects:** None. Documentation and preview asset changes only.

---

<a id="entry-4"></a>
## [Entry #4] 2026-12-20T21:36:23Z — Fix O/Y Wordmark Residue on IM7, Add 2x Retina HiDPI Mode & 4 New 800x800 Logos

- **Date & Exact Timestamp:** `2026-12-20T21:36:23Z`
- **Executed By Agent:** `Antigravity (agy)` | Model: `Gemini Neon (High)`
- **Category:** `Fixed`
- **Status:** `committed`
- **Tier:** `full`
- **Commits Made in This Specific Work:** `1 Commit (`51c2d66`)`
  - Commit `51c2d66` (`2026-12-20T21:36:23Z`): `fix(pixelmark): erase OMARCHY cleanly on IM7, add 2x Retina HiDPI mode, and ship 4 new 800x800 logos`
- **Files Touched Summary:** `10 files changed, 150 insertions(+), 55 deletions(-)`

### 1. In-Depth Executive Summary of Work

All 14 reveal logos on non-Omarchy distros (macOS, Arch, CachyOS, NixOS) were rendering with leftover `O` and `Y` characters flanking the replaced distro wordmark (e.g., `OMACOSY` instead of `MACOS`). Root-cause diagnosis revealed that ImageMagick 7 ignores `-compose Copy` on MVG `-draw "rectangle ..."` calls when erasing transparent PNG regions, turning the wordmark erase pass in `_ensure_reveal_frames()` and `_ensure_preview_frame()` into a silent no-op.

This change fixes the erase pass permanently with an ImageMagick 6 & 7 compatible `-compose DstOut -composite` helper (`_erase_wordmark_box`), upgrades Kitty/Ghostty rendering to crisp 2× Retina HiDPI (`up to 960px` mapped via `c=/r=` cell dimensions, `Catrom` resampling, `PIXELMARK_HIRES=0|1`), bumps the frame cache version to `v10`, and adds 4 brand-new high-res `800×800` monochrome 16-bit pixel-art logos (`phoenix`, `astro`, `kraken`, `anubis` — expanding the collection from 16 to 20 modes).

### 2. Exhaustive Change-by-Change & File Breakdown

- **`bin/pixelmark`** (`+89 / -49`):
  - **Functions / Classes / Symbols Modified:** `PHOENIX_SRC`, `ASTRO_SRC`, `KRAKEN_SRC`, `ANUBIS_SRC`, `MODES`, `PICK_ITEMS`, `set_logo_mode`, `_to_sixel`, `_kitty_image`, `_kitty_hires_px`, `_erase_wordmark_box`, `_theme_remap`, `_cache_key`, `_ensure_hand_frames`, `_ensure_reveal_frames`, `REVEAL_SPECS`, `_ensure_preview_frame`, `_sixel_decrypt`, `pick`.
  - **Detailed Breakdown of Changes:** Replaced both broken `-compose Copy -fill none -draw rectangle` calls with `_erase_wordmark_box()` (`-compose DstOut -composite`), bumped cache key tag `v9 → v10` (incorporating optional `c×r` geometry), added optional `cols`/`rows` cell-sizing parameters to `_kitty_image()` + `_kitty_hires_px()` 2× Retina HiDPI rendering (up to `960px`), switched `_theme_remap()` resize to `-filter Catrom`, and wired 4 new `800×800` reveal specs with exact glowing eye / visor lens coordinates.
  - **Reason & Technical Impact:** Completely eliminates `O`/`Y` (`OMACOSY`) residue on all 20 logos across ImageMagick 6 and 7, delivers noticeably sharper Retina rendering in Ghostty/Kitty, and expands the logo roster to 20 modes.
- **`assets/cyber-phoenix.png`** (`new, 141 KB`), **`assets/cyber-astronaut.png`** (`new, 107 KB`), **`assets/cyber-kraken.png`** (`new, 136 KB`), **`assets/cyber-anubis.png`** (`new, 107 KB`):
  - **Detailed Breakdown of Changes:** Four brand-new `800×800` pure 8-bit grayscale 16-bit pixel-art logos on `#000000` with clean bottom margin, crisp monochrome side ornaments, and authentic `OMARCHY` wordmark cleanly erasable for macOS/Arch/CachyOS/NixOS.
  - **Reason & Technical Impact:** Adds 4 high-resolution retro-cyber themes matching the existing visual language.
- **`assets/header.png`** (`updated, 336 KB`):
  - **Detailed Breakdown of Changes:** Rebuilt 5×4 20-logo high-res showcase gallery reflecting all fixed `MACOS` logos + the 4 new designs.
- **`shell/fastfetch.sh`** (`+1 / -1`) & **`shell/fastfetch.fish`** (`+1 / -1`):
  - **Detailed Breakdown of Changes:** Added `phoenix|firebird|astro|astronaut|cosmonaut|space|kraken|leviathan|octopus|squid|anubis|jackal|pharaoh` dispatch aliases.
- **`README.md`** (`+7 / -2`):
  - **Detailed Breakdown of Changes:** Documented 20 logo modes, the 4 new 800×800 hi-res modes, and `PIXELMARK_HIRES=0|1`.
- **`tests/test_suite.py`** (`+52 / -2`):
  - **Functions / Classes / Symbols Modified:** `test_pick_non_interactive_lists_all_modes`, `test_erase_wordmark_box_clears_omarchy_and_hires_new_modes`.
  - **Detailed Breakdown of Changes:** Added regression test verifying `_erase_wordmark_box` zeroes 100% of alpha inside `erase_box` on IM6/IM7, verifying Kitty `c=/r=` HiDPI headers, and verifying all 4 new modes render cleanly on `macos`.

### 3. Verification & System Impact

- **Tests & Commands Run:**
  - `python3 -B -m unittest -v tests/test_suite.py` — `Ran 31 tests in 5.138s — OK`.
  - Full 20-logo `720×720` macOS Kitty pipeline contact sheet visual inspection — verified zero `O`/`Y` leftovers across all 20 logos and exact glowing red eye / visor lens alignment on `phoenix`, `astro`, `kraken`, `anubis`.
  - `./install.sh macos` — synced local install cleanly while preserving user's modified `~/.config/fastfetch/config.jsonc` (SHA-256 identical before/after) and purged stale `v9` cache.
  - `python3 ~/.agents/skills/detailed-changelog/scripts/changelog.py lint` — verified Entry #4 integrity.
- **Breaking Changes / Side Effects:**
  - Cache key bumped to `v10`; first render of each mode rebuilds crisp 2× HiDPI frames automatically. Existing user configs and aliases remain 100% compatible.

---

<a id="entry-5"></a>
## [Entry #5] 2026-12-20T21:46:44Z — Add High-Res 800x800 Text-Free Cyber-Anime Girl Logo (fastfetch anime)

- **Date & Exact Timestamp:** `2026-12-20T21:46:44Z`
- **Executed By Agent:** `Antigravity (agy)` | Model: `Gemini Neon (High)`
- **Category:** `Added`
- **Status:** `committed`
- **Tier:** `full`
- **Commits Made in This Specific Work:** `1 Commit (`915a1da`)`
  - Commit `915a1da` (`2026-12-20T21:46:44Z`): `feat(logos): add 800x800 text-free cyber-anime girl logo mode (fastfetch anime)`
- **Files Touched Summary:** `6 files changed, 20 insertions(+), 11 deletions(-)`

### 1. In-Depth Executive Summary of Work

Added a 21st logo mode (`anime`) featuring an `800×800` pure monochrome 16-bit PC-98 / cyber-noir anime girl portrait (`assets/cyber-anime.png`) rendered completely text-free on every OS (macOS, Omarchy, Arch, CachyOS, NixOS). Updated `bin/pixelmark` to support wordmark-free reveal specs (`erase_box=None, draw_box=None`) so the artwork fills the canvas cleanly with zero wordmark overlay while retaining the smooth upward reveal animation and 2× Retina HiDPI theme gradient remapping.

### 2. Exhaustive Change-by-Change & File Breakdown

- **`assets/cyber-anime.png`** (`new, 199 KB`):
  - **Detailed Breakdown of Changes:** `800×800` 8-bit pure grayscale PNG (PC-98 Bayer-dithered cyber-anime girl portrait on `#000000`, zero text, zero borders).
  - **Reason & Technical Impact:** Provides a crisp text-free anime portrait that adapts smoothly to any terminal theme palette.
- **`bin/pixelmark`** (`+12 / -4`):
  - **Functions / Classes / Symbols Modified:** `ANIME_SRC`, `MODES`, `PICK_ITEMS`, `set_logo_mode`, `REVEAL_SPECS`, `_ensure_reveal_frames`, `_ensure_preview_frame`.
  - **Detailed Breakdown of Changes:** Registered `anime` (aliases `girl`, `waifu`, `cyber-girl`) with `(ANIME_SRC, None, None, None, "up")` and guarded erase/wordmark calls on `erase_box is not None` / `draw_box is not None`.
  - **Reason & Technical Impact:** Allows pure text-free artwork modes without breaking wordmark-bearing modes.
- **`shell/fastfetch.sh`** (`+1 / -1`) & **`shell/fastfetch.fish`** (`+1 / -1`):
  - **Detailed Breakdown of Changes:** Added `anime|girl|waifu|cyber-girl` shell wrapper aliases.
- **`README.md`** (`+3 / -2`) & **`tests/test_suite.py`** (`+3 / -3`):
  - **Detailed Breakdown of Changes:** Documented 21 total modes including `fastfetch anime` and extended non-interactive picker and HiDPI preview regression tests to cover `anime`.

### 3. Verification & System Impact

- **Tests & Commands Run:**
  - `python3 -B -m unittest -v tests/test_suite.py` — `Ran 31 tests in 5.429s — OK`.
  - Visual inspection of `720×720` themed Kitty render (`anime_vis.png`) — verified crisp cyan-blue-violet gradient remapping, Bayer dithering, and zero text.
  - `./install.sh macos` — synced local install cleanly while preserving user's `~/.config/fastfetch/config.jsonc`.
  - `python3 ~/.agents/skills/detailed-changelog/scripts/changelog.py lint` — verified Entry #5 integrity.
- **Breaking Changes / Side Effects:**
  - None. Purely additive 21st logo mode.

---
