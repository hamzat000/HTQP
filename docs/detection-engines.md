# Detection engines

You can choose from three detection engines (the method that finds the nuclei) in the first setup window. Changing
the engine changes nothing else about the run: the same counts, classification, plate workbook, QC images and
per-cell files are produced from the nuclei it finds. Run the same data set with each engine to compare the results.

| Engine | Strengths | Needs |
|---|---|---|
| [Watershed (built-in)](#watershed) | Fast, well understood, and good for clearly separated nuclei | Nothing extra |
| [StarDist nuclei (extension)](#stardist) | Deep-learning model for touching and irregular nuclei | StarDist extension and model (First-Time Setup installs both); slower |
| [Import label masks](#imported-label-masks) | Use nuclei from other software, models, or hand annotations | One mask file per image in [label-mask format](label-mask-format.md) |

All three find nuclei only inside the analysis region (the whole image, or the round or square well region chosen
in the [plate options](plates.md#analysis-region)).

## Watershed

QuPath's own cell detection: it smooths the image, removes the background, thresholds it and splits touching nuclei
with a watershed. Settings in the detection window (per channel in Cell Detection, shared in the other analyses):

| Setting | Default | Meaning |
|---|---|---|
| Background radius | 10 µm | Size of the background estimate; must exceed the largest nucleus |
| Sigma | 3 µm | Smoothing before thresholding; larger values merge, smaller values split |
| Minimum area | 40 µm² | Discards objects smaller than this |
| Maximum area | 1000 µm² | Discards objects larger than this |
| Cell expansion | 0 µm | Grows an outline around nuclei; 0 µm is nuclei only |
| Detection threshold | 10 | Intensity a nucleus must exceed after background removal, in the image's units |

More settings (median filter, background method, splitting by shape, smoothing, the requested pixel size, and two
brightfield settings) are under [Advanced](advanced-settings.md#watershed). Their defaults are QuPath's usual
choices.

**Images without a pixel size.** If a TIFF or PNG file lacks a pixel size, the program treats every µm setting as
**pixels**. The run log warns you once, Run info lists the images, and *per mm²* values are `NA`. To give them a
pixel size, set *Pixel size of images whose files state none* under [Advanced](advanced-settings.md#image).

**Brightfield images.** For RGB images that QuPath recognises as brightfield (for example H-DAB or H&E), the
watershed detects haematoxylin optical density (OD). Use a threshold of about 0.1 instead of 10. A threshold above 5
will find nothing and result in an ERROR row suggesting 0.1. Test your settings in preview mode first.

RGB Positive Cell Detection with watershed does not score brightfield images because QuPath's brightfield watershed
measures stain optical densities, not colour channels. Each such image is an ERROR row, and Run info lists them
(*Brightfield images not scored*).

**Failed detections are never reported as zero.** If QuPath fails a detection due to an internal error or missing
channel, the image shows an ERROR row with the reason. Failed tasks retry once. Images with no nuclei are reported
as OK with 0.

## StarDist

StarDist (Schmidt et al. 2018) uses a neural network to predict nuclei as star-convex polygons. HTQP uses the QuPath
StarDist extension and ships the `dsb2018_heavy_augment.pb` model, trained by the StarDist authors on fluorescent
nuclei (see `THIRD_PARTY_NOTICES.md`). It processes single channels; for RGB images, it uses your chosen colour
channel.

| Setting | Default | Meaning |
|---|---|---|
| Use a custom StarDist model (.pb) | off | Select a custom TensorFlow frozen graph model file. |
| Detection probability (0-1) | 0.7 | Higher values find fewer, more certain nuclei. |
| Global normalization | on | Calculates intensity percentiles once over the whole downsampled image to avoid noise detections in empty tiles. |
| Normalize percentile (low / high) | 1 / 99 % | Defines the intensity range mapped to 0-1 for the network. |
| Global-norm max image dimension | 4096 px | The dimension of the downsampled copy used for global normalization. |
| Detection pixel size | 0 µm | Use 0 for the image's own resolution (recommended). Larger values are faster and coarser. |
| Cell expansion | 0 µm | Expands a cell around each nucleus to score the cell or cytoplasm. |

Tile size, padding, outline simplification, threads and other options are under
[Advanced](advanced-settings.md#stardist). If the extension cannot be loaded, HTQP says so before asking anything
else; run First-Time Setup again, or choose the watershed engine.

A StarDist error (for the whole image or for one tile, which would leave nuclei missing) makes the image an ERROR
row instead of a low count.

## Imported label masks

Use this engine for nuclei from other sources, such as hand annotations, other programs, or Python/GPU models like
Cellpose or InstanSeg. Each image needs a mask file and a JSON manifest in the [label-mask
format](label-mask-format.md).

- **Folder**: HTQP looks in the `labels` folder within the image folder by default, but you can specify any folder
  in the detection window. It searches mirrored sub-folders first.
- **Checks**: HTQP refuses masks (it never adapts them) if the manifest is missing, the format version is too new,
  the size differs from the image, the SHA-256 fingerprint does not match the source file, or the mask belongs to a
  different channel. For multichannel images, HTQP refuses manifests that do not name a channel. Refused masks
  result in an ERROR row with a reason, and the batch continues.
- **Measurements**: HTQP measures the shape and intensity of imported nuclei itself. Positivity and per-cell exports
  work like other engines. Imported masks represent nuclei only, so you can only score positivity on the nucleus.
- **Cell Detection**: You must provide a mask for each channel, named with the channel (see the format page).
  Channels without masks are marked as SKIPPED (NA) rather than 0.
- Not in this version: masks for images joined from per-channel files ([File
  naming](file-naming.md#one-file-per-channel)).

Mask files are never analysed as images: files named `*_labels.tif`, folders named `labels` or `labelMasks`, and
the mask folder in use are skipped by the image scan.

## Exporting nucleus label masks

Tick *Export nucleus label masks* in the first window to write the nuclei that watershed or StarDist found as label
images, in the same [label-mask format](label-mask-format.md), into `labelMasks\` in the results folder (sub-folders
of the image folder are mirrored). Uses:

- score HTQP's engines against hand-drawn nuclei with any segmentation benchmark that reads label images;
- re-run an analysis later on exactly the same nuclei with the *Import label masks* engine;
- inspect or edit the nuclei in other software.

Cell Detection writes one mask per counted channel (`<name>_Blue_labels.tif`, `<name>_ch1_labels.tif`); the other
analyses write one per image. Masks are not exported for images joined from one file per channel, and not when the
engine is itself *Import label masks*.
