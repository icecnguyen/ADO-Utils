# Automatic updates

ADO Utils checks the [latest stable GitHub release](https://github.com/icecnguyen/ADO-Utils/releases/latest) when the mod loads. It downloads a newer version in the background. Drafts, prereleases, and versions equal to or older than the installed version are skipped.

## Install an update

1. Open **ADO Utils** in Unity Mod Manager. Select **Check again** (**Kiểm tra lại**) to retry a check or **View release** (**Xem bản phát hành**) to read the release notes.
2. Save any open level edits. When the download is ready, select **Update and restart game** (**Cập nhật và khởi động lại game**). You can keep playing and install later.
3. ADO Utils saves its settings and starts a Windows PowerShell helper in the background. The helper checks the files and backs up the installed pair before the mod asks the game to close.
4. Once the game exits, the helper replaces `ADOUtils.dll` and `Info.json` and attempts to restart the game with its original arguments.

Downloaded files are cached per installation under `%LOCALAPPDATA%\ADOUtils\Updates`. Module settings, `Languages.json`, and Key Viewer profiles are kept separately and are not replaced.

## Troubleshooting

- **No update appears:** Check the installed version and make sure the newer release is stable and includes `ADOUtils.zip`. If GitHub limits requests, try again later.
- **Preparation fails or the game stays open:** Check the status in ADO Utils. The helper needs Windows PowerShell and write access to the mod folder. It does not request administrator access. If the game never exits, the helper times out without replacing the installed files.
- **Installation fails after exit:** The helper attempts to restore the previous files. If the game does not restart, check the installed files and reopen it manually.
- **Manual recovery:** Close the game, download `ADOUtils.zip` from [GitHub Releases](https://github.com/icecnguyen/ADO-Utils/releases), and replace only the DLL and `Info.json` in `Mods/ADOUtils/`. Keep the settings and profile files listed in the [README](README.md#settings-and-key-viewer-profiles).

## Release package

Publish a stable release with the version from `Info.json` as its tag, prefixed with `v`. For example, `0.1.4` uses `v0.1.4`. Attach `ADOUtils.zip` with these two files at the archive root:

- `ADOUtils.dll`
- `Info.json`

The updater checks the download size and GitHub’s SHA-256 digest when supplied. It rejects missing or duplicate package files and checks the mod identity and version against the release. The installer checks the extracted files again before replacement.
