# Running an analysis

Click **Run Analysis** in the HTQP window. QuPath runs in the background (its own window does not appear) while HTQP
opens setup windows titled *HTQP - ...*. The HTQP window shows your progress.

Use **Back**, **Continue**, and **Cancel** in every setup window. **Back** returns to the previous window with your
answers kept. All questions come before any slow work starts, so once the last window is answered the run needs no
attention.

## 1. Choose the image folder

Select the folder containing your images. HTQP reads the **file names** from this folder and its sub-folders
(nothing is opened yet) to see how they are named and which wells they cover.

HTQP does not read files starting with `.` or ending with `_`, tables, configurations, logs, scripts (`.txt`,
`.json`, `.csv`, `.xlsx`), instrument metadata (`.htd`, `.xml`, `.mlf`, `.mrf`, `.wpi`, `.mes`, `.scanprotocol`),
label masks ([Detection engines](detection-engines.md)), videos (`.avi`, `.mp4`, `.mov`, `.mkv`, `.wmv`, `.gif`),
HTQP colony pictures (`*_colonies.jpg`, `*_strip.jpg`, `*_timelapse.avi`), or anything inside a QuPath project
folder, `allChResults...`, `detectionQC`, or `perCellResults` folders. Other JPEG, PNG and BMP files are read as
images. HTQP skips sub-folders containing `project.qpproj` and logs the count. To analyse such images, choose that
folder itself. Images with identical names in different sub-folders are kept apart: each name is prefixed with its
sub-folder (`session1__`).

## 2. Analysis setup (the first window)

| Field | Choices and meaning |
|---|---|
| Load my saved settings from a file instead | Tick to select an `analysisConfig_*.json` from a previous run. This loads all subsequent answers and skips remaining windows. |
| File naming | Choose how file names indicate plate positions. Each choice is labelled with what it reads in this folder, so the label is the preview. See [File naming](file-naming.md). |
| Image type | **RGB (3-channel)**: For brightfield or stitched colour images. **Fluorescence (multi-channel)**: For images with one channel per stain of any bit depth. Images joined from separate files per channel are always fluorescence; this is the default when Auto joins them, and RGB is refused with them. |
| Analysis | Choose Cell Detection, Positive Cell Detection, In Vivo Ki67/EdU, or Longitudinal Colony Tracking. See [Analysis modes](analysis-modes.md). In Vivo requires fluorescence images. |
| Detection engine | Choose Watershed (built-in), StarDist nuclei (extension), or Import label masks. See [Detection engines](detection-engines.md). |
| Use custom channel names? | Provide a name for each channel to label result columns and plate blocks. |
| Export per-cell measurements (FCS and text)? | Export one row per detected cell as tab-separated text and FCS 3.1 files ([Outputs](outputs.md#per-cell-files)). |
| Export nucleus label masks? | Save detected nuclei as label images in the [label-mask format](label-mask-format.md). |
| Also save results to another location? | Copy the main result files to a second folder at the end. |
| QC images | Choose **Simple (recommended)**, **Simple + Advanced**, or **None**. See [QC images](qc-images.md). |
| Check each image's focus and saturation | [Image QC](image-qc.md). On by default. |
| Preview mode | Analyse the first 3 images and show their QC images before you change settings, continue, or cancel. |

The **Advanced…** button at the bottom left of this and later windows shows settings that the short windows do
not; see [Advanced settings](advanced-settings.md). If you never open it, the defaults apply.

## 3. Further windows

Which windows follow depends on your answers:

1. **File naming**: Appears for custom patterns, patterns with few names, experimental presets, or if you choose
   *Check how files are read*. See [File naming](file-naming.md#the-file-naming-window).
2. **Channels**: Appears to select channels for analysis and identify nuclei or markers. When the images carry
   informative channel names, the choices show them, like `1 - DAPI`. See [Analysis modes](analysis-modes.md).
3. **Channel names**: Appears only if you tick *Use custom channel names?*. Boxes default to `Channel1`, `Channel2`,
   etc. The prompt shows the image's own name (`Channel 1 - DAPI name`) when it has one.
4. **Detection parameters**: Appears to set engine settings and positivity thresholds in micrometres (µm) on images
   with a pixel size; see [Detection engines](detection-engines.md).
5. **Colony parameters**: Appears only for Longitudinal Colony Tracking.
6. **Plate options**: Appears only for images on a plate. Includes plate layout, condition names, a control, edge
   correction, calculated measures, plate format, and analysis region. See [Plates](plates.md).

After the Channels window HTQP briefly opens a few images to read their channel count, channel names and size (and,
for plates, whether the well images are square); nothing is analysed yet.

## 4. Preview mode (recommended for new settings)

With preview mode ticked, HTQP analyses the first 3 images into a temporary folder, `allChResults_PREVIEW` (where the
results go: the image folder, or `HTQP_OUT_DIR` when set), and opens their QC images. You then choose:

- **Continue**: the full run starts with these settings (the preview folder is replaced by the real results);
- **Change settings**: the detection windows open again, filled with the values just used; the preview runs again;
- **Cancel**: nothing is kept.

Settings changed here are saved in the run's configuration file, so it always holds what the full run used.
Preview mode is skipped in unattended runs ([headless use](headless.md)) and in Longitudinal Colony Tracking,
which needs every time point.

## 5. When results already exist

Results go into a folder named `allChResults` inside the image folder. If that folder already holds results, HTQP
asks what to do:

| Choice | Effect |
|---|---|
| New timestamped folder | Create a new folder `allChResults_<date_time>` and keep old results (default) |
| Resume (skip finished images) | Continue a stopped run by skipping already finished images |
| Overwrite | Delete old results and start again |
| Cancel | Stop without making changes |

A run from a loaded configuration file, and every unattended run, always makes a new `allChResults_<date_time>`
folder. Every file inside carries the run timestamp, so two runs never overwrite each other's files.

## 6. During and after the run

The HTQP window shows progress and, once enough images have finished, an estimate of the time left. Images are
analysed several at a time; HTQP chooses how many from the image size and the memory available.

One unreadable or failing image never stops the batch: it becomes an **ERROR** row, and an image that cannot be
analysed with the chosen settings (for example it lacks a channel) becomes a **SKIPPED** row, each with the reason.
Check the *Status* column of the results table ([Outputs](outputs.md#status-values)).

When the run ends, open the results folder ([Outputs](outputs.md)) and look at a few QC images
([QC images](qc-images.md)).

## Cancelling

Cancel in any setup window ends the run; nothing is written, and the HTQP window says *Cancelled*. A run that stops
because of an error says *Something went wrong*, and its run log (if one was started) gives the reason.

## Repeating a run exactly

HTQP saves your settings as `analysisConfig_<date_time>.json` in the results folder. To repeat this analysis, select
*Load my saved settings* in the first window and choose that file. The program checks all values before starting and
refuses any out of range. If images name their channels, the configuration matches them by name regardless of order
([Channels by name](headless.md#channels-by-name)).
