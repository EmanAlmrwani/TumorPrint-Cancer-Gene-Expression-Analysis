# TumorPrint — Cancer Gene Expression Analysis

**Exploring gene expression patterns across five cancer types using data analytics and machine learning.**

TumorPrint is a bioinformatics and data science project that uses RNA sequencing (RNA-Seq) data to explore molecular differences among five labeled tumor types. It combines data quality assessment, statistical analysis, visualization, dimensionality reduction, and supervised machine learning.

## Key results

| Metric | Result |
|---|---:|
| Tumor samples | 801 |
| Original gene expression features | 20,531 |
| Features after exploratory cleaning | 20,264 |
| Features removed (constant) | 267 |
| Random Forest test accuracy | **98.14%** |
| Balanced test accuracy | **97.32%** |
| Correct predictions | 158 / 161 |
| PCA explained variance (2 components) | 57.69% |

The results above are the recorded outputs of the supplied notebook, evaluated on one stratified 80/20 split (640 training samples and 161 test samples). Feature selection and constant-feature removal for classification are fitted on the training partition only.

## Dataset

Source: UCI Machine Learning Repository — [Gene Expression Cancer RNA-Seq (dataset 401)](https://archive.ics.uci.edu/dataset/401/gene+expression+cancer+rna+seq), derived from The Cancer Genome Atlas (TCGA).

| Cancer type | Label | Samples |
|---|---|---:|
| Breast invasive carcinoma | BRCA | 300 |
| Kidney renal clear cell carcinoma | KIRC | 146 |
| Lung adenocarcinoma | LUAD | 141 |
| Prostate adenocarcinoma | PRAD | 136 |
| Colon adenocarcinoma | COAD | 78 |

The notebook downloads the data from UCI. Raw data is not bundled with this repository.

![Sample distribution](results/cancer_type_distribution.png)

## Analysis workflow

1. Download and load the RNA-Seq dataset and cancer labels.
2. Assess missing values, duplicate sample IDs, infinite values, constant features, and label alignment.
3. Remove 267 constant features for exploratory analysis.
4. Explore class distributions, summary statistics and highly variable gene features.
5. Visualize the 20 highest-variance features and compare expression across tumor types.
6. Apply one-way ANOVA with Benjamini–Hochberg FDR correction and calculate eta-squared effect sizes.
7. Use PCA to visualize the selected gene expression features.
8. Train a Random Forest pipeline with training-only variance filtering and SelectKBest (ANOVA F-statistic, 20 features), then evaluate on the held-out test set.

## Visual results

### Gene expression heatmap

The heatmap shows standardized mean expression of the 20 most variable gene features across the five tumor types.

![Gene expression heatmap](results/gene_expression_heatmap.png)

### Principal component analysis

The first two principal components explain 57.69% of the variance in the 20 selected features. The plot is exploratory, not an independent validation of model performance.

![PCA scatter plot](results/pca.png)

### Classification performance

The Random Forest uses 100 trees, balanced class weights, and a fixed random seed of 42. The test-set results show 158 correct predictions and three misclassifications.

![Confusion matrix](results/confusion_matrix.png)

## How to run

Use Google Colab or Jupyter with Python 3.12 or newer and an internet connection.

```bash
python -m pip install -r requirements.txt
jupyter notebook TumorPrint_Gene_Expression_Analysis.ipynb
```

Run the notebook cells in order. The first cell downloads and extracts the UCI dataset.

## Repository structure

```text
TumorPrint-Cancer-Gene-Expression-Analysis/
├── README.md
├── TumorPrint_Gene_Expression_Analysis.ipynb
├── TumorPrint_Report.pdf
├── requirements.txt
├── .gitignore
└── results/
    ├── cancer_type_distribution.png
    ├── gene_expression_heatmap.png
    ├── pca.png
    └── confusion_matrix.png
```

The [project report](TumorPrint_Report.pdf) provides the original research objectives, methodology, findings, recommendations and study limitations in Arabic.

## Tools

Python · Pandas · NumPy · Matplotlib · Seaborn · SciPy · Statsmodels · Scikit-learn · Google Colab

## Limitations

This is an exploratory research and portfolio project, not a clinical diagnostic tool. The evaluation uses a single dataset and a single held-out split; external validation and cross-validation would be needed to establish broader generalizability. The ANOVA results are exploratory, on selected high-variance features; very small displayed p-values may be rounded to zero. Anonymous feature IDs such as `gene_9175` do not establish biological gene identity or clinical biomarker status.

## References

- UCI Machine Learning Repository, Gene Expression Cancer RNA-Seq (dataset 401).
- The Cancer Genome Atlas (TCGA), National Cancer Institute.
- Scikit-learn documentation.
