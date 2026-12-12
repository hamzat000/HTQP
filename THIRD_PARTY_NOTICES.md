# Third-party notices

`HTQP_v1.0.0.exe` is licensed under the MIT License (see `LICENSE`). The source code is not published. The
program includes two unchanged third-party files, one piece of ported code, and three numeric constants from other
projects. Notices for these follow. HTQP uses QuPath but does not carry it.

Contents:

1. StarDist QuPath extension (Apache License 2.0), bundled
2. StarDist model `dsb2018_heavy_augment.pb` (BSD 3-Clause License), bundled
3. Model training data (CC0)
4. scikit-image `blur_effect` (BSD 3-Clause License), ported
5. QuPath (GNU General Public License v3.0), not bundled
6. Published methods HTQP implements
7. DBSCAN-CellX minPts constants (MIT License)

## 1. StarDist extension for QuPath 0.6.0 (bundled)

- File: `qupath-extension-stardist-0.6.0.jar`, unchanged (SHA-256
  `8c8be80fc9169802a5ef58f7d73f8c0474f7dbbfd13709d24e18d3cc445ff73b`).
- Source: https://github.com/qupath/qupath-extension-stardist
- Licence: Apache License, Version 2.0. The full text is from the `licenses/LICENSE` file inside the jar. No NOTICE
  file exists.
- HTQP copies the jar to the QuPath extensions folder during First-Time Setup without modification.

