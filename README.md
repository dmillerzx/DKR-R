# 📱 DKR-R — Community Android & Handheld Port

<p align="center">
  <a href="https://github.com/dmillerzx/DKR-R/releases/latest">
    <img src="https://img.shields.io/github/v/release/dmillerzx/DKR-R?label=Latest%20Android%20APK&color=brightgreen&style=for-the-badge" alt="Latest Android APK">
  </a>
  <a href="https://github.com/dmillerzx/DKR-R/releases">
    <img src="https://img.shields.io/badge/Platform-Android%20arm64--v8a-blue?style=for-the-badge&logo=android" alt="Platform: Android arm64-v8a">
  </a>
  <img src="https://img.shields.io/badge/Graphics-Vulkan%201080p%2060FPS-red?style=for-the-badge&logo=vulkan" alt="Vulkan 1080p 60FPS">
  <img src="https://img.shields.io/badge/Updates-Obtainium%20Ready-purple?style=for-the-badge" alt="Obtainium Ready">
  <a href="https://github.com/dmillerzx/DKR-R/issues">
    <img src="https://img.shields.io/github/issues/dmillerzx/DKR-R?style=for-the-badge&color=orange" alt="GitHub Issues">
  </a>
  <a href="https://github.com/dmillerzx/DKR-R/releases">
    <img src="https://img.shields.io/github/downloads/dmillerzx/DKR-R/total?style=for-the-badge&color=teal" alt="Total Downloads">
  </a>
  <a href="https://github.com/dmillerzx/DKR-R/actions/workflows/build-android.yml">
    <img src="https://img.shields.io/github/actions/workflow/status/dmillerzx/DKR-R/build-android.yml?style=for-the-badge&label=Android%20CI" alt="Android CI">
  </a>
</p>

> [!NOTE]
> **Native Android-Only Fork**: This repository is a community-driven fork maintained by [dmillerzx](https://github.com/dmillerzx) dedicated **exclusively to native Android (`arm64-v8a`) handheld releases** — actively maintained and verified on the **Retroid Pocket 5** (Qualcomm Snapdragon 865, Adreno 650, Android 13) and compatible Snapdragon / Adreno handhelds.
>
> * **Android Releases Only**: We do **not** publish Windows, Linux, macOS, or Steam Deck releases from this repository. For official desktop builds and full documentation, visit [ThatGuyMcd/DKR-R](https://github.com/ThatGuyMcd/DKR-R).
> * **Issue Reporting**: Please report Android-specific issues on [dmillerzx/DKR-R/issues](https://github.com/dmillerzx/DKR-R/issues) rather than upstream desktop trackers.
> * **No Game Assets**: This repository and its releases contain **no game data or ROMs**. You must provide your own legally obtained **Diddy Kong Racing (US v1.0 or US Rev A / v1.1)** ROM.

> [!TIP]
> **Save Data & Checksum Verification**: Save files and runtime logs live in `/sdcard/Android/data/io.github.thatguymcd.dkrr.preview/files/` (back up this folder before uninstalling if a signing key ever rotates). Every release includes a `.sha256` file (`sha256sum -c DKR-R-*-Android-arm64.apk.sha256`).

### 📱 Captured on Retroid Pocket 5 (1080p Widescreen, Vulkan, 60 FPS)

| Android Launcher | 16:9 3D Intro / Title | 16:9 In-Game |
| :---: | :---: | :---: |
| ![DKR-R Android Launcher on RP5](docs/assets/android-rp5/launcher.png) | ![Diddy Kong Racing 16:9 Title on RP5](docs/assets/android-rp5/title.png) | ![Diddy Kong Racing 16:9 In-Game on RP5](docs/assets/android-rp5/gameplay.png) |

---

### What Makes This Android Fork Different

| Feature | Android Handheld Implementation |
| :--- | :--- |
| **Mobile TBDR Tuning** | Clamps internal resolution to `2x`/`1x`, `MSAA2x`, `RGBA8`, and anisotropy `<= 4x` to prevent Adreno tile-memory stalls |
| **Adreno 650 Crash Guard** | `vulkan-pipeline-failure.patch` ensures failed `vkCreate*Pipelines` never reach `vkCmdBindPipeline` as a null handle |
| **Handheld Defaults** | Defaults to Modern 60 FPS interpolated presentation, `16:9` widescreen, sky-reflection water, and `sensorLandscape` orientation |
| **HUD & Shadow Restoration** | Restores HUD visibility and shadow-scope environment color across modern presentation passes |
| **Android Lifecycle & SAF** | `WindowInsetsController` sticky immersive mode, in-app SAF ROM import, and `DKRCrashReports` diagnostics |

---

### 🎮 Android Quick Start & Hardware Compatibility

1. **Download**: Grab the latest `DKR-R-*-Android-arm64.apk` from [GitHub Releases](https://github.com/dmillerzx/DKR-R/releases/latest).
2. **ROM Selection (In-App Picker)**: Provide an authentic **US v1.0 or US Rev A (v1.1)** Diddy Kong Racing ROM (`.z64`, `.n64`, or `.v64`). No manual folder placement or storage permission is required — on first launch, scroll down in **Play**, tap **Browse for ROM...** → **System File Picker**, and select your ROM from Downloads or your MicroSD card (e.g., `<MicroSD>/ROMs/n64/`). *(Note: Legacy `.xdelta` mods require a US v1.0 ROM to install.)*
3. **Diagnostic Logs**: Runtime and GPU logs are mirrored to `Android/data/io.github.thatguymcd.dkrr.preview/files/runtime.log` (and `rt64.log`), and can also be exported as a ZIP from **About DKR-R → Support**.
4. **Verified Handheld Hardware**:
   - **Retroid Pocket 5 / 4 Pro**: Locked 60 FPS interpolated presentation at native 1080p.
   - **Ayn Odin 1 / Odin 2**: Full hardware acceleration across Snapdragon 845 / 865 / 8 Gen 2 chipsets.
5. **Obtainium Auto-Updates**: Add `https://github.com/dmillerzx/DKR-R` in Obtainium with APK filter `DKR-R-.*-Android-arm64\.apk$` to receive automatic updates.

---

## Features

- **Modern & Accurate Presentation**: Choose **Accurate** for original presentation or **Modern** for `16:9` widescreen, 60 FPS interpolation, **DKR colours** water brightening, and CRT/HUD controls (**Escape / F1 / Back-View** opens the in-game overlay).
- **Mod Library & Track Lab**: Browse and install free tracks, characters, custom `.dkrkart` cars, Custom Magic Codes (including **Analogue Acceleration & Braking** for triggers), and HD texture packs directly from the launcher/overlay.
- **Online Multiplayer & Speedrunning**: Rollback netplay lobbies (up to 4 racers and 8 spectators) with Discord Mod Library sign-in, plus **Speedrunning & Leaderboards** with replay seeking.
- **Separated Save Profiles**: **Vanilla Adventure** and **Modded Adventure** maintain separate save slots, balloons, and unlocks; online and development saves are also isolated.

---

## Upstream Project & Credits

This Android port tracks upstream **[ThatGuyMcd/DKR-R](https://github.com/ThatGuyMcd/DKR-R)** (see the [documentation index](docs/README.md) for upstream feature guides on [Graphics](docs/GRAPHICS.md), [Online Multiplayer](docs/ONLINE_MULTIPLAYER.md), [Saves](docs/SAVES.md), and [Modding](docs/LEGACY-MODS-BETA.md)).

Core upstream technologies include **[N64: Recompiled](https://github.com/N64Recomp/N64Recomp)** and **[RT64](https://github.com/rt64/rt64)**.
