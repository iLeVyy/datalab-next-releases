# DataLab Next releases

Published Windows builds of **DataLab Next**, a desktop viewer for large TDMS and CSV test recordings.

This repository holds **builds only**: no source code. DataLab Next checks it for updates on its own.
**A valid DataLab Next licence is required.** Without one the program does not start.

## Download

Open [Releases](../../releases/latest), download `DataLab-Next-<version>.zip`, unzip it into a folder you can write to
(for example `C:\DataLab Next`) and start `DataLab Next.exe`. Keep the whole folder together: the EXE needs the files
beside it.

To check the download, compare its SHA-256 with the `.sha256` file of the same release:

```powershell
(Get-FileHash .\DataLab-Next-0.1.9.zip -Algorithm SHA256).Hash
```

## Automatic updates

From version 0.1.9 on, DataLab Next can update itself from this repository:

1. `Configuration\app_settings.json` holds `"ota_update": {"enabled": true, "repo": "iLeVyy/datalab-next-releases"}`
   (shipped switched on). Set `"enabled"` to `false` to turn updates off on a PC.
2. After start-up DataLab Next asks GitHub for the latest release. When it is newer, DataLab Next **asks first**.
3. After **Yes** it downloads the zip, checks its SHA-256, closes, replaces its files and starts again.
   Existing files in `Configuration\` are kept. The replaced files are saved in `DataLabNext.backup-<old version>`
   beside the DataLab Next folder. A failed install puts the old files back.

PCs without open internet access should set `ota_update.enabled` to `false`.

## Release layout (for the maintainer)

Each release must have:

| Item | Value |
|---|---|
| Tag | `v<major>.<minor>.<patch>`, for example `v0.1.9` |
| Asset | `DataLab-Next-<version>.zip` (made by `build_nuitka.ps1`, `DataLab Next.exe` at the zip root) |
| Asset | `DataLab-Next-<version>.zip.sha256` (made by the same build) |
| Notes | the release notes text; DataLab Next shows it in the update question |

Only **published** releases are offered. Drafts and pre-releases are ignored, so a draft can be tested safely.
Never replace the files of a published release: publish a new version instead.
