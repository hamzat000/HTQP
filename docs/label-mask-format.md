# Label-mask format (version 1)

This is the file format HTQP reads with the **Import label masks** engine and writes with **Export nucleus label
masks**. Any program that writes it can supply the nuclei for an HTQP analysis; any program that reads label images
can use HTQP's exported nuclei.

A *label image* (label mask) is an image of whole numbers the size of the original image: 0 is background, and all
pixels of one nucleus carry the same number (1, 2, 3, ...).

## Files

For a source image whose *stem* is `<stem>`, two files in the same folder:

| File | Content |
|---|---|
| `<stem>_labels.tif` | The label image (below) |
| `<stem>_labels.json` | The manifest: what made the mask, from which file and channel (below). HTQP refuses a mask without one. |

**The stem** is the image's file name without `.ome.tif` or `.ome.tiff` (any case) when it ends that way, and
otherwise without its last extension:

| Image file | Stem | Mask |
|---|---|---|
| `Plate1_B03_s1.tif` | `Plate1_B03_s1` | `Plate1_B03_s1_labels.tif` |
| `Plate1_B03_s1.ome.tif` | `Plate1_B03_s1` | `Plate1_B03_s1_labels.tif` |
| `scan.czi` | `scan` | `scan_labels.tif` |

Two further parts may come before `_labels.tif`:

- `_scene<N>` for scene N in multi-image files like `.lif` or multi-series OME-TIFF (e.g.,
  `scan_scene2_labels.tif`). A scene only uses its own named mask because every scene shares one file and one
  fingerprint.
