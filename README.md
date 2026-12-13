# HTQP

**H**igh-**T**hroughput, **Q**u**P**ath-based image analysis

**Count and score stained nuclei across a folder of images without writing code.** You provide a folder of 2-D
fluorescence or RGB images, such as multi-well plates, and complete a short series of setup windows. HTQP counts and
scores nuclei as positive or negative based on your thresholds. It arranges results by plate layout if file names
include well positions. By default, it outlines every nucleus on a quality control picture. This free Windows
program runs in [QuPath](https://qupath.github.io) 0.7.1 (free, open-source) without opening its window.

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25105291.svg)](https://doi.org/10.5281/zenodo.25105291) [![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

<p align="center"><img src="docs/images/hero-demo-plate.png" width="880" alt="Three panels: synthetic blue nuclei, most also green; the same image with 38 nuclei outlined green, 12 grey; a 4 by 6 grid of percentages rising down the rows."></p>
<p align="center"><em>The synthetic demo plate: an input image (left); HTQP's quality-control (QC) picture, positive nuclei green, negative grey (middle); % positive per well, first field (imaging position), from the plate workbook, shaded here (right).</em></p>

With the [demo settings](docs/getting-started.md), HTQP's counts matched the known answers on all 48 images of this
demo plate. Synthetic images are idealised: on your own, set the thresholds in preview mode and check the QC
pictures.

## Why HTQP

<p align="center"><img src="docs/images/setup-window.png" width="760" alt="The Analysis setup window: a saved-settings box, drop-down lists for file naming, image type, analysis, engine and QC images; preview and focus-check boxes; Advanced, Continue and Cancel buttons."></p>
<p align="center"><em>The first setup window, with the demo's choices. Before any image is opened it shows how the file names were read: 48 of 48 files, one 24-well plate.</em></p>

- **One run without user scripting.** Configure the setup windows once. Extra settings are provided behind
  *Advanced…* with defaults, and impossible combinations are refused before the run.
- **Results shaped like your plate.** Plate, well and field come from the file names. The program joins per-channel
  files by well and field for 6- to 1,536-well plates. You get Excel plate grids and per-condition statistics
  without building a plate map.
- **Easily checkable by eye.** Preview mode analyses the first 3 images to tune parameters. Every image generates a
  QC picture by default, so after a run you can quickly look through them and trust (or adjust) the analysis.
- **Quality-control flags.** Outliers, empty wells, blur, and saturation are flagged, but aren't automatically
  removed. Bad images create a SKIPPED or ERROR row with a reason; the batch continues.
- **Repeatable.** Each run saves settings for future folders or [unattended](docs/headless.md) use. The results
  table and workbook record the HTQP version and engine. Earlier results are kept by default.
- **Offline.** Only First-Time Setup goes online to download QuPath; your images stay on your computer.

<p align="center"><img src="docs/images/plate-qc-edge.svg" width="760" alt="Two 4 by 6 count grids. Left: row A, about half the other rows, shaded as flagged. Right: edge-corrected, row A close to the others, still shaded."></p>
<p align="center"><em>A simulated plate whose row A received half the cells (one condition per column): Plate QC flags row A (left); edge correction, in added sheets, largely removes the row effect (right).</em></p>

## What it measures

<p align="center"><img src="docs/images/qc-gallery.png" width="680" alt="Four QC pictures: three intensity levels plus negatives; four marker combinations; only nuclei inside a dashed circle counted; subset and proliferation classes."></p>
<p align="center"><em>QC pictures of synthetic test images with known answers. Legends use the test images' channel names (Graded, Coexpr, Nuclear, Tumor); yours show your own.</em></p>

- **Cell Detection**: counts nuclei per channel, e.g. dead-cell stain.
- **Positive Cell Detection**: +/- per marker; optionally 1+/2+/3+ with H-score (intensity-weighted % positive) and
  two-marker combinations.
- **In Vivo Ki67/EdU**: % positive for two markers within a subset gated on a third (e.g. reporter-marked tumour
  cells). Marker names are only labels.
- **Longitudinal Colony Tracking**: see below.

HTQP identifies nuclei using three engines: classical threshold-based watershed, StarDist (deep learning; includes a
fluorescent-nucleus model, or use your own), or label masks from software like Cellpose
([format](docs/label-mask-format.md)). All engines produce the same outputs, so you can compare them on your images.
You can also export nuclei as label masks.

## Colonies across days

<p align="center"><img src="docs/images/colony-well-over-time.png" width="880" alt="Six synthetic image crops, day 0 to 21, with cell and colony counts above each: two single cells grow into one large outlined colony of 457 cells; below, a log-scale chart of cells per day."></p>
<p align="center"><em>One simulated well over 21 days, cropped from HTQP's time-lapse; numbers and colours are HTQP's tracked clones. Two red day-0 cells grow into colonies that merge (457 of 460 cells by day 21); clones 2 and 3 stay at one or two cells.</em></p>

Image the same wells over several days, including a well and day token like `D7` in each file or folder name. HTQP
identifies nuclei, groups them into colonies, and links them between time points. It reports cells, colonies,
growth, fold change, and fate per clone. It also creates a time-lapse video per well. Note the demo has no time course.

## Is it a good fit?

- **Computer**: Windows 10 or 11 64-bit (tested on 11). 8 GB RAM or more is recommended (16 GB for stitched
  whole-well images) and internet once for setup.
- **Images**: 2-D, nuclear-stained, QuPath-readable formats (tested with TIFF and OME-TIFF).
- **Nucleus-based**: Cell outlines are a fixed expansion around the nucleus. Imported masks are nuclei only.
- **Brightfield**: The watershed engine counts nuclei on haematoxylin (e.g., H&E). Positive/negative scoring is for
  fluorescence only.
- **Thresholds are yours**: HTQP does not set thresholds; use preview mode to set them.
- **Plate statistics and QC**: Conditions must fill whole columns or rows with replicates. Outlier tests require 4+
  replicates (5+ for both); edge correction requires 3+ conditions ([details](docs/plates.md)). Focus checks compare
  images within a plate and will not catch a plate blurred throughout.
- **File naming**: EVOS presets are verified on real exports. ImageXpress, Opera Phenix / Operetta, Cytation,
  Incucyte, CellVoyager, and generic `A01` presets are **experimental** (synthetic names only).
- **Colony tracking is by position**: Far-moving cells are not followed reliably; merged colonies count as one
  thereafter. High-confidence links were correct 88-98% of the time on simulated time courses
  ([details](docs/analysis-modes.md#link-confidence)).
- **Testing**: Synthetic images with known answers (touching, clumped, dim nuclei, debris, blur) were used; these
  are not accuracy measures for real images.

## Get started

1. Download `HTQP_v1.0.0.exe`, `SHA256SUMS.txt`, and `HTQP-demo-synthetic-plates.zip` from the [releases
   page](https://github.com/hamzat000/HTQP/releases) or [Zenodo](https://doi.org/10.5281/zenodo.25105291). Check the SHA-256 hash against `SHA256SUMS.txt`
   ([how](docs/install.md#1-download-and-check-the-program-file)). Windows may warn as it is not code-signed
   ([Troubleshooting](docs/troubleshooting.md)).
2. Start the program and click **First-Time Setup** once to install QuPath 0.7.1 if needed (accept the installer's
   defaults), the StarDist extension and model, and a Desktop shortcut.
3. Click **Run Analysis**, choose your folder, and answer the windows (tick *Preview mode* the first time). Results
   save to an `allChResults…` folder inside your image folder.

**No images at hand?** [Getting started](docs/getting-started.md) walks through the demo plate shown above.

## Documentation

[Getting started](docs/getting-started.md) · [Installing](docs/install.md) · [Running](docs/running.md) ·
[Analysis modes](docs/analysis-modes.md) · [Plates](docs/plates.md) · [QC images](docs/qc-images.md) ·
[Outputs](docs/outputs.md) · [Troubleshooting](docs/troubleshooting.md) · [User Guide](docs/index.md) (also
offline, in the program).

## Citing

Please cite the HTQP version you used by its DOI, and QuPath, and StarDist if you used it
([details](docs/citing.md), [CITATION.cff](CITATION.cff)):

> Hamza T. HTQP: High-Throughput, QuPath-based image analysis, version 1.0.0. Zenodo; 2026. https://doi.org/10.5281/zenodo.25105291

## Completed (but pending integration), In Progress, or Potential Future Directions

Support for 3D images (Z-stacks) with 3D segmentation and per-cell profiling. Single-file time course images. Machine
learning support for feature-based or deep-learning predictions.

## Licence

HTQP is research software provided as is under the [MIT License](LICENSE), copyright 2026 the HTQP authors. You receive
the Windows executable only; the source is not published. The [MIT License](LICENSE) covers the executable and
compiled analysis script ([details](docs/install.md#the-program-contains-the-analysis-script)). Bundled StarDist and
third-party code have their own licences ([notices](THIRD_PARTY_NOTICES.md)). QuPath (GPL-3.0) is not bundled. HTQP
is an independent project and is not affiliated with or endorsed by QuPath developers.

## Support

- Report questions and bugs at [issues](https://github.com/hamzat000/HTQP/issues). **Never attach unpublished images or data**: describe them
  or use synthetic or public examples.
- Security: [SECURITY.md](SECURITY.md). Changes: [CHANGELOG.md](CHANGELOG.md).

Author: Hamza T. (ORCID [0009-0000-0445-3865](https://orcid.org/0009-0000-0445-3865)).
