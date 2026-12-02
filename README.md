# Campus Leaf Freshness Classification: Integrating Digital Image Processing, Classical Machine Learning, and Deep Learning

[[https://img.shields.io/badge/Python-3.10%2B-blue](https://img.shields.io/badge/Python-3.10%2B-blue)]
[[https://img.shields.io/badge/OpenCV-Computer%20Vision-green](https://img.shields.io/badge/OpenCV-Computer%20Vision-green)]
[[https://img.shields.io/badge/Scikit--Learn-Machine%20Learning-orange](https://img.shields.io/badge/Scikit--Learn-Machine%20Learning-orange)]
[[https://img.shields.io/badge/TensorFlow%20%2F%20PyTorch-Deep%20Learning-red](https://img.shields.io/badge/TensorFlow%20%2F%20PyTorch-Deep%20Learning-red)]
[[https://img.shields.io/badge/Ultralytics-YOLOv8n-purple](https://img.shields.io/badge/Ultralytics-YOLOv8n-purple)]
[[https://img.shields.io/badge/Status-Completed%20(100%25](https://img.shields.io/badge/Status-Completed%20(100%25)]-brightgreen)
[[https://img.shields.io/badge/License-MIT-lightgrey](https://img.shields.io/badge/License-MIT-lightgrey)]

## Overview

This repository contains the complete source code, Digital Image Processing (PCD v2) pipeline, Classical Machine Learning benchmarks, Deep Learning and Object Detection experiments, inferential statistics notebooks, LaTeX final paper, and live multi-model demonstration prototype for the **Campus Leaf Freshness Classification** system.

Built on a **100% primary dataset** collected directly within the **Faculty of Computer Science (FILKOM), Universitas Brawijaya (UB)** campus environment across three distinct acquisition sessions, the system classifies campus plant leaves into three physiological freshness classes:

1. **Healthy (`sehat`):** Fresh green leaves with intact chlorophyll pigmentation, smooth surface texture, and no massive necrotic spots.
2. **Yellowing (`menguning`):** Leaves exhibiting chlorosis with dominant yellow or yellow-green coloration while remaining relatively flat and structurally intact.
3. **Dried (`kering`):** Leaves experiencing advanced necrosis with light-to-dark brown or grayish coloration accompanied by coarse, brittle, curled, or spotted textures.

Beyond raw accuracy, this study provides a rigorous **cross-session generalization audit (Leave-One-Session-Out / LOSO)**, **Grad-CAM visual explainability**, and **3-layer inferential statistics** to prove whether Digital Image Processing genuinely prevents background shortcut learning across real-world lighting shifts.

---

## Academic Information

- **Course:** Digital Image Processing and Computer Vision (*Pengolahan Citra Digital dan Visi Komputer*)
- **Course Code & Class:** CIF61339 / Class A
- **Lecturer:** Yuita Arum Sari, S.Kom., M.Kom., Ph.D.
- **Study Program:** Informatics Engineering (*Teknik Informatika*)
- **Faculty:** Faculty of Computer Science (*Fakultas Ilmu Komputer / FILKOM*)
- **Institution:** Universitas Brawijaya, Malang, Indonesia
- **Academic Term:** Odd Semester 2026/2027

---

## Direct Project Resources & Documentation

- **GitHub Repository:** [https://github.com/nadhif-royal/LeafFreshnessClassification-PCD-CV](https://github.com/nadhif-royal/LeafFreshnessClassification-PCD-CV)
- **Google Drive (Dataset, Models & Outputs):** [https://drive.google.com/drive/folders/1s7lHyoU14-Wv5sPcG180zhVHcgom5Vvg](https://drive.google.com/drive/folders/1s7lHyoU14-Wv5sPcG180zhVHcgom5Vvg)
- **Primary Data Acquisition Field Documentation (Photos/Videos):** [https://drive.google.com/drive/folders/1ia4uBuFkJvIDmFfbGeLm8Z6xZXpdVoOB](https://drive.google.com/drive/folders/1ia4uBuFkJvIDmFfbGeLm8Z6xZXpdVoOB)
- **Public Interactive Demo (Google Colab, No Drive Mount Required):** [https://colab.research.google.com/drive/178YbMI6OaWb_DhJvULm2aAziSf52C3Gi](https://colab.research.google.com/drive/178YbMI6OaWb_DhJvULm2aAziSf52C3Gi)
- **Inferential Statistics Notebook (NB 07):** [https://colab.research.google.com/drive/1ltSYnLJPy4dwzW3YZJ6l7nP702dPKmgy](https://colab.research.google.com/drive/1ltSYnLJPy4dwzW3YZJ6l7nP702dPKmgy)
- **Demo Video Recording:** [https://drive.google.com/drive/folders/1J71Va9N1ph9IIqNmUiImzmk0MO4kn-x7](https://drive.google.com/drive/folders/1J71Va9N1ph9IIqNmUiImzmk0MO4kn-x7)

---

## Project Team & Collaborative Contributions

All three members actively participated in **on-campus primary data acquisition across Sessions 1-3** (documented in the Field Documentation folder above), cross-verified class labeling, co-authored the **Progress 1-3 and Final presentations**, collaboratively wrote and compiled the **final LaTeX report**, and conducted regular technical knowledge-sharing sessions so every member masters the end-to-end pipeline.

| Member Role | Full Name | Student ID (NIM) | Primary Technical Leads & Collaboration |
| :--- | :--- | :--- | :--- |
| **Student 1: Data, PCD v2 & Integration Lead** | **Nadhif Rif'at Rasendriya** | `235150201111074` | Primary data (48 photos), Cohen's Kappa ($\kappa=0.882$) & background bias audit (NB 01), PCD v2 pipeline & anti-leakage split (NB 02), E7 segmentation validation (NB 05), YOLOv8n No-HSV (NB 04b), inferential statistics (NB 07), multi-model QC & public demo prototype (NB 06), collaborative LaTeX report & PPT. |
| **Student 2: Feature Engineering & Classical ML Lead** | **Nadhif Adita Fernanda** | `235150201111033` | Primary data (46 photos), background-free 28 handcrafted feature extraction (HSV/LAB, masked GLCM, Uniform LBP), Nested 5-Fold hyperparameter tuning (RF, SVM RBF, KNN), feature ablation, LOSO E1-E9, CPU latency benchmark, ML error analysis (NB 03), collaborative LaTeX report & PPT. |
| **Student 3: Deep Learning & CV Lead** | **Muzhaffar Ammar** | `235150200111033` | Primary data (33 photos), Two-Stage Transfer Learning MobileNetV2 (Scenarios B, C1, C2) on 5-Fold & LOSO, overfitting curve analysis, Grad-CAM visual explainability, DL vs ML error overlap audit, SSD MobileNetV3-Large & YOLOv8n exploration (NB 04), collaborative LaTeX report & PPT. |

---

## Primary Dataset & Anti-Leakage Protocol

Images were captured in open shade on neutral A4 white paper (top-down 90 degrees, 25-35 cm, flash and AI Scene Optimizer disabled) around Gedung GKM and FILKOM UB across three separate dates:
- **Session 1 (22 October 2026, overcast, 3 smartphones):** 85 original images.
- **Session 2 (28 October 2026, bright morning):** 42 original images.
- **Session 3 (25 November 2026, external field test):** 9 unseen new leaf images (3 per class).

| Leaf Class | Session 1 | Session 2 | Original (N) | Augmented | Master v2 Total | Test / Fold | Session 3 Test |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **Healthy (`sehat`)** | 22 | 19 | 41 | 164 | 205 | ~8 | 3 |
| **Yellowing (`menguning`)** | 40 | 11 | 51 | 153 | 204 | ~10 | 3 |
| **Dried (`kering`)** | 23 | 12 | 35 | 175 | 210 | ~7 | 3 |
| **Total** | **85** | **42** | **127** | **492** | **619** | **25-26** | **9** |

**Data Quality & Leakage Prevention:**
- **Inter-Rater Reliability Audit:** 10 flat golden-yellow transition images were corrected from `kering` to `menguning`, achieving **92.1% agreement** and **Cohen's Kappa $\kappa = 0.882$** (*almost perfect agreement*).
- **Background Bias Audit (500x permutation on 40x40 px paper corner patches):** Paper patches alone predicted leaf class at **50.6%** vs 47.1% majority baseline ($p = 0.032$), proving background shortcut signals exist and justifying strict ROI isolation.
- **Anti-Leakage Partitioning:** Uses `StratifiedGroupKFold` grouped by `parent_id` (`LEAF_001` to `LEAF_127`) with validation and test sets filtered strictly to **100% original camera images** (`is_augmented = 0`), plus **Leave-One-Session-Out (LOSO)** cross-session testing (`S1 -> S2` and `S2 -> S1`).

---

## System Pipeline (PCD v2) & Quantitative Results

```text
[UB Primary Leaf Dataset: 127 Orig -> 619 Master v2 + 9 Session 3]
                               │
                               ▼
                 [Pipeline PCD v2 (Student 1)]
   1. Proportional Resize (longest side = 800 px, INTER_AREA)
   2. Adaptive Gamma Correction on CIE-LAB L* (target L* = 0.716, clip [0.80, 1.25])
   3. Edge-Preserving Denoising: Bilateral Filter (d=9, sigma=75)
   4. Local Contrast Enhancement: CLAHE on L* (clipLimit=2.0, 8x8) -> [Scenario C1: Unmasked]
   5. Dual Otsu Segmentation (b* OR S) + Morphology (Open 1x, Close 2x) + LCC
   6. Letterbox ROI Crop 224x224 (8% padding) + Color-Safe Aug -> [Scenario C2: Masked]
                               │
              ┌────────────────┴────────────────┐
              ▼                                 ▼
 [Branch 1: Classical ML (Student 2)]  [Branch 2: Deep Learning (Student 3)]
  - 28 Background-Free Features:        - MobileNetV2 Two-Stage Fine-Tuning
    12 Color (HSV/LAB), 6 Masked GLCM,    (B: Raw, C1: Unmasked, C2: Masked)
    10 Uniform LBP                      - Grad-CAM Visual Explainability
  - Nested 5-Fold: RF, SVM RBF, KNN     - Object Detection: SSD vs YOLOv8n
              │                                 │
              └────────────────┬────────────────┘
                               ▼
   [5-Fold, LOSO, 3-Layer Inferential Stats & Error Analysis]
                               │
                               ▼
  [Multi-Model Consensus Prototype + Automatic Segmentation QC]
```

### 1. Quantitative Segmentation Validation (E7, N = 21 Manual Ground-Truth Polygons)

| Segmentation Method | Mean IoU (± Std) | Mean Dice (± Std) | Healthy | Yellowing | Dried |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **Dual Otsu (`b* + S`) + Morph. + LCC (PCD v2)** | **0.9628 ± 0.0382** | **0.9806 ± 0.0214** | **0.9477** | **0.9764** | **0.9641** |
| K-Means Clustering (`a*, b*`) | 0.8280 ± 0.2977 | 0.8668 ± 0.2533 | 0.7709 | 0.8556 | 0.8576 |
| GrabCut (5% Border Init) | 0.3753 ± 0.2661 | 0.4990 ± 0.2567 | 0.5049 | 0.2806 | 0.3402 |
| Single-Channel Otsu (`a*`) | 0.3178 ± 0.4436 | 0.3366 ± 0.4549 | 0.9282 | 0.0100 | 0.0150 |

### 2. Cross-Paradigm Benchmark Results (Dataset v2)

| Scenario & Model | Protocol | Accuracy (%) | Macro-F1 (%) | LOSO S1->S2 (%) | LOSO S2->S1 (%) | Gap (pts) | Latency / Speed | Weight Size |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **A: PCD v2 + Random Forest (Tuned)** | Nested 5-Fold (N=127) | **92.89 ± 4.57** | **92.70 ± 4.70** | **100.00** | **83.68** | **0.86** | 341.98 ms (2.92 FPS, CPU) | 1.02 MB |
| A: PCD v2 + SVM RBF (Tuned) | Nested 5-Fold (N=127) | 89.75 ± 7.22 | 89.62 ± 7.32 | 97.10 | 77.37 | 2.38 | 295.94 ms (3.38 FPS, CPU) | <1 MB |
| A: PCD v2 + KNN (Tuned) | Nested 5-Fold (N=127) | 87.45 ± 5.12 | 87.22 ± 5.22 | 97.10 | 62.54 | 7.40 | 296.84 ms (3.37 FPS, CPU) | <1 MB |
| B: Raw Image (A0) + MobileNetV2 | 5-Fold CV (N=127) | 93.66 ± 4.83 | 93.48 ± 5.33 | 69.52 | 39.37 | 39.03 | 119.4-151.6 ms (GPU L4) | 22.64 MB |
| C1: PCD Unmasked + MobileNetV2 | 5-Fold CV (N=127) | 96.03 ± 4.38 | 95.72 ± 4.91 | 17.83 | 58.00 | 57.80 | 73.5-148.7 ms (GPU L4) | 22.64 MB |
| C2: PCD Masked + MobileNetV2 | 5-Fold CV (N=127) | 88.15 ± 5.70 | 88.10 ± 6.00 | 52.71 | 65.94 | 28.77 | 75.2-145.6 ms (GPU L4) | 22.64 MB |
| D: Raw (A0) + SSD MobileNetV3-Large | Fold 0 Orig (N=26)* | 100.00* | 100.00* | Future Work | Future Work | - | 17.89 ms (55.9 FPS, T4) | 8.82 MB |
| **D: PCD (C2) + YOLOv8n (No-HSV)** | Fold 0 Orig (N=26)* | **100.00*** | **100.00*** | Future Work | Future Work | - | **12.75 ms (78.4 FPS, T4)** | **6.16 MB** |

*\*Note: Object detection models were evaluated on Fold 0 original images (N=26; 95% Wilson CI lower bound ~87.1%). SSD achieved 96.15% Val Accuracy (Epoch 8) and 100.0% Test Top-1. YOLOv8n C2 No-HSV achieved **93.1% Val mAP@50** and **89.1% Val mAP@50-95** (+19.8 pts vs Raw A0 69.3%).*

### 3. Key Scientific Findings (Inferential Statistics & Error Overlap)

- **No Significant Winner on Random 5-Fold:** Cochran's Q gave $p = 0.0159$, but all 15 pairwise Holm-corrected McNemar tests were non-significant ($p_{\text{Holm}} \ge 0.191$).
- **ROI Masking Saves Cross-Session Generalization:** On LOSO, unmasked ML pipelines (A0: 15.9-34.7%; C1: 12.6-31.4%) collapsed below majority baseline (45.2%/47.1%), whereas masked Pipeline A jumped to 62.9-100.0% ($p_{\text{Holm}} \le 10^{-15}$ on 6/6 pairs). Similarly, MobileNetV2 C1 collapsed to 17.83% due to paper background shortcut learning confirmed via Grad-CAM.
- **Covariate Analysis (GEE & ANCOVA):** Model effect ($p = 0.085$) and `gamma_used` ($p = 0.124$) were non-significant; Session effect ($p = 0.0008$) and Model x Session interaction ($p = 0.0113$) were significant.
- **ML-DL Complementarity:** Error overlap between RF baseline (11 errors) and MobileNetV2 C2 (15 errors) occurred on only **2/127 leaves** (`LEAF_097_orig`, `LEAF_098_orig`), motivating the 3-model Majority Voting consensus prototype.

### 4. External Field Test Evaluation (Session 3, N = 9 Unseen Leaves, 25 Nov 2026)

| Model | Correct / N | Accuracy | 95% Wilson CI | Macro-F1 | Recall (S/M/K) |
| :--- | :---: | :---: | :---: | :---: | :---: |
| Classical ML (RF Tuned) | 8/9 | 88.9% | 56-98% | 88.6% | 100 / 100 / 66.7 |
| MobileNetV2 (C2 Masked) | 9/9 | 100.0% | 70-100% | 100.0% | 100 / 100 / 100 |
| YOLOv8n (C2 No-HSV) | 8/9 | 88.9% | 56-98% | 88.6% | 100 / 100 / 66.7 |
| **Multi-Model Consensus** | **9/9** | **100.0%** | **70-100%** | **100.0%** | **100 / 100 / 100** |

*On 8/8 QC-passed photos, all three models agreed 100% (Wilson CI 68-100%). On 1 poorly framed dried leaf (`IMG_20261125_103708`, 41% border touch), the automated Quality Control module successfully triggered a **QC GAGAL** warning while the highest-confidence tie-breaker still predicted `Kering`.*

---

## Repository Structure

```text
LeafFreshnessClassification-PCD-CV/
├── Dataset_P2_Processed/     # Balanced dataset metadata, manifests, and processed outputs
├── Kode Program/             # Colab notebooks (EDA, PCD v2, ML, MobileNetV2, YOLOv8n, Stats, Public Demo)
├── Laporan/                  # Final compiled PDF report (Laporan_Final_PCD_CV_Topik2_Klasifikasi_Kesegaran_Daun_UB.pdf)
├── Presentation/             # Progress 1, Progress 2, Progress 3, and Final presentation decks
├── latex/                    # Official two-column IEEEtran LaTeX source (main.tex, references.bib, figures/)
├── .gitignore                # Git ignore configuration
├── LICENSE                   # MIT License
└── README.md                 # Project documentation
```

---

## Quick Start

### 1. Run the Public Multi-Model Demo (Recommended, Zero Local Setup)
Open the public Google Colab notebook directly (no Google Drive mounting required) and run all cells to test Batch Session 3 evaluation, EXIF-safe Live Image Upload, or Live Webcam inference with the 5-panel Executive Dashboard:
- [Open `Demo_Public_LeafFreshness.ipynb` in Google Colab](https://colab.research.google.com/drive/178YbMI6OaWb_DhJvULm2aAziSf52C3Gi)

### 2. Clone the Repository & Build the LaTeX Paper Locally
```bash
git clone https://github.com/nadhif-royal/LeafFreshnessClassification-PCD-CV.git
cd LeafFreshnessClassification-PCD-CV/latex
```
See [`latex/README.md`](latex/README.md) for Overleaf import or local `pdflatex` / `latexmk -pdf main.tex` compilation instructions.

---

## License & Academic Integrity

All primary dataset images in this project were acquired directly by the team within the **Universitas Brawijaya** campus in full compliance with institutional privacy and ethical guidelines (no personal identities, faces, license plates, or sensitive data). Released under the **MIT License** for academic and research purposes at **FILKOM UB**.
