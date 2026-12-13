# Citing HTQP

If HTQP helped your work, please cite the version you used and the software it builds on. The program's **About**
window has a **Copy citation** button; the repository has a `CITATION.cff` file, which GitHub shows as *Cite this
repository*.

## HTQP

> Hamza T. HTQP: High-Throughput, QuPath-based image analysis, version 1.0.0. Zenodo; 2026. https://doi.org/10.5281/zenodo.25105291

The release you used is recorded in every output (the *Release* row; [Outputs](outputs.md#provenance)), so you can
always find which version made a result.

## QuPath

HTQP runs inside QuPath, which does the image reading and much of the detection and measurement:

> Bankhead P, Loughrey MB, Fernandez JA, Dombrowski Y, McArt DG, Dunne PD, McQuaid S, Gray RT, Murray LJ, Coleman
> HG, James JA, Salto-Tellez M, Hamilton PW. QuPath: Open source software for digital pathology image analysis.
> Scientific Reports. 2017;7:16878. https://doi.org/10.1038/s41598-017-17204-5

HTQP is an independent project and is not affiliated with or endorsed by the QuPath developers.

## If you used the StarDist engine

> Schmidt U, Weigert M, Broaddus C, Myers G. Cell detection with star-convex polygons. Medical Image Computing and
> Computer Assisted Intervention (MICCAI 2018). Springer; 2018. p. 265-273.
> https://doi.org/10.1007/978-3-030-00934-2_30

The bundled model was trained on data from the 2018 Data Science Bowl (BBBC038v1):

> Caicedo JC, Goodman A, Karhohs KW, Cimini BA, Ackerman J, Haghighi M, Heng C, Becker T, Doan M, McQuin C,
> Rohban M, Singh S, Carpenter AE. Nucleus segmentation across imaging experiments: the 2018 Data Science Bowl.
> Nature Methods. 2019;16:1247-1253. https://doi.org/10.1038/s41592-019-0612-7

If you imported label masks, cite the software that made them.

## Methods, when you describe them

| Feature | Reference |
|---|---|
| Image QC focus (blur effect) | Crete-Roffet F, Dolmiere T, Ladret P, Nicolas M. The blur effect: perception and estimation with a new no-reference perceptual blur metric. Proc. SPIE 6492, Human Vision and Electronic Imaging XII. 2007;64920I. https://doi.org/10.1117/12.702790 |
| Image QC nucleus pixels (Otsu threshold) | Otsu N. A threshold selection method from gray-level histograms. IEEE Trans. Systems, Man, and Cybernetics. 1979;9(1):62-66. https://doi.org/10.1109/TSMC.1979.4310076 |
| Plate QC outliers (ROUT, Q = 5%) | Motulsky HJ, Brown RE. Detecting outliers when fitting data with nonlinear regression - a new method based on robust nonlinear regression and the false discovery rate. BMC Bioinformatics. 2006;7:123. https://doi.org/10.1186/1471-2105-7-123 |
| Plate QC outliers (3 × IQR fences) | Tukey JW. Exploratory Data Analysis. Addison-Wesley; 1977. |
| Colony grouping (DBSCAN) | Ester M, Kriegel H-P, Sander J, Xu X. A density-based algorithm for discovering clusters in large spatial databases with noise. Proc. KDD-96. AAAI Press; 1996. p. 226-231. |
| Colony matching `hungarian` (experimental) | Kuhn HW. The Hungarian method for the assignment problem. Naval Research Logistics Quarterly. 1955;2:83-97. https://doi.org/10.1002/nav.3800020109 |
| Colony grouping `dbscanCellX` and edge labels (experimental) | Küchenhoff L, Lukas P, Metz-Zumaran C, Rothhaar P, Ruggieri A, Lohmann V, Höfer T, Stanifer ML, Boulant S, Talemi SR, Graw F. Extended methods for spatial cell classification with DBSCAN-CellX. Sci Rep. 2023;13:18868. https://doi.org/10.1038/s41598-023-45190-4 |

## Describing an HTQP analysis in a methods section

Run info (in the plate workbook) holds what a methods section needs: the analysis, engine, every detection
setting and threshold, the analysis region, edge correction and any Advanced setting changed from its default. A
template:

> Images were analysed with HTQP version 1.0.0 (Hamza T., 2026; https://doi.org/10.5281/zenodo.25105291) in QuPath <version used, e.g. 0.7.1>
> (Bankhead et al. 2017). Nuclei were detected with <the watershed cell detection / StarDist (Schmidt et al. 2018)>
> on the <channel> channel (<key settings from Run info>). A nucleus was called positive for <marker> when its
> mean nuclear intensity exceeded <threshold>.
