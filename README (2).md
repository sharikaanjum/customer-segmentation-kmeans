# 🛍️ Customer Segmentation using K-Means Clustering

![Python](https://img.shields.io/badge/Python-3.9+-blue?logo=python)
![scikit-learn](https://img.shields.io/badge/scikit--learn-1.0+-orange?logo=scikit-learn)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-orange?logo=jupyter)
![Status](https://img.shields.io/badge/Status-Complete-brightgreen)

> Unsupervised machine learning project that segments mall customers into 5 distinct behavioral groups using K-Means clustering — enabling targeted marketing strategies for each segment.

---

## 📌 Project Overview

Businesses need to understand their customers to market effectively. This project applies **K-Means clustering** to group 200 mall customers based on their **Annual Income** and **Spending Score** — revealing hidden patterns that drive smarter business decisions.

---

## 📊 Key Results

| Segment | Customers | Avg Income | Avg Spend Score | Strategy |
|---|---|---|---|---|
| ⭐ Target Customers | ~40 | High | High | Premium loyalty programmes |
| 💡 Potential Targets | ~40 | High | Low | Personalised conversion campaigns |
| 🛒 Impulsive Buyers | ~35 | Low | High | Flash sales, FOMO marketing |
| 📊 Standard Customers | ~40 | Medium | Medium | Retention + upsell |
| 💸 Careful Spenders | ~45 | Low | Low | Budget deals, value packs |

**Silhouette Score: ~0.55** — indicating well-separated, meaningful clusters.

---

## 🖼️ Visualisations

### Cluster Scatter Plot
<img width="644" height="466" alt="Screenshot 2026-11-28 184555" src="https://github.com/user-attachments/assets/c28cf94f-49ee-43e1-9eb8-46c42b887158" />

### Cluster Size Distribution
<img width="1286" height="637" alt="image" src="https://github.com/user-attachments/assets/2dd8dfb9-9370-431e-9c67-f47bc31e58b1" />

### Cluster Profile Heatmap
<img width="1099" height="507" alt="image" src="https://github.com/user-attachments/assets/d9777505-7b9f-489c-8da9-43793f8fda6a" />

### Silhouette Analysis
<img width="1156" height="767" alt="image" src="https://github.com/user-attachments/assets/1f8d9b6f-4275-4150-87e5-90270c33ad6d" />

---

## 🗂️ Project Structure

```
customer-segmentation/
│
├── Mall_Customers.csv                    # Raw dataset (200 customers)
├── customers_with_clusters.csv           # Dataset with cluster labels
│
├── customer_segmentation_eda.ipynb       # Phase 1 & 2: Setup + EDA
├── customer_segmentation_kmeans.ipynb    # Phase 3 & 4: Preprocessing + K-Means
├── customer_segmentation_viz.ipynb       # Phase 5: Polished visualisations
│
├── viz_01_hero_clusters.png
├── viz_02_cluster_sizes.png
├── viz_03_profile_heatmap.png
├── viz_04_silhouette.png
│
└── README.md
```

---

## 🔧 Tech Stack

| Tool | Purpose |
|---|---|
| Python 3.9+ | Core language |
| Pandas & NumPy | Data manipulation |
| Matplotlib & Seaborn | Visualisation |
| Scikit-learn | K-Means, StandardScaler, Silhouette Score |
| Jupyter Notebook | Development environment |

---

## 🚀 How to Run

**1. Clone the repo**
```bash
git clone https://github.com/sharikaanjum/customer-segmentation-kmeans
cd customer-segmentation-kmeans
```

**2. Install dependencies**
```bash
pip install pandas numpy matplotlib seaborn scikit-learn jupyter
```

**3. Run notebooks in order**
```bash
jupyter notebook
```
Open and run:
1. `customer_segmentation_eda.ipynb`
2. `customer_segmentation_kmeans.ipynb`
3. `customer_segmentation_viz.ipynb`

---

## 📈 Methodology

```
Raw Data → EDA → StandardScaler → Elbow Method → K-Means (k=5) → Silhouette Validation → Business Insights
```

1. **EDA** — Explored distributions, correlations, and visual patterns
2. **Preprocessing** — StandardScaler applied (K-Means is distance-based)
3. **Elbow Method** — WCSS plotted for k=1–10, optimal k=5 identified
4. **K-Means Clustering** — `k-means++` initialisation, `n_init=10`, `random_state=42`
5. **Validation** — Silhouette Score confirms cluster quality
6. **Insights** — Each cluster mapped to a business strategy

---

## 📚 Dataset

- **Source:** [Mall Customer Segmentation Data — Kaggle](https://www.kaggle.com/datasets/vjchoudhary7/customer-segmentation-tutorial-in-python)
- **Size:** 200 rows × 5 columns
- **Features:** CustomerID, Gender, Age, Annual Income (k$), Spending Score (1–100)

---

## 💼 Resume Line

> *Implemented customer segmentation using K-Means clustering on mall customer data, identifying 5 distinct behavioral groups with a Silhouette Score of 0.55, enabling targeted marketing strategies per segment.*

---

## 🙋 Author

**Sharika Anjum **  
[LinkedIn]-- https://www.linkedin.com/in/sharika-anjum-5b67712b5/
[GitHub]-- https://github.com/sharikaanjum
