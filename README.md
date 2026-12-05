# ADO Utils

ADO Utils brings gameplay helpers, overlays, and a customizable Key Viewer to A Dance of Fire and Ice in one mod. Modules are listed alphabetically, with an enable checkbox and expandable settings where available.

## Installation

Requires A Dance of Fire and Ice on Windows with Unity Mod Manager 0.22.0 or newer installed.

1. Download `ADOUtils.zip` from [GitHub Releases](https://github.com/icecnguyen/ADO-Utils/releases).
2. Install the ZIP through Unity Mod Manager, or extract `ADOUtils.dll` and `Info.json` into the game's `Mods/ADOUtils` folder.
3. Launch the game and open ADO Utils in the Unity Mod Manager menu to configure modules.

The release package contains one mod DLL, `ADOUtils.dll`, and `Info.json`. Key Viewer and the other modules are compiled into that DLL.

## Modules

- **Allow Special Keys** — blocks selected Windows shortcuts and makes Windows/Alt/Ctrl and F12 available to the game's keyboard input.
- **Always Countdown** — keeps the countdown enabled when Auto Play is on.
- **Better Calibration** — adds decimal offsets, expanded calibration results, a failed-attempt adjustment prompt, optional calibration song controls, and per-map timing history.
- **CircleArc** — applies CircleArc's floor-angle calculation patch. It can be enabled or disabled from the module list.
- **Custom Resolution** — applies a custom width and height in Windowed or Fullscreen mode.
- **DecoPreview** — displays the decoration's actual artwork and custom particle images in the editor list.
- **Disable Gameplay Zoom** — blocks mouse-wheel and +/- zoom while playing in the editor.
- **Disable Judgement Text** — hides Perfect−, X-Perfect, and Perfect+ text while playing.
- **Disable Planet Ring** — keeps planet rings hidden.
- **Disable VFX** — skips selected level effects, including particles, flash, filters, screen effects, and framerate changes. Set Particle uses Stop and Clear.
- **FixWinShift** — reports left and right Shift input independently on Windows.
- **Key Viewer** — customizable keys, key rain, counters, profile import/export, and Key Limit. Background, outline, text, and rain support global Gradient and RGB effects with Fixed or Cycle modes. Connected outline has adjustable thickness and X/Y offsets.
- **Performance** — FPS, CPU/GPU usage, RAM, and GPU VRAM with configurable layout and position.
- **Progress Displayer** — shows progress as `Progress: start% - current%`, plus optional Accuracy, X-Accuracy, and Combo. Supports custom text formats, position, size, alignment, and decimal places.
- **Show BPM** — shows Tile BPM, Real BPM, KPS, Real KPS, and the next BPM change, with custom formats, display order, and layout settings.
- **Timing Window Scale** — shows the current timing window scale with customizable text, position, size, alignment, and decimal formatting.
- **YouTubeStream Support** — plays level audio from YouTubeStream links and satisfies its required-mod check while preserving other dependency checks.

## Updates

On launch, ADO Utils checks the latest stable GitHub Release and downloads a newer version in the background. The downloaded package stays available across game restarts.

To install it, open the ADO Utils settings and click **Cập nhật và khởi động lại game** (Update and restart game). Checking and downloading never install the update or restart the game on their own.

The installer saves settings, waits for the game to close, replaces the DLL and `Info.json`, and reopens the game. Module settings and Key Viewer profiles are preserved. If file replacement fails, it attempts to restore the previous version.

Automatic installation requires Windows PowerShell and write access to the mod folder. Packages and installation logs are stored under `%LOCALAPPDATA%\ADOUtils\Updates`.

See [the update and release guide](AUTO-UPDATE.md) for packaging requirements and troubleshooting.

## Build

Build `ADOUtils.csproj` in Release configuration with the .NET Framework 4.8 targeting pack. Assembly references come from `../Library` and the game installation paths in the project file; adjust those paths for your machine.

`build.bat` builds the mod, packages `bin/Release/ADOUtils.zip`, and copies the DLL and `Info.json` to the configured game folder. Set `GAME_MOD_DIR` in the script to your installation path.

For each new release, increase `Version` in `Info.json`, build the ZIP, and attach **ADOUtils.zip** to a stable GitHub Release with a matching tag, such as `v0.1.1`. The updater checks published releases, so pushing commits or creating a tag alone does not distribute an update.

## Settings

Settings are saved as JSON beside the mod DLL. Each module has its own settings file, while `ADOUtils.settings.json` stores shared migration information. For example:

| File | Contents |
| --- | --- |
| `disable-vfx.settings.json` | Disabled effects and module state |
| `performance.settings.json` | Performance counters and layout |
| `keyviewer-module.settings.json` | Key Viewer module state |
| `keyviewer.settings.json` | Key Viewer profiles and appearance |
| `progress-displayer.settings.json` | Progress, Accuracy, X-Accuracy, and Combo |
| `show-bpm.settings.json` | BPM and KPS display settings |
| `custom-resolution.settings.json` | Resolution and window mode |

Existing combined JSON settings and Unity Mod Manager XML settings are imported when needed. Keep the module JSON files when updating manually to retain your configuration.

Key Viewer profiles can be imported and exported from its settings menu. Gradient, RGB, and Connected outline options are saved with each profile. Key Limit restricts gameplay input to registered keys while allowing Escape and the Application/Menu key to open game menus.
