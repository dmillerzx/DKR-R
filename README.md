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
> **Native Android-Only Fork**: This repository is a community-driven fork dedicated **exclusively to native Android (`arm64-v8a`) handheld releases** (Retroid Pocket, Ayn Odin, Qualcomm Snapdragon / Adreno devices).
>
> * **Android Releases Only**: We do **not** publish Windows, Linux, macOS, or Steam Deck releases from this repository. For official desktop builds, visit the upstream repository: [ThatGuyMcd/DKR-R](https://github.com/ThatGuyMcd/DKR-R).
> * **Handheld-Specific Optimizations**: All downstream optimizations (mobile TBDR 2x/MSAA2x/RGBA8 clamping, Adreno null-`VkPipeline` crash guard, 60 FPS modern defaults, sky-reflection water defaults, and Android SAF/immersive lifecycle) are tailored specifically for the Android handheld environment.
> * Core game recompilation logic tracks upstream `ThatGuyMcd/DKR-R`.

> [!TIP]
> **Save Data & Checksum Verification**: Save files and runtime logs live in `/sdcard/Android/data/io.github.thatguymcd.dkrr.preview/files/` (back up this folder before uninstalling if a signing key ever rotates). Every release includes a `.sha256` file (`sha256sum -c DKR-R-*-Android-arm64.apk.sha256`).

### 📱 Captured on Retroid Pocket 5 (1080p Widescreen, Vulkan, 60 FPS)

| Android Launcher | 16:9 3D Intro / Title | 16:9 In-Game |
| :---: | :---: | :---: |
| ![DKR-R Android Launcher on RP5](docs/assets/android-rp5/launcher.png) | ![Diddy Kong Racing 16:9 Title on RP5](docs/assets/android-rp5/title.png) | ![Diddy Kong Racing 16:9 In-Game on RP5](docs/assets/android-rp5/gameplay.png) |

### 🎮 Android Quick Start & Hardware Compatibility
1. **Download**: Grab the latest `DKR-R-*-Android-arm64.apk` from [GitHub Releases](https://github.com/dmillerzx/DKR-R/releases/latest).
2. **ROM Selection (In-App Picker)**: Provide an authentic **US v1.0 or US Rev A (v1.1)** Diddy Kong Racing ROM (`.z64`, `.n64`, or `.v64`). No manual folder placement or storage permission is required — on first launch, scroll down in **Play**, tap **Browse for ROM...** → **System File Picker**, and select your ROM from Downloads or your MicroSD card (e.g., `<MicroSD>/ROMs/n64/`). DKR-R will import it into app-private storage.
3. **Diagnostic Logs**: Runtime and GPU logs are mirrored to `Android/data/io.github.thatguymcd.dkrr.preview/files/runtime.log` (and `rt64.log`), and can also be exported as a ZIP from **About DKR-R → Support**.
4. **Verified Handheld Hardware**:
   * **Retroid Pocket 5 / 4 Pro**: Locked 60 FPS interpolated presentation at native 1080p.
   * **Ayn Odin 1 / Odin 2**: Full hardware acceleration across Snapdragon 845 / 865 / 8 Gen 2 chipsets.
   * **Adreno 650 GPU Crash Guard**: Built-in Vulkan pipeline protection eliminating driver `SIGSEGV` faults on Qualcomm devices.
4. **Obtainium Auto-Updates**: Add `https://github.com/dmillerzx/DKR-R` in Obtainium with APK filter `DKR-R-.*-Android-arm64\.apk$` to receive automatic updates.

### What Makes This Android Fork Different

| Feature | Android Handheld Implementation |
| :--- | :--- |
| **Mobile TBDR Tuning** | Clamps internal resolution to `2x`/`1x`, `MSAA2x`, `RGBA8`, and anisotropy `<= 4x` to prevent Adreno tile-memory stalls |
| **Adreno 650 Crash Guard** | `vulkan-pipeline-failure.patch` ensures failed `vkCreate*Pipelines` never reach `vkCmdBindPipeline` as a null handle |
| **Handheld Defaults** | Defaults to Modern 60 FPS presentation, 16:9 widescreen, sky-reflection water, and `sensorLandscape` orientation |
| **HUD & Shadow Restoration** | Restores HUD visibility and shadow-scope environment color across modern presentation passes |
| **Android Lifecycle & SAF** | `WindowInsetsController` sticky immersive mode, in-app SAF ROM import, and `DKRCrashReports` diagnostics |

---

# DKR-R - Diddy Kong Racing Recompiled

<img width="1672" height="941" alt="Diddy Kong Racing Recompiled" src="https://github.com/user-attachments/assets/c913bee2-029c-4e29-9921-0f6abe7a3bf1" />

[Join our Discord](https://discord.com/invite/AMWfXdBjNP) · [Open the Mod Library](https://positron-portal.com/dkr-r/) · [Downloads](https://github.com/ThatGuyMcd/DKR-R/releases)

## DKR-R v1.0.17

Open **Speedrunning & Leaderboards** beside **Start Casual Gameplay**. The
Getting Started guide and tour show how to race and post your first run.
Full Game and single-track replays start after a short buffer and support
seeking. Sign in with Discord from Play and choose whether to stay logged in.

This release fixes an online checkpoint crash, reports graphics startup
failures in the Launcher and repairs Linux AppImage updates. The DKR-R
website now has a community homepage, News & Updates, expanded player
profiles and optional push notifications.

Use matching builds for online play. Bring your own legally obtained
**US v1.0 or US Rev A/v1.1 ROM**. See the [release notes](docs/releases/1.0.17/RELEASE-NOTES.txt),
[documentation index](docs/README.md) and
[validation record](RELEASE-VALIDATION.md).

## Get started

1. Download the complete package for your platform from [GitHub Releases](https://github.com/ThatGuyMcd/DKR-R/releases).
2. Windows: extract the whole ZIP and start **DKR-R.exe**. Keep `assets`,
   `libexec`, helpers and licence notices together.
3. Linux / Steam Deck: make the **AppImage** executable and launch it.
4. Add your original ROM in **Play**, choose your controls and start.

v1.0.16 is available for Windows x64, Linux x86_64, Linux ARM64 and Steam Deck. Android releases are maintained in this community fork under [GitHub Releases](https://github.com/dmillerzx/DKR-R/releases), featuring native Vulkan pipeline guards for Qualcomm Adreno 650/Snapdragon 865 devices, dual US v1.0 and Rev A ROM support, and tuned handheld gamepad bindings. There are no new macOS or iOS downloads in this release. See [platform support](docs/PLATFORMS.md) and the [validation record](RELEASE-VALIDATION.md) for requirements.

Some legacy `.xdelta` mods require a clean **US v1.0 ROM to install**, including manual imports. Add it once in Play; you can keep v1.1 selected for playing. There is no bundled revision-conversion data. See [ROM setup](docs/ROM_SETUP.md).

## Play and the overlay

**Escape**, **F1** or controller **Back/View** opens the overlay. It uses the same
pages as the launcher. **Play** contains Achievements,
**Session Mods** and Save Manager. Turn **Session Mods** off to play Vanilla
Adventure or on to play Modded Adventure. Each has its own save slots, balloons
and unlocks. Online and development saves are stored separately. See the
[Speedrunning guide](docs/SPEEDRUNNING.md) and [Saves](docs/SAVES.md).

The pinned Play bar puts **Start Casual Gameplay** beside **Speedrunning &
Leaderboards**. Casual Gameplay starts selected when a ROM is ready. The
overlay uses the same position for Return to the Race.

**Skip launcher** boots the selected game automatically and can be turned off
again in the overlay. **Language** changes the launcher and overlay immediately;
it does not translate the ROM or community content. The initial eleven language
packs are drafts awaiting native-speaker review. Seasonal colours, decorations
and button patterns follow your computer's region and local date.

The left stick moves between page elements and the right stick scrolls. The
sidebar switch chooses LB/RB or D-pad navigation. See the [launcher guide](docs/LAUNCHER.md),
[languages](docs/LOCALISATION.md) and [seasonal themes](docs/LAUNCHER_THEMES.md).

## Graphics and controls

Accurate keeps the original presentation. Modern offers wider aspect ratios,
explicit render resolutions, interpolation and optional graphics features.
You can render above the display's resolution if your GPU can handle it.
**DKR colours** brightens enhanced water while keeping your reflection method.
Hardware ray tracing remains experimental. CRT controls and standalone Look
behind are in **Graphics > HUD & effects**. Look behind works online too.

The optional **Analogue Acceleration & Braking** Custom Magic Code adds proper
trigger travel for all three standard vehicle types. Its bindings, calibration
and live bars are in the mod's **Details**. It must be installed and enabled.

**Controls > Controller feedback** offers Classic/Enhanced effects, per-player
settings and output diagnostics. DualSense extras and direct Deck patterns have
capability checks and experimental options. Physical feel depends on the device
and input route; the LCD Deck has trackpad haptics rather than grip rumble motors.

See [Graphics](docs/GRAPHICS.md), [analogue driving](docs/ANALOGUE-DRIVING.md)
and [controller feedback](docs/CONTROLLER_FEEDBACK.md).

## Online

Sign in with your Mod Library Discord account, browse Public/Friends lobbies,
or host a Private/Public lobby. Up to four racers and eight spectators can share
a supported lobby; Adventure supports two racers. Host approval, compatible
ROM/build/settings, verified mods and save admission still apply.

Lobby cards show connection timing for hosts and clients. **Check Rollback
connection** opens the shared Scoreboard. Ping and route readings describe the
connection; they do not guarantee a frame rate. Initial startup uses the new
Syncing Game screen until the game is ready.

Hosts can open **Host settings** while the room is open or during a race. Press
**Apply changes** to update prediction/input delay live or close new spectator
joins. Capacity, menu and replay edits made during play wait until the lobby.
Fresh profiles use automatic delay and a 14-frame prediction window; saved
preferences are kept. Larger windows can cover more latency and need more memory
and correction work. Spectators never supply racing inputs; loading and catching
up can take longer than the initial 1.5-second playback-buffer target.

See [Online](docs/ONLINE_MULTIPLAYER.md), [public lobbies](docs/PUBLIC_LOBBIES.md)
and [spectators](docs/SPECTATORS.md). Gameplay uses the admitted peer transport.
The website handles discovery and accounts. In a supported waiting lobby, the
host can offer ownership to another connected player. Everyone stays in the
lobby once the new host accepts and the transfer completes. If the current host
disconnects before a transfer completes, the lobby closes.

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

SDK 2.0 remains additive to API 1. See [mods](docs/LEGACY-MODS-BETA.md),
[vehicles](docs/VEHICLES.md), [Track Lab](tools/blender/README.md) and the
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

- [All current guides](docs/README.md), [release notes](docs/releases/1.0.17/RELEASE-NOTES.txt)
  and [known limitations/validation](RELEASE-VALIDATION.md).
- [Troubleshooting](docs/TROUBLESHOOTING.md), [building](docs/BUILDING.md),
  [development](docs/DEVELOPMENT.md) and [contributing](CONTRIBUTING.md).
- [Release procedure](docs/RELEASING.md), [third-party credits](THIRD_PARTY.md),
  [licence](LICENSE.md) and [runtime licensing](runtime-recomp/COPYING-NOTICE.md).