- `_<channel>` for a mask of one channel (as HTQP's Cell Detection export writes them), by channel name or number
  (e.g., `Plate1_B03_s1_Blue_labels.tif`, `Plate1_B03_s1_ch2_labels.tif`).

## The label image

- The label image must have one plane, the same dimensions, and the same pixel grid as the source image without
  resampling. Map results back to source pixels if segmenting at another scale.
- Use 0 for background and 1 to N for nuclei. Assign one number per nucleus; consecutive numbers are recommended.
- Use unsigned 16-bit integers for up to 65,535 nuclei. Use unsigned 32-bit integers for more nuclei and check the
  counts on one such image before relying on it.
- Use TIFF with uncompressed or Deflate (zlib) compression.
- A mask with no nuclei is valid (an empty well).
- HTQP's export, and its reading of masks, use this rule: a pixel belongs to a nucleus if its **centre** lies inside
  the outline. If outlines overlap, the later nucleus wins.
- Segment the **nucleus channel**. Masks from a marker channel find mainly marker-bright nuclei and overstate the
  positive fraction.

## The manifest

A JSON (JavaScript Object Notation) file. Fields:

| Field | Required | Meaning | Checked by HTQP |
|---|---|---|---|
| `contract_version` | yes | `1` (this version of the format) | A higher or unreadable value is refused; a missing field is read as 1 |
| `engine` | yes | Method name used for the mask, e.g. `cellpose` or `manual` | Recorded in Run info |
| `engine_version` | yes | Software versions, e.g. `cellpose 4.0.6; torch 2.5.1` | Recorded |
| `params` | yes | All used parameters including defaults (an object; may hold `model`) | Recorded (`params.model` is shown in Run info) |
| `source_image` | yes | File path of the segmented image | Used to find per-channel masks |
| `source_sha256` | yes | SHA-256 of the image file (lower-case hex) | Must equal the image's; `-` skips the check |
| `um_per_px` | yes | Pixel size in µm; `null` if no pixel size exists | No |
| `shape` | yes | `[height, width]` of the label image | Must equal the image's |
| `n_labels` | yes | Total nuclei count | No |
| `dtype` | yes | `uint16` or `uint32` (`rgb24` in HTQP exports above 65,535 nuclei) | No |
| `created` | yes | ISO 8601 date and time (`YYYY-MM-DDThh:mm:ss`) | No |
| `channel` | on multi-channel images | Segmented channel name | Must match the channel detected on, when `channel_index` is absent |
| `channel_index` | on multi-channel images | The same channel, numbered from 0 | Must match the channel detected on |
| `encoding` | no | `plain` (default) or `rgb24` | Only `plain` is imported |

For multi-channel images, HTQP refuses masks without a `channel_index` or `channel` in the manifest. It cannot
confirm the nucleus channel without these. Use `channel_index` because HTQP renames channels before detection.

`rgb24` is how HTQP's export stores more than 65,535 nuclei: each label is packed into a 24-bit RGB pixel,
label = R × 65536 + G × 256 + B. Such exports are for other software; HTQP does not import them.

Example manifest (made-up values):

```json
{
  "contract_version": 1,
  "engine": "my-segmenter",
  "engine_version": "my-segmenter 1.2.0",
  "params": {"model": "nuclei-v2", "diameter_um": 8.0},
  "source_image": "D:\\data\\Plate1\\Plate1_B03_s1.tif",
  "source_sha256": "<64 hexadecimal characters>",
  "um_per_px": 0.65,
  "shape": [2048, 2048],
  "n_labels": 1530,
  "dtype": "uint16",
  "created": "YYYY-MM-DDThh:mm:ss",
  "channel": "DAPI",
  "channel_index": 0
}
```

## Writing masks from Python

A minimal writer with NumPy and tifffile; `labels` is a 2-D integer array from your segmentation:

```python
import hashlib, json, datetime
import numpy as np, tifffile

def write_mask(labels, image_path, out_stem, channel, channel_index, um_per_px, engine, engine_version, params):
    lab = np.asarray(labels)
    n = int(lab.max())
    lab = lab.astype(np.uint16 if n <= 65535 else np.uint32)
    tifffile.imwrite(out_stem + "_labels.tif", lab, compression="zlib")
    sha = hashlib.sha256(open(image_path, "rb").read()).hexdigest()
    manifest = {"contract_version": 1, "engine": engine, "engine_version": engine_version, "params": params,
                "source_image": image_path, "source_sha256": sha, "um_per_px": um_per_px,
                "shape": list(lab.shape), "n_labels": int(len(np.unique(lab)) - (1 if 0 in lab else 0)),
                "dtype": str(lab.dtype), "created": datetime.datetime.now().isoformat(timespec="seconds"),
                "channel": channel, "channel_index": channel_index}
    with open(out_stem + "_labels.json", "w", encoding="utf-8") as f:
        json.dump(manifest, f, indent=2)
```

`out_stem` is the mask folder plus the image's stem, for example `D:\data\Plate1\labels\Plate1_B03_s1`.

## Where HTQP looks

The *Import label masks* engine looks in `<mask folder>\<the image's sub-folder>\` first, then in `<mask folder>\`.
In each it takes the first of:

1. `<stem>_<channel>_labels.tif` or `<stem>_ch<N>_labels.tif` for the channel being detected on, only if the
   manifest `source_image` names this file.
2. `<stem>_labels.tif`.
3. `<file name without its last extension>_labels.tif` (or `<name>.ome_labels.tif` for OME-TIFF), excluding scenes.

The mask folder defaults to `labels` inside the image folder.

## HTQP's export

*Export nucleus label masks* saves `labelMasks\<image sub-folder>\<stem>[_scene<N>][_<channel>]_labels.tif` and a
manifest to the results folder. The masks are 16-bit and Deflate-compressed (24-bit packed RGB with `"encoding":
"rgb24"` above 65,535 nuclei). The manifest includes `engine` (`htqp-watershed` or `htqp-stardist`),
`engine_version` (HTQP version and release, and the QuPath version that ran), and `params` (detection settings).
Masks with up to 65,535 nuclei import again unchanged.

## Version policy

The `contract_version` changes only when a field changes meaning or a required field is added; a new optional
field does not change it. A reader refuses a version newer than it knows rather than guessing what it means.
