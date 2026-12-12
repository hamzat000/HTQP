# File naming

HTQP reads each image's **plate, well and field** from its file name and uses them to position images on the plate
workbook, fill the corresponding columns, label FCS files, and group colony time points. Images without readable
positions are analysed individually but do not appear on a plate.

Microscopes name their files in different ways, so HTQP has a **preset** per instrument family, a **custom
pattern** for anything else, and **None** for images that are not from a plate.

## The File naming row

The first setup window has one row, *File naming (<your folder>)*. Its choices are labelled with what each one
reads in the folder you chose, so the selected label is the preview, for example:

    Auto: ImageXpress / MetaXpress - 384 of 384 files, 1 plate, 96-well, 3 channels in separate files

| Choice | Meaning |
|---|---|
| **Auto** (the default) | Uses the preset that best fits your folder. |
| A preset by name | Uses that specific preset instead of Auto. |
| **Custom pattern…** | Opens the File naming window to type a pattern ([syntax](#custom-patterns)). |
| **None** | Disables plate positions; every image is analysed individually without a plate workbook. |
| **Check how files are read…** | Opens the File naming window with Auto's choice, to show exactly what it reads. |

**How Auto chooses.** Auto selects the preset that reads at least 90% of your file names. A metadata file in your
folder (`.HTD`, `Index.xml`, `.wpi`, `.mlf`, `.mrf`, `.mes`, `MeasurementResult.xml`, `.scanprotocol`) takes
priority if it identifies a specific preset (see the Metadata column of the Presets table). If no preset reaches the
90% threshold but one matches half of the names, HTQP selects it and opens the File naming window for you to review.
If no preset matches half of the names, images will lack a plate position, though names in the EVOS form will still
be placed.

These are never Auto's answer by themselves; choose them by name:

- **EVOS raw** (`evos-raw`): Auto analyses a folder of EVOS raw files one file at a time; its label says so and
  points to this choice, which joins each well's channel files.
- **Generic**: Auto never picks it when every "well" it reads is in a single row D, F or C, as in `Ctrl_D1.tif`,
  `D3\Ctrl.tif` or `sample_F2.tif`: those are day, field or channel numbers, not wells.
- **A one-file-per-channel preset**: Choose it for names like `Plate1_B03.tif` that lack instrument tokens. Any
  `<prefix>_<well>` name reads this way, and the folder is read as *Generic* unless the instrument's metadata file
  (an `.HTD` for ImageXpress, say) selects the preset. Files are joined, and the image type is set to Fluorescence,
  only if channel files are found.

## The File naming window

It opens for a custom pattern, an experimental preset, a preset that reads fewer than 90% of the names, or *Check
how files are read*. It shows:

- **Read the file names as**: select a preset, *Custom pattern*, or *None*.
- **Pattern** and **Each file holds one channel**: use these for a *Custom pattern*.
- The window displays the number of files read, the number of plates, the plate format, how many files it cannot
  place (and the first of them), and the **first 6 file names as read**, for example `Plate1_B03_s2_w1.tif  ->
  plate Plate1, well B03, field 2, channel 1`.
- For one file per channel, it shows the channel files found, their assigned names, the number of images to be
  analysed, and the number of well/field groups skipped.
- For presets that do not join files (*Generic*, a custom pattern without *Each file holds one channel*), it shows
  how many files per well and field differ only by their channel token. Because these are analysed as separate
  images, the window points to a *Custom pattern* with *Each file holds one channel* to join them. This choice
  always opens the window.

Changing the preset or the pattern refreshes the preview; **Continue** on an unchanged preview accepts it.

## Presets

| Preset (id) | Status | Instrument and example file name | Channels | Metadata HTQP reads | First field |
|---|---|---|---|---|---|
| EVOS (`evos`) | verified | Thermo Fisher EVOS, merged export: `Demo_Plate_TM_p00_0_B03f00d0.TIF` | all in one file | `*.scanprotocol` (acquisition settings) | 0 |
| EVOS raw (`evos-raw`) | verified | EVOS raw export, one file per channel (`d0`, `d1`, ...): `Demo_Plate_TR_p00_0_B03f00d1.TIF` | one file per channel | `*.scanprotocol`: channel names | 0 |
| ImageXpress (`imagexpress`) | experimental | Molecular Devices ImageXpress / MetaXpress: `Plate1_B03_s2_w1.tif` | one file per channel (`_w<n>`) | `*.HTD`: plate size, channel names (`WaveName<n>`) | 1 |
| Opera Phenix / Operetta (`operetta`) | experimental | Revvity Harmony export: `r02c03f01p01-ch1sk1fk1fl1.tiff` (row 2 = B) | one file per channel (`-ch<n>`) | `Index.idx.xml`, `Index.xml`, `Index.ref.xml`: plate size, channel names, pixel size | 1 |
| Cytation / Gen5 (`cytation`) | experimental | Agilent BioTek Cytation export: `B3_01_1_2_DAPI_001.tif` | one file per channel | none | 1 |
| Incucyte (`incucyte`) | experimental | Sartorius Incucyte export: `Vessel1_Red_B3_2_00d00h00m.tif`; the channel (`Phase`, `Green`, `Red`, `NIR`, `Blue`, `Orange` or `Brightfield`) may also come first (`Red_Vessel1_B3_...`) or be the folder (`Red\Vessel1_B3_...`) | one file per channel | none | 1 |
| CellVoyager CV7000 / CV8000 (`yokogawa`) | experimental | Yokogawa: `Assay1_B03_T0001F002L01A01Z01C01.tif` (T time point, F field, L timeline, A action, Z plane, C channel) | one file per channel (`C<nn>`) | `.mrf`: plate size, pixel size; `.wpi`: plate size; `.mes`: channel names | 1 |
| CellVoyager CQ1 (`yokogawa-cq1`) | experimental | Yokogawa CQ1: `W0009F0002T0001Z000C1.tif` (W running well number) | one file per channel | `.mlf` or `MeasurementResult.xml`: which row and column each well number is | 1 |
| Generic (`generic`) | experimental | Any name with a well such as `A01`, `B3` or `AF48` (upper-case row) standing on its own: `Plate1_B03_2.tif`, `scan-C05.tif` | all in one file | none | 1 |

All example names are made up. Wells run from A01 to AF48: rows A-Z, then AA-AF (the 32 rows of a 1536-well plate).

*Generic* reads the file's own name first and the folders only when the file name has no well: in `D1\Plate1_B03.tif`
the well is B03 (plate `D1__Plate1`), not D01.

**Verified** means the preset is confirmed on real exports.

**Experimental** means the preset is not yet confirmed on real exports. All non-EVOS presets are experimental; their
file names come from the vendors' documentation. These presets always open the File naming window, and the run log
reminds you to check the *Plate*, *Well* and *Field* columns. To confirm or correct one, report its real file names
(names only, never images) at [https://github.com/hamzaturkistani/HTQP/issues](https://github.com/hamzaturkistani/HTQP/issues).

Notes:

- **Plate.** The `{plate}` text before the well names the plate. Images in sub-folders include the sub-folder name
  as a prefix, so the same plate name in two sessions creates two plates. For Operetta and CQ1, the sub-folder is
  the plate, and the files at the top of the chosen folder form one plate.
- **EVOS merged names.** The EVOS preset keeps the original table layout without *Plate*, *Well*, and *Field*
  columns. All other presets add these columns.
- **Incucyte channels.** The program reads only Incucyte channel names as the channel. A vessel named `Exp_Ctrl`
  stays a vessel. The program joins a well's channel files into one image.
- **Cytation read steps.** The second number of a Cytation name is the read step. Two read steps of one well are two
  images.
- **ImageXpress thumbnails.** Files with `_thumb` in the name are not analysed. Time points and z-steps in
  `TimePoint_<n>` and `ZStep_<n>` folders are read from the folder names.
- **Instrument metadata files are never analysed as images.** This holds under every preset, for example for `.HTD`,
  `Index.xml` and `.wpi` files.

## Custom patterns

Type a **template** in which each `{token}` stands for a part of the name and everything else is literal text, for
example:

    {plate}_{well}_s{field}_w{channel}

| Token | Matches | Example |
|---|---|---|
| `{plate}` | Any text (as little as possible) | `Plate1` |
| `{well}` | Row letter(s) and column number | `B03`, `B3`, `AA12` |
| `{row}` | Row letter(s), with `{col}` | `B`, `AF` |
| `{rownum}` | Row as a number, 1 = A, with `{col}` | `02` |
| `{col}` | Column number | `03` |
| `{wellnum}` | A running well number, placed only through instrument metadata | `0009` |
| `{field}` | Field number | `2` |
| `{channel}` | Channel: a number or a name (no `_`, `.` or slash) | `1`, `DAPI` |
| `{z}` | z-plane number | `01` |
| `{t}` | Time-point number | `0001` |
| `{day}` | Day, may be negative (colony tracking) | `-2`, `14` |
| `{any}` or `{*}` | Any text, skipped | |

Rules:

- The pattern must name the well: `{well}`, or `{row}` or `{rownum}` together with `{col}`, or `{wellnum}`.
- Each token except `{any}` may appear once.
- Upper and lower case are not distinguished.
- The file extension may be left out: up to two extension parts (`.tif`, `.ome.tif`) may follow the pattern.
- The pattern must match the **whole** file name (without extension).

**Regular expressions.** For full control, type `re:` followed by a Java regular expression with named groups of
the token names: `(?<plate>...)`, `(?<well>...)` or `(?<row>...)`/`(?<rownum>...)` with `(?<col>...)`,
`(?<wellnum>...)`, `(?<field>...)`, `(?<channel>...)`, `(?<z>...)`, `(?<t>...)`, `(?<day>...)`. For example:

    re:(?i)^(?<plate>[^_]+)_(?<row>[A-P])(?<col>\d{2})_f(?<field>\d+)\.tif$

**Field numbering.** A field token is used as it is; a name without one gets field 1 (field 0 under the EVOS
presets, which count from 0).

## Where a position comes from

For each image, in this order:

1. The well of its **joined channel group** (one file per channel).
2. The **preset's pattern** applied to the file name (or the part after the sub-folder).
3. The **image's own metadata**, such as OME plate and well data or a Bio-Formats scene name like `Well C04, Field
   #1`.
4. Otherwise **no position**: the image is analysed as a whole and is not on the workbook. *None* skips step 3.

Run info lists how many images were placed, and how many through their own metadata
([Outputs](outputs.md#run-info)).

## One file per channel

Instruments often save each channel as a separate file. Under such a preset (or a custom pattern with *Each file
holds one channel* ticked), HTQP **joins** files by well, field, z-plane, and time point into one multi-channel
image.

- **Grouping.** Files with the same plate, well, field, z-plane, time point, and day form a group. Files without a
  channel token are analysed individually.
- **Channel order.** Channels are ordered by number (e.g., `w1`, `ch2`, `C03`, `d0`), then by instrument channel
  list, then by natural name order (e.g., Incucyte: Green, NIR, Red).
- **Channel names.** Names come from metadata (`WaveName1` for `w1`, Harmony channel name for `ch1`, or scan
  protocol's first channel for `d0`), the file name (Cytation, Incucyte), or as `Channel <n>`. The program makes
  names unique, such as `DAPI (2)`.
- **The joined image's name** is the first file's name with channel tokens joined by `+`:
  `Plate1_B03_s2_w1+2+3.tif`, `Demo_Plate_TR_p00_0_B03f00d0+1+2.TIF`. Results, QC images, and per-cell files use
  this name.
- **Checks.** Each file must contain one channel (not RGB), one z-plane, and one time point. Group files must have
  the same width, height, and pixel type, with pixel sizes agreeing within 1%. Failed groups are marked as SKIPPED
  with the reason.
- **Incomplete groups.** If a well and field has a missing channel or duplicate files for one channel, the program
  creates a SKIPPED row naming the files and the reason. The program does not guess.
- **Reading.** Each file is read individually. A TIFF that would open as a whole plate is read as one file.
  Unreadable files are not analysed, and the log explains why.
- **Pixel size.** The order is: instrument metadata, the file's own, *Pixel size of images whose files state none*
  ([Advanced](advanced-settings.md#image)), then none.
- **Not in this version:** label masks are not supported for joined images.

Run info lists the joined images, the channels in order, where the pixel size came from, and the skipped groups.

## z-planes, time points and read steps

This version analyses each image on its own; it does not combine z-planes or time points.

- If an image **file** contains several z-planes or time points, HTQP analyses only the first plane. The run log
  warns you once, and Run info lists these images.
- If you provide separate **files** for one well and field that differ only by z-plane, time point, or read step,
  the program analyses each as a separate image. The run log warns you once, and Run info lists them. The plate
  workbook draws one grid per z-plane, time point, or read step, adding the suffix `z<n>`, `t<n>`, or `step<n>` to
  the plate name to prevent overwriting.
- Under a preset that does not join files, the channel files of one well and field are also analysed separately,
  with one grid per channel (`ch<n>`). To analyse these as one image, use a custom pattern with *Each file holds one
  channel*.

**Colony tracking** takes each time point's day from the first of these: the `{day}` token, a `D<day>` token in the
file name, a folder or plate name (e.g., `D0\`, `D3\`, `D7\`), the preset's time-point number or an Incucyte elapsed
time (e.g., `02d04h00m`), or a date-time in the folder or plate name (days since the plate's first image). Well,
field, and channel tokens are never days. Each time course is one plate, well, and field ([Analysis
modes](analysis-modes.md#preparing-the-images)).

## TIFFs with default resolution tags

Some instruments write TIFF tags as "1 pixel per unit, no unit". Bio-Formats reads this as 1 µm/px, but HTQP treats
these as having **no pixel size** under any `naming` preset other than the EVOS preset, which reads images as
before. Consequently, µm settings are read as pixels unless you set a pixel size under
[Advanced](advanced-settings.md#image). These images appear in Run info.

## Your own presets

To reuse a pattern on several computers, add it to `%LOCALAPPDATA%\HTQP\naming-presets.json`, a JSON list:

```json
[
  {"id": "my-scope", "label": "Our widefield scope", "template": "{plate}_{well}_s{field}_w{channel}",
   "channelMode": "perFile", "fieldBase": 1, "example": "Plate1_B03_s2_w1.tif"}
]
```

Each preset requires an `id` and either a `template` or `regex`. Optional keys include `label`, `channelMode`
(`merged` or `perFile`), `fieldBase` (0 or 1), `exclude` (a regular expression), `skipExt`, and `example`.

Your presets show a *user* status. An `id` that a built-in preset already uses is ignored. It saves the pattern and
non-default values for `channelMode`, `fieldBase`, `exclude`, `folder`, and `label` in the configuration, so the
configuration also runs on computers without your `naming-presets.json` file.

## In a configuration file

The choice is saved as the `naming` key of `analysisConfig_*.json`:

| Setting | Example |
|---|---|
| A preset | `"naming": {"preset": "imagexpress"}` |
| A custom template | `"naming": {"preset": "custom", "template": "{plate}_{well}_s{field}_w{channel}", "channelMode": "perFile"}` |
| A custom regular expression | `"naming": {"preset": "custom", "template": "re:(?i)^(?<plate>.+)_(?<well>[A-P]\\d{2})\\.tif$"}` |
| No plate positions | `"naming": {"preset": "none"}` |

You can use `channelMode` (`merged` or `perFile`) and `fieldBase` (0 or 1) to override preset values. The EVOS
preset without them reads images exactly as a configuration without the `naming` key; with one of them it reads the
names another way, and the run says so. Every run records the exact regular expression it used as `regex` in its
saved configuration. When present, HTQP uses this saved `regex` instead of the preset's, so a saved run reads its
files the same way with a later HTQP version.

A configuration **without** a `naming` key reads EVOS names only (the EVOS preset).
