# ADO Utils v0.1.4

ADO Utils brings 17 modules for **A Dance of Fire and Ice** into one Unity Mod Manager entry. Choose Vietnamese or English, or add a translation in JSON.

## Installation

Requires A Dance of Fire and Ice on Windows and Unity Mod Manager 0.22.0 or newer.

1. Download `ADOUtils.zip` from [GitHub Releases](https://github.com/icecnguyen/ADO-Utils/releases).
2. Install the ZIP with Unity Mod Manager, or extract `ADOUtils.dll` and `Info.json` into `A Dance of Fire and Ice/Mods/ADOUtils`.
3. Launch the game and open ADO Utils in Unity Mod Manager to enable or configure modules.

No separate module DLLs or language packs are required. Enable a module and click the arrow beside its name to open its settings, if available.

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
- **Key Viewer** — customize displayed keys, appearance, counters, and input. Profiles support import and export; Key Limit restricts gameplay input to registered keys. Use a connected outline or apply fixed or cycling gradients and RGB effects to the background, outline, text, and key rain.
- **Performance** — shows FPS and resource usage for the game process. CPU is relative to all logical processors. GPU reports the busiest engine, RAM the working set, and VRAM dedicated graphics memory. `N/A` means a sample is pending or unavailable.
- **Progress Displayer** — shows progress as `Progress: {start}% - {current}%`, with optional Accuracy, X-Accuracy, and Combo. Text format, position, size, alignment, and decimal places are configurable.
- **Show BPM** — displays Tile BPM, Real BPM, KPS, Real KPS, and upcoming BPM changes with configurable formats and layout.
- **Timing Window Scale** — shows the current timing-window scale during a level with configurable text and layout.
- **YouTubeStream Support** — supports levels that require YouTubeStream.

## Automatic updates

ADO Utils checks for stable releases at startup and downloads newer versions in the background. To install one, select **Update and restart game** (**Cập nhật và khởi động lại game**). Drafts and prereleases are skipped. See [Automatic Updates](AUTO-UPDATE.md) for installation and recovery steps.

## Settings and Key Viewer profiles

ADO Utils saves settings in the mod folder. When updating manually, replace only `ADOUtils.dll` and `Info.json`.

| File or folder | Contents |
| --- | --- |
| `ADOUtils.settings.json` | General settings, including the selected language |
| `*.settings.json` | Module settings, such as `performance.settings.json` |
| `keyviewer.settings.json` | Profile names, filenames, and selected index |
| `KeyViewerProfiles/` | One JSON file per profile |
| `Languages.json` | Language names and translations |

In **Key Viewer**, adjust **Corner radius (px)** below **Y position** to round the keys and connected outline. Each profile remembers its own value from 0 (square) to 50 px. The default is 16 px.

For **Font**, enter an installed font family name or a font file path. Use `Default` to restore the standard font for key labels and counters.

In **Key Viewer**, use **Export Profile** to share the selected profile. **Import Profile** adds a copy and selects it. When loading an older combined settings file, ADO Utils saves `keyviewer.settings.json.legacy.bak` before splitting the profiles. To back up all profiles, keep both the index and the profile folder.

## Languages

Choose **Ngôn ngữ / Language** at the top of the mod settings. Vietnamese is the default. Select **English** to switch immediately. ADO Utils creates `Languages.json` beside `ADOUtils.dll` on first launch. The selected code is saved in `ADOUtils.settings.json`.

To add a language, copy the `en` entry under a new code in `Languages.json`. Change `name` and the values inside `strings`. Keep the English keys and placeholders such as `{0}`, `{value}`, `{start}` and `{current}` intact. This minimal file adds French alongside the built-in languages. If you already have custom translations, merge the `fr` entry into the existing top-level object:

```json
{
  "fr": {
    "name": "Français",
    "strings": {
      "Language": "Langue",
      "Performance": "Performances",
      "Apply": "Appliquer"
    }
  }
}
```

Save as UTF-8, then reopen the settings or click **Tải lại ngôn ngữ / Reload languages**. Missing translations use English. Invalid JSON leaves the last working language list in place. Keep your edited file when updating manually.
