# Automatic Updates

ADO Utils checks the latest stable GitHub Release when the game starts. If a newer version is available, it downloads the release package in the background. This check does not install anything or restart the game.

After the download finishes, open the ADO Utils settings in Unity Mod Manager and select **Cập nhật và khởi động lại game**. ADO Utils saves its settings, installs the downloaded package, and restarts the game. Module settings and Key Viewer profiles are preserved.

The update package is cached under `%LOCALAPPDATA%\ADOUtils\Updates`, so it remains available if the game closes before you apply it. If checking or downloading fails, you can retry later or install the latest release manually through Unity Mod Manager.

## Release package

Each stable GitHub Release must include an asset named **ADOUtils.zip**. The ZIP contains exactly these two files at its top level:

- `ADOUtils.dll`
- `Info.json`

The `Version` in `Info.json` must match the release tag. For example, version `0.1.1` uses the tag `v0.1.1`. Publish the release as stable; draft and prerelease versions are not installed by automatic updates.

The updater rejects packages with missing, duplicate, damaged, or mismatched files. It verifies the downloaded archive against GitHub's SHA-256 digest when one is provided, then checks the extracted files before installation.

## Installation and recovery

Automatic installation currently supports Windows. The game and mod folder must be accessible to the current Windows account, and the mod folder must allow updates. The updater does not request administrator access. If the mod folder is protected, install the release manually with Unity Mod Manager.

Before replacing the mod, the updater saves the previous DLL and `Info.json`. If the replacement fails, it restores the previous files and attempts to reopen the game. If the update was applied but the game did not reopen, start the game manually.

Settings and Key Viewer profiles are stored separately from the release package and are not replaced during an update.
