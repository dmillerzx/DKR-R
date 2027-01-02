# 📱 DKR-R — Community Android & Handheld Port

<p align="center">
  <a href="https://github.com/dmillerzx/DKR-R/releases/latest">
    <img src="https://img.shields.io/github/v/release/dmillerzx/DKR-R?label=Latest%20Android%20APK&color=brightgreen&style=for-the-badge" alt="Latest Android APK">
  </a>
  <a href="https://github.com/dmillerzx/DKR-R/releases">
    <img src="https://img.shields.io/badge/Platform-Android%20arm64--v8a-blue?style=for-the-badge&logo=android" alt="Platform: Android arm64-v8a">
  </a>
  <img src="https://img.shields.io/badge/Graphics-Vulkan%201080p%2060FPS-red?style=for-the-badge&logo=vulkan" alt="Vulkan 1080p 60FPS">
  <a href="https://apps.obtainium.imranr.dev/redirect?r=obtainium://add/https://github.com/dmillerzx/DKR-R">
    <img src="https://img.shields.io/badge/Updates-Obtainium%20Ready-purple?style=for-the-badge" alt="Obtainium Ready">
  </a>
  <img src="https://img.shields.io/badge/Verified-Retroid%20Pocket%205-blueviolet?style=for-the-badge" alt="Verified on Retroid Pocket 5">
  <a href="https://github.com/dmillerzx/DKR-R/blob/main/LICENSE">
    <img src="https://img.shields.io/github/license/dmillerzx/DKR-R?style=for-the-badge&color=lightgrey" alt="License">
  </a>
  <img src="https://img.shields.io/badge/Game%20Data-BYOD%20Required-blue?style=for-the-badge" alt="BYOD Required">
  <a href="https://github.com/sponsors/dmillerzx">
    <img src="https://img.shields.io/badge/Sponsor-%40dmillerzx-pink?style=for-the-badge&logo=githubsponsors" alt="Sponsor @dmillerzx">
  </a>
  <a href="https://ko-fi.com/dmillerzx">
    <img src="https://img.shields.io/badge/Ko--fi-%40dmillerzx-FF5E5B?style=for-the-badge&logo=ko-fi&logoColor=white" alt="Ko-fi @dmillerzx">
  </a>
  <a href="https://droidports.com/games/diddy-kong-racing/">
    <img src="https://img.shields.io/badge/Listed%20on-DroidPorts-2ea44f?style=for-the-badge" alt="Listed on DroidPorts">
  </a>
  <br>
  <a href="https://github.com/dmillerzx/DKR-R/issues">
    <img src="https://img.shields.io/github/issues/dmillerzx/DKR-R?style=for-the-badge&color=orange" alt="GitHub Issues">
  </a>
  <a href="https://github.com/dmillerzx/DKR-R/releases">
    <img src="https://img.shields.io/github/downloads/dmillerzx/DKR-R/total?style=for-the-badge&color=teal" alt="Total Downloads">
  </a>
  <a href="https://github.com/dmillerzx/DKR-R/commits/main">
    <img src="https://img.shields.io/github/last-commit/dmillerzx/DKR-R/main?style=for-the-badge&label=Last%20Commit&color=blue" alt="Last Commit">
  </a>
  <a href="https://github.com/dmillerzx/DKR-R/actions/workflows/build-android.yml">
    <img src="https://img.shields.io/github/actions/workflow/status/dmillerzx/DKR-R/build-android.yml?branch=main&style=for-the-badge&label=Android%20CI" alt="Android CI">
  </a>
</p>

