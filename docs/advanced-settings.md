# Advanced settings

**Advanced…** buttons at the bottom left of windows provide additional settings. Defaults apply if you never open
these windows.

Values entered in the short window sync with the Advanced form. **Apply** saves your changes, while **Cancel**
discards them.

The configuration file saves only non-default values, though the watershed pixel size is always saved. If a
configuration lacks specific values, the program uses defaults.

The program checks every value before a run starts, whether from the windows, a configuration file, or an unattended
run. It verifies the type and range of each input. It refuses invalid combinations and provides a reason, such as:
- scoring positivity on the cell or cytoplasm with a cell expansion of 0
- scoring the cell or cytoplasm with imported label masks
- a StarDist tile size other than 0 or 128 to 4096 in steps of 16, or a padding of half the tile size or more
- an Image QC fail level not above its warn level
- a watershed minimum area not below the maximum area

You can find your changes in the run log and under *Advanced settings (changed from defaults)* in Run info.

Units: µm = micrometres, px = pixels, OD = optical density. On an image without a pixel size, µm settings are read
as pixels ([Detection engines](detection-engines.md#watershed)).

<!-- BEGIN GENERATED from the analysis script's table of defaults: do not edit by hand -->

## Watershed

Set with the **Advanced…** button of the watershed detection window, one section per settings map. Saved in each watershed settings map: `params.shared` (one set for all channels), `params.rgb.<Red|Green|Blue>` or `params.fluo.<channel number>` (Cell Detection and colony tracking: one set per channel).

| Setting | Key | Default | Unit | Allowed values | Notes |
|---|---|---|---|---|---|
| Requested pixel size (0 = full resolution) | `pixelSize` | `0` | µm | number, 0 to 100 | always saved |
| Median filter radius | `medianRadius` | `0` | µm | number, 0 to 100 |  |
| Background by opening by reconstruction | `bgReconstruct` | `true` |  | `true`, `false` |  |
| Split merged nuclei by shape | `splitByShape` | `true` |  | `true`, `false` |  |
| Smooth boundaries | `smoothBoundaries` | `true` |  | `true`, `false` |  |
| Include the nucleus in each cell | `includeNuclei` | `true` |  | `true`, `false` |  |
| Brightfield detection image | `detectionImageBrightfield` | `Hematoxylin OD` |  | `Hematoxylin OD`, `Optical density sum` | brightfield images only |
| Brightfield max background (optical density) | `maxBackground` | `2` | OD | number, 0 to 10 | brightfield images only |

## StarDist

Set with the **Advanced…** button of the StarDist window. Saved in `stardist`, beside the StarDist window's own settings.

| Setting | Key | Default | Unit | Allowed values | Notes |
|---|---|---|---|---|---|
| Tile size (0 = QuPath's 1024) | `tileSize` | `0` | px | whole number, 0 to 4096 | 0, or 128 to 4096 in steps of 16 |
| Tile padding | `padding` | `32` | px | whole number, 0 to 2048 | below half the tile size |
| Outline simplification distance | `simplify` | `1.4` | px | number, 0 to 10 |  |
| Constrain cell expansion to nucleus size x (0 = off) | `cellConstrainScale` | `0` |  | number, 0 to 100 |  |
| Ignore overlaps between expanded cells | `ignoreCellOverlaps` | `false` |  | `true`, `false` |  |
| Keep nuclei inside the analysis region | `constrainToParent` | `true` |  | `true`, `false` |  |
| Threads (0 = all) | `nThreads` | `0` |  | whole number, 0 to 256 |  |
| Global normalization: percentiles inside the region only | `normUseMask` | `false` |  | `true`, `false` |  |

## Positivity

Set with the **Advanced…** button of the detection window, in Positive Cell Detection and In Vivo Ki67/EdU. Saved in `positivity` (one setting for every scored channel).

| Setting | Key | Default | Unit | Allowed values | Notes |
|---|---|---|---|---|---|
| Score positivity on the | `compartment` | `Nucleus` |  | `Nucleus`, `Cell`, `Cytoplasm` |  |
| Intensity statistic | `statistic` | `Mean` |  | `Mean`, `Max` |  |

## Colony

Set with the **Advanced…** button of the colony tracking window. Saved in `colony`, beside the colony window's own settings.

| Setting | Key | Default | Unit | Allowed values | Notes |
|---|---|---|---|---|---|
| Auto colony gap: x median nearest-neighbour distance | `epsFactor` | `2.5` |  | number, 0.1 to 100 |  |
| Auto colony gap: at least | `epsMinUm` | `20` | µm | number, 0 to 100000 |  |
| Auto movement limit: x colony gap | `linkFactor` | `4` |  | number, 0.1 to 1000 |  |
| Auto movement limit: at least | `linkMinUm` | `400` | µm | number, 0 to 1000000 |  |
| Drift search: bin size at least (bin = colony gap) | `driftBinMinUm` | `50` | µm | number, 0.1 to 100000 |  |
| Drift search: range x colony gap | `driftRangeFactor` | `5` |  | number, 0.1 to 1000 |  |
| Drift search: range at least | `driftRangeMinUm` | `1000` | µm | number, 0 to 1000000 |  |
| Merge/split overlap tolerance: x colony gap | `overlapFactor` | `2` |  | number, 0 to 100 |  |
| Tracking outputs (v2: link confidence, drift, lineage; methods below) | `trackMethod` | `legacy` |  | `legacy`, `v2` | set in the colony window itself |
| Also write colonyMembers (one row per nucleus: its clone and position) | `exportMembers` | `false` |  | `true`, `false` |  |
| Time-lapse of each series (when QC images are on): AVI video + strip of the days | `video` | `avi` |  | `avi`, `none` |  |
| Time-lapse frame size, long side (0 = automatic: 1000 px, 600 px above 48 series) | `videoPx` | `0` | px | whole number, 0 to 2048 |  |
| Time-lapse: time each day is shown (the last one 3x as long) | `videoDelayMs` | `800` | ms | whole number, 50 to 10000 |  |
| Plate views of the colonies (overview of series x days, plate layout, plate video) | `plateMontage` | `on` |  | `on`, `off` | set in the colony window itself |
| Drift correction method (experimental except legacy) | `regMethod` | `legacy` |  | `legacy`, `votes`, `occupancy`, `occupancyRot`, `thumbnail`, `thumbnailRot` |  |
| Auto colony gap from (experimental except legacy) | `epsMode` | `legacy` |  | `legacy`, `series`, `seriesClamped`, `nucleus` |  |
| Auto colony gap (nucleus): x median nucleus diameter | `epsNucleusK` | `2.5` |  | number, 0.5 to 20 |  |
| Clustering (experimental except singleLinkage) | `clusterMode` | `singleLinkage` |  | `singleLinkage`, `dbscan`, `dbscanCellX`, `lineageSplit` |  |
| Clustering dbscan: neighbours within the gap for a core cell (itself included; at most the colony size) | `minPts` | `3` |  | whole number, 2 to 50 |  |
| Clustering dbscan / dbscanCellX: cells with no core cell near | `noisePolicy` | `attach` |  | `attach`, `singleton` |  |
| Clustering dbscanCellX: grid square side for the cell density (0 = the series' median nucleus diameter) | `cellxGridUm` | `20` | µm | number, 0 to 1000 |  |
| Clustering dbscanCellX: minPts curve (code = the authors' program, paper = the paper's Eq. 2) | `cellxNmin` | `code` |  | `code`, `paper` |  |
| Edge / centre label per nucleus in colonyMembers (written when on) | `edgeLabels` | `off` |  | `off`, `on` |  |
| Edge labels: a gap of at least this angle among a cell's neighbours makes it an edge cell | `edgeAngleDeg` | `140` | deg | number, 60 to 300 |  |
| Matching between time points (experimental except legacy) | `matchMethod` | `legacy` |  | `legacy`, `hungarian`, `hungarianOverlap`, `hungarianGap` |  |
| Matching (not legacy): cell migration per day | `migUmPerDay` | `50` | µm | number, 0 to 10000 |  |
| Matching hungarianGap: time points a clone may be missed | `maxGap` | `1` |  | whole number, 0 to 5 |  |
| Matching with overlap: weight of distance in the cost (the rest: footprint overlap) | `matchDistWeight` | `0.5` |  | number, 0 to 1 |  |
| One time course (series) per | `seriesBy` | `auto` |  | `auto`, `plateWell`, `well` |  |
| Founders and fold change counted at | `baseline` | `first` |  | `first`, `day` | set in the colony window itself |
| Baseline day (with baseline = day) | `baselineDay` | `0` |  | number, -10000 to 100000 | set in the colony window itself |
| Days from (name = the file name; acquisition = the time stored in the image file) | `daySource` | `name` |  | `name`, `acquisition` |  |
| Cells for a clone to count as a 'large colony' | `largeCells` | `100` |  | whole number, 2 to 1000000 | set in the colony window itself |
| Nucleus cache for adding time points later (on = reuse unchanged images) | `cache` | `off` |  | `off`, `on` |  |
| Colony QC images: long side at most (0 = full resolution) | `qcMaxPx` | `0` | px | whole number, 0 to 100000 |  |
| Clone ID labels in the colony QC images and videos | `qcLabels` | `ids` |  | `ids`, `none` | set in the colony window itself |
| Colony QC labels: text size (full-resolution px; 0 = automatic) | `qcLabelSize` | `0` | px | whole number, 0 to 2000 |  |
| Colony QC labels: smallest colony labelled (cells; 0 = the colony size) | `qcLabelMinCells` | `0` |  | whole number, 0 to 1000000 |  |

## Plate

Set with the **Advanced…** button of the plate options window. Saved in the top level of the configuration.

| Setting | Key | Default | Unit | Allowed values | Notes |
|---|---|---|---|---|---|
| Well circle diameter (% of the shorter image side) | `wellCirclePct` | `98` | % | number, 50 to 100 |  |

## Plate layout

Set with the plate options window itself (*Plate format* and *Analysis region*). Saved in the top level of the configuration.

| Setting | Key | Default | Unit | Allowed values | Notes |
|---|---|---|---|---|---|
| Plate format (wells) | `plateFormat` | `Auto` |  | `Auto`, `6`, `12`, `24`, `48`, `96`, `384`, `1536` |  |
| Analysis region in each well image | `wellShape` | `none` |  | `none`, `round`, `square` |  |

## Image

Set with a configuration file only (no window shows it in this version). Saved in the top level of the configuration.

| Setting | Key | Default | Unit | Allowed values | Notes |
|---|---|---|---|---|---|
| Pixel size of images whose files state none (0 = none) | `pixelSizeOverrideUm` | `0` | µm | number, 0 to 1000 |  |

## Image QC

Set with the **Advanced…** button of the first setup window. Saved in `imageQCRules`.

| Setting | Key | Default | Unit | Allowed values | Notes |
|---|---|---|---|---|---|
| Focus: warn at z >= | `zWarn` | `3` |  | number, 0 to 100 |  |
| Focus: fail at z >= | `zFail` | `5` |  | number, 0 to 100 |  |
| Saturation: warn at (% of nucleus pixels) | `satWarnPct` | `1` | % | number, 0 to 100 |  |
| Saturation: fail at (% of nucleus pixels) | `satFailPct` | `5` | % | number, 0 to 100 |  |
| Focus: judge plates of at least (images) | `minImages` | `5` |  | whole number, 2 to 100000 |  |

<!-- END GENERATED -->

## What the less obvious settings do

**Watershed.** *Requested pixel size*: 0 uses full resolution; larger values downsample for faster, coarser results.
*Median filter radius*: an extra smoothing step (0 is off). *Background by opening by reconstruction*: uses the
QuPath default background. *Split merged nuclei by shape*: separates touching nuclei. *Include the nucleus in each
cell*: includes the nucleus in cell measurements. Brightfield settings apply only to RGB brightfield images:
*Brightfield detection image* and *Brightfield max background (optical density)*.

**StarDist.** *Tile size*: large images use tiles (0 is QuPath's 1024 px). *Tile padding*: tile overlap. *Constrain
cell expansion*: limits a cell to a multiple of its nucleus size. *Keep nuclei inside the analysis region*: drops
nuclei with centres outside the region. *Global normalization: percentiles inside the region only*: uses only the
analysis region for normalisation percentiles.

**Positivity.** Which measurement decides positivity: the marker's *Mean* or *Max* intensity in the *Nucleus*, the
whole *Cell* or the *Cytoplasm* (cell minus nucleus). Cell and cytoplasm need a cell expansion above 0.

**Colony.** The methods themselves, and their limits, are explained in
[Analysis modes](analysis-modes.md#longitudinal-colony-tracking).

- *Automatic values*: when the colony window gap (eps) or maximum movement is 0, the gap is a multiple of the median
  distance between neighbouring nuclei (with a floor). The movement limit, drift search, and merge/split tolerance
  are multiples of the gap (with a floor).
- *Tracking outputs* (`trackMethod`): a configuration without this key runs `legacy`; the colony window starts new
  setups at `v2`. `legacy` (default) writes earlier version tables. `v2` adds link confidence, drift, lineage,
  Plate, Field, baseline, fold change, acquisition time, and 24 colony colours
  ([Outputs](outputs.md#colony-tracking-files)). It does not change how clones are tracked; method settings also
  give v2 outputs.
- *Founders and fold change counted at* (`baseline`, `baselineDay`): `first` (default) uses each series' first day;
  `day` uses `baselineDay` for the whole run. Series without an image on that day get blank founder and fold values
  ([Analysis modes](analysis-modes.md#baseline-and-fold-change)). `day` gives the v2 outputs.
- *Days from* (`daySource`): `name` (default) uses the day in the file name; `acquisition` uses days elapsed since
  the series' day-0 image from acquisition times. Gives the v2 outputs.
- *Also write colonyMembers* (`exportMembers`, default off): writes a file with one row per nucleus, its clone, and
  its position.
- *Time-lapse of each series* (`video`, default `avi`): writes a video and a strip of the days per time course in
  its QC folder ([QC images](qc-images.md#colony-time-lapse)) if QC images are on; `none` writes neither.
  *Time-lapse frame size* (`videoPx`): the long side of a frame in px (1 to 199 count as 200); 0 (default) means
  1000 px, or 600 px above 48 series. *Time-lapse: time each day is shown* (`videoDelayMs`, default 800 ms): the
  last day stays three times as long.
- *Drift correction method* (`regMethod`): `legacy` (default) compares each time point to the previous one. Other
  experimental options include: `votes` uses the shift most colonies agree on; `occupancy` aligns maps of nucleus
  positions; `thumbnail` aligns small pictures of the nuclear channel; and `Rot` variants look for turns up to 3°.
  These report movement and confidence per time point (high, medium, low, none) in the colony summary. A confidence
  of `none` treats the plate as unmoved since the previous point with a wider limit.
- *Auto colony gap from* (`epsMode`): `legacy` (default) uses one gap for the whole run from the busiest image,
  meaning adding wells can change a well's results. Experimental options provide per-series gaps: `series` uses the
  busiest image of that series; `seriesClamped` uses the busiest image but holds the gap between half and twice the
  median gap of the same plate; `nucleus` uses the median nucleus size of the series (*x median nucleus diameter*,
  default 2.5). These add an `Eps_um` column to the colony summary, and a well run alone will match the results of
  the whole plate.
- *Clustering* (`clusterMode`): `singleLinkage` (default) groups cells within the gap into one clone. Experimental
  options include `dbscan`, which links cells with at least `minPts` (default 3, at most the colony size; a larger
  value stops the run before any image is opened) within the gap. If a cell is next to such a group, it joins the
  nearest one. Other cells (`noise`) join the nearest clone within the gap if `noisePolicy` is `attach` (default),
  or become individual clones if `singleton`. Every nucleus must belong to exactly one clone; the program stops with
  an error otherwise. `dbscanCellX`: similar to `dbscan`, but gap and `minPts` depend on cell density from a grid
  with a `grid square side` (default 20 µm; 0 = median nucleus diameter) as in DBSCAN-CellX (Küchenhoff et al. 2023;
  see [Citing](citing.md)). Density is measured once per series on the busiest image. This gap only affects
  grouping; movement and drift limits follow the colony gap. This requires a pixel size; otherwise, the program uses
  `singleLinkage` and issues a warning. *minPts curve*: `code` (default) follows the authors' program; `paper`
  follows the paper's Eq. 2. `lineageSplit`: groups as `singleLinkage`, then splits clones containing two or more
  colonies of different origins from the previous time point. Each cell joins the nearest colony. This is an
  estimate: parts are marked `Touching` in the tracks table with a `touching` event.
- *Edge / centre label per nucleus* (`edgeLabels`, off by default): adds `EdgeClass` and `EdgeDegree` to the
  `colonyMembers` file (and writes that file). A nucleus is on the edge if its neighbours in the clone within the
  gap leave a gap of at least `edgeAngleDeg` (default 140°) around it. This does not change clones or counts. See
  [Outputs](outputs.md).
- *Matching between time points* (`matchMethod`): `legacy` (default) assigns the nearest clone from the previous
  time point within the movement limit. Experimental options: `hungarian` uses the Hungarian method to minimise
  total distance; its movement limit grows with days between points (`cell migration per day` default 50 µm), colony
  size, and drift confidence. `hungarianOverlap` weighs the earlier footprint coverage (`weight of distance in the
  cost` default 0.5). `hungarianGap` allows a missed colony to keep its ID if found within `time points a clone may
  be missed` (default 1; `track-gap` event) and ensures the largest colony keeps its ID during merges. For single
  cells and clones below colony size, IDs end with `untracked-single` if links are unclear, counted apart from lost
  founders.
- *One time course (series) per* (`seriesBy`): `auto` tracks each well and field of each plate separately. It treats
  plate names that share wells but never image the same well on the same day as one plate renamed between sessions
  (with a warning), such as `Exp3` with `Exp3_top` and `Exp3_bottom`. `plateWell` functions similarly without the
  renaming rule or the stop for plate names that differ only by a number after a `d`. `well` groups by row and
  column only; use this for one plate with one field per well. See [Analysis
  modes](analysis-modes.md#longitudinal-colony-tracking) for methods and limits.

**Plate.** The size of the round or square analysis region, as a percentage of the shorter image side.

**Plate layout.** Set *Plate format* to `Auto` or a number of wells ([Plates](plates.md#plate-format)). Choose
`none`, `round`, or `square` for *Analysis region* ([Plates](plates.md#analysis-region)). If `wellShape` is missing,
the configuration file reads `wellCircle` (`true` = round).

**Image.** *Pixel size of images whose files state none*: gives every image without a pixel size (and, under a
naming preset, every TIFF with default resolution tags) this pixel size in µm; 0 leaves them without one.

**Image QC.** The warn and fail levels of the focus z score and of the saturated share of nucleus pixels, and the
smallest plate whose focus is judged ([Image QC](image-qc.md)).