```text
                                 Apache License
                           Version 2.0, January 2004
                        http://www.apache.org/licenses/

   TERMS AND CONDITIONS FOR USE, REPRODUCTION, AND DISTRIBUTION

   1. Definitions.

      "License" shall mean the terms and conditions for use, reproduction,
      and distribution as defined by Sections 1 through 9 of this document.

      "Licensor" shall mean the copyright owner or entity authorized by
      the copyright owner that is granting the License.

      "Legal Entity" shall mean the union of the acting entity and all
      other entities that control, are controlled by, or are under common
      control with that entity. For the purposes of this definition,
      "control" means (i) the power, direct or indirect, to cause the
      direction or management of such entity, whether by contract or
      otherwise, or (ii) ownership of fifty percent (50%) or more of the
      outstanding shares, or (iii) beneficial ownership of such entity.

      "You" (or "Your") shall mean an individual or Legal Entity
      exercising permissions granted by this License.

      "Source" form shall mean the preferred form for making modifications,
      including but not limited to software source code, documentation
      source, and configuration files.

      "Object" form shall mean any form resulting from mechanical
      transformation or translation of a Source form, including but
      not limited to compiled object code, generated documentation,
      and conversions to other media types.

      "Work" shall mean the work of authorship, whether in Source or
      Object form, made available under the License, as indicated by a
      copyright notice that is included in or attached to the work
      (an example is provided in the Appendix below).

      "Derivative Works" shall mean any work, whether in Source or Object
      form, that is based on (or derived from) the Work and for which the
      editorial revisions, annotations, elaborations, or other modifications
      represent, as a whole, an original work of authorship. For the purposes
      of this License, Derivative Works shall not include works that remain
      separable from, or merely link (or bind by name) to the interfaces of,
      the Work and Derivative Works thereof.

      "Contribution" shall mean any work of authorship, including
      the original version of the Work and any modifications or additions
      to that Work or Derivative Works thereof, that is intentionally
      submitted to Licensor for inclusion in the Work by the copyright owner
      or by an individual or Legal Entity authorized to submit on behalf of
      the copyright owner. For the purposes of this definition, "submitted"
      means any form of electronic, verbal, or written communication sent
      to the Licensor or its representatives, including but not limited to
      communication on electronic mailing lists, source code control systems,
      and issue tracking systems that are managed by, or on behalf of, the
      Licensor for the purpose of discussing and improving the Work, but
      excluding communication that is conspicuously marked or otherwise
      designated in writing by the copyright owner as "Not a Contribution."

      "Contributor" shall mean Licensor and any individual or Legal Entity
      on behalf of whom a Contribution has been received by Licensor and
      subsequently incorporated within the Work.

   2. Grant of Copyright License. Subject to the terms and conditions of
      this License, each Contributor hereby grants to You a perpetual,
      worldwide, non-exclusive, no-charge, royalty-free, irrevocable
      copyright license to reproduce, prepare Derivative Works of,
      publicly display, publicly perform, sublicense, and distribute the
      Work and such Derivative Works in Source or Object form.

   3. Grant of Patent License. Subject to the terms and conditions of
      this License, each Contributor hereby grants to You a perpetual,
      worldwide, non-exclusive, no-charge, royalty-free, irrevocable
      (except as stated in this section) patent license to make, have made,
      use, offer to sell, sell, import, and otherwise transfer the Work,
      where such license applies only to those patent claims licensable
      by such Contributor that are necessarily infringed by their
      Contribution(s) alone or by combination of their Contribution(s)
      with the Work to which such Contribution(s) was submitted. If You
      institute patent litigation against any entity (including a
      cross-claim or counterclaim in a lawsuit) alleging that the Work
      or a Contribution incorporated within the Work constitutes direct
      or contributory patent infringement, then any patent licenses
      granted to You under this License for that Work shall terminate
      as of the date such litigation is filed.

   4. Redistribution. You may reproduce and distribute copies of the
      Work or Derivative Works thereof in any medium, with or without
      modifications, and in Source or Object form, provided that You
      meet the following conditions:

      (a) You must give any other recipients of the Work or
          Derivative Works a copy of this License; and

      (b) You must cause any modified files to carry prominent notices
          stating that You changed the files; and

      (c) You must retain, in the Source form of any Derivative Works
          that You distribute, all copyright, patent, trademark, and
          attribution notices from the Source form of the Work,
          excluding those notices that do not pertain to any part of
          the Derivative Works; and

      (d) If the Work includes a "NOTICE" text file as part of its
          distribution, then any Derivative Works that You distribute must
          include a readable copy of the attribution notices contained
          within such NOTICE file, excluding those notices that do not
          pertain to any part of the Derivative Works, in at least one
          of the following places: within a NOTICE text file distributed
          as part of the Derivative Works; within the Source form or
          documentation, if provided along with the Derivative Works; or,
          within a display generated by the Derivative Works, if and
          wherever such third-party notices normally appear. The contents
          of the NOTICE file are for informational purposes only and
          do not modify the License. You may add Your own attribution
          notices within Derivative Works that You distribute, alongside
          or as an addendum to the NOTICE text from the Work, provided
          that such additional attribution notices cannot be construed
          as modifying the License.

      You may add Your own copyright statement to Your modifications and
      may provide additional or different license terms and conditions
      for use, reproduction, or distribution of Your modifications, or
      for any such Derivative Works as a whole, provided Your use,
      reproduction, and distribution of the Work otherwise complies with
      the conditions stated in this License.

   5. Submission of Contributions. Unless You explicitly state otherwise,
      any Contribution intentionally submitted for inclusion in the Work
      by You to the Licensor shall be under the terms and conditions of
      this License, without any additional terms or conditions.
      Notwithstanding the above, nothing herein shall supersede or modify
      the terms of any separate license agreement you may have executed
      with Licensor regarding such Contributions.

   6. Trademarks. This License does not grant permission to use the trade
      names, trademarks, service marks, or product names of the Licensor,
      except as required for reasonable and customary use in describing the
      origin of the Work and reproducing the content of the NOTICE file.

   7. Disclaimer of Warranty. Unless required by applicable law or
      agreed to in writing, Licensor provides the Work (and each
      Contributor provides its Contributions) on an "AS IS" BASIS,
      WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or
      implied, including, without limitation, any warranties or conditions
      of TITLE, NON-INFRINGEMENT, MERCHANTABILITY, or FITNESS FOR A
      PARTICULAR PURPOSE. You are solely responsible for determining the
      appropriateness of using or redistributing the Work and assume any
      risks associated with Your exercise of permissions under this License.

   8. Limitation of Liability. In no event and under no legal theory,
      whether in tort (including negligence), contract, or otherwise,
      unless required by applicable law (such as deliberate and grossly
      negligent acts) or agreed to in writing, shall any Contributor be
      liable to You for damages, including any direct, indirect, special,
      incidental, or consequential damages of any character arising as a
      result of this License or out of the use or inability to use the
      Work (including but not limited to damages for loss of goodwill,
      work stoppage, computer failure or malfunction, or any and all
      other commercial damages or losses), even if such Contributor
      has been advised of the possibility of such damages.

   9. Accepting Warranty or Additional Liability. While redistributing
      the Work or Derivative Works thereof, You may choose to offer,
      and charge a fee for, acceptance of support, warranty, indemnity,
      or other liability obligations and/or rights consistent with this
      License. However, in accepting such obligations, You may act only
      on Your own behalf and on Your sole responsibility, not on behalf
      of any other Contributor, and only if You agree to indemnify,
      defend, and hold each Contributor harmless for any liability
      incurred by, or claims asserted against, such Contributor by reason
      of your accepting any such warranty or additional liability.

   END OF TERMS AND CONDITIONS

   APPENDIX: How to apply the Apache License to your work.

      To apply the Apache License to your work, attach the following
      boilerplate notice, with the fields enclosed by brackets "[]"
      replaced with your own identifying information. (Don't include
      the brackets!)  The text should be enclosed in the appropriate
      comment syntax for the file format. We also recommend that a
      file or class name and description of purpose be included on the
      same "printed page" as the copyright notice for easier
      identification within third-party archives.

   Copyright [yyyy] [name of copyright owner]

   Licensed under the Apache License, Version 2.0 (the "License");
   you may not use this file except in compliance with the License.
   You may obtain a copy of the License at

       http://www.apache.org/licenses/LICENSE-2.0

   Unless required by applicable law or agreed to in writing, software
   distributed under the License is distributed on an "AS IS" BASIS,
   WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
   See the License for the specific language governing permissions and
   limitations under the License.

```

