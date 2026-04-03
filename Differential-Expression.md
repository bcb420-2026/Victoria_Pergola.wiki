
**Exercise repo:** `in_class_exercises/differential_expression`
**Primary GEO records:** GSE233947 and GSE240829

---

## Step 1: Set up and render workflow

The `differential_expression` exercise was already present in my student repository, so I worked directly in:

- `in_class_exercises/differential_expression/`

Render command used (from the project root in Docker):

```r
bookdown::render_book(".")
```

I fixed several blocking bugs (see Step 4) and then ran the full book to completion. All 10 chapters executed and outputs were written to `docs/`.

---

## Step 2: Dataset 1 — GSE233947 (CTG-treated cells)

Reference: https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE233947

### Dataset overview

GSE233947 measures gene expression in three CTG-responsive cell lines (900CTG, 1150CTG, 1450CTG) treated at two doses (3CTG and 20CTG) compared to untreated controls (NT). The design is fully crossed: 3 cell lines × 3 conditions = 9 samples.

### QC and filtering

```r
# Filtering with edgeR::filterByExpr + TMM normalization
dge <- DGEList(counts = count_mat, group = meta$treatment)
keep <- filterByExpr(dge)
dge_f <- dge[keep, , keep.lib.sizes = FALSE]
dge_f <- calcNormFactors(dge_f, method = "TMM")
```

- Genes before filtering: **62,248**
- Genes after filtering: **14,704**
- Samples: **9**

HGNC mapping results from the current render run:

- Unique Ensembl IDs: **62,249**
- Mapped to HGNC symbol: **40,177**
- Unmapped: **22,072**
- Mapped proportion: **0.6454**

The MDS plot colored by treatment shows limited separation of treatment groups along dim 1 (33%), with cell line accounting for more variation along dim 2 (27%). This foreshadows that cell line is an important blocking factor in the model.

### D1 limma-voom results

Three contrasts were tested: 3CTG vs NT, 20CTG vs NT, and 20CTG vs 3CTG.

```r
design <- model.matrix(~ 0 + treatment + cellline, data = meta)
v <- voom(dge_f, design)
fit <- lmFit(v, design)
fit2 <- contrasts.fit(fit, contrasts = contr)
fit2 <- eBayes(fit2)
res_3_vs_nt   <- topTable(fit2, coef = "3CTGvsNT",   n = Inf, sort.by = "P")
res_20_vs_nt  <- topTable(fit2, coef = "20CTGvsNT",  n = Inf, sort.by = "P")
res_20_vs_3   <- topTable(fit2, coef = "20CTGvs3CTG", n = Inf, sort.by = "P")
```

Significant DEGs (adj.P < 0.05):

| Contrast | Total | Up | Down |
|---|---|---|---|
| 3CTG vs NT | 145 | 111 | 34 |
| 20CTG vs NT | 197 | 159 | 38 |
| 20CTG vs 3CTG | 0 | — | — |

### D1 edgeR QLF results

```r
fit <- glmQLFit(dge_f, design)
qlf_3_vs_nt  <- glmQLFTest(fit, contrast = contr[, "3CTGvsNT"])
qlf_20_vs_nt <- glmQLFTest(fit, contrast = contr[, "20CTGvsNT"])
qlf_20_vs_3  <- glmQLFTest(fit, contrast = contr[, "20CTGvs3CTG"])
```

Significant DEGs (FDR < 0.05):

| Contrast | Total | Up | Down |
|---|---|---|---|
| 3CTG vs NT | 227 | 171 | 56 |
| 20CTG vs NT | 308 | 238 | 70 |
| 20CTG vs 3CTG | 0 | — | — |

### D1 DESeq2 results

```r
dds <- DESeqDataSetFromMatrix(countData = count_mat, colData = meta,
                               design = ~ cellline + treatment)
dds <- DESeq(dds)
res_20_vs_nt <- results(dds, contrast = c("treatment", "20CTG", "NT"))
res_3_vs_nt  <- results(dds, contrast = c("treatment", "3CTG",  "NT"))
res_20_vs_3  <- results(dds, contrast = c("treatment", "20CTG", "3CTG"))
```

Significant DEGs (padj < 0.05):

| Contrast | Total | Up | Down |
|---|---|---|---|
| 3CTG vs NT | 394 | 273 | 121 |
| 20CTG vs NT | 569 | 409 | 160 |
| 20CTG vs 3CTG | 0 | — | — |

### Top DEGs for 20CTG vs NT (edgeR)

Top 10 genes ordered by FDR:

| HGNC | logFC | FDR |
|---|---|---|
| RSAD2 | 7.39 | 8.95e-04 |
| POU2F2 | 5.42 | 8.95e-04 |
| BST2 | 4.85 | 8.95e-04 |
| EPHA2 | 3.51 | 8.95e-04 |
| HERC5 | 5.13 | 9.68e-04 |
| TRIM14 | 2.89 | 1.26e-03 |
| TNFRSF10C | 3.77 | 1.37e-03 |
| ISG15 | 4.54 | 1.37e-03 |
| OASL | 5.35 | 1.56e-03 |
| USP18 | 3.09 | 1.56e-03 |

