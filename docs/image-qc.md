# Image QC

Image QC checks every image for focus and saturation. This differs from [Plate QC](plates.md#plate-qc), which
compares well **numbers** against replicates. The *Check each image's focus and saturation* option is on by default
and adds about 1-2 s per large stitched image.

## What is measured

Image QC measures the nucleus channel using 512 × 512 pixel tiles within the [analysis
region](plates.md#analysis-region). With a round or square region, it leaves out tiles near the edge, which straddle
the well wall.

The program uses the Otsu threshold (Otsu 1979) to separate nuclei from the background. A tile counts as holding
nuclei only when the two clearly differ, so an empty tile reads as empty.

- **Focus**: the *blur effect* from Crete-Roffet et al. (2007), as in scikit-image. It compares tiles to
  further-blurred copies; 0 is sharp and 1 is fully blurred. The value is the median of tiles containing nuclei.
- **Saturation**: the proportion of nucleus pixels at the camera maximum: 255 for 8-bit images, and for 16-bit
  images whichever of 4095, 65520 or 65535 the image reaches.

**Brightfield images** (H&E, H-DAB, or transmitted-light RGB) are measured inverted to treat nuclei as the
foreground. "Saturated" then means nucleus pixels clipped at black. The Image QC channel shows `<channel>
(inverted)`.

## Verdicts

| Check | WARN | FAIL | Compared with |
|---|---|---|---|
| Focus | z ≥ 3 | z ≥ 5 | the other images of the same plate |
| Saturation | ≥ 1% of nucleus pixels | ≥ 5% of nucleus pixels | fixed limits |

**Focus is relative.** Blur has no absolute scale because it varies with pixel size, stain, and cell density. The
program compares each image to its plate using a one-sided robust z score: z = (blur − plate median) / (1.4826 ×
median absolute deviation). Only images blurrier than their plate are flagged. Plates require at least 5 images;
otherwise, the result is "focus not compared". Unplaced images are judged as one group.

**Saturation is absolute.** A saturated pixel has lost its true intensity, so intensities and intensity-based calls
in those nuclei are clipped. Counts are not affected by saturation; intensity measurements are.

An image with no nuclei in the analysed region gets "no nuclei found in the analysed region: nothing to judge".

All four limits and the minimum number of images can be changed under the first window's
[Advanced](advanced-settings.md#image-qc) button.

## Where the results are

- `imageQC_<date_time>.csv` in the results folder, one row per image ([columns](outputs.md#image-qc-file));
- the **Image QC** sheet of the plate workbook (and of the colony workbook), with the same rows.

## What it cannot see

- HTQP does not flag plates that are out of focus **everywhere**, because every image is compared with that plate.
- Dense wells appear slightly blurrier than sparse ones; check the image before acting on a focus flag for dense
  wells.
- Image QC only reports results; it never removes or changes them.