## 2. StarDist model `dsb2018_heavy_augment.pb` (bundled)

- File: `dsb2018_heavy_augment.pb`, unchanged (SHA-256
  `fc1f1148f22180bf2874346d14926e7baf8486088cb66277e13cb22ddccfe01b`, 5,719,933 bytes). This is identical to the
  file in the `stardist` folder of https://github.com/qupath/models, checked 2026-12-09.
- Origin: Uwe Schmidt and Martin Weigert trained this model. The QuPath project converted it and provides it under
  the same terms as the originals, with credit to the original authors.
- Licence: BSD 3-Clause License, the `LICENSE.txt` of that folder, reproduced here:

```text
BSD 3-Clause License

Copyright (c) 2019, Uwe Schmidt, Martin Weigert
All rights reserved.

Redistribution and use in source and binary forms, with or without
modification, are permitted provided that the following conditions are met:

* Redistributions of source code must retain the above copyright notice, this
  list of conditions and the following disclaimer.

* Redistributions in binary form must reproduce the above copyright notice,
  this list of conditions and the following disclaimer in the documentation
  and/or other materials provided with the distribution.

* Neither the name of the copyright holder nor the names of its
  contributors may be used to endorse or promote products derived from
  this software without specific prior written permission.

THIS SOFTWARE IS PROVIDED BY THE COPYRIGHT HOLDERS AND CONTRIBUTORS "AS IS"
AND ANY EXPRESS OR IMPLIED WARRANTIES, INCLUDING, BUT NOT LIMITED TO, THE
IMPLIED WARRANTIES OF MERCHANTABILITY AND FITNESS FOR A PARTICULAR PURPOSE ARE
DISCLAIMED. IN NO EVENT SHALL THE COPYRIGHT HOLDER OR CONTRIBUTORS BE LIABLE
FOR ANY DIRECT, INDIRECT, INCIDENTAL, SPECIAL, EXEMPLARY, OR CONSEQUENTIAL
DAMAGES (INCLUDING, BUT NOT LIMITED TO, PROCUREMENT OF SUBSTITUTE GOODS OR
SERVICES; LOSS OF USE, DATA, OR PROFITS; OR BUSINESS INTERRUPTION) HOWEVER
CAUSED AND ON ANY THEORY OF LIABILITY, WHETHER IN CONTRACT, STRICT LIABILITY,
OR TORT (INCLUDING NEGLIGENCE OR OTHERWISE) ARISING IN ANY WAY OUT OF THE USE
OF THIS SOFTWARE, EVEN IF ADVISED OF THE POSSIBILITY OF SUCH DAMAGE.
```