Top 10 genes for 20CTG vs NT by DESeq2 (padj):

| HGNC | log2FC | padj |
|---|---|---|
| ISG15 | 4.54 | 2.98e-27 |
| BST2 | 4.90 | 4.34e-21 |
| MX1 | 4.41 | 4.69e-21 |
| IFI6 | 4.29 | 1.16e-20 |
| TRIM14 | 2.88 | 3.60e-18 |
| RSAD2 | 7.35 | 3.60e-18 |
| IFI27 | 4.14 | 3.60e-18 |
| OAS3 | 4.10 | 6.12e-17 |
| EPHA2 | 3.50 | 6.15e-16 |
| BATF2 | 4.36 | 2.52e-15 |

The leading DEGs are overwhelmingly interferon-stimulated genes (ISGs): ISG15, BST2, MX1, IFI6, RSAD2, OASL, IFI27, HERC5, and TRIM14 are all canonical ISGs, and BATF2 is a transcription factor that activates under IFN-γ signalling. This pattern is consistent with CTG treatment triggering innate immune activation in these cell lines.

Notably, the 20CTG vs 3CTG contrast yields **zero significant DEGs** by all three methods. This suggests the transcriptional response saturates at the 3CTG dose with no detectable further change at 20CTG.

The heatmap of top-50 edgeR genes clusters NT samples cleanly away from CTG-treated samples, with a less clear separation of 3CTG from 20CTG — visually consistent with the null result for that contrast.

Snippet used to summarize hit counts:

```r
cat("20CTG_vs_NT sig (FDR<0.05):",
    sum(tab_20_vs_nt$FDR < 0.05, na.rm = TRUE), "\n")
cat("  up:",
    sum(tab_20_vs_nt$FDR < 0.05 & tab_20_vs_nt$logFC > 0, na.rm = TRUE), "\n")
cat("  down:",
    sum(tab_20_vs_nt$FDR < 0.05 & tab_20_vs_nt$logFC < 0, na.rm = TRUE), "\n")
```

---

## Step 3: Dataset 2 — GSE240829 (ovarian cancer primary vs metastatic)

Reference: https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE240829

### Dataset overview

GSE240829 contains salmon-quantified counts from ovarian cancer tumour biopsies from 20 patients. Each patient has one or more samples collected from different anatomical sites. The contrast of interest is status 0 (primary tumour site) vs status 1 (metastatic tumour site).

### QC and filtering

```r
dge2 <- DGEList(counts = count_mat, group = meta$status)
keep2 <- filterByExpr(dge2)
dge2_f <- dge2[keep2, , keep.lib.sizes = FALSE]
dge2_f <- calcNormFactors(dge2_f, method = "TMM")
```

- Genes before filtering: **33,969**
- Genes after filtering: **13,041**
- Samples after subsetting to status 0/1: **33** (21 status-0, 12 status-1)

HGNC mapping results: **0/33,969 mapped** (rechecked after rerunning the full book and one additional targeted D2 mapping retry; raw Ensembl IDs with version suffixes were used throughout for D2).

The sample composition bar charts show extreme location heterogeneity within the status-0 group (l_ovary = 8, omentum = 4, r_ovary = 4, and 9 other sites). The MDS plot coloured by status shows complete intermingling of status-0 and status-1 samples, with no visible treatment-related clustering. Both leading logFC dimensions together explain only **12% of variance each**, indicating high residual variance not captured by any single source.

### D2 limma-voom results

```r
design2 <- model.matrix(~ 0 + status, data = meta)
v2 <- voom(dge2_f, design2)
fit2_d2 <- lmFit(v2, design2)
fit2_d2 <- contrasts.fit(fit2_d2, contrasts = contr2)
fit2_d2 <- eBayes(fit2_d2)
res_0_vs_1 <- topTable(fit2_d2, coef = "status0vs1", n = Inf, sort.by = "P")
```

Significant DEGs (adj.P < 0.05): **0**

The minimum adjusted p-value across all 13,041 tested genes is **0.967**, and the volcano plot shows a dense, symmetric cloud of points well below the significance threshold with no genes crossing it.

### D2 edgeR QLF results

Significant DEGs (FDR < 0.05): **0**

### D2 DESeq2 results (rounded counts)

```r
dds2 <- DESeqDataSetFromMatrix(countData = round(count_mat),
                                colData = meta, design = ~ status)
dds2 <- DESeq(dds2)
res_0_vs_1 <- results(dds2, contrast = c("status", "0", "1"))
```

Significant DEGs (padj < 0.05): **0**


---

## Step 4: Comparison of methods — Dataset 1

| Method | 3CTG vs NT | 20CTG vs NT | 20CTG vs 3CTG |
|---|---|---|---|
| limma-voom | 145 | 197 | 0 |
| edgeR QLF | 227 | 308 | 0 |
| DESeq2 | 394 | 569 | 0 |

