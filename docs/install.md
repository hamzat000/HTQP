# Installing HTQP

## What you need

- **Windows 10 or 11**: You need a 64-bit system (tested on Windows 11). HTQP uses the built-in .NET Framework, so
  you do not need to install anything manually.
- **QuPath 0.7.0**: First-Time Setup installs this automatically if it is missing. If you have QuPath 0.7.x, the
  program uses it as is. Older versions (for example 0.4 or 0.5) can remain on your system as HTQP does not use
  them.
- **Memory (RAM)**: 8 GB runs ordinary images; 16 GB or more is recommended for stitched whole-well images (around
  100 megapixels each). HTQP runs as many images as your memory allows
  ([Troubleshooting](troubleshooting.md#memory)).
- **Disk space**: You need about 300 MB for QuPath and space for results. QC images take the most space, roughly 5
  MB per stitched well image ([QC images](qc-images.md#disk-space)).
- An internet connection is required only for First-Time Setup; analyses run offline.

## 1. Download and check the program file

1. Download `HTQP_v1.0.0.exe` and `SHA256SUMS.txt` from the releases page,
   [https://github.com/hamzaturkistani/HTQP/releases](https://github.com/hamzaturkistani/HTQP/releases). These files are also archived on Zenodo at [DOI
   10.5281/zenodo.25105291](https://doi.org/10.5281/zenodo.25105291).
2. Check that the download is complete and unchanged. In PowerShell, in the download folder:

   ```powershell
   Get-FileHash .\HTQP_v1.0.0.exe -Algorithm SHA256
   Get-Content .\SHA256SUMS.txt
   ```

   Check that the 64-character hash printed by `Get-FileHash` matches the value in `SHA256SUMS.txt` for
   `HTQP_v1.0.0.exe` (ignore case). If they differ, delete the file and download it again.
3. Put the file anywhere, such as your Desktop or `Documents`. It is the whole program: there is nothing to unzip
   and nothing that must sit beside it.

The program is not code-signed, so Windows may warn the first time you start it. See
[Troubleshooting](troubleshooting.md#windows-protected-your-pc) before you click past a warning.

## 2. First-Time Setup (once per computer and user)

Start `HTQP_v1.0.0.exe`. Its window has four buttons:

| Button | What it does |
|---|---|
| **Run Analysis** | Starts an analysis ([Running an analysis](running.md)) |
| **First-Time Setup** | Installs what HTQP needs (below) |
| **User Guide** | Opens this guide in your web browser |
| **About** | Version, licence, third-party notices, how to cite, the repository |

Click **First-Time Setup**. It:

1. **Installs QuPath 0.7.0 if no QuPath 0.7.x is found.** HTQP downloads `QuPath-v0.7.0-Windows.msi` (about 270 MB)
   from the QuPath GitHub release. It runs the installer only if the file size and SHA-256 fingerprint match the
   built-in values. If the check fails, the file is deleted and nothing runs. Otherwise, follow the installer steps.
2. **Installs the StarDist extension and its nucleus model** in `%USERPROFILE%\QuPath\v0.7\extensions\` and
   `%USERPROFILE%\QuPath\stardist-models\`. If an extension already exists, it remains unchanged to prevent QuPath
   from loading two copies.
3. **Creates a Desktop shortcut**, `HTQP`, to open the program.

Clicking First-Time Setup again later is harmless; it repairs what is missing and renews the shortcut.

## Settings in the program window

| Setting | Choices | Meaning |
|---|---|---|
| **Memory** | Automatic, 50%, 60% or 75% of RAM | The maximum memory QuPath uses. Automatic allocates 50% below 15 GB of RAM, 60% from 15 GB, and 75% from 31 GB. Windows requires memory too, so more is not always better. |
| **C2 processing** | Automatic (recommended), On, Off | Java's optimising compiler. Off is about 1.5 times slower but avoids a rare Java runtime crash on some computers ([Troubleshooting](troubleshooting.md#a-run-stops-with-a-java-error)). |

Both are remembered between runs.

## Where HTQP keeps its files

| Location | Content |
|---|---|
| `%LOCALAPPDATA%\HTQP\<version>\` (for example `1.0.0`) | The compiled analysis script for each version. The program unpacks and overwrites these files every run. |
| `%LOCALAPPDATA%\HTQP\settings.txt` | Memory and C2 settings. |
| `%LOCALAPPDATA%\HTQP\lastrun.log` | A log of the last run started with `--exit-when-done` ([headless use](headless.md)). |
| `%LOCALAPPDATA%\HTQP\naming-presets.json` | Optional: your own file-naming presets ([File naming](file-naming.md#your-own-presets)). |
| `%USERPROFILE%\QuPath\` | The QuPath user folder containing the StarDist extension and model. |

`%LOCALAPPDATA%` is usually `%USERPROFILE%\AppData\Local`. Results never go there: they are written next to your
images ([Outputs](outputs.md)).

## The program contains the analysis script

The executable contains the compiled analysis script for QuPath 0.7, the guide, the licence, third-party notices,
and the StarDist extension and model. Each run unpacks the compiled script (a `.jar` file) to
`%LOCALAPPDATA%\HTQP\<version>\` and verifies its SHA-256 fingerprint against a built-in value. The program will not
run if the script is damaged or changed; you must download the file again. The script is covered by the same MIT
licence as the program. Only the executable is provided; the script source is not published.

Compiling makes the analysis start faster and discourages casual editing. It is not secret, as it can be decompiled.
You must use QuPath 0.7.x; with another version it stops with a message saying so.

## Updating

Download the new program file, verify it as in step 1, and delete the old version. Run First-Time Setup once if the
release notes ([CHANGELOG](https://github.com/hamzaturkistani/HTQP/blob/main/CHANGELOG.md)) ask for it. Saved configurations from earlier
versions keep working.

## Removing HTQP

1. Delete the program file and the `HTQP` Desktop shortcut.
2. Delete the folder `%LOCALAPPDATA%\HTQP`.
3. Optional: remove QuPath via *Apps* settings and delete StarDist files from `%USERPROFILE%\QuPath\` if no other
   QuPath work needs them.

Your results stay where they were written.