> [!NOTE]
> **Native Android-Only Fork**: This repository is a community-driven fork maintained by [dmillerzx](https://github.com/dmillerzx) dedicated **exclusively to native Android (`arm64-v8a`) handheld releases** — actively maintained and verified on the **Retroid Pocket 5** (Qualcomm Snapdragon 865, Adreno 650, Android 13) and compatible Snapdragon / Adreno handhelds.
>
> * **Android Releases Only**: We do **not** publish Windows, Linux, macOS, or Steam Deck releases from this repository. For official desktop builds and full documentation, visit [ThatGuyMcd/DKR-R](https://github.com/ThatGuyMcd/DKR-R).
> * **Issue Reporting**: Please report Android-specific issues on [dmillerzx/DKR-R/issues](https://github.com/dmillerzx/DKR-R/issues) rather than upstream desktop trackers.
> * **No Game Assets**: This repository and its releases contain **no game data or ROMs**. You must provide your own legally obtained **Diddy Kong Racing (US v1.0, US Rev A / v1.1, or Japan v1.0 for offline play)** ROM.

> [!TIP]
> **Save Data & Checksum Verification**: Save files and runtime logs live in `/sdcard/Android/data/io.github.thatguymcd.dkrr.preview/files/` (back up this folder before uninstalling if a signing key ever rotates). Every release includes a `.sha256` file (`sha256sum -c DKR-R-*-Android-arm64.apk.sha256`).

### 📱 Captured on Retroid Pocket 5 (1080p Widescreen, Vulkan, 60 FPS)

| Android Launcher | 16:9 3D Intro / Title | 16:9 In-Game |
| :---: | :---: | :---: |
| ![DKR-R Android Launcher on RP5](docs/assets/android-rp5/launcher.png) | ![Diddy Kong Racing 16:9 Title on RP5](docs/assets/android-rp5/title.png) | ![Diddy Kong Racing 16:9 In-Game on RP5](docs/assets/android-rp5/gameplay.png) |

---

### Upstream vs. This Fork

> **Latest Verified Build:** [`v1.0.27-android-r1`](https://github.com/dmillerzx/DKR-R/releases/latest) — verified 1080p 60 FPS on Retroid Pocket 5 (Snapdragon 865 / Adreno 650)

| | Upstream (`ThatGuyMcd/DKR-R`) | This Fork (`dmillerzx/DKR-R`) |
| :--- | :--- | :--- |
| **Target Hardware** | Desktop / Steam Deck | Android `arm64-v8a` handhelds (RP5 primary target) |
| **APK Releases / Obtainium** | Desktop-first releases | Signed, Obtainium-ready APKs + `.sha256` checksums |
| **Key Additions** | Core recomp, Track Lab, 8-player online | Mobile TBDR clamping, Adreno 650/8xx crash guards, PowerVR texture-decode barrier, 16:9 60 FPS handheld defaults, SAF ROM picker |
| **Issue Tracker** | Upstream desktop tracker | [Android Issues](https://github.com/dmillerzx/DKR-R/issues) |

### What Makes This Android Fork Different

| Feature | Android Handheld Implementation |
| :--- | :--- |
| **Mobile TBDR Tuning** | Clamps internal resolution to `2x`/`1x`, `MSAA2x`, `ColorFormat::Standard`, `idleWorkActive = false`, and anisotropy `<= 4x` to prevent Adreno tile-memory stalls |
| **Adreno 650/8xx & PowerVR Guards** | Disables `water_ray_queries` on Android/Adreno (upstreamed in `73002c8`), adds Pixel 10 PowerVR texture-decode barriers (`12586e61`), surfaces native `ApplicationExitInfo` startup crash dialogs, and guards null `vkCreate*Pipelines` handles |
| **Upstream v1.0.29 Parity** | Tracks `ThatGuyMcd/DKR-R` `v1.0.29` (`73002c8`) with Online Adventure independent vehicles & seat recovery, Android animation residency budget, empty-ring UV guard, 8-player online lobbies / `JOINTVENTURE` co-op, and Japan v1.0 offline ROM support |
| **Handheld Defaults** | Defaults to Modern 60 FPS interpolated presentation, `16:9` widescreen, sky-reflection water, and `sensorLandscape` orientation |
| **HUD & Shadow Restoration** | Restores HUD visibility and shadow-scope environment color across modern presentation passes |
| **Android Lifecycle & SAF** | `WindowInsetsController` sticky immersive mode, in-app SAF ROM import, and `DKRCrashReports` diagnostics |

---

### Exact Required Files & Checksums

DKR-R accepts `.z64` (big-endian), `.v64` (byte-swapped), or `.n64` (little-endian) dumps and normalizes them into a canonical 12 MiB big-endian image (`12,582,912` bytes) before verifying the `XXH3_64bits` hash in [`runtime-recomp/src/game/rom_revision.hpp`](runtime-recomp/src/game/rom_revision.hpp).

| ROM Revision | Size | Canonical `.z64` `XXH3_64` | Support Scope |
| :--- | :--- | :--- | :--- |
| **Diddy Kong Racing (USA) v1.0** (`us.v77`) | `12,582,912` bytes | `0x68512C37A6FDA951` | Full support: Offline, 8-player Online, Speedrunning, `JOINTVENTURE` co-op, & legacy `.xdelta` mods |
| **Diddy Kong Racing (USA) Rev A / v1.1** (`us.v80`) | `12,582,912` bytes | `0xB55D4348B9AB07F5` | Full support: Offline, 8-player Online, Speedrunning, & `JOINTVENTURE` co-op *(legacy `.xdelta` mods still need US v1.0 once to install)* |
| **Diddy Kong Racing (Japan) v1.0** (`jpn.v79`) | `12,582,912` bytes | `0x7284BE6C25315461` | Offline play only *(online lobbies & speedrunning require US v1.0 or US v1.1)* |
| **Diddy Kong Racing (Europe / PAL)** (`pal.v80`) | `12,582,912` bytes | `0xE7261E57ABFD6AA1` | Temporarily disabled upstream |

---

<a id="downloads"></a>

### 🎮 Android Quick Start & Hardware Compatibility

1. **Download**: Grab the latest `DKR-R-*-Android-arm64.apk` from [GitHub Releases](https://github.com/dmillerzx/DKR-R/releases/latest).
2. **ROM Selection (In-App Picker)**: Provide an authentic **US v1.0, US Rev A (v1.1), or Japan v1.0 (offline)** Diddy Kong Racing ROM (`.z64`, `.n64`, or `.v64`). No manual folder placement or storage permission is required — on first launch, scroll down in **Play**, tap **Browse for ROM...** → **System File Picker**, and select your ROM from Downloads or your MicroSD card (e.g., `<MicroSD>/ROMs/n64/`). *(Note: Legacy `.xdelta` mods require a clean US v1.0 ROM once to install.)*
3. **Diagnostic Logs**: Runtime and GPU logs are mirrored to `Android/data/io.github.thatguymcd.dkrr.preview/files/runtime.log` (and `rt64.log`), and can also be exported as a ZIP from **About DKR-R → Support**.
4. **Verified Handheld Hardware**:
   - **Retroid Pocket 5 / 4 Pro**: Locked 60 FPS interpolated presentation at native 1080p.
   - **Ayn Odin 1 / Odin 2**: Full hardware acceleration across Snapdragon 845 / 865 / 8 Gen 2 chipsets.
5. **Obtainium Auto-Updates**: Add `https://github.com/dmillerzx/DKR-R` in Obtainium with APK filter `DKR-R-.*-Android-arm64\.apk$` to receive automatic updates.

---

## Features

- **Modern & Accurate Presentation**: Choose **Accurate** for original presentation or **Modern** for `16:9` widescreen, 60 FPS interpolation, **DKR colours** water brightening, and CRT/HUD controls (**Escape / F1 / Back-View** opens the in-game overlay).
- **Mod Library & Track Lab**: Browse and install free tracks, characters, custom `.dkrkart` cars, Custom Magic Codes (including **Analogue Acceleration & Braking** for triggers), and HD texture packs directly from the launcher/overlay.
- **Online Multiplayer, Co-Op & Speedrunning**: Rollback netplay lobbies supporting up to **8 racers** (plus Compatibility Mode for older 4-racer lobbies, 8 spectators, and 2-player `JOINTVENTURE` co-op Adventure), Discord Mod Library sign-in, and **Speedrunning & Leaderboards** with replay seeking.
- **Separated Save Profiles**: **Vanilla Adventure** and **Modded Adventure** maintain separate save slots, balloons, and unlocks; online and development saves are also isolated.

---

## Upstream Project & Credits

This Android port tracks upstream **[ThatGuyMcd/DKR-R](https://github.com/ThatGuyMcd/DKR-R)** (see the [documentation index](docs/README.md) for upstream feature guides on [Graphics](docs/GRAPHICS.md), [Online Multiplayer](docs/ONLINE_MULTIPLAYER.md), [Saves](docs/SAVES.md), and [Modding](docs/MOD_LIBRARY.md)).

Core upstream technologies include **[N64: Recompiled](https://github.com/N64Recomp/N64Recomp)** and **[RT64](https://github.com/rt64/rt64)**.

For multiplayer lobbies and [spectators](docs/SPECTATORS.md), gameplay uses the admitted peer transport while the website handles discovery and accounts. In a supported waiting lobby, the host can offer ownership to another connected player. Everyone stays in the lobby once the new host accepts and the transfer completes. If the current host disconnects before a transfer completes, the lobby closes.

## Free mods and authoring

**Mod Library** has its own sidebar page, including in the overlay. Browse free
tracks, characters, custom cars, Custom Magic Codes and textures; open a card
for details, download counts, comments and reviews. Downloads requested in-game
wait for the launcher before installation. **Installed Mods** manages your local
content, including Textures and Track Lab. Changed executable code needs approval.

Custom `.dkrkart` cars change visuals, not handling. They are selected after
character selection in Track Select; custom hovercraft/planes remain reserved
formats. Track Lab imports `.dkrmap` courses and supports Blender authoring,
music, minimaps and matching HD packs. A battle map needs valid mode-specific
objects and connected AI paths; selecting a battle type alone is not enough.

SDK 2.1 supports API 1 and API 2. See [Custom Soundtracks](docs/SOUND.md#custom-soundtracks),
[mods](docs/MOD_LIBRARY.md),
[vehicles](docs/VEHICLES.md), [Track Lab](docs/TRACK_LAB.md) and the
[Modding Bible](modding/MODDERS-GUIDE.txt). Distribute only assets you have
permission to share; keep original-game texture dumps private.

## Saves, support and updates

[Saves and Save Manager](docs/SAVES.md) explains personal, online and development
progress. Updating does not require a reset or mod reinstall. Portable mode
selects a different profile location on the next launch; it does not move data.

Automatic crash reporting is optional. The first-launch notice saves your choice,
and **About DKR-R > Support** can change it later. Reports use redacted log
snapshots and retry while the launcher is open after a connection failure.
Raw dumps need separate consent and can contain personal information. Complete
anonymity cannot be guaranteed. See [crash reporting](docs/CRASH_REPORTING.md).

The launcher checks GitHub for compatible signed updates; downloading and
installing remain your choice. Use Quiver Launcher for Quiver-managed copies.
See [Updates](docs/UPDATES.md).

Startup cleanup clears verified leftover downloads, installation preparation and
old caches once per launch, continuing at low priority while playing.
Completed Mod Library installs also clear their own verified disposable files
without starting another full cleanup pass.
**About DKR-R > Support > Storage** provides a preview and manual
controls. Saves, ROMs and installed content are kept. See [Storage](docs/STORAGE.md).

## Documentation and contributing

- [All current guides](docs/README.md), [release notes](docs/releases/1.0.29/RELEASE-NOTES.txt)
  and [earlier validation records](https://github.com/ThatGuyMcd/DKR-R/blob/6df51d9d1924533e95fa8092358ed4fd001afb5d/RELEASE-VALIDATION.md).
- [Troubleshooting](docs/TROUBLESHOOTING.md), [building](docs/BUILDING.md),
  [development](docs/DEVELOPMENT.md) and [contributing](CONTRIBUTING.md).
- [Release procedure](docs/RELEASING.md), [third-party credits](THIRD_PARTY.md),
  [licence](LICENSE.md) and [runtime licensing](runtime-recomp/COPYING-NOTICE.md).

---

## More Android Ports

Check out my other native Android ports on [github.com/dmillerzx](https://github.com/dmillerzx) (**OutRun 2006**, **Castlevania: SotN**, **Diddy Kong Racing**, **Banjo-Kazooie**, **SSX 3**, **TimeSplitters Collection**), or track automatic APK updates with [Obtainium-Emulation-Pack](https://github.com/dmillerzx/Obtainium-Emulation-Pack).

---

## Support

Every port I maintain stays free and open source. If this build saved you some tinkering or brought a favorite game back to your handheld, you can toss a tip toward my AI dev usage and extra Mali/Snapdragon test hardware on [GitHub Sponsors](https://github.com/sponsors/dmillerzx), [Ko-fi](https://ko-fi.com/dmillerzx), or [Buy Me a Coffee](https://buymeacoffee.com/dmillerzx). Zero pressure—just playing it and filing bug reports helps plenty.