If you publish results obtained with the StarDist engine, please cite the StarDist paper:

- Schmidt U, Weigert M, Broaddus C, Myers G. Cell detection with star-convex polygons. In: Medical Image
  Computing and Computer Assisted Intervention (MICCAI 2018). Lecture Notes in Computer Science.
  Springer; 2018. p. 265-273. https://doi.org/10.1007/978-3-030-00934-2_30 (preprint: https://arxiv.org/abs/1806.03535)

This paper is the basis for StarDist 2D models and is the citation requested by the QuPath StarDist documentation.
The 3D (2020) and histopathology (2022) papers are not required here.

## 3. Training data of the StarDist model (not bundled)

The StarDist 2D fluorescence-nuclei models were trained on a subset of the DSB2018 nuclei data. This data is
published as BBBC038v1 by the Broad Bioimage Benchmark Collection under CC0. HTQP does not include these images.
Please cite the collection:

- Caicedo JC, Goodman A, Karhohs KW, Cimini BA, Ackerman J, Haghighi M, Heng C, Becker T, Doan M, McQuin C,
  Rohban M, Singh S, Carpenter AE. Nucleus segmentation across imaging experiments: the 2018 Data Science Bowl.
  Nature Methods. 2019;16:1247-1253. https://doi.org/10.1038/s41592-019-0612-7

Note: the model's file name ("dsb2018") and the StarDist documentation point to DSB2018 data. The exact training
subset of this particular file is not documented separately.

## 4. scikit-image `blur_effect` (ported)

HTQP's Image QC focus measure is a port of `skimage.measure.blur_effect` from scikit-image (https://scikit-image.org). scikit-image is licensed
under the BSD 3-Clause License; its copyright line and licence text:

```text
Copyright: 2009-2022 the scikit-image team
License: BSD-3-Clause

Redistribution and use in source and binary forms, with or without
modification, are permitted provided that the following conditions
are met:
1. Redistributions of source code must retain the above copyright
   notice, this list of conditions and the following disclaimer.
2. Redistributions in binary form must reproduce the above copyright
   notice, this list of conditions and the following disclaimer in the
   documentation and/or other materials provided with the distribution.
3. Neither the name of the University nor the names of its contributors
   may be used to endorse or promote products derived from this software
   without specific prior written permission.

THIS SOFTWARE IS PROVIDED BY THE COPYRIGHT HOLDERS AND CONTRIBUTORS
``AS IS'' AND ANY EXPRESS OR IMPLIED WARRANTIES, INCLUDING, BUT NOT
LIMITED TO, THE IMPLIED WARRANTIES OF MERCHANTABILITY AND FITNESS FOR
A PARTICULAR PURPOSE ARE DISCLAIMED. IN NO EVENT SHALL THE HOLDERS OR
CONTRIBUTORS BE LIABLE FOR ANY DIRECT, INDIRECT, INCIDENTAL, SPECIAL,
EXEMPLARY, OR CONSEQUENTIAL DAMAGES (INCLUDING, BUT NOT LIMITED TO,
PROCUREMENT OF SUBSTITUTE GOODS OR SERVICES; LOSS OF USE, DATA, OR
PROFITS; OR BUSINESS INTERRUPTION) HOWEVER CAUSED AND ON ANY THEORY OF
LIABILITY, WHETHER IN CONTRACT, STRICT LIABILITY, OR TORT (INCLUDING
NEGLIGENCE OR OTHERWISE) ARISING IN ANY WAY OUT OF THE USE OF THIS
SOFTWARE, EVEN IF ADVISED OF THE POSSIBILITY OF SUCH DAMAGE.
```

