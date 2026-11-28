<p align="center">
  <img src="assets/brand/logo-horizontal.png" width="520" alt="BeastEmu · Beast Edition">
</p>

<p align="center"><strong>Your Game Boy, Game Boy Color and Game Boy Advance classics, together in one place.</strong></p>
<p align="center"><a href="README.md">Português</a> · <strong>English</strong></p>

BeastEmu is a free, open-source emulator for **Windows x64**, built with Flutter/Dart. Beast Edition brings your library, controls and progress together in a dark interface with the project's dragon identity.

## Download BeastEmu

**[Get the official v0.2.0-beta.1 release →](https://github.com/Beastpsych/BeastEmu/releases/tag/v0.2.0-beta.1)**

| Package | Getting started |
|---|---|
| [Windows x64 installer](https://github.com/Beastpsych/BeastEmu/releases/download/v0.2.0-beta.1/BeastEmu-0.2.0-beta.1%2B4-Windows-x64-Setup.exe) | Installs for your Windows account, creates shortcuts and updates the previous public version. |
| [Windows x64 portable ZIP](https://github.com/Beastpsych/BeastEmu/releases/download/v0.2.0-beta.1/BeastEmu-0.2.0-beta.1%2B4-Windows-x64-Portable.zip) | Extract the complete folder and open `beastemu.exe`. Data stays in your Windows profile. |

This is a **pre-release** for Windows 10/11 x64. The installer **does not have an Authenticode digital signature**. Install Microsoft's [Visual C++ v14 Redistributable x64](https://aka.ms/vc14/vc_redist.x64.exe) if requested. Verify your download against the official [SHA256SUMS.txt](https://github.com/Beastpsych/BeastEmu/releases/download/v0.2.0-beta.1/SHA256SUMS.txt).

## Three consoles, one library

| Game Boy | Game Boy Color | Game Boy Advance |
|---|---|---|
| SameBoy Libretro | SameBoy Libretro | mGBA Libretro |

Import your own `.gb`, `.gbc` and `.gba` files. Both cores and their license notices are included. Commercial ROMs and proprietary BIOS images are excluded from the distribution.

**Local Link Cable** is experimental and supports **GB/GBC**. GBA runs in single-player mode.

## See the interface

<p align="center"><img src="design/previews/inicio.png" width="960" alt="Real historical Beast Edition home screen, captured before GBA support"></p>

*Real screenshot of the earlier interface, recorded during beta 0.1. Version 0.2 adds GBA to the library. This image documents the existing visual identity.*

<details>
<summary>View the compact window and About screen</summary>

<p align="center"><img src="design/previews/janela-estreita.png" width="560" alt="Real historical screenshot of the narrow window"></p>

*Narrow window from the earlier interface.*

<p align="center"><img src="design/previews/sobre.png" width="760" alt="Real historical screenshot of the About screen"></p>

*About screen from the earlier interface. The displayed version belongs to the historical capture.*

</details>

## Play your way

| Feature | In BeastEmu |
|---|---|
| Your collection | Unified library, console filters, favorites, recent games and custom local covers. |
| Your progress | Normal cartridge saves, five manual state slots and a separate quick state per ROM. GBA supports EEPROM, SRAM and Flash saves. |
| Your controls | Remappable keyboard and Xbox/XInput gamepads, with D-pad, left stick and GBA L/R buttons. |
| Your pace | 1×–4× fast-forward, plus temporary 4× while holding Tab. Actual performance depends on your computer and game. |
| Your screen and sound | Preserved aspect ratio, configurable scaling and filtering, fullscreen, stereo audio, volume and mute. |
| Your shortcuts | F5/F9 for quick save/load, F8 for speed, Tab for temporary 4×, M for mute and F11 for fullscreen. All configurable. |

Loading a state protects the normal cartridge save until you reopen the session. Keep subsequent progress in state slots or the quick state. Fast-forward temporarily mutes audio and restores the selected volume at 1×. [Save behavior and data locations, in Portuguese](docs/beta-0.2.md).

## Start in four steps

1. **Download** the installer or portable package from the official release.
2. **Install or extract** the complete ZIP, then open BeastEmu.
3. **Import your own games** through Biblioteca → Adicionar jogos GB/GBC/GBA.
4. **Select Jogar.** Arrows/WASD move, X maps to A, Z to B, Enter to Start and Shift to Select. GBA L/R use Q/E when free of mapping conflicts, or LB/RB on XInput.

Configure controls, shortcuts, volume and video in **Configurações**. Use **Sair** and wait for the session to close when finished. The application interface currently uses Portuguese labels.

The owner confirmed manual GB/GBC/GBA tests, including FireRed and Emerald, audio, RTC, saves, controls, external tests and the 0.1.1 → 0.2 upgrade cycle. These statements describe the reported tests. Other ROMs and revisions require game-specific validation.

## Build and contribute

Development uses Flutter/Dart and native Windows helpers. You need Flutter, Visual Studio with C++, Windows SDK and the validated core DLL revisions. [Build instructions, in Portuguese](docs/desenvolvimento.md).

Read [CONTRIBUTING.md](CONTRIBUTING.md), browse [Issues](https://github.com/Beastpsych/BeastEmu/issues) or report a problem with your BeastEmu version, console and reproduction steps. Reports and contributions are welcome in Portuguese or English. Remove personal information from screenshots and logs before sharing.

| Explore | Reference |
|---|---|
| Install and upgrade | [Windows guide](docs/windows-instalador.md) · [Beta 0.2 and optional GBA Dev import](docs/beta-0.2.md) |
| Changes | [CHANGELOG](CHANGELOG.md) · [0.2 release notes](docs/release-0.2.md) |
| Code and identity | [MIT for original code](LICENSE) · [Separate brand policy](MARCA.md) |
| Cores and dependencies | [Credits](docs/terceiros.md) · [mGBA source information](docs/mGBA-fontes.md) |

<p align="center"><img src="assets/brand/symbol.png" width="64" alt="BeastEmu symbol"><br><strong>BeastEmu · Beast Edition</strong><br>Explore the project, report what you find and leave a star if you enjoy it.</p>
