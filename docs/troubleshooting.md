# Troubleshooting

## "Windows protected your PC"

Because the program is not code-signed, Windows SmartScreen may show *Windows protected your PC* the first time you
start a new version. Before you go on, check the file's hash ([below](#checking-the-download)). If it matches, click
**More info**, then **Run anyway**. Windows remembers this choice.

## Antivirus or a managed computer blocks the program

Security software sometimes quarantines a new, unsigned program file, and some managed computers refuse to run
any unsigned program. What helps:

- Verify the file's SHA-256 ([below](#checking-the-download)) to confirm it is the published version.
- Ask your IT department to allow that exact file. Provide them with the name, SHA-256, the release page
  (https://github.com/hamzat000/HTQP/releases), and the Zenodo record ([DOI 10.5281/zenodo.25105291](https://doi.org/10.5281/zenodo.25105291)).
- Report any antivirus flags of the published file to the vendor as a false positive.
- For IT: the program unpacks its analysis script (a compiled `.jar` file with a small loader script) to
  `%LOCALAPPDATA%\HTQP\`, verifies the `.jar` against a built-in SHA-256, and starts QuPath. It connects to the
  internet only during First-Time Setup to download the QuPath installer from the QuPath project's GitHub release,
  which it verifies by size and SHA-256.

## Checking the download

Every release lists the SHA-256 fingerprint of each file in `SHA256SUMS.txt`, on the release page and in the
Zenodo record. In PowerShell:

```powershell
Get-FileHash .\HTQP_v1.0.0.exe -Algorithm SHA256
```

Compare the `Hash` it prints with the line for `HTQP_v1.0.0.exe` in `SHA256SUMS.txt` (case does not
matter). One way to compare without reading 64 characters:

```powershell
$expected = ((Get-Content .\SHA256SUMS.txt | Select-String 'HTQP_v1.0.0.exe').Line -split '\s+')[0]
(Get-FileHash .\HTQP_v1.0.0.exe -Algorithm SHA256).Hash -eq $expected.ToUpper()
```

`True` means the file is exactly the published one. `False`: delete it and download it again from the release page.

## "QuPath 0.7.1 or a later 0.7.x not found"

Click **First-Time Setup**. If the QuPath installer was cancelled or failed, run setup again. If your network blocks
the download, install QuPath 0.7.1 from https://qupath.github.io (its usual install locations are found
automatically), then click **First-Time Setup** once more for the StarDist files and the shortcut.

If only QuPath 0.7.0 is installed, the status reads "QuPath 0.7.0 was found, but this HTQP needs QuPath 0.7.1 or a
later 0.7.x." First-Time Setup then installs 0.7.1 beside it and leaves 0.7.0 alone.

## Memory

QuPath uses the **Memory** setting to allocate RAM. The Automatic setting uses 50% below 15 GB, 60% from 15 GB, and
75% from 31 GB. HTQP analyses as many images as fit into memory at once; the run log states the number at the start.
If a run still fails with an out-of-memory error or the computer becomes very slow:

- Close other programs or increase **Memory** by one step, leaving at least a few GB for Windows.
- Split your folder to analyse fewer large images at once.
- Use the [Advanced](advanced-settings.md) settings to downsample images via *Detection pixel size* or *Requested
  pixel size*.
- Choose *Simple* (not *Simple + Advanced*) QC images, or *None*. `HTQP_QC_MEMORY_MB` changes the memory set aside
  for QC images ([headless use](headless.md)).

## A run stops with a Java error

On some computers, a Java C2 compiler crash can cause a "fatal error" and stop your run. If **C2 processing** is set
to *Automatic*, the program retries once with C2 off and keeps it off for later runs. You can manually set it to
**Off** to avoid crashes, though runs take about 1.5 times as long. If runs still crash with C2 off, the cause is
more likely the computer (memory or CPU stability) than HTQP; try a lower Memory setting.

## z-stacks and time series

HTQP analyses only the **first z-plane and the first time point** (plane 0) of each image. If an image has more, the
program logs a warning once (*WARNING: <image> has 5 z-planes. This version analyses only the first z-plane and time
point ...*) and lists these in Run info. Make a single plane first, for example a maximum-intensity projection in
Fiji (*Image > Stacks > Z Project...*) or your instrument software to analyse z-stacks. Under a one-file-per-channel
preset, z-planes and time points saved as separate files are analysed as separate images.

## No plate workbook / images not placed on the plate

The plate workbook needs plate positions from your file names. In the first window, the File naming label shows how
many files your chosen preset reads. Select *Check how files are read…* to view the first names, then choose another
preset or a [custom pattern](file-naming.md#custom-patterns).

## Common messages

| Message | Meaning and fix |
|---|---|
| *No image files were found in the selected folder* | The folder and sub-folders contain no files for HTQP to analyse. See [which files are read](running.md#1-choose-the-image-folder) |
| *StarDist not available* | The StarDist extension failed to load. Run First-Time Setup again or choose the watershed engine. |
| *StarDist model: The StarDist model file in this configuration was not found* | The configuration was saved on another computer or account. Install the model in QuPath (or copy it to your `QuPath/stardist-models` folder) or set up the run again. When the same file is in that folder, HTQP uses it and says so. |
| *... would both be named ...* | Two channels have the same name. Give each a unique name in the Channel names window or the `channelNames` configuration. |
| *ERROR: a detection thread stopped on java.lang.OutOfMemoryError ...* | QuPath ran out of memory during the run, which is then stopped (exit code 1). Process fewer or smaller images at once, or give QuPath more memory. |
| *Per mm² values are NA* | The images have no pixel size. Set *Pixel size of images whose files state none* in [Advanced](advanced-settings.md#image). |
| *ERROR: brightfield image: the detection threshold ... is far above the optical-density range* | Watershed detects brightfield images on optical density. Use a detection threshold of about 0.1 ([Detection engines](detection-engines.md#watershed)). |
| *ERROR: brightfield image (QuPath type ...): RGB Positive Cell Detection with watershed scores colour channels ...* | Brightfield images are not scored in this mode ([Detection engines](detection-engines.md#watershed)). |
| *WARNING: the ... threshold ladder ... is written ... but runs as ...* | The configuration has too many, too few, or incorrectly ordered 2+/3+ thresholds. Fix `thrExtra` ([Headless](headless.md)). |
| *SKIPPED: ... label mask ...* | The mask was refused. The message specifies which check failed ([label-mask format](label-mask-format.md)). |
| *SKIPPED: channel order differs from the configuration's* | The image channels are in a different order than the configuration. See [Channels by name](headless.md#channels-by-name). |
| *SKIPPED: channel ... missing* or *two files for channel ...* | The one-file-per-channel group is incomplete ([File naming](file-naming.md#one-file-per-channel)). |
| *Environment variables: These settings are given twice ...* | An `HTQP_` variable and its old `HT_` name are both set with different values. Unset one. |
| *... must be an absolute path* | Provide `HTQP_CONFIG`, `HTQP_IMAGE_DIR`, and `HTQP_OUT_DIR` as full paths. |
| *This configuration cannot be run as it is* | A setting is out of range or a combination is invalid. The message lists the issues. |

## Results look wrong

1. Open [QC images](qc-images.md#how-to-check-detections) at 100% to check detections.
2. Check the *Status* column: rows that are not `OK` contain placeholders, not measurements.
3. Check the Image QC verdicts: blurred or saturated images give unreliable numbers.
4. Search the run log for `WARNING` and `NOTE`.

If you think HTQP is at fault, report it at [https://github.com/hamzat000/HTQP/issues](https://github.com/hamzat000/HTQP/issues) with the HTQP version, the analysis settings
(`analysisConfig_*.json`) and the run log. **Never attach unpublished images or data**; describe them, or share a
synthetic or public example that shows the problem.
