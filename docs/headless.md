# Running without the setup windows

For scheduled jobs, scripts, or analysing many folders the same way, HTQP can run from a saved configuration
without any window. Set it up once in the windows, keep the run's `analysisConfig_<date_time>.json`, then start
later runs with that file and an image folder.

## Environment variables

Each variable answers one setup question. Unset variables cause no changes. Variables start with `HTQP_`. The older
names starting with `HT_` (`HT_CONFIG`, ...) are still read; if both names of one variable are set to different
values, the run is refused.

| Variable | Value | Replaces |
|---|---|---|
| `HTQP_CONFIG` | Full path of an `analysisConfig_*.json` | All setup windows, as if *Load my saved settings* had been ticked and that file chosen |
| `HTQP_IMAGE_DIR` | Full path of the image folder | The folder prompt |
| `HTQP_OUT_DIR` | Full path of a folder | The results folder location (default is inside the image folder); the results folder name remains unchanged |
| `HTQP_ON_EXISTING` | `new` | The prompt about existing results: always creates a new `allChResults_<date_time>` folder |
| `HTQP_QC_MEMORY_MB` | A whole number of MB, at least 64 | Memory for drawing QC images (default is a quarter of QuPath's memory, minimum 512 MB) |
| `HTQP_STARDIST_JAR` | Full path of the StarDist extension `.jar` | The location for the StarDist extension if QuPath has not loaded it |

Rules:

- Use **absolute** paths like `D:\data\plate1`. The program resolves relative paths from the starting folder, so use
  absolute paths to ensure accuracy. One pair of surrounding double quotes is removed; for example, `set
  HTQP_CONFIG="D:\a b\cfg.json"` works.
- When you set **both** `HTQP_CONFIG` and `HTQP_IMAGE_DIR`, the program runs in **unattended** mode. In this mode,
  no window opens, errors appear in the console and log, preview mode is skipped, and `copyDir` configurations do
  not create a copy.
- The program checks the configuration before analysis and stops with a reason if it finds missing files, keys, or
  out-of-range values.

## Starting the program for a scripted run

The program passes the variables on **only** when started with `--run`. A click on **Run Analysis** ignores them
(and says which it ignored), so a variable left set by accident can never make the setup windows disappear.

| Option | Effect |
|---|---|
| `--run` | Start the analysis immediately, without waiting for the button |
| `--exit-when-done` | Close the program window when that run ends, after writing its log to `%LOCALAPPDATA%\HTQP\lastrun.log` |
| `--about` | Show only the About window (version, licence, notices, citation, repository) and exit when it is closed |

Example in PowerShell:

```powershell
$env:HTQP_CONFIG      = "D:\analysis\analysisConfig_20270115_143002.json"
$env:HTQP_IMAGE_DIR   = "D:\data\Plate2"
$env:HTQP_OUT_DIR     = "D:\results"
$env:HTQP_ON_EXISTING = "new"
Start-Process -FilePath "D:\tools\HTQP_v1.0.0.exe" -ArgumentList "--run", "--exit-when-done" -Wait
Get-Content "$env:LOCALAPPDATA\HTQP\lastrun.log" -Tail 20
```

Check the end of `lastrun.log` for the outcome: *Finished.*, *Cancelled.*, or *Something went wrong (exit code N)*
with the error above it. The results folder log contains details. The program's own exit code is 1 only if it
refuses to start; it does not report the analysis outcome.

## Configuration file

HTQP writes an `analysisConfig_<date_time>.json` file for every run. It ignores unknown keys. If you use a
configuration from a newer version, the log shows a warning.

**Required**: `imageType`, `analysis` and `params`.

| Key | Values | Meaning |
|---|---|---|
| `configVersion` | `4` | The configuration format, written by every run (absent = 1). An older HTQP warns about colony settings it does not know instead of ignoring them. |
| `imageType` | `"RGB (3-channel)"`, `"Fluorescence (multi-channel)"` | Image type |
| `analysis` | `"Cell Detection"`, `"Positive Cell Detection"`, `"In Vivo Ki67/EdU"`, `"Longitudinal Colony Tracking"` | Analysis |
| `engine` | `"Watershed (built-in)"`, `"StarDist nuclei (extension)"`, `"Import label masks (...)"` | Engine; the program reads the first words |
| `naming` | see [File naming](file-naming.md#in-a-configuration-file) | How file names give plate positions; if absent, the program uses EVOS names only |
| `useNames`, `channelNames` | `true`/`false`; list of names, one per channel (`""` for unused) | Custom channel names |
| `channelRoleNames` | list of the images' channel names | The channels by name ([below](#channels-by-name)) |
| `rgbChannels` | list of `"Red"`, `"Green"`, `"Blue"` | RGB Cell Detection channels; colony tracking: the one nucleus channel |
| `fluoChannels` | list of channel numbers; `[]` = all | Fluorescence Cell Detection channels; colony tracking: the one nucleus channel |
| `rgbDetect` | `"Blue"`, `"Red"`, `"Green"` | RGB Positive Cell Detection: channel the nuclei are found on |
| `rgbPosChannels` | list of colours | RGB Positive Cell Detection: channels scored |
| `nuclearPosition` | `"First channel"`, `"Last channel"` | Fluorescence Positive Cell Detection: the nuclear stain |
| `inVivo` | `{"det": 1, "sub": 2, "ki": 3, "edu": 4}` | In Vivo channel roles (channel numbers) |
| `posLevels` | `1`, `2`, `3` | Marker intensity levels |
| `combo` | `{"a": "Red", "b": "Green"}` or `{"a": 2, "b": 3}` | Two-marker combinations (absent = off) |
| `params` | object, below | Detection settings and thresholds |
| `stardist` | object, below | StarDist settings |
| `labels` | `{"dir": "D:\\masks"}` | Imported label masks: the mask folder (empty = `labels` in the image folder) |
| `colony` | object, below | Colony tracking settings |
| `positivity`, `imageQCRules`, `wellCirclePct`, `plateFormat`, `wellShape`, `pixelSizeOverrideUm` | | [Advanced settings](advanced-settings.md) |
| `perCell`, `fcs` | `true`/`false` | Per-cell text and FCS export (the window sets both together) |
| `exportLabels` | `true`/`false` | Export nucleus label masks |
| `saveQC`, `qcAdvanced` | `true`/`false` | QC images: Simple on or off; Advanced too |
| `imageQC` | `true`/`false` | Image QC (absent = on) |
| `previewMode` | `true`/`false` | Preview mode (skipped when unattended) |
| `copyElsewhere`, `copyDir` | `true`/`false`; a folder | Copy the main results to a second folder |
| `wellCircle` | `true`/`false` | Round analysis region (older key; `wellShape` wins when present) |
| `edgeCorrect`, `edgeAxis`, `edgeMul`, `edgeAdd` | `true`/`false`; `"Column (replicates down rows)"` or `"Row (replicates across columns)"` | Edge correction and the condition axis |
| `conditions` | `{"axis": "col", "labels": {"2": "vehicle", "3": "dose 1"}, "control": "2"}` | Condition names and control, by column number (or row letter with `"axis": "row"`) |
| `derived` | `{"total": "<channel name>", "diff": true, "pct": true, "allPairs": false}` | Calculated measures |
| `scriptId`, `scriptVersion`, `scriptRelease`, `loadedFrom` | | Written for the record; not read |

**`params`** holds the watershed settings and the thresholds:

| Key | Meaning |
|---|---|
| `shared` | One watershed settings map for all channels in Positive Cell Detection and In Vivo. |
| `rgb` | `{"Red": {...}, ...}`: one map per RGB channel in Cell Detection and colony tracking. |
| `fluo` | `{"1": {...}, ...}`: one map per fluorescence channel in Cell Detection and colony tracking. |
| `thrBlue` | RGB Positive Cell Detection nucleus detection threshold (watershed). |
| `thrRed`, `thrGreen`, `thrBluePos` | RGB Positive Cell Detection positivity thresholds for scored channels. A configuration that scores Blue without `thrBluePos` scores Blue at `thrBlue`, and the log says so. |
| `thresholds` | `{"1": 300, "2": 500}`: fluorescence Positive Cell Detection thresholds, one per channel. |
| `thrDet`, `thrSub`, `thrKi`, `thrEdu` | In Vivo thresholds for detection, subset gate, Ki67, and EdU. |
| `thrExtra` | Thresholds for 2+ and 3+ levels: `{"thrRed": [20, 40]}` (RGB; Blue uses `thrBluePos`), `{"2": [800, 1600]}` (fluorescence), or `{"thrKi": [...]}` (In Vivo). Provide exactly one ascending value per level above 1+. Otherwise, the program sorts and cuts the list, logs a warning, and shows the ladder in Run info (*Threshold ladder used*). |

A watershed settings map: `bgRadius`, `sigma`, `minArea`, `maxArea`, `expansion` (µm, µm², see
[Detection engines](detection-engines.md#watershed)), `threshold` (per-channel maps), `pixelSize`, and the
[Advanced](advanced-settings.md#watershed) keys.

**`stardist`**: `probability`, `globalNorm`, `normLow`, `normHigh`, `maxDim`, `pixelSize`, `expansion`,
`modelPath` (the model file), and the [Advanced](advanced-settings.md#stardist) keys.

**`colony`**: Use `epsUm` for the colony gap (0 is automatic), `growCells` for the cells that make a colony,
`maxLinkUm` for maximum movement (0 is automatic), and `enableReg` for drift correction. Set `trackMethod` (the
outputs) to `"legacy"` (default) or `"v2"`; if absent, the program runs `legacy`. Other colony keys and their
defaults are in [Advanced](advanced-settings.md#colony).

### Channels by name

HTQP prevents scoring the wrong stain by matching channels to their roles. When the images name their channels
(e.g., `DAPI`, `GFP`, `Cy5`), the program saves these as `channelRoleNames`. If you apply a configuration to images
with the same channels in a different order, the program reorders the numbers and lists the moves in Run info. If a
single image has the same channels in another order, that image is SKIPPED with the reason. Generic names like
`Channel 1`, `C2`, file names, or `c:1/4 - <title>` are ignored; the program then uses channels by number.
