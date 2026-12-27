# Machine Learning — Assignment 4

This repository contains the analytical report and Python implementations for **Machine Learning Homework 4**, covering **Clustering**, **Dimensionality Reduction**, **Feature Selection**, and **Image Segmentation**.

## Topics Covered

### 1. Theoretical & Analytical Foundations (Questions 1–6)
* **Clustering Algorithms (Questions 1–2):**
  * Manual execution of a full **K-Means** iteration (Euclidean distances, assignments, and centroid updates).
  * Complexity and outlier-robustness analysis of **Single vs. Complete Linkage** in Agglomerative Clustering, with manual distance matrix computation and dendrogram construction.
* **Dimensionality Reduction & Formal Theory (Questions 3–5):**
  * Geometric comparison of **PCA**, **Kernel PCA**, and **LDA** across four data scenarios (Gaussian, concentric circles, high-dimensional overlapping, and noisy features).
  * Formal proofs that LDA yields at most $C - 1$ discriminant directions ($\text{rank}(S_B) \le C - 1$) and derivation of the **Kernel PCA** eigenvalue problem and out-of-sample projection.
  * Step-by-step manual computation of 2-class **LDA** ($S_W$, $S_B$, optimal projection vector, and 1D projections).
* **Feature Selection Theory (Question 6):**
  * Analysis of greedy sequential methods (**SFS**, **SBS**, **Bidirectional/Stepwise**), **RFE**, and **L1 (Lasso)** regularization in terms of global optimality, feature interactions, correlation sensitivity, and computational cost.

### 2. Practical Implementations (Questions 7–9)
* **PCA, LDA & Kernel PCA on Structured Data (Question 7):**
  * **Iris Dataset:** Standardized 4D features and applied 2D **PCA**, retaining **95.81%** of total variance (PC1: 72.96%, PC2: 22.85%); compared unsupervised PCA with supervised **LDA** for class separability.
  * **Nested Circles:** Generated 400 nonlinearly separable samples (`make_circles`) and demonstrated why linear PCA fails while **RBF Kernel PCA** ($\gamma = 10$) separates the two classes.
* **Feature Selection on a Real Dataset (Question 8):**
  * Analyzed the Heart Disease dataset (`heart.csv`, 1,025 samples, 13 features) using correlation filtering (max correlation 0.58; no pairs $> 0.85$) and a standardized **Logistic Regression** baseline (**80.98%** test accuracy).
  * Compared **Mutual Information (MI)** (peaking at **82.93%** accuracy with top-11 features), **RFE** (**81.95%** with 11 features), **RFECV** (5-fold Stratified CV selecting 12 features, dropping `fbs`), **L1 Logistic Regression (Lasso)** ($C = 0.05$, **82.44%** accuracy, zeroing `fbs`), and exploratory **PCA** (9, 10, and 12 components for 80%, 90%, and 95% variance).
* **Image Segmentation — K-Means vs. GMM (Question 9):**
  * Mapped RGB images (`321×481×3`) into a normalized 5D feature space (spatial coordinates + RGB intensities) and segmented two scenes (airplane & bird on branches) for $K \in \{2, 3, 4, 5\}$.
  * Showed that **GMM (EM)** captures elliptical clusters and produces smoother, more coherent object boundaries on complex textures compared to **K-Means**.

## Repository Structure
* `HW4.pdf` — Complete analytical solutions, mathematical proofs, dendrograms, feature selection comparisons, and segmentation visualizations.
* `Q7_PCA_KernelPCA.ipynb` — PCA, LDA, and RBF Kernel PCA implementations on Iris and nested circles datasets *(نام دقیق فایل نوت‌بوک سوال ۷ را جایگزین کنید)*.
* `Q8_Feature_Selection.ipynb` — Correlation filtering, MI, RFE, RFECV, L1 Lasso, and PCA on `heart.csv` *(نام دقیق فایل نوت‌بوک سوال ۸ را جایگزین کنید)*.
* `Q9_Image_Segmentation.ipynb` — K-Means and GMM (EM) image segmentation *(نام دقیق فایل نوت‌بوک سوال ۹ را جایگزین کنید)*.

## Tools & Libraries
* **Language & Environment:** Python 3, Jupyter Notebook
* **Libraries:** `NumPy`, `Pandas`, `scikit-learn`, `Matplotlib`
```[cite: 166, 167, 168, 169, 225, 226, 227]

فقط در بخش `Repository Structure`، نام واقعی سه فایل `.ipynb` خودتان را جایگزین کنید.
