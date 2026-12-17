# The Localization Gap
## Why Representation-Space Control Does Not Produce Spatially Meaningful Edits in Medical Imaging

<p align="center">
  <img src="pipeline.jpg" width="95%" alt="Architecture Model">
</p>

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Python 3.8+](https://img.shields.io/badge/python-3.8+-blue.svg)](https://www.python.org/downloads/)
[![PyTorch](https://img.shields.io/badge/PyTorch-%23EE4C2C.svg?style=flat&logo=PyTorch&logoColor=white)](https://pytorch.org/)
[![Paper](https://img.shields.io/badge/Paper-Medical%20Image%20Analysis%20%28Under%20Review%29-green.svg?style=flat-square)](#)

> **Official Code Repository for the paper:**  
> *"The Localization Gap: Why Representation-Space Control Does Not Produce Spatially Meaningful Edits in Medical Imaging"*  
> Submitted to **Medical Image Analysis** (Elsevier, Q1, IF ~15)

---

## 🖼️ Graphical Abstract

<p align="center">
  <img src="graphical_abstract.jpg" width="95%" alt="Graphical Abstract">
</p>

Left to right: **(1)** Representation-space steering pipeline with frozen foundation model (DINOv2 / BiomedCLIP) → **(2)** The localization–magnitude trade-off: unconstrained steering achieves large shift (Δcos=+0.017) but produces diffuse artifacts; ROI-constrained steering is spatially precise but shift collapses (Δcos=+0.0054) → **(3)** Key empirical findings: capacity ablation, external validation (CMMD/MIAS), downstream classification null result.

---

## ⚡ Reproducibility

Pre-trained model checkpoints are available in `checkpoints/`:

| Model | File |
|---|---|
| Malignant-centroid steering | `malignant_steering_model_v1.pt` |
| Subtlety-centroid steering | `subtlety_steering_model_v1.pt` |
| ROI-masked steering (BiomedCLIP) | `masked_biomed_steering_model_v1.pt` |
| MIAS external validation | `mias_steering_model_v1.pt` |
| CMMD external validation | `cmmd_steering_model_v1.pt` |
| Steering audit log | `malignant_steering_audit_v1.json` |

Analysis code and Colab notebooks will be added upon acceptance.

> **📝 Note:** All experiments use seeds `{42, 7, 13, 99, 2024}`.
> The frozen patient-safe CBIS-DDSM split (`frozen_experimental_split_v1.csv`,
> SHA256: `ccddc0ff533443869680c9c1305ad84e1125e10e597e9af02677e9024885295c`) ensures zero patient overlap between partitions.

---

## 📖 Overview

This repository addresses a fundamental question in medical image synthesis:

> *Can a frozen foundation-model representation serve as a write-side signal for spatially localized image transformation?*

We study this using a **frozen DINOv2-small backbone** to steer mammography lesion images toward representation-space targets through a lightweight 3-layer CNN transformation driven solely by backbone gradients.

**Key numbers:**

| Metric | Value |
|:---|:---|
| Backbone | DINOv2-small (ViT-S/14, 22M params, 0 trainable) |
| Transformation | 3-layer CNN, 32 channels, 11,011 params |
| Pixel budget (L∞) | 0.15 |
| Primary dataset | CBIS-DDSM (3,568 records, 1,566 patients) |
| Training seeds | 5 independent runs {42, 7, 13, 99, 2024} |
| Unconstrained shift | Δcos = +0.163 (100% directional consistency) |
| ROI-constrained shift | Δcos = +0.014 (68.6% directional consistency) |

---

## 📊 Key Results

| Experiment | Result |
|:---|:---|
| Unconstrained steering (CBIS-DDSM) | Δcos = +0.163, p < 10⁻¹⁰, 100% improved |
| Multi-run reproducibility (N=5 seeds) | Δcos = +0.017 ± 0.014, p = 0.003 ± 0.004 |
| ROI vs. Random-mask control | +0.0054 vs. +0.0059 (indistinguishable, p > 0.05) |
| External validation — CMMD | Δcos = +0.009, p = 3.7×10⁻⁵ (partial shift) |
| External validation — MIAS | p = 0.377 (n=23, power 7.1%) |
| Downstream classification (AUC) | 0.705 → 0.700 (null result) |

---

## 🗂️ Datasets

| Dataset | Modality | N | Split | Access |
|:---|:---|:---|:---|:---|
| [CBIS-DDSM](https://www.cancerimagingarchive.net) | Mammography | 3,568 | Leakage-corrected | Public |
| [CMMD](https://portal.imaging.datacommons.cancer.gov) | Mammography | 1,872 pairs | Leakage-free | Public |
| [MIAS](http://peipa.essex.ac.uk/info/mias.html) | Mammography | 322 | Full | Public |

> **Patient-safe split:** `data/frozen_experimental_split_v1.csv`  
> SHA256: `ccddc0ff533443869680c9c1305ad84e1125e10e597e9af02677e9024885295c`

---

## 📝 Citation

```bibtex
@article{anon2026localizationgap,
  title   = {The Localization Gap: Why Representation-Space Control
             Does Not Produce Spatially Meaningful Edits in Medical Imaging},
  author  = {Anonymous},
  journal = {Medical Image Analysis},
  year    = {2026},
  note    = {Under review}
}
```

---

## 📄 License

MIT License — see [LICENSE](LICENSE) for details.
