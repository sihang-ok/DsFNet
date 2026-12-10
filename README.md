# DsFNet: Despeckling-Aware Mutual Promotion for SAR-Optical Image Fusion

Jing Li<sup>1,2</sup> · Sihang Zhao<sup>1,2</sup> · Haoyang Wang<sup>1,2</sup> · Junyi Yan<sup>1,2</sup> · Yu Liu<sup>3,†</sup>

<sup>1</sup>School of Geospatial Artificial Intelligence, East China Normal University<br>
<sup>2</sup>The Hinton Institute of Spatiotemporal Artificial Intelligence<br>
<sup>3</sup>Department of Biomedical Engineering, Hefei University of Technology

**Accepted by AAAI-2027.** The extended version and code will be released soon.

## Abstract

Synthetic aperture radar (SAR) and optical image fusion aims to integrate SAR scattering structures with optical spectral and texture information. However, SAR observations are inherently degraded by multiplicative speckle, making the acquisition of reliable SAR representations a prerequisite for effective fusion. Existing deep fusion methods insufficiently model SAR speckle, which can transmit noisy SAR responses into fused representations. Sequential despeckle-then-fuse pipelines alleviate speckle but optimize restoration independently of fusion, potentially attenuating subtle yet fusion-relevant scattering structures. To address these issues, we propose DsFNet, an iterative mutual promotion framework for fusion-oriented SAR despeckling and SAR-optical image fusion. DsFNet couples the two low-level processes by using fused representations to guide SAR refinement, while confidence cues from refined SAR features improve subsequent fusion. SAR refinement is performed in the log-wavelet domain, where low-frequency components are enhanced through fusion-guided modulation and four-direction Mamba context modeling, while high-frequency speckle-sensitive coefficients are suppressed by KAN-parameterized adaptive shrinkage. To prevent unreliable SAR responses from dominating the SAR-optical fusion process, a confidence-guidance mechanism is further introduced to regulate SAR feature injection during cross-modal interaction. Experiments on three public SAR-optical benchmarks show that DsFNet improves fusion quality, preserves complementary structural cues, and benefits downstream semantic understanding.

## Overview

DsFNet formulates SAR despeckling and SAR-optical fusion as an iterative mutual-promotion process. Fused representations guide SAR refinement in the log-wavelet domain, while confidence cues from refined SAR features regulate their injection into subsequent cross-modal fusion. This design aims to suppress speckle while retaining scattering structures that are useful for fusion.

## Publication

This work has been accepted by the AAAI-2027 conference. The extended version and implementation will be made publicly available soon.

## Citation

BibTeX will be added with the extended version.
