# Feature-level SMOTE: Augmenting Fault Samples in Learnable Feature Space for Imbalanced Fault Diagnosis of Gas Turbines

*Dan Liu, Shisheng Zhong\*, Lin Lin, Minghang Zhao\*, Xuyun Fu, Xueyun Liu*  
*Harbin Institute of Technology*

[![DOI](https://img.shields.io/badge/DOI-10.1016%2Fj.eswa.2023.122027-blue)](https://doi.org/10.1016/j.eswa.2023.122027)
[![Free PDF](https://img.shields.io/badge/PDF-Author's_Manuscript-brightgreen)](https://zhao62.github.io/Feature-Level-SMOTE/Feature-Level-SMOTE-Gas-Turbine-Fault-Diagnosis-Liu-2024.pdf)
[![Project Page](https://img.shields.io/badge/Website-Project_Page-informational)](https://zhao62.github.io/Feature-Level-SMOTE/)
[![Journal](https://img.shields.io/badge/Expert_Syst._Appl._(Elsevier)-2024-orange)](https://doi.org/10.1016/j.eswa.2023.122027)
[![Google Scholar](https://img.shields.io/badge/Google_Scholar-Profile-4285F4)](https://scholar.google.com/citations?user=k82TzLwAAAAJ&hl=en)

---

### 📄 Free Full-Text Access (Open-Access Author's Manuscript)

* **Download Free PDF:** **[Feature-Level-SMOTE-Gas-Turbine-Fault-Diagnosis-Liu-2024.pdf](https://zhao62.github.io/Feature-Level-SMOTE/Feature-Level-SMOTE-Gas-Turbine-Fault-Diagnosis-Liu-2024.pdf)**
* **Publisher Version (Version of Record):** [ScienceDirect (Elsevier)](https://doi.org/10.1016/j.eswa.2023.122027)

> *Copyright & License Notice: This is the author's accepted manuscript of an article published in Expert Systems with Applications, Vol. 238, 122027 (2024), available online at https://doi.org/10.1016/j.eswa.2023.122027. Made available under a [CC BY-NC-ND 4.0](https://creativecommons.org/licenses/by-nc-nd/4.0/) license for non-commercial use.*

---

## 🔍 Research Problem: Class Imbalance Meets Inter-Class Overlap

In **Prognostics and Health Management (PHM)** of aero-derivative and civil aviation gas turbines, labeled fault samples are vastly outnumbered by normal operational records. More critically, incipient fault trajectories closely resemble normal engine behavior, creating severe **inter-class overlap** in the original data space.

<p align="center">
  <img src="fig1.png" alt="Fig. 1. Original-space vs. feature-level data augmentation" width="78%">
</p>
<p align="center">
  <em>Fig. 1. Comparison between (a)–(b) conventional original-space augmentation (which exacerbates overlap and synthetic noise) and (c)–(d) Feature-level SMOTE in a learned class-separable feature space.</em>
</p>

Synthesizing minority samples directly in the original overlapping space via conventional oversampling often introduces noisy boundary points near normal clusters—improving fault recall only at the expense of misclassifying healthy samples.

---

## ⚙️ Methodology Overview (Feature-level SMOTE)

To simultaneously resolve **class imbalance** and **inter-class overlap** in multivariate time series, **Feature-level SMOTE** operates in three stages:

<p align="center">
  <img src="fig2.png" alt="Fig. 2. Procedures of the developed fault diagnosis framework" width="82%">
</p>
<p align="center">
  <em>Fig. 2. Three-stage framework: (I) DSMHSA space mapping, (II) feature-level SMOTE augmentation, and (III) fault classification.</em>
</p>

1. **Learnable Class-Separable Space Mapping (`DSMHSA`):** A **Deep Siamese Multi-Head Self-Attention (DSMHSA)** network—built from weight-sharing Transformer Encoder branches (`MHSANet`) trained with a margin-based contrastive loss—extracts complex temporal dependencies from gas-turbine performance deviations (`EGTM`, `DEGT`, `DN2`, `DFF`) and projects samples into a latent space where inter-class distances are maximized.
2. **Feature-Level Minority Augmentation (`SMOTE`):** Within this well-separated latent feature space, **SMOTE** interpolates between nearest intra-class minority embeddings (`Z_synthetic = α · Z_i + (1 − α) · Z_{i,n}`) to construct a balanced training distribution without generating overlapping raw-space noise.
3. **Fault Classification (`SMC`):** A Softmax classifier is trained on the balanced, separable latent representations for fault diagnosis.

---

## 🌐 Key Findings & Cross-Disciplinary Relevance

Evaluated on a real civil airline **gas turbine** fault dataset (covering EGT and TAT sensor indication faults) and the public **Robot Execution Failures** dataset (see full paper for detailed experiments, ROC curves, and t-SNE visualizations):

Qualitative Takeaways:
* **Separation Before Augmentation:** Mapping overlapping time series into a contrastive Siamese attention space prior to oversampling effectively prevents synthetic minority samples from intruding into healthy regions.
* **Temporal Pattern Extraction via Multi-Head Self-Attention:** Replacing recurrent encoders with `MHSANet` captures multi-scale dependencies across multivariate sensor deviations more effectively under high-overlap regimes.
* **Cross-Disciplinary Applicability:** This **"Siamese Metric Space Mapping → Latent SMOTE Augmentation"** paradigm generalizes beyond gas turbines to **robotics, aero-engines, industrial process monitoring, healthcare, and any imbalanced tabular or time-series task with severe class overlap**.

---

## 🔗 Related Work in Our Group (PHM & Intelligent Diagnostics)

* **CAAN (Ships and Offshore Structures, 2026):** *Control-aware affine network: a novel framework for reliable fault diagnosis of marine diesel engines in dynamic maneuvers* — [Project Page & Free PDF](https://zhao62.github.io/Control-Aware-Affine-Network/)
* **CA-DANN (Transactions of the Institute of Measurement and Control, 2026):** *Fault diagnosis of marine diesel engine via control-aware domain adversarial network: A control-diagnosis collaboration perspective* — [Project Page & Free PDF](https://zhao62.github.io/Control-Aware-Domain-Adversarial-Network/)
* **CCRL (Advanced Engineering Informatics, 2025):** *Continual contrastive reinforcement learning: Towards stronger agent for environment-aware fault diagnosis of aero-engines through long-term optimization under highly imbalance scenarios* — [Project Page & Free PDF](https://zhao62.github.io/Continual-Contrastive-Reinforcement-Learning/)
* **CUR-Estimator (Neurocomputing, 2025):** *CUR-Estimator: Towards reliable missing data imputation for aero-engine degradation process* — [Project Page & Free PDF](https://zhao62.github.io/CUR-Estimator/)
* **TSRF (Measurement, 2025):** *Thermodynamic Simulation-assisted Random Forest: Towards explainable fault diagnosis of combustion chamber components of marine diesel engines* — [Project Page & Free PDF](https://zhao62.github.io/Thermodynamic-Simulation-Assisted-Random-Forest/)
* **SDTL (Journal of Power Sources, 2025):** *Deep transfer learning enabled online state-of-health estimation of lithium-ion batteries under small samples across different cathode materials, ambient temperature and charge-discharge protocols* — [Project Page & Free PDF](https://zhao62.github.io/SDTL-Battery-SOH/)
* **BMSFormer (Energy, 2024):** *BMSFormer: An efficient deep learning model for online state-of-health estimation of lithium-ion batteries under high-frequency early SOC data with strong correlated single health indicator* — [Project Page & Free PDF](https://zhao62.github.io/BMSFormer/)
* **RWE (IEEE TIM, 2022):** *Data Augmentation via Randomized Wavelet Expansion and Its Application in Few-Shot Fault Diagnosis of Aviation Hydraulic Pumps* — [Project Page & Free PDF](https://zhao62.github.io/Randomized-Wavelet-Expansion/)
* **WPD (Advanced Engineering Informatics, 2022):** *Highly Imbalanced Fault Diagnosis of Mechanical Systems Based on Wavelet Packet Distortion and Convolutional Neural Networks* — [Project Page & Free PDF](https://zhao62.github.io/Wavelet-Packet-Distortion/)
* **EMR (Computers in Industry, 2022):** *Empirical Mode Reconstruction: Preserving Intrinsic Components in Data Augmentation for Intelligent Fault Diagnosis of Civil Aviation Hydraulic Pumps* — [Project Page & Free PDF](https://zhao62.github.io/Empirical-Mode-Reconstruction/)
* **ResNet-APReLU (IEEE TIE, 2021):** *Deep Residual Networks With Adaptively Parametric Rectifier Linear Units for Fault Diagnosis* — [Project Page & Free PDF](https://zhao62.github.io/Adaptively-Parametric-ReLU/)
* **DRSN (IEEE TII, 2020):** *Deep Residual Shrinkage Networks for Fault Diagnosis* — [Project Page & Free PDF](https://zhao62.github.io/Deep-Residual-Shrinkage-Networks/)

---

## 📝 Citation

If you find this method or paper helpful for your research, please consider citing:

```bibtex
@article{liu2024featurelevelsmote,
  title={Feature-level SMOTE: Augmenting fault samples in learnable feature space for imbalanced fault diagnosis of gas turbines},
  author={Liu, Dan and Zhong, Shisheng and Lin, Lin and Zhao, Minghang and Fu, Xuyun and Liu, Xueyun},
  journal={Expert Systems with Applications},
  volume={238},
  pages={122027},
  year={2024},
  publisher={Elsevier},
  doi={10.1016/j.eswa.2023.122027}
}
```

---

## 📬 Contact

For academic inquiries or full-text PDF requests for personal, non-commercial academic use, please feel free to contact the corresponding author: Minghang Zhao (`zhaomh@hit.edu.cn`). I am always happy to share a personal copy.

* **Google Scholar:** [Minghang Zhao's Google Scholar](https://scholar.google.com/citations?user=k82TzLwAAAAJ&hl=en)

---

**Topics:** `Feature-level SMOTE` · `Class Imbalance` · `Inter-Class Overlap` · `Siamese Network` · `Multi-Head Self-Attention` · `Data Augmentation` · `Fault Diagnosis` · `Gas Turbine` · `PHM`