The method itself is from Crete-Roffet et al. 2007 (section 6).

## 5. QuPath (not bundled)

HTQP runs inside QuPath 0.7.0. QuPath is free, open-source software by the QuPath developers under the GPL-3.0
licence (https://qupath.github.io). HTQP does **not** include QuPath. During First-Time Setup, the program downloads
the official `QuPath-v0.7.0-Windows.msi` from the QuPath GitHub release. It verifies the size and SHA-256 before
running the installer. You install QuPath under its own licence. QuPath includes components like Bio-Formats and
ImageJ under separate licences.

If you publish results obtained with HTQP, please also cite QuPath:

- Bankhead P, Loughrey MB, Fernandez JA, Dombrowski Y, McArt DG, Dunne PD, McQuaid S, Gray RT, Murray LJ,
  Coleman HG, James JA, Salto-Tellez M, Hamilton PW. QuPath: Open source software for digital pathology image
  analysis. Scientific Reports. 2017;7:16878. https://doi.org/10.1038/s41598-017-17204-5

## 6. Published methods HTQP implements

These are methods, not code: HTQP implements them from the publications. They are listed so that results can be
described accurately; see also [docs/citing.md](docs/citing.md).

- Image QC foreground (nucleus pixels per tile): Otsu N. A threshold selection method from gray-level histograms.
  IEEE Transactions on Systems, Man, and Cybernetics. 1979;9(1):62-66. https://doi.org/10.1109/TSMC.1979.4310076
- Image QC focus (blur effect): Crete-Roffet F, Dolmiere T, Ladret P, Nicolas M. The blur effect: perception and
  estimation with a new no-reference perceptual blur metric. Proceedings of SPIE 6492, Human Vision and Electronic
  Imaging XII. 2007;64920I. https://doi.org/10.1117/12.702790
- Plate QC outliers, ROUT: Motulsky HJ, Brown RE. Detecting outliers when fitting data with nonlinear regression - a
  new method based on robust nonlinear regression and the false discovery rate. BMC Bioinformatics. 2006;7:123.
  https://doi.org/10.1186/1471-2105-7-123
- Plate QC outliers, interquartile-range fences: Tukey JW. Exploratory Data Analysis. Reading, MA: Addison-Wesley;
  1977.
- Colony tracking, grouping nuclei into colonies (density-based clustering, DBSCAN): Ester M, Kriegel H-P, Sander J,
  Xu X. A density-based algorithm for discovering clusters in large spatial databases with noise. In: Proceedings of
  the 2nd International Conference on Knowledge Discovery and Data Mining (KDD-96). AAAI Press; 1996. p. 226-231.
- Nucleus detection with the watershed engine and positive cell detection: QuPath's own cell detection (Bankhead et
  al. 2017, section 5).
- Colony tracking, `dbscanCellX` clustering and the edge / centre labels (experimental, Advanced settings):
  Küchenhoff L, Lukas P, Metz-Zumaran C, Rothhaar P, Ruggieri A, Lohmann V, Höfer T, Stanifer ML, Boulant S, Talemi
  SR, Graw F. Extended methods for spatial cell classification with DBSCAN-CellX. Scientific Reports. 2023;13:18868.
  https://doi.org/10.1038/s41598-023-45190-4 HTQP implements the methods of the paper; see also section 7.

## 7. DBSCAN-CellX's minPts constants

The default `minPts` curve for `dbscanCellX` clustering (setting `cellxNmin` = `code`) uses three constants from the
authors' published implementation, DBSCAN-CellX (https://github.com/GrawLab/DBSCAN-CellX, commit b53973f). These
differ from the paper's Eq. 2 (`cellxNmin` = `paper`). HTQP does not copy or bundle any DBSCAN-CellX code; its
clustering is its own implementation of the published equations. The following MIT notice belongs to DBSCAN-CellX.

```text
MIT License

Copyright (c) 2022 GrawLab

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

The repository asks that the paper be cited when the method is used (section 6).
