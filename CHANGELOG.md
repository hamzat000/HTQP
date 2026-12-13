# Changelog

All notable changes to HTQP are recorded here. The format follows
[Keep a Changelog 1.1.0](https://keepachangelog.com/en/1.1.0/), and versions follow
[Semantic Versioning 2.0.0](https://semver.org/spec/v2.0.0.html) as described below. Dates are YYYY-MM-DD.

## Versions

HTQP versions are MAJOR.MINOR.PATCH:

- **MAJOR**: The version increases if default results change or if an output file, column, sheet, or configuration
  key is renamed or removed.
- **MINOR**: The version increases for new features. Saved configurations produce the same results as before.
- **PATCH**: The version increases for fixes. Results only change where they were incorrect, and the entry says
  which.

Configurations saved by an earlier version always load in a later one. A configuration saved by a newer version
loads with a warning that settings unknown to the older version are ignored.

Every output records two versions: the **Release** (this version number) and the **Script version**, the date-based
version of the analysis script inside the program file. They correspond as follows:

| Release | Script version |
|---|---|
| 1.0.0 | 2026-12-08 |

## [1.0.0] - 2026-12-12

The first public release: one Windows program file, `HTQP_v1.0.0.exe`, for QuPath 0.7.1.

### Added

- **Program file and setup.** A single Windows executable includes the analysis script (checked by SHA-256 before
  every run), the StarDist extension and model, and the User Guide. First-Time Setup installs QuPath 0.7.1 if
  missing, StarDist, and a Desktop shortcut. It includes Memory and C2 settings and automatic retry after Java
  crashes. HTQP uses the MIT License; source code is not published.
- **Guided setup.** Windows with Back, Continue, and Cancel buttons appear before analysis. An **Advanced…** button
  shows all settings. **Preview mode** runs the first three images. Settings are saved with every run and can be
  reloaded.
- **Four analyses.** Cell Detection (nuclei per channel, per mm²); Positive Cell Detection (positive/negative,
  graded 1+/2+/3+ with H-score, two-marker combinations, nucleus, cell, or cytoplasm scoring); In Vivo Ki67/EdU (two
  proliferation markers in a gated subset); Longitudinal Colony Tracking (colonies followed across days with drift
  correction, merge, split detection, and lineage metrics).
- **Three detection engines.** QuPath watershed (including brightfield optical density), StarDist (bundled or own
  model), and imported or exported label masks.
- **File naming and plates.** Plate, well and field are read from file names. Presets exist for EVOS (verified) and,
  as experimental, ImageXpress, Opera Phenix, CellVoyager, Cytation, Incucyte, and a generic form. You can use
  custom patterns, your own presets file, or OME metadata for positions. Per-channel files are joined. Supports 6 to
  1536 wells with whole, round, or square regions.
- **Plate workbook.** Results follow the plate layout with edge-effect correction. Includes condition names, a
  control, and per-condition statistics. Includes Plate QC for missing data, empty wells, and outliers (ROUT and
  Tukey).
- **Quality control.** Provides a QC image per input image. Includes Image QC for focus and saturation.
- **Outputs.** Provides a results table, Image QC table, run log, and optional per-cell text and FCS 3.1 files.
  Records release and script versions.
- **Colony tracking.** Track time courses across plates, wells, and fields. Days are identified from `D<day>`
  tokens, naming presets, or folder dates. Invalid time courses stop the run early with a problem list. Outputs
  include a Motion JPEG AVI video, a day strip with a cells-per-day chart, and a plate overview with a plate video.
  The *v2* output set includes link confidence, lineage IDs, fold change against a baseline, and acquisition times.
  It also provides clone origins, fates, founder lineages, colony footprints, and founder counts per 100 baseline
  cells. An optional nucleus cache avoids re-detecting earlier images.
- **Mixed folders.** The program skips images inside other QuPath projects (folders holding `project.qpproj`) and
  ignores its own output files.
- **Unattended runs.** Use environment variables `HTQP_CONFIG`, `HTQP_IMAGE_DIR`, `HTQP_OUT_DIR`, `HTQP_ON_EXISTING`
  and the `--run` and `--exit-when-done` options.
- **Documentation.** Access the offline User Guide via the **User Guide** button and the Getting started demo plate
  page.

### Known limitations

- This program runs on Windows only.
- The program file needs QuPath 0.7.1 or a later 0.7 version; QuPath 0.7.0 is not used.
- For z-stacks or time series in one file, the program analyses only the first z-plane and time point. It provides a
  warning listing these images. Separate files for one well at different z-planes, time points, or read steps are
  analysed as separate images, with one grid per step. Channel files of one well read by a preset that does not join
  files (*Generic*) are also separate images, with one grid per channel.
- Label masks are not imported or exported for images joined from one file per channel.
- Experimental file-naming presets are unconfirmed on real exports.
- RGB Positive Cell Detection with the watershed engine does not score brightfield images, such as H-DAB. These
  appear as ERROR rows. Cell Detection still counts nuclei on these images.
- Colony tracking follows colonies by position. Moving single cells are not followed reliably, and touching colonies
  of different origin are counted as one. A link marked `high` is right 88-98% on simulated time courses. Check your
  time-lapse and QC images.

[1.0.0]: https://github.com/hamzat000/HTQP/releases/tag/v1.0.0
