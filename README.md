# ADO Utils

ADO Utils is a binary mod for **A Dance of Fire and Ice** that groups gameplay helpers, overlays, performance information, and a customizable Key Viewer in one Unity Mod Manager entry.

## Installation

Requires A Dance of Fire and Ice on Windows and Unity Mod Manager 0.22.0 or newer.

1. Download `ADOUtils.zip` from [GitHub Releases](https://github.com/icecnguyen/ADO-Utils/releases).
2. Install the ZIP with Unity Mod Manager, or extract `ADOUtils.dll` and `Info.json` into `A Dance of Fire and Ice/Mods/ADOUtils`.
3. Launch the game and open ADO Utils in Unity Mod Manager to enable or configure modules.

The release ZIP contains `ADOUtils.dll` and `Info.json`. Install only that package; no separate module DLLs are required.

## Modules

- **Allow Special Keys** — configure Windows shortcut blocking and special-key input for gameplay.
- **Always Countdown** — keeps the countdown enabled when Auto Play is on.
- **Better Calibration** — adds decimal offsets, expanded calibration results, a failed-attempt adjustment prompt, optional calibration-song controls, and per-map timing history.
- **CircleArc** — applies CircleArc's floor-angle calculation patch.
- **Custom Resolution** — choose a custom resolution and Windowed or Fullscreen mode.
- **DecoPreview** — displays decoration artwork and custom particle images in the editor list.
- **Disable Gameplay Zoom** — blocks mouse-wheel and +/- zoom while playing in the editor.
- **Disable Judgement Text** — hides Perfect−, X-Perfect, and Perfect+ while playing.
- **Disable Planet Ring** — keeps planet rings hidden.
- **Disable VFX** — skips selected level effects, including particles, flash, filters, screen effects, and framerate changes. Set Particle uses Stop and Clear.
- **FixWinShift** — reports left and right Shift input independently on Windows.
- **Key Viewer** — customize displayed keys, appearance, counters, and input. Profiles support import and export; Key Limit restricts gameplay input to registered keys. Background, outline, text, and rain support Gradient and RGB effects with Fixed or Cycle modes.
- **Performance** — display FPS, CPU/GPU usage, RAM, and GPU VRAM with configurable layout and position.
- **Progress Displayer** — shows progress as `Progress: start% - current%`, with optional Accuracy, X-Accuracy, and Combo. Text format, position, size, alignment, and decimal places are configurable.
- **Show BPM** — displays Tile BPM, Real BPM, KPS, Real KPS, and upcoming BPM changes with configurable formats and layout.
- **Timing Window Scale** — shows the current timing-window scale during a level with configurable text and layout.
- **YouTubeStream Support** — supports levels that require YouTubeStream.

## Automatic updates

When the game starts, ADO Utils checks GitHub for a newer stable release and downloads it in the background. Checking or downloading never installs the update or closes the game.

To install a downloaded update, open ADO Utils settings and select **Cập nhật và khởi động lại game**. The game closes, installs the update, and restarts. Module settings and Key Viewer profiles are preserved. If automatic installation is unavailable, download the latest release and install it with Unity Mod Manager.

Automatic installation currently supports Windows. See [Automatic Updates](AUTO-UPDATE.md) for details.

## Settings

Settings are saved as JSON beside the mod. Each module has its own settings file; for example, `keyviewer.settings.json` stores Key Viewer profiles, `performance.settings.json` stores performance options, and `progress-displayer.settings.json` stores Progress Displayer options. Keep these files when manually replacing the mod if you want to retain your settings and profiles.

## Releases

ADO Utils is distributed as a compiled mod package. Each stable GitHub Release includes `ADOUtils.zip`, containing `ADOUtils.dll` and `Info.json`. Its release tag uses the same version as `Info.json`, for example `v0.1.1`.
