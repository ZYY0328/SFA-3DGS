# Structured Tokens for 3DGS-Image-Text Alignment (AAAI 2027)

[![Paper](https://img.shields.io/badge/AAAI-2027-blue.svg)](#citation)
[![Code](https://img.shields.io/badge/Code-Coming%20Soon-lightgrey.svg)](#todo)
[![License](https://img.shields.io/badge/License-MIT-yellow.svg)](#license)

Official repository for **"Structured Tokens for 3DGS-Image-Text Alignment"** (*Proceedings of the 41st AAAI Conference on Artificial Intelligence (AAAI-27)*).

**Authors:** Yangyi Zhao, Xiufeng Huang, Renjie Wan*  
**Affiliation:** Renjie Group, Department of Computer Science, Hong Kong Baptist University

> **Note:** The source code, data preprocessing scripts, and pretrained checkpoints are currently being organized and will be released soon.

---

## Overview

Existing multimodal 3D encoders typically aggregate 3D Gaussian Splatting (3DGS) primitives directly into a single global descriptor, which can obscure object-specific geometry and appearance attributes.

We propose a **Structure-First Alignment** framework that organizes local point/color and Gaussian-attribute evidence into compact **latent scene tokens** via **top-$\kappa$ sparse slot routing** and **token self-attention** before attention pooling:
* **Structured Output ($S_i \in \mathbb{R}^{K \times d}$):** Preserves object-specific geometric and appearance cues ($K=6, d=512$) without requiring part-level annotations or token-level supervision.
* **Globally Aligned Feature ($h_i \in \mathbb{R}^{d}$):** Supports standard cross-modal comparison with frozen CLIP image and text embeddings.
* **Training Objective:** Jointly optimizes bidirectional cross-modal contrastive alignment ($\mathcal{L}_{\text{align}}$) and a routing-balance regularizer ($\mathcal{L}_{\text{route}}$).

---

## Main Results

### Text-to-3D Retrieval (Strict Instance Recall@K, %)

| Method | Representation | Objaverse-LVIS (R@1 / R@5 / R@10) | SUNRGBD (R@1 / R@5 / R@10) | ABO (R@1 / R@5 / R@10) |
| :--- | :---: | :---: | :---: | :---: |
| OpenShape | Point Cloud | 10.08 / 25.33 / 30.09 | 11.72 / 27.84 / 35.62 | 18.41 / 31.56 / 40.78 |
| ULIP-2 | Point Cloud | 13.34 / 34.23 / 41.94 | 15.89 / 38.26 / 47.93 | 22.76 / 40.81 / 52.43 |
| Uni3D | Point Cloud | 19.25 / 29.95 / 41.33 | 20.68 / 44.85 / 55.91 | 29.14 / 49.06 / 61.27 |
| UniGS | 3DGS | 21.67 / 40.03 / 56.92 | 23.57 / 50.62 / 63.45 | 33.92 / 56.84 / 68.11 |
| **Ours** | **3DGS** | **30.94 / 66.19 / 80.63** | **31.76 / 57.88 / 69.74** | **37.54 / 68.60 / 84.38** |

### Scene Recognition on SUNRGBD (%)
* **Overall Top-1 Accuracy:** **75.41%** (+5.77% over UniGS's 69.64%).

---

## TODO
- [ ] Release data preparation instructions (Objaverse-LVIS, ABO, SUNRGBD)
- [ ] Release training and evaluation code
- [ ] Release pretrained checkpoints

---

## Citation

If you find this work helpful in your research, please consider citing:

```bibtex
@inproceedings{zhao2027structured,
  title     = {Structured Tokens for 3DGS-Image-Text Alignment},
  author    = {Zhao, Yangyi and Huang, Xiufeng and Wan, Renjie},
  booktitle = {Proceedings of the 41st AAAI Conference on Artificial Intelligence (AAAI)},
  year      = {2027}
}
