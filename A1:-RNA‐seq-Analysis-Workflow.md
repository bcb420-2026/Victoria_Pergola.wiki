
## Overview

An outline of my approach to analyzing paired RNA-seq data from the NEXTEND clinical trial, which investigated nintedanib treatment in early-stage breast cancer. The dataset includes 108 samples (54 patients × 2 timepoints: baseline and post-treatment). 

Note: See journal entry "A1 Dataset Selection" for more details.

---

## Installing Relevant Packages

- **Data retrieval**: GEOquery, readr
- **Gene annotation**: biomaRt  
- **Differential expression**: edgeR
- **Data manipulation**: dplyr, tidyr, tibble
- **Visualization**: ggplot2, ggrepel, patchwork, ComplexHeatmap, circlize
- **Reporting**: knitr, rmarkdown


Useful tips:
- Used `setdiff()` to avoid reinstalling packages that were already installed
- BiocManager handles Bioconductor dependencies automatically, which is much cleaner than manual installation.

---

## Data Acquisition from GEO

### Downloading the Data

```r
if(!file.exists("GSE255359/GSE255359_RAW_RNAseq_counts.csv.gz")) {
  getGEOSuppFiles("GSE255359", makeDirectory = TRUE)
}
```

Useful tips:
- `file.exists()` prevents re-downloading 50+ MB files every time I knit the document
- The supplementary file contains the count matrix already - no need to process raw FASTQ files


## Initial Quality Assessment
I began by assessing sequencing depth across samples through library size analysis. All samples fell within an acceptable 2.7-fold range, indicating consistent sequencing quality and no need for sample exclusion. A unimodal, slightly right-skewed library size distribution further supported the absence of batch effects.

---

## Gene Identifier Mapping
Because the count matrix used Ensembl gene IDs, I mapped these to HGNC gene symbols using **biomaRt** to improve interpretability. Unmapped genes were retained until low-expression filtering to avoid prematurely discarding potentially novel transcripts. For duplicate gene symbols, I kept the most highly expressed Ensembl ID, a standard and biologically sensible approach.

---

## Normalization and Filtering
I selected **TMM normalization** (edgeR) because it corrects for both library size and compositional bias and integrates naturally with downstream differential expression testing. Lowly expressed genes were removed using `filterByExpr()`, leaving 16,413 reliably expressed genes. Visualization with violin plots confirmed that normalization successfully aligned expression distributions across samples.

---

## Sample Quality Control
Quality control analyses showed strong technical reproducibility. Within-group correlations exceeded 0.83, and slightly lower correlations across treatment conditions reflected real biological effects. Dispersion estimation yielded a BCV of ~0.64, consistent with heterogeneous human tumour samples. An MDS plot showed clear separation by treatment status, confirming that treatment was the dominant source of variation and that batch effects were minimal.

---

## Differential Expression Analysis
Differential expression testing was performed using edgeR’s **quasi-likelihood framework**, chosen for its robust error control in clinical datasets. Visualization with volcano plots and heatmaps revealed strong, biologically coherent treatment effects, including extracellular matrix remodelling and suppression of proliferative pathways.

---

## Key Takeaways
This assignment reinforced the importance of:
- Careful quality control at every step
- Matching statistical methods to the data type
- Using visualization as a diagnostic and interpretive tool


