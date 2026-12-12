# Plates

When file names give plate positions ([File naming](file-naming.md)), HTQP lays the results out as plates in a
workbook, `plateLayout_<date_time>.xlsx`, and offers the plate options described here. Without plate positions none
of this appears; every other output is the same.

## Plate options window

It appears after the detection settings, only when images were placed on a plate.

| Option | Meaning |
|---|---|
| Each biological condition occupies one | Choose **Column** (replicates down rows) or **Row** (replicates across columns) for condition statistics and edge correction. |
| Name your conditions (optional) | Enter a name for each column (or row) in the folder; otherwise, the plate position is used. |
| Control condition (optional) | Adds *% of control* and *fold vs control* to condition statistics. |
| Correct for plate edge effects | Adds edge-corrected sheets ([below](#edge-correction)). Use *Multiplicative* (recommended for counts) and/or *Linear/additive*. |
| Calculated measures | For Cell Detection with 2+ channels only ([below](#calculated-measures)). |
| Plate format | *Auto* or 6, 12, 24, 48, 96, 384, 1536 wells ([below](#plate-format)). |
| Analysis region | *Whole image*, *Round well* or *Square well* ([below](#analysis-region)). |

## Plate format

The grid each plate is drawn on. *Auto* takes the plate size stated by the instrument's metadata file when there is
one, otherwise the smallest standard format the wells fit:

| Format | Rows × columns | Rows |
|---|---|---|
| 6 | 2 × 3 | A-B |
| 12 | 3 × 4 | A-C |
| 24 | 4 × 6 | A-D |
| 48 | 6 × 8 | A-F |
| 96 | 8 × 12 | A-H |
| 384 | 16 × 24 | A-P |
| 1536 | 32 × 48 | A-Z, AA-AF |

A chosen format that the wells do not fit is not used; the smallest format they fit is, and Run info says so.
Unused wells stay empty and are never flagged as missing data.

## Analysis region

A stitched image of a whole well is square, but the well is round: its corners show the well wall, whose
reflections can be detected as cells.

| Region | What is analysed |
|---|---|
| Whole image (default) | Everything |
| Round well | A circle centred in each well image, 98% of the shorter image side across |
| Square well | A square centred in each well image, 98% of the shorter side wide |

- This applies only to images placed on a plate; all other images are analysed in full.
- All three engines exclude nuclei with centres outside the region.
- *Per mm²* values use the region area rather than the image area. For square images, the circle covers about 75% of
  the area, so these densities are not comparable to whole-image results.
- The 98% region size is an [Advanced setting](advanced-settings.md#plate).
- The window notes if images are non-square (the region then spans the shorter side) or if wells have multiple
  fields (a region only approximates a well captured as one image).
- QC images show the region as a dashed outline; [Image QC](image-qc.md) measures inside this area.

## The plate workbook

`plateLayout_<date_time>.xlsx` has these sheets:

| Sheet | Content |
|---|---|
| `<plate>_Raw` | One per plate: the measurements laid out as the plate |
| `<plate>_EdgeCorMul`, `<plate>_EdgeCorLin` | Edge-corrected copies if edge correction is on |
| Condition stats | Statistics per condition for all plates |
| Plate QC | Wells to check for all plates |
| Image QC | Focus and saturation per image ([Image QC](image-qc.md)) if on |
| Run info | How results were made ([Outputs](outputs.md#run-info)) |

Sheet names are cut to Excel's 31 characters; the suffix is always kept.

Each plate sheet contains one grid shaped like the plate (rows A, B, ... down; columns 1, 2, ... across) per field,
measurement, and channel. Channels appear side by side, measurements stack vertically, and fields occupy separate
grids. Calculated measures follow the same layout below. Wells flagged by Plate QC are shaded ([below](#plate-qc)).

## Calculated measures

Cell Detection with two or more channels counts different things in each channel, so differences and ratios mean
something. Choose which channel counts **total** cells; for every other channel X HTQP can add:

- **Total - X**, for example viable cells when X is a dead-cell stain;
- **% X of Total**, for example % dead.

*Also add every other channel pairing* adds the same for all pairs. Blocks use your channel names. Percentages are
blank if the total is 0. Values are computed from unrounded counts then rounded.

## Edge correction

Wells at the edge of a plate often behave differently (evaporation, temperature). Edge correction removes a
systematic position effect **along the replicate axis only**, so a real difference between conditions is never
removed:

1. Remove each condition's own median (the biology).
2. Calculate the position effect as the median residual per replicate position.
3. Subtract it, and re-centre the plate so its overall level is unchanged.

You can choose between **Multiplicative** correction on log(count + 1), right for counts (suffix `_EdgeCorMul`) or
**linear/additive** correction on raw counts (suffix `_EdgeCorLin`). You can produce both. This applies to *Num
Detections* and *Num Nuclei Detected* and needs at least 3 conditions along the condition axis. Raw values remain in
the `_Raw` sheet.

A gradient along the condition axis cannot be told apart from the treatment effect, so it is left alone; only
dedicated control wells could separate the two.

## Condition statistics

One row per plate, field, source (raw or each correction), condition, channel and measurement:

| Column | Meaning |
|---|---|
| Plate, Field | The plate, and the field when wells have several |
| Source | Raw data or the edge correction used for calculation |
| Condition | Your condition name or the row or column |
| Series | The channel or calculated measure |
| Measurement | Omitted if all rows use the same measurement |
| n | Number of wells with a value (minimum 2) |
| Mean, SD, SEM, CV %, Median, Min, Max | SD uses n − 1; SEM = SD / √n; CV is blank if mean is 0 |
| % of control, Fold vs control | Included only with a control condition |

Values have two decimal places. *Per mm²* measures are not included.

## Plate QC

The *Plate QC* sheet lists wells worth a look before the data are used. The same colour shades the well in the data
sheets, for every measurement of that channel and every calculated block that uses it.

| Flag | Colour | Meaning |
|---|---|---|
| Outlier: both tests | red | Both outlier tests flag the well: the strongest candidates |
| Outlier: ROUT only | orange | The well is far from the condition's centre compared to the whole spread |
| Outlier: IQR fence only | green | Outside the interquartile fence; often a borderline call when middle replicates agree closely |
| Zero detections | amber | No detections found in the well |
| No data | lavender | No image or value for the well while others have data; SKIPPED or ERROR wells show *not analysed* with their Status |

The count tested is each channel's number of nuclei (or detections); in In Vivo Ki67/EdU it is *Total cells
detected*. An In Vivo well with cells but none above the subset threshold is also flagged *Zero detections* on
*Subset marker positive cells*; its subset percentages (0 of 0) are `NA`.

The outlier tests run on the raw counts of each condition's replicates, with wells already flagged as zero left
out. Each test needs a minimum number of those remaining replicates and flags nothing below it:

- **ROUT** (robust regression and outlier removal; Motulsky & Brown 2006, the method in GraphPad Prism): uses a
  robust fit and a false discovery rate Q of 5%. Requires **4 or more** replicates.
- **Tukey's fence**: identifies values more than 3 × the interquartile range (IQR) beyond the quartiles. Requires
  **5 or more** replicates.

With 4 replicates only ROUT can flag a well; with 3 or fewer, neither test runs.

The two tests fail in opposite directions, so which one fired says how much weight to give the flag. A flag is a
prompt to look at the well's QC image; **no well is ever excluded automatically**.

Plate QC judges the numbers. [Image QC](image-qc.md) judges the pictures.
