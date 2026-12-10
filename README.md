<p align="center"><a href="https://alexbeavs-ps1-ports.github.io/psxrecomp-ports/"><img src="https://raw.githubusercontent.com/alexbeavs-ps1-ports/psxrecomp-ports/main/docs/assets/alexbeav-ps1-recomps-banner.png" alt="Alexbeav's PS1 Recomps" width="100%"></a></p>

# Rival Schools: United by Fate

<!-- retcomm-readme-metrics -->
[![GitHub downloads (all assets, all releases)](https://img.shields.io/github/downloads/Alexbeav/rival-schools-recomp/total)](https://github.com/Alexbeav/rival-schools-recomp/releases)
[![GitHub downloads (latest release)](https://img.shields.io/github/downloads/Alexbeav/rival-schools-recomp/latest/total)](https://github.com/Alexbeav/rival-schools-recomp/releases/latest)
[![GitHub release](https://img.shields.io/github/v/release/Alexbeav/rival-schools-recomp)](https://github.com/Alexbeav/rival-schools-recomp/releases/latest)
<!-- /retcomm-readme-metrics -->

Static recompilation of **Rival Schools: United by Fate** built on
[psxrecomp](https://github.com/mstan/psxrecomp) and
[recomp-ui](https://github.com/RetroPortingToolKit/recomp-ui).

This is an owned-input setup kit. You supply your own disc images (SLUS-00681 and
SLUS-00771) and your own SCPH-1001 (USA) BIOS dump; first-run setup generates and compiles the game on
your machine. The kit and its release archives contain no game disc, retail BIOS,
generated game code, or saved game.

| | |
|---|---|
| Region | USA |
| Disc serials | SLUS-00681 (Arcade Disc), SLUS-00771 (Evolution Disc) |
| Discs | 2 |
| Supported dumps | Redump `Rival Schools - United by Fate (USA) (Disc 1) (Arcade Disc).cue` and `(Disc 2) (Evolution Disc).cue`, as CUE/BIN or CHD |
| BIOS | SCPH-1001 (USA), 524288 bytes, SHA-256 `71af94d1e47a68c11e8fdb9f8368040601514a42a5a399cda48c7d3bff1e99d3` |

<!-- release-standard:bios -->
**BIOS:** SCPH-1001 (USA) retail BIOS, 524288 bytes, SHA-256 `71af94d1e47a68c11e8fdb9f8368040601514a42a5a399cda48c7d3bff1e99d3`. Supply your own dump; releases do not use OpenBIOS.
<!-- /release-standard:bios -->

## Setup

1. Download the setup ZIP for your platform from [Releases](https://github.com/Alexbeav/rival-schools-recomp/releases)
   and extract it into a writable folder.
2. Start `Rival_Schools` (`.exe` on Windows).
3. In the setup wizard select both disc images (the Redump CUEs, or CHDs of the
   same dumps) and your BIOS file.
4. Run Generate & rebuild and wait for the game to start. The first run compiles
   the game and takes several minutes.

On Windows the wizard downloads the portable build tools (cmake-clang-v1) or uses
cmake/ninja already on PATH. On Linux and macOS install CMake, Ninja, Python 3,
and a C/C++ compiler first. Keep a CUE and every file it references together.
Setup produces both a normal and a diagnostic build; see *Diagnostic mode* below.

<!-- retcomm-readme-launcher -->
## Retro Launcher

You can run this title **standalone** (release zip + the built-in recomp-ui
Generate & Build flow), or manage installs, updates, ROM/BIOS wiring, and queued
builds more intuitively with
**[Retro Launcher](https://github.com/RetroPortingToolKit/Retro-Launcher)** —
the Retro Compilation Manager hub for self-compiling recomps.

[Downloads](https://github.com/RetroPortingToolKit/Retro-Launcher/releases) ·
[Full README & features](https://github.com/RetroPortingToolKit/Retro-Launcher#readme)

<p align="center">
  <img src="https://raw.githubusercontent.com/RetroPortingToolKit/Retro-Launcher/main/docs/screenshots/hub-and-game-launcher.png" alt="Retro hub with a background build, next to a title’s recomp-ui launcher" width="720">
</p>

<p align="center">
  <img src="https://raw.githubusercontent.com/RetroPortingToolKit/Retro-Launcher/main/docs/screenshots/queue-and-background-build.png" alt="Background cmake build with titles queued" width="720">
</p>

Retro checks for updates, rebuilds with existing build data when possible,
shares the portable toolchain used by per-title launchers, and automates
BIOS/ROM/save plumbing so you are not stuck repeating each game’s wizard by hand.
<!-- /retcomm-readme-launcher -->

## Two discs, one install

Rival Schools: United by Fate (USA) ships on two discs that are two separate
programs: the **Arcade Disc** (disc 1, SLUS-00681) and the **Evolution Disc**
(disc 2, SLUS-00771). Setup builds both into one installation. The game window
lists both discs and starts the program on the disc you choose. Both programs
share one memory card folder, so the Evolution Disc can read the Arcade Disc's
save as it does on the console; that carry-over has not been tested on the
recompiled builds yet.

| Path | What it holds |
|---|---|
| `set.toml` | The set: its programs, which disc boots which, the shared BIOS |
| `CMakeLists.txt`, `codegen_setup.c/.h` | The set's setup program (`psxrecomp/tools/program_set.py init-host`) |
| `programs/arcade/` | The Arcade Disc's project (SLUS-00681) |
| `programs/evolution/` | The Evolution Disc's project (SLUS-00771) |

## Status

Version 0.2.0 joins both discs into one game, built on psxrecomp pin I 0.1.23
plus the one-window set launcher (psxrecomp `75c035e`). Version 0.1.x shipped the
Arcade Disc alone; the Evolution Disc was the separate repository
`rival-schools-evolution-recomp`.

- Release CI builds and package-checks Windows x64, Linux x64, macOS Apple Silicon and macOS Intel.
- Not claimed: full-game completion, audio fidelity or multiplayer. Setup and gameplay reports from Linux, macOS and Steam Deck are welcome.

Results for each version are in its [release notes](https://github.com/alexbeavs-ps1-ports/rival-schools-recomp/releases).

## Known issues

- Save carry-over from the Arcade Disc to the Evolution Disc is untested.

## Diagnostic mode

If the game crashes, freezes, or misbehaves, switch to the diagnostic build
that first-run setup already produced (no recompiling): create an empty file
named `diagnostic-mode.txt` next to `Rival_Schools_Arcade.exe` (or `Rival_Schools_Evolution_Disc.exe`) and start the game as
usual, or run `Rival_Schools_Arcade.exe --diagnostic`. Reproduce the problem, quit, then
run `Rival_Schools_Arcade.exe --collect-diagnostics`: it writes `diagnostics-<date>.zip`
next to the exe. Attach that zip to a GitHub issue on this repository with a
short description of what you did. The zip holds only the runtime's report
files, never saves, BIOS, or disc images. Delete `diagnostic-mode.txt` to go
back to normal mode. Details: `psxrecomp/docs/DIAGNOSTIC_MODE.md`.

## Legal

You must own the original game. Disc images under `disc/` are gitignored and
must never be committed. Retail BIOS dumps are not redistributed and OpenBIOS is
not shipped: this title is retail-BIOS-only, so first-run Generate needs your own
legally dumped SCPH-1001 image.

Default app icon: `programs/arcade/assets/psxrecomp.ico` (and `.png` / `.svg`) — Retro-themed controller mark from `psxrecomp/assets/`. Windows builds embed it via `APP_ICON`.

Box art is not shipped in this kit or its repository. Redistribution permission for third-party cover images is unresolved, so the launcher runs without one.

## About this project

This project was developed with AI assistance. AI assists with code,
documentation, and investigation; Alex tests the game and makes release
decisions. Validation claims describe only the tests actually performed.

## Credits and licenses

Framework: [psxrecomp](https://github.com/mstan/psxrecomp), built from the
pinned fork commit named by the `psxrecomp` submodule. Launcher:
[recomp-ui](https://github.com/RetroPortingToolKit/recomp-ui), pinned by the
`recomp-ui` submodule. This kit's own files are under [LICENSE](LICENSE); third-party
notices are in [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md), and the framework
and launcher licenses remain in their source directories. The original game and its
trademarks belong to their respective owners.

<!-- retcomm-readme-raid -->
---

<p align="center">
  <sub><b>R.A.I.D. — Retro AI Development</b> · a Discord for AI-assisted retro reverse-engineering, decomp &amp; recomp</sub>
</p>

<p align="center">
  <a href="https://discord.gg/Ad9BwSzctP"><img src=".github/raid-discord.png" alt="Join the Retro AI Development (R.A.I.D.) Discord" width="200"></a>
</p>
<!-- /retcomm-readme-raid -->
