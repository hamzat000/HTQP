# HTQP User Guide

HTQP (High-Throughput, QuPath-based image analysis) 1.0.0 is a batch-analysis tool for microscopy images of
cells, especially well plates. It runs inside QuPath 0.7.0 (free, open-source image-analysis software) and is
started from one Windows program file, `HTQP_v1.0.0.exe`. After you complete the setup windows, the program
finds and measures nuclei in every image of a folder. It generates a results table, a plate-layout workbook, QC
images, and optional per-cell files.

This guide is also embedded in the program: the **User Guide** button opens it.

New to HTQP? Start with [Getting started](getting-started.md).

## Contents

| Page | What it covers |
|---|---|
| [Getting started](getting-started.md) | From download to a first run on the demo plate |
| [Installing](install.md) | Requirements and setup |
| [Running an analysis](running.md) | Setup windows, preview mode, re-runs |
| [Analysis modes](analysis-modes.md) | Cell Detection, Positive Cell Detection, In Vivo, colony tracking |
| [Detection engines](detection-engines.md) | Watershed, StarDist, imported label masks |
| [Label-mask format](label-mask-format.md) | File format for nuclei found by other software |
| [File naming](file-naming.md) | Plate position patterns |
| [Plates](plates.md) | Plate formats, workbook, statistics, Plate QC |
| [QC images](qc-images.md) | Visual detection checks |
| [Image QC](image-qc.md) | Focus and saturation checks |
| [Advanced settings](advanced-settings.md) | Every Advanced setting and its default |
| [Outputs](outputs.md) | Every file, column and sheet HTQP writes |
| [Running without the setup windows](headless.md) | Scripted run configuration |
| [Troubleshooting](troubleshooting.md) | Windows warnings, memory, common errors |
| [Citing HTQP](citing.md) | Citation instructions |

## Words used in this guide

- **Nucleus channel**: the channel containing the nuclear stain, such as DAPI or Hoechst.
- **Marker channel**: the channel where intensity determines if a nucleus is positive.
- **Field**: one image position in a well. A stitched well counts as one field.
- **Configuration**: the settings for a run, saved as `analysisConfig_<date_time>.json` next to the results. You can
  reload this file to repeat a run exactly.
- **Run timestamp** (`<date_time>` in file names): the start time in `yyyyMMdd_HHmmss` format, for example
  `20270115_143002`.
- **Release** and **script version**: every output records the HTQP release (for example `1.0.0`) and the
  date-based script version. See [Outputs](outputs.md).

## Limits of this version

- This program runs on Windows only.
- HTQP analyses only the first z-plane and first time point of each image. It warns you if an image contains more
  ([Troubleshooting](troubleshooting.md#z-stacks-and-time-series)).
- File-naming presets marked *experimental* were built from vendor documentation and are not confirmed on real
  exports; always check the preview ([File naming](file-naming.md)).
- Colony tracking follows position: single cells that move between distant days are not followed reliably, and
  colonies that grow into each other count as one from then on ([Analysis modes](analysis-modes.md#limits)).
- Check results against the QC images, at least the first time you use a setting on a new kind of image. Report
  problems at [https://github.com/hamzaturkistani/HTQP/issues](https://github.com/hamzaturkistani/HTQP/issues).
