# Getting started: from download to your first results

A first run on the synthetic demo data published with every release. You will end with a results table (one row
per image), a plate workbook and a quality-control (QC) picture of every image, from a simulated 24-well plate with
known answers.

You need Windows 10 or 11 (64-bit; 8 GB RAM or more recommended) and an internet connection once, for First-Time
Setup. More detail: [Installing](install.md).

## 1. Download and install

1. Download `HTQP_v1.0.0.exe`, `SHA256SUMS.txt` and `HTQP-demo-synthetic-plates.zip` from the releases page
   ([https://github.com/hamzaturkistani/HTQP/releases](https://github.com/hamzaturkistani/HTQP/releases)).
2. Verify the file in the download folder. Use PowerShell to run `Get-FileHash .\HTQP_v1.0.0.exe -Algorithm
   SHA256` and ensure the hash matches `SHA256SUMS.txt`, ignoring case
   ([details](install.md#1-download-and-check-the-program-file)).
3. Run `HTQP_v1.0.0.exe`. Windows may warn you because the file is not code-signed
   ([Troubleshooting](troubleshooting.md)).
4. Click **First-Time Setup** once. This installs QuPath 0.7.0 if needed (its installer opens; accept the defaults),
   the StarDist extension and model, and a Desktop shortcut.

## 2. The demo data

Unzip `HTQP-demo-synthetic-plates.zip` to a short path like `C:\HTQP-demo\`. It contains four synthetic 24-well
plates, each named for one file-naming preset: `evos-rgb`, `generic`, `imagexpress`, and `operetta`. Each image is
256 × 256 pixels with 2 fields per well. Beside each set's `plate` folder, `truth.json` gives the true number of
nuclei and of marker-positive nuclei for every well and field.

Start with `evos-rgb`: its preset, EVOS, is the verified one, and it needs no File naming window.

## 3. Analyse the demo plate

1. Click **Run Analysis**. Click **OK** on the welcome window while QuPath starts in the background.
2. In the folder picker, choose the folder `evos-rgb\plate` containing 48 images.
3. In **Analysis setup**:
   - File naming: keep **Auto: EVOS - 48 of 48 files, 1 plate, 24-well**.
   - Image type: **RGB (3-channel)**. Analysis: **Positive Cell Detection**.
   - Detection engine: **Watershed (built-in)**.
   - Untick *Use custom channel names?*.
   - QC images: **Simple (recommended)**; keep *Check each image's focus and saturation* ticked.
   - Tick *Preview mode* and click **Continue**.
4. In **Channel selection**, detect nuclei on **Blue**. Untick **Red** and keep **Green** ticked under *Channels to
   classify +/-*. Click **Continue**.
5. In **Positive cell detection parameters**, enter these values and click **Continue**:

   | Setting | Demo value | What it does |
   |---|---|---|
   | Background radius, Sigma | 8 µm, 1 µm | Background estimate, smoothing |
   | Minimum area, Maximum area | 10 µm², 400 µm² | Size range of a nucleus |
   | Cell expansion | 0 | No cell ring around the nucleus |
   | Blue nuclear detection threshold | 20 | Brightness above background that finds a nucleus (0-255 here) |
   | Green positive threshold | 30 | Nucleus mean above which a nucleus is Green-positive |

   These thresholds work for the demo's small synthetic nuclei, but you choose your own values ([Detection
   engines](detection-engines.md#watershed)).
6. In **Plate options**, keep the plate format *Auto (24-well, smallest that fits)*. Untick *Correct for plate edge
   effects* as the demo lacks edge effects; keeping this ticked adds only corrected sheets. Leave other defaults and
   click **Continue**.
7. Preview: HTQP analyses the first 3 images and opens a folder window with QC pictures (all grey outlines: row A
   has no positives). In *Preview complete*, keep **Continue - process all images with these settings** and click
   **OK**.
8. Wait until the HTQP window says *Finished*.

## 4. What to look at

Results are in a new folder inside `evos-rgb\plate`: `allChResults` on the first run, `allChResults_<date_time>`
on later ones.

- `combinedResults_<date_time>.csv`: 48 rows, all OK. Nuclei counts rise 25, 30, … 50 in columns 1-6. Row A is 0%
  Green-positive; rows B-D are about 25%, 50%, 75%. Image names show well and field (`A06f00` is well A6, first
  field).
- `plateLayout_<date_time>.xlsx`: lists the same numbers as plate grids per field and measurement. No well has Plate
  QC flags.
- `detectionQC\`: one QC picture per image. `DemoRGB_Plate_TM_p00_0_D06f00d0.TIF_Green.jpg` shows 38 green, 12 grey
  outlines, and 50 detections.
- `imageQC_<date_time>.csv`: every image PASS.
- `analysisConfig_<date_time>.json`: settings to repeat the run.

Compare your results with `truth.json`. Its wells add up to 1,800 nuclei and 674 Green-positive nuclei, the same
totals as the HTQP results table. Counts agree image by image for every well and field. This shows that HTQP
computes what it says, not that it is right on your images.

Pictures of these outputs are on the project page, [https://github.com/hamzaturkistani/HTQP](https://github.com/hamzaturkistani/HTQP).

## 5. Your own images: three checks

1. **File names read as expected**: Check the File naming label to see what HTQP read. During setup, an experimental
   preset opens the File naming window so you can check it ([File naming](file-naming.md)).
2. **Preview mode on 3 images**: Adjust thresholds until the calls look correct.
3. Check a few QC pictures from the full run ([QC images](qc-images.md)) and keep the `analysisConfig` file to
   repeat the run on the next folder.

## Next

- The `generic`, `imagexpress`, and `operetta` demos use fluorescence images with synthetic names from experimental
  presets. The File naming window shows how these are read, but synthetic names do not show that an instrument's
  real exports are read correctly.
- [Running an analysis](running.md), [Analysis modes](analysis-modes.md), [Detection engines](detection-engines.md),
  [Outputs](outputs.md), [unattended runs](headless.md).
- [Troubleshooting](troubleshooting.md), and questions at [https://github.com/hamzaturkistani/HTQP/issues](https://github.com/hamzaturkistani/HTQP/issues). Never attach unpublished
  images.

Colony tracking is not in the demo download
([how to prepare a time course](analysis-modes.md#longitudinal-colony-tracking)).
