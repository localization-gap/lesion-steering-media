# The Localization Gap: Why Representation-Space Control Does Not Produce Spatially Meaningful Edits in Medical Imaging

**Submitted to Medical Image Analysis (MedIA)**

---

## Overview

This repository contains the code, data artifacts, and analysis 
notebooks for the paper:

> **The Localization Gap: Why Representation-Space Control Does 
> Not Produce Spatially Meaningful Edits in Medical Imaging**  
> *Submitted to Medical Image Analysis, 2026*

![Graphical Abstract](figures/graphical_abstract.jpg)

---

## Key Findings

- Frozen backbone gradients steer lesion representations but 
  produce diffuse, non-localized pixel changes
- ROI and random-mask constraints yield indistinguishable shift 
  magnitudes, revealing a degrees-of-freedom effect
- The localization–magnitude trade-off persists across backbones, 
  capacity, and pixel budget choices
- Post-hoc power analysis attributes the MIAS null result to 
  insufficient sample size (n=23, power 7.1%)
- Neither unconstrained nor localized synthetic images improve 
  downstream classification performance

---

## Repository Structure

```
lesion-steering-media/
├── notebooks/          # Colab notebooks (experiments)
├── data/               # Frozen split manifest + feature artifacts
├── figures/            # Graphical abstract and figures
└── README.md
```

---

## Datasets

- **CBIS-DDSM**: [Cancer Imaging Archive](https://www.cancerimagingarchive.net) 
  / [Kaggle](https://www.kaggle.com/datasets/awsaf49/cbis-ddsm-breast-cancer-image-dataset)
- **CMMD**: [NCI Imaging Data Commons](https://portal.imaging.datacommons.cancer.gov)
- **MIAS**: [Essex University](http://peipa.essex.ac.uk/info/mias.html)

---

## Patient-Safe Split

The leakage-corrected CBIS-DDSM split is available as:

`data/frozen_experimental_split_v1.csv`

SHA256: `ccddc0ff533443869680c9c1305ad84e1125e10e597e9af02677e9024885295c`

---

## Citation

*This paper is currently under anonymous review at 
Medical Image Analysis (Elsevier). Citation information 
will be added upon acceptance.*

---

## License

MIT License
