# 🏎️ Top Gear 2 Recomp

**A native Windows & Linux reimplementation of Top Gear 2.**

Top Gear 2 Recomp is an independent reimplementation of the classic SNES racing game, built for Windows x64 and Linux x64 using .NET 10 Native AOT.

The project aims to preserve the original gameplay while introducing modern improvements to graphics, presentation, and overall experience — without requiring an external emulator.

> **BYOR — Bring Your Own ROM:** No copyrighted game ROMs or original game assets are distributed with this project.

[Download Latest Release](https://github.com/Undeon/tg2-recomp/releases/latest) · [Report a Bug](https://github.com/Undeon/tg2-recomp/issues) · [Changelog](changelog.md) · [YouTube](https://www.youtube.com/@Undeon) · [Patreon](https://www.patreon.com/cw/Undeon)

---

| ![Title Screen](screenshots/titlescreen.png) | ![Main Screen](screenshots/mainscreen.png) |
| :---: | :---: |
| ![Advanced Options 1](screenshots/advopt1.png) | ![Advanced Options 2](screenshots/advopt2.png) |
| ![Password Screen](screenshots/passwordscreen.png) | ![Race Details](screenshots/racedetails.png) |
| ![Gameplay 1](screenshots/gameplay1.png) | ![Gameplay 2](screenshots/gameplay2.png) |
| ![Gameplay 3](screenshots/gameplay3.png) | ![Race Results](screenshots/raceresults.png) |

## ✨ Features

- **Native PC Application:** Compiled using .NET 10 Native AOT for Windows x64 and Linux x64.
- **No External Emulator:** Runs independently without requiring a SNES emulator.
- **Native Widescreen:** 16:9 presentation without simply stretching the original image.
- **CRT Display Options:** Classic 4:3 presentation and CRT bezels.
- **Integer Scaling:** Preserves pixel sharpness when scaling the image.
- **Optional Enhancement Toggles:** Toggleable fixes for 1P engine sound, KM/H speedometer conversion, and AI deceleration.
- **Save States:** Ten save slots to save and restore game progress.
- **Multiplayer:** Support for one or two players.
- **Localization:** English and Brazilian Portuguese.
- **Lightweight:** No advertisements, telemetry, or internet connection required.
- **Controller Support:** Native SDL3 gamepad support for up to 2 players with hot-plug (Xbox, PlayStation, Nintendo, 8BitDo, etc).
- **Free:** The project is completely free to download and use.

## 📥 Download & Installation

Download the latest release from the official GitHub releases page:

**[⬇️ Download Top Gear 2 Recomp](https://github.com/Undeon/tg2-recomp/releases/latest)**

### Installation

1. Download `TopGear2-Recomp-win-x64.zip` (Windows) or `TopGear2-Recomp-linux-x64.tar.gz` (Linux).
2. Extract the archive to a folder of your choice.
3. Obtain your own legal copy of the original **Top Gear 2 (USA)** ROM.
4. Place the ROM inside the `rom/` directory or alongside the executable.
5. Run `Top Gear 2 Recomp.exe` (Windows) or the Linux binary.

No external emulator or separate .NET installation is required to run the published release.

### Required ROM

The application requires a clean, headerless ROM image corresponding to the original US release of Top Gear 2.

| Property | Value |
|---|---|
| Game | Top Gear 2 (USA) |
| Supported extensions | `.sfc`, `.smc` |
| File size | 1,048,576 bytes (1 MiB) |
| SHA-256 | `76B2702C4BE8B668C1017F2817C280283C275EAA41535BF6FFA8B2D2220B68C6` |
| SHA-1 | `8AC5DAB79B319DEB525DE73F9A51877DF7A7ED9F` |
| CRC32 | `2B88BEE8` |

The ROM filename does not matter, provided it uses a supported extension and matches the expected ROM image.

> **Important:** This project does not provide, host, or distribute ROM files. Users are responsible for obtaining and using their own legal copies.

## 🎮 Features in Detail

### Advanced Options

The scrollable **ADVANCED OPTIONS** submenu provides control over display presentation as well as optional gameplay and audio fixes.

Available options include:

| Option | Description |
|---|---|
| Fullscreen | Run the game in fullscreen mode. |
| CRT 4:3 | Classic 4:3 display presentation. |
| Widescreen 16:9 | Native widescreen presentation. |
| Integer Scaling | Integer-based image scaling. |
| Integer Overscale | Overscaled integer presentation. |
| CRT Bezels | CRT-style decorative bezels. |
| Engine Sound Fix | Loads the Player 1 engine sample into DSP slot `1C` in single-player mode. |
| KM/H Fix | Optional corrected KM/H speedometer conversion. |
| AI Decel Fix | Optional corrected AI deceleration behavior. |

Preferences are saved automatically. Incompatible display combinations are handled automatically to prevent conflicting settings.

### Native Widescreen

Widescreen support goes beyond simply stretching the original image.

Multiple game screens have been adapted to a native internal resolution of **400 × 224 pixels**, preserving image proportions and avoiding distortion.

Adapted screens include:

- Main menus and configuration screens.
- Track selection and introduction screens.
- Password and continue screens.
- Race results.
- Qualification screens.
- Single-player and two-player races.

The project also includes native 4K graphical elements, including bezels and backgrounds adapted to different display formats.

### Save States

The built-in Save State system allows players to save and restore their current game state independently of the original progression system.

A total of ten save slots are available.

| Key | Function |
|---|---|
| `F1` | Save to the selected slot. |
| `F2` | Select the previous slot. |
| `F3` | Select the next slot. |
| `F4` | Load the selected slot. |

Save States include race progression, pause and finish states, and audio state information.

The system also provides visual notifications for save and load operations, along with handling for outdated or incompatible files.

### Gameplay Accuracy & Physics

The reimplementation aims to reproduce the original Top Gear 2 gameplay behavior, including details of its physics simulation.

Improvements include:

- Steering calculations based on actual simulation speed.
- More accurate centrifugal force during cornering.
- Corrections to steering response, drifting, and full-RPM launch wheelspin behavior.
- Improved friction handling across curbs, grass, dirt, sand, and snow.
- Corrected collision processing order near track boundaries.
- Animated dust, grass, and dirt particles generated by rear wheels.
- Tire smoke effects when driving over curbs.
- Accurate speedometer and post-finish autopilot speed calculations matching the original ROM.

## 🌎 Localization

Top Gear 2 Recomp currently supports:

- English (`en-US`)
- Brazilian Portuguese (`pt-BR`)

The game language can be configured through `TopGear2.cfg`:

```ini
Language=en-US
```

Or:

```ini
Language=pt-BR
```

## ⚙️ Configuration

The `TopGear2.cfg` file allows players to customize game settings.

The main configuration sections include:

- `[P1]`: Player 1 settings and key bindings.
- `[P2]`: Player 2 settings and key bindings.
- `[Game]`: General game preferences.

Display and enhancement settings can also be configured directly through the ADVANCED OPTIONS menu.

It is recommended to close the game before manually editing the configuration file.

## 🔒 Security & Integrity

Top Gear 2 Recomp does not use telemetry and does not require an internet connection to operate.

Published releases provide SHA-256 hashes to help users verify file integrity.

### Version 0.2.1 Checksums

| File | Size | SHA-256 |
|---|---:|---|
| `Top Gear 2 Recomp.exe` | 2.58 MB | `574FA75DB86137098D4DB66E5E72D6ABD94B5C64FB5AFD9339F9283B224A23C4` |
| `assets.pak` | 11.65 MB | `F2548C851947BB074FD9BCE2C2163CF16714FCC762A25AA0790B8162FA733298` |
| `TopGear2-Recomp-win-x64.zip` | 13.83 MB | `459F4AE0997A3D4D09D586DEE5FF184C3455A3A180863A6E5C488A7F25855D7A` |
| `TopGear2-Recomp-linux-x64.tar.gz` | 12.56 MB | `39592AC79AF090001D327D5CFE72278DBA32823BEF988D41CC5B5C10B5637E98` |

Windows SmartScreen may display a warning when launching the application for the first time. This can happen with executables that do not have an established Windows reputation or recognized code-signing certificate.

Always download releases from official project channels and verify their checksums before running them.

## 🛠️ Development & AI Transparency

The codebase uses AI-assisted code generation, but it is **not** the result of a simple one-shot prompt (e.g., *"make a Top Gear 2 clone in C#"*).

- **Custom Skills & Engineering Rules:** Code generation is guided by custom-built skills, strict rules, and architectural guidelines designed to enforce code quality and consistency.
- **Extensive Manual Validation:** Physics, 60 FPS timing, widescreen projection, audio, and UI are continuously tested, debugged, and validated against the original SNES behavior.
- **Iterative Refinement:** Every subsystem goes through repeated cycles of regression testing, bug fixing, and refactoring rather than accepting raw generated output.

AI is used as a code synthesis tool; architecture, quality standards, debugging, and final verification are human-driven.

## 🤝 Contributing

Although the reimplementation source code is private, contributions related to documentation, localization, and bug reports are welcome.

You can contribute by:

- **Reporting Issues:** Report bugs or suggest improvements through [GitHub Issues](https://github.com/Undeon/tg2-recomp/issues).
- **Submitting Pull Requests:** Contribute community translations and documentation improvements through [Pull Requests](https://github.com/Undeon/tg2-recomp/pulls).

## 📌 About

Top Gear 2 Recomp is an independent project dedicated to reimplementing a classic racing game.

This project is not affiliated with, sponsored by, or endorsed by Nintendo, Kemco, or any of the respective rights holders of Top Gear 2.

The reimplementation source code is proprietary and closed-source to prevent unauthorized reuse of the development work.

The project is and will remain free to download and use.

**Thank you for supporting the project and keeping the legacy of Top Gear 2 alive!** 🏁
