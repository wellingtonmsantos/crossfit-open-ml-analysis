# CrossFit Open Performance Analysis — Unsupervised ML Clustering

> **MBA Dissertation** · Data Science & Analytics · USP ESALQ

This project applies unsupervised machine learning to 13 years of CrossFit Open competition data (2011–2024) to identify distinct athlete performance profiles based on workout execution patterns. The full analysis pipeline covers data collection, cleaning, feature engineering, statistical analysis, and multiple clustering approaches.

---

## Objectives

- Discover natural athlete segments hidden in real competition data
- Compare clustering methods suited for mixed (numerical + categorical) data
- Validate clusters through statistical tests and interpret results

---

## Methods & Techniques

| Technique | Purpose |
|---|---|
| **K-means** | Baseline clustering on continuous features |
| **K-prototypes** | Clustering with mixed-type data (numerical + categorical) |
| **MCA** (Multiple Correspondence Analysis) | Dimensionality reduction for categorical variables |
| **PCA** (Principal Component Analysis) | Dimensionality reduction for continuous variables |
| **Gower Distance** | Similarity metric for heterogeneous datasets |
| **Factor Analysis** | Latent variable identification |
| **Statistical Tests** (Kruskal-Wallis, Dunn) | Cluster validation |

---

## Tech Stack

- **Python 3.10+**
- **pandas** / **numpy** — data manipulation
- **scikit-learn** — K-means, PCA, preprocessing
- **kmodes** — K-prototypes for mixed data
- **prince** — MCA / Factor Analysis of Mixed Data (FAMD)
- **factor-analyzer** — Factor Analysis
- **gower** — Gower distance matrix
- **matplotlib** / **seaborn** / **plotly** — visualization
- **scipy** / **statsmodels** / **scikit-posthocs** — statistical testing
- **Jupyter Notebook** — interactive analysis

---

## Dataset

The dataset covers **CrossFit Open competitions from 2011 to 2024**, comprising:

- **~100 individual workout files** — one per event per year (Open 11.1 through 24.3)
- **Workout types**: AMRAP, EMOM, For Time, For Load, Tabata
- **Features**: exercise modalities, movement categories, rep schemes, load targets, time caps

The raw data was scraped and manually organized from public competition records, then processed through a multi-step cleaning and feature engineering pipeline.

---

## Repository Structure

```
├── notebooks/
│   ├── 1-Limpeza_featuring.ipynb       # Data cleaning & initial feature engineering
│   ├── 1.1-Featuring.ipynb             # Extended feature engineering
│   ├── 2-Análises.ipynb                # Exploratory analysis & statistical tests
│   ├── 3-Relação_variáveis.ipynb       # Variable relationships & correlation
│   ├── 3.1-K-means.ipynb               # K-means clustering
│   ├── 4-K-prototypes.ipynb            # K-prototypes (mixed data) clustering
│   ├── 4-A-MCA_PCA.ipynb               # MCA & PCA dimensionality reduction
│   ├── All-TCC-Analysis.ipynb          # Consolidated full analysis
│   └── ...                             # Intermediate pipeline notebooks
│
├── data/
│   ├── raw/
│   │   ├── workouts/                   # Individual workout files (Open 11.1 → 24.3)
│   │   ├── amrap.csv / emom.csv / ...  # Workouts split by type
│   │   └── dados_combinados_detalhado  # Full merged dataset
│   └── processed/
│       ├── 2.2-Movements_analysis_NO_NAN.xlsx
│       ├── df_analysis_sum.xlsx
│       ├── df_merged_reps.xlsx
│       └── validation_df_export.xlsx
│
├── results/
│   ├── cluster.png                     # Cluster visualization
│   ├── cluster-along-years.png         # Cluster distribution over years
│   ├── fatores-variavel.png            # Factor loadings chart
│   ├── Resumo_Estruturado_por_Cluster.csv
│   └── Resumo clusters.xlsx
│
├── requirements.txt
└── README.md
```

---

## How to Run

```bash
# 1. Clone the repository
git clone <repo-url>
cd crossfit-open-ml-analysis

# 2. Create and activate a virtual environment
python -m venv venv
source venv/bin/activate        # Linux/Mac
venv\Scripts\activate           # Windows

# 3. Install dependencies
pip install -r requirements.txt

# 4. Launch Jupyter
jupyter notebook

# 5. Start with the main analysis
# Open notebooks/All-TCC-Analysis.ipynb for the full pipeline
# Or follow the numbered notebooks sequentially
```

---

## Key Results

- **3–4 distinct athlete clusters** identified, stable across both K-means and K-prototypes
- Clusters differ significantly in **workout modality preference** (gymnastics vs. weightlifting vs. metabolic conditioning)
- **K-prototypes outperformed K-means** in capturing the mixed nature of the data
- MCA revealed that **movement category and rep format** are the strongest differentiating dimensions

---

## Author

**Wellington Martins dos Santos**
MBA in Data Science & Analytics — USP ESALQ
