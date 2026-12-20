<h1 align="center">
  <picture>
    <source media="(max-width: 540px)" srcset="assets/cover-mobile.webp">
    <img src="assets/cover.webp" width="100%" alt="DsFNet: Despeckling-Aware Mutual Promotion for SAR-Optical Image Fusion">
  </picture>
</h1>

<p align="center">
  <strong>Jing&nbsp;Li</strong><sup>1,2</sup> &emsp;
  <strong>Sihang&nbsp;Zhao</strong><sup>1,2</sup> &emsp;
  <strong>Haoyang&nbsp;Wang</strong><sup>1,2</sup> &emsp;
  <strong>Junyi&nbsp;Yan</strong><sup>1,2</sup> &emsp;
  <strong>Yu&nbsp;Liu</strong><sup>3,†</sup>
</p>

<p align="center">
  <sup>1</sup>&nbsp;School of Geospatial Artificial Intelligence, East&nbsp;China&nbsp;Normal&nbsp;University<br>
  <sup>2</sup>&nbsp;The Hinton Institute of Spatiotemporal&nbsp;Artificial&nbsp;Intelligence, East&nbsp;China&nbsp;Normal&nbsp;University<br>
  <sup>3</sup>&nbsp;Department of Biomedical Engineering, Hefei&nbsp;University&nbsp;of&nbsp;Technology<br>
  <sub><em>† Corresponding author</em></sub>
</p>

## Abstract

Synthetic aperture radar (SAR) and optical image fusion aims to integrate SAR scattering structures with optical spectral and texture information. However, SAR observations are inherently degraded by multiplicative speckle, making the acquisition of reliable SAR representations a prerequisite for effective fusion. Existing deep fusion methods insufficiently model SAR speckle, which can transmit noisy SAR responses into fused representations. Sequential despeckle-then-fuse pipelines alleviate speckle but optimize restoration independently of fusion, potentially attenuating subtle yet fusion-relevant scattering structures. To address these issues, we propose **DsFNet**, an iterative mutual promotion framework for fusion-oriented SAR despeckling and SAR-optical image fusion. DsFNet couples the two low-level processes by using fused representations to guide SAR refinement, while confidence cues from refined SAR features improve subsequent fusion. SAR refinement is performed in the log-wavelet domain, where low-frequency components are enhanced through fusion-guided modulation and four-direction Mamba context modeling, while high-frequency speckle-sensitive coefficients are suppressed by KAN-parameterized adaptive shrinkage. To prevent unreliable SAR responses from dominating the SAR-optical fusion process, a confidence-guidance mechanism is further introduced to regulate SAR feature injection during cross-modal interaction. Experiments on three public SAR-optical benchmarks show that DsFNet improves fusion quality, preserves complementary structural cues, and benefits downstream semantic understanding.

## Method

DsFNet alternates between SAR refinement and image fusion for **three iterations**. Each iteration passes information in both directions.

- **Fusion → SAR.** The Mutual Promotion Denoiser Module (MPDM) uses structure from the fused image to refine low-frequency SAR features and suppress speckle in the high-frequency bands.
- **SAR → Fusion.** The Confidence-Guided Fusion Module (CGFM) estimates which SAR features are reliable and controls how much they contribute to the fused image at each scale.

<p align="center">
  <a href="assets/dsfnet_overview.jpg"><img src="assets/dsfnet_overview.jpg" width="100%" alt="DsFNet architecture. The denoiser and confidence-guided fusion module exchange features through the multi-scale fusion head."></a><br>
  <em>DsFNet architecture. The fused features from each iteration guide the next round of SAR refinement.</em>
</p>

## Results

<p align="center">
  <a href="assets/fusion.webp">
    <picture>
      <source media="(max-width: 600px)" srcset="assets/fusion-mobile.webp">
      <img src="assets/fusion.webp" width="100%" alt="Optical input, SAR input and DsFNet output for a riverside city, a park with tennis courts and agricultural fields. The insets enlarge the same area in each column.">
    </picture>
  </a><br>
  <em>WHU-OPT-SAR, OpenEarthMap-SAR and the high-resolution SAR-optical dataset, from top to bottom.</em>
</p>

<details>
<summary><strong>Compare DsFNet with nine baselines</strong></summary>

<p align="center">
  <a href="assets/comparison.webp">
    <picture>
      <source media="(max-width: 700px)" srcset="assets/comparison-mobile.webp">
      <img src="assets/comparison-grid.webp" width="100%" alt="Optical, SAR and DsFNet images alongside SIBA, DCEvo, TDFusion, CDTFusion, IS-Fusion, VSFF, Deno-IF, BASHVS and UniFusion results for each of the three datasets.">
    </picture>
  </a>
</p>

</details>

### Fusion quality

DsFNet outperforms the nine fusion baselines in Table 1 of the paper on mutual information (MI), structural similarity (SSIM) and peak signal-to-noise ratio (PSNR) across all three datasets.

| Dataset | MI ↑ | SSIM ↑ | PSNR (dB) ↑ |
| :--- | ---: | ---: | ---: |
| WHU-OPT-SAR | 3.03 | 0.57 | 17.42 |
| OpenEarthMap-SAR | 3.31 | 0.52 | 13.98 |
| High-resolution SAR-optical | 3.64 | 0.58 | 15.48 |

### Semantic segmentation

On WHU-OPT-SAR, SegFormer achieves **58.8% mIoU** and **88.6% overall accuracy** with DsFNet images. These scores exceed the strongest baseline (VSFF) by 3.3 and 0.8 percentage points, respectively.

## Publication

🎉 Our paper has been accepted at **AAAI-2027**. We will release the extended version of the paper and open-source the code here soon.

<details>
<summary><strong>Cite DsFNet</strong> (BibTeX)</summary>

```bibtex
@inproceedings{li2027dsfnet,
  title     = {{DsFNet}: Despeckling-Aware Mutual Promotion for {SAR}-Optical Image Fusion},
  author    = {Jing Li and Sihang Zhao and Haoyang Wang and Junyi Yan and Yu Liu},
  booktitle = {Proceedings of the AAAI Conference on Artificial Intelligence},
  year      = {2027},
  note      = {Accepted}
}
```

</details>
