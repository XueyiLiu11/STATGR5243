# 🐸 Frog Tail Regeneration: Single-Cell Transcriptomic Analysis Using Scanpy and scVI

**Author:** Xueyi Liu  
**Course:** STAT GR5243 — Statistical Machine Learning for Data Science  
**Institution:** Columbia University  
**Semester:** Fall 2025  

---

## 📘 Project Overview
This repository contains all code, figures, and documentation for the project  
**“Frog Tail Regeneration: Single-Cell Transcriptomic Analysis Using Scanpy and scVI.”**

The goal of this project is to reanalyze *Xenopus laevis* tail regeneration data and identify regenerative organizing cells (ROCs) responsible for initiating tissue repair.  
Using the **Scanpy** and **scVI** frameworks, this project implements a complete single-cell RNA-seq workflow including:

- Quality control and normalization  
- Dimensionality reduction (PCA, UMAP)  
- Clustering (Leiden, Louvain, and K-means)  
- Differential expression analysis  
- Deep generative denoising using scVI  
- Quantitative evaluation via Silhouette and Adjusted Rand Index (ARI)

---

## 🧠 Analysis Pipeline

### 1. Data Preprocessing
- Filtered low-quality cells and high mitochondrial-content cells  
- Normalized gene counts and log-transformed expression  
- Selected 2,000 highly variable genes (HVGs)  

### 2. Clustering
- Built a nearest-neighbor graph from PCA-reduced space  
- Applied **Leiden**, **Louvain**, and **K-means** clustering  
- Evaluated cluster stability using **Silhouette Score** and **ARI**

### 3. Differential Expression
- Identified top marker genes per cluster using **Wilcoxon test** and **logistic regression**  
- Visualized results with heatmaps and dot plots  

### 4. Deep Denoising and Integration
- Applied **scVI** (Variational Autoencoder) to denoise and integrate latent representations  
- Compared performance of scVI vs. PCA and Harmony  
- Visualized enhanced embeddings and cluster separation  

---

## 📊 Figures
All figures referenced in the report are included in the `/figures` folder:

| Figure | Description |
|---------|--------------|
| **Figure 1** | UMAP projection showing 26 clusters (Leiden) |
| **Figure 2** | Heatmap of top 50 marker genes per cluster |
| **Figure 3** | Dot plot showing expression fraction and intensity for key markers |
| **Figure 4** | PCA-based embedding illustrating overall topology |
| **Figure 5** | scVI latent embedding showing improved separation and denoising |
| **Figure 6** | Quantitative comparison of PCA, Harmony, and scVI using Silhouette and ARI metrics |

---

## ⚙️ Reproducibility

### 🔗 Run in Google Colab
You can run the entire workflow online without local setup:

1. Open the notebook in Colab:  
   👉 [mini_project3.ipynb](./mini_project3.ipynb)
2. Click “**Runtime → Run all**” to reproduce all figures and metrics.

### 💻 Local Setup
To reproduce locally:
```bash
git clone https://github.com/XueyiLiu11/STATGR5243.git
cd STATGR5243
pip install -r requirements.txt
jupyter notebook mini_project3.ipynb