All three methods agree on direction: more DE genes at the higher dose, predominantly upregulated, and zero signal for the dose-vs-dose comparison. DESeq2 calls substantially more hits than limma-voom or edgeR in this small-n (n=3 per group) setting, which is expected: DESeq2 uses a shrinkage estimator that can be more permissive at low replicate counts. All three methods share the same top biological theme (ISG upregulation), so the calls are consistent qualitatively even where they differ in raw hit counts.

---

## Step 5: Code fixes required to complete activities

The exercises required five categories of fixes before the book would render completely.

### A) BioMart robustness (D1_01, D2_01)

Initial render attempts crashed with:

```
Error: Could not connect to mysql database ensembl_mart_115
```

Fix: added mirror fallback and cache-backed safe mapping, matching the pattern used in the id_mapping exercises.

```r
connect_ensembl <- function() {
  mirrors <- c("www", "useast", "uswest", "asia")
  for (m in mirrors) {
    mart <- tryCatch(
      biomaRt::useEnsembl(biomart = "genes",
                          dataset = "hsapiens_gene_ensembl",
                          mirror = m),
      error = function(e) NULL
    )
    if (!is.null(mart)) return(mart)
  }
  NULL
}

safe_map_to_hgnc <- function(ids, cache_key) {
  cleaned   <- unique(strip_ensembl_version(ids))
  cleaned   <- cleaned[grepl("^ENSG", cleaned)]
  cache_file <- file.path("cache", paste0("hgnc_map_", cache_key, ".rds"))
  mart <- connect_ensembl()
  if (!is.null(mart)) {
    live_map <- tryCatch(
      biomaRt::getBM(attributes = c("ensembl_gene_id", "hgnc_symbol"),
                     filters = "ensembl_gene_id",
                     values = cleaned, mart = mart),
      error = function(e) NULL
    )
    if (!is.null(live_map)) { saveRDS(live_map, cache_file); return(live_map) }
  }
  if (file.exists(cache_file)) return(readRDS(cache_file))
  tibble::tibble(ensembl_gene_id = cleaned, hgnc_symbol = NA_character_)
}
```

### B) Undefined counts_mapped in QC chapters (D1_02, D2_02)

```r
# Before (broken): counts_mapped was never loaded in this chapter
counts_mapped_filtered <- counts_mapped[counts_mapped$ensembl_gene_id %in%
                            rownames(dge_f$counts), ]

# After (fixed): use mappings from the loaded RDS
counts_mapped_filtered <- mappings[mappings$ensembl_gene_id %in%
                            rownames(dge_f$counts), ]
```

### C) DESeq2 metadata column typo (D1_05)

```r
# Before
stopifnot(all(colnames(count_mat) == meta$sample))

# After
stopifnot(all(colnames(count_mat) == meta$samples))
```

### D) edgeR glmLRT and volcano object names (D2_04)

```r
# Before (wrong object)
glmtest_0_vs_1 <- edgeR::glmLRT(fit, contrast = contr[, "status0vs1"])
ggplot(tab, aes(...))

# After
glmtest_0_vs_1 <- edgeR::glmLRT(glmfit_0_vs_1, contrast = contr[, "status0vs1"])
ggplot(tab_glm, aes(...))
```

### E) DESeq2 result object names (D2_05)

```r
# Before (copied D1 variable names)
summary(res_20_vs_nt)
saveRDS(list(..., res_20_vs_nt = res_20_vs_nt, ...), ...)

# After
summary(res_0_vs_1)
saveRDS(list(meta = meta, dds = dds, res_0_vs_1 = res_0_vs_1), ...)
```

---

## Challenges

### BioMart service instability

I encountered the BioMart connection failure pattern from the id_mapping exercises again here. The same mirror-fallback + cache strategy was applied to both D1 and D2 get-data chapters.

The D2 BioMart mapping remained unavailable in the latest rerun and one additional targeted retry (still 0/33,969 HGNC-mapped IDs), leaving all D2 genes as Ensembl IDs with version suffixes. This is a limitation of the D2 results section: gene-name level summaries and pathway-style interpretation remain limited until BioMart mapping succeeds and is cached.


---

## File references

- Tutorial bookdown config: `in_class_exercises/differential_expression/_bookdown.yml`
- Dataset 1 get-data + BioMart hardening: `in_class_exercises/differential_expression/D1_01-get-data.Rmd`
- Dataset 1 QC fix: `in_class_exercises/differential_expression/D1_02-qc-filtering.Rmd`
- Dataset 1 DESeq2 fix: `in_class_exercises/differential_expression/D1_05-deseq2.Rmd`
- Dataset 2 get-data + BioMart hardening: `in_class_exercises/differential_expression/D2_01-get-data.Rmd`
- Dataset 2 QC fix: `in_class_exercises/differential_expression/D2_02-qc-filtering.Rmd`
- Dataset 2 edgeR fix: `in_class_exercises/differential_expression/D2_04-edgeR.Rmd`
- Dataset 2 DESeq2 fix: `in_class_exercises/differential_expression/D2_05-deseq2.Rmd`
- Rendered book: `in_class_exercises/differential_expression/docs/index.html`
