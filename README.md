# Whole-blood gene expression in coronary artery disease

**Yizhou Wang · BMIN 5030 Final Project**

## Project overview

This project examines whether whole-blood gene expression differs between patients with coronary artery disease (CAD) and asymptomatic controls, and whether a small gene panel can distinguish the two groups. The analysis uses [GEO dataset GSE42148](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE42148), which contains Agilent microarray data from 24 participants: 11 controls, seven patients with stable angina, and six with myocardial infarction.

The analysis includes expression quality control, principal component analysis, hierarchical clustering, and probe-level differential expression. Logistic regression and random forest were evaluated using a prespecified panel of **S100A8, S100A12, and CLEC4E** with leave-one-out cross-validation.

## Main findings

Of 42,405 probes tested, 29 showed differential expression between CAD cases and controls at a false discovery rate below 0.05. The three-gene panel showed limited discrimination in this cohort. The area under the ROC curve was **0.615** for logistic regression and **0.497** for random forest.

## Repository contents

| File | Description |
|---|---|
| [`5030FINAL.qmd`](5030FINAL.qmd) | Quarto source containing the report and R code |
| [`5030FINAL.html`](5030FINAL.html) | Rendered report with figures, tables, and references |

Download `5030FINAL.html` and open it in a browser to read the report.

## Reproducing the analysis

The report requires R, Quarto, and the R packages `ggplot2`, `randomForest`, `pROC`, and `limma`. Install any missing packages in the R console:

```r
install.packages(c("ggplot2", "randomForest", "pROC"))

if (!requireNamespace("BiocManager", quietly = TRUE)) {
  install.packages("BiocManager")
}

BiocManager::install("limma")
```

Open `5030FINAL.qmd` in RStudio and click **Render**, or run the following command from the repository directory:

```bash
quarto render 5030FINAL.qmd
```

The report uses `GSE42148_RAW.tar` if it is present beside the `.qmd` file. Otherwise, the code downloads the archive from GEO and extracts the expression files and platform annotation needed for the analysis. Keep any images referenced by the `.qmd` at their original relative paths so they are available when re-rendering.
