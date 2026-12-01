# Trans-MUF for DM-CKD Stage Classification

Optimizing the Trans-MUF architecture for four-class DM-CKD stage classification
using retinal fundus images and clinical tabular data, with a Mixture-of-Experts (MoE) extension.

Published in *Jurnal Pengembangan Teknologi Informasi dan Ilmu Komputer (J-PTIIK)*, Universitas Brawijaya.

## Overview

Diabetes Mellitus (DM) and Chronic Kidney Disease (CKD) are progressive comorbidities
that need non-invasive early-stage detection. The original Trans-MUF (Dong et al., 2025)
was designed for binary classification. This project adapts it to four stages:
**Normal, DM, DM+CKD, DM+CKD Stage V**.

## Architecture

- **Image encoder**: pretrained Trans-MUF encoder, frozen, used as a feature extractor.
  Input is 5-channel (RGB + optic disc mask + lesion mask) at 1024 x 1024, output is a 512-d vector.
  Masks are generated automatically (circular bright spot detection and Seg_Net).
- **Tabular MLP**: FC(8 -> 64 -> 128) + BN + ReLU + Dropout over 8 clinical features:
  sex, age, BMI, HbA1c, GDP, SBP, serum creatinine, eGFR.
- **Fusion Classifier**: late fusion by concatenation (640-d), then FC(640 -> 256 -> 64 -> 4) + Softmax.
- **MoE extension**: 4 expert networks + linear gating network, evaluated as a replacement
  for the Fusion Classifier (Soft gating and Hard Top-2, load-balancing loss with lambda = 0.05).
- **Interpretability**: SHAP (tabular features) and Grad-CAM (retina regions).

## Dataset

591 fundus images from 280 patients at RS Panti Nirmala Malang
(Normal 96, DM 180, DM+CKD 211, DM+CKD Stage V 104).
Patient-level split 70/15/15 (415 train, 89 validation, 87 test).
Missing values are imputed with the per-class median; the imputer and StandardScaler
are fit on the training set only.

> The dataset is clinical data and is **not** included in this repository.

## Results (test set, 87 samples)

| Scenario | Accuracy | Macro F1 | Macro AUC |
| --- | --- | --- | --- |
| Image only | 34.48% | 0.3248 | 0.6667 |
| Tabular only | 74.71% | 0.7548 | 0.9621 |
| Multimodal (Trans-MUF 5-Channel) | 85.06% | 0.8680 | 0.9485 |
| Multimodal ZeroPad | 86.21% | 0.8720 | 0.9739 |
| MoE Soft | 80.46% | 0.7982 | 0.9552 |
| MoE Hard (Top-2) | 75.86% | 0.7613 | 0.9432 |

Key findings:
- Combining both modalities improves accuracy by 10.35 points over tabular only.
- SHAP shows eGFR as the most influential tabular feature, in line with its role as a
  defining feature in KDIGO 2024.
- MoE does not improve performance at this data scale (about 68 effective samples per expert),
  which is consistent with Shazeer et al. (2017) and Fedus et al. (2022).

## Repository Structure

```
(adjust to your actual folders)
├── notebooks/
├── src/
├── configs/
└── README.md
```

## Setup

```bash
git clone https://github.com/<username>/trans-muf-dmckd.git
cd trans-muf-dmckd
pip install -r requirements.txt
```

Pretrained Trans-MUF weights are from the original authors (Dong et al., 2025)
and are not redistributed here.

## Citation

```bibtex
@article{silalahi2026transmuf,
  title   = {Optimasi Arsitektur Trans-MUF untuk Klasifikasi Multikelas Stadium DM-CKD
             Menggunakan Citra Fundus Retina dan Data Klinis dengan Mekanisme Mixture-of-Experts},
  author  = {Silalahi, Gratia Yudika Morado and Yudistira, Novanto and Dewi, Candra},
  journal = {Jurnal Pengembangan Teknologi Informasi dan Ilmu Komputer},
  year    = {2026}
}
```

## Acknowledgements

Based on Trans-MUF: Dong et al., 2025, *npj Digital Medicine*, 8, 50.
