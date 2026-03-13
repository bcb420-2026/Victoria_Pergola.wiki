# Assignment 2 Journal — Pathway Enrichment Analysis

**Dataset:** GSE255359 (Quintela-Fandino et al. 2024, *Clin Cancer Res*)

---


## Step 1: Preparing Gene Lists and Ranked File in R

Before running any enrichment tools, three gene lists and a ranked gene list were exported from the Assignment 1 differential expression results.

### Gene lists for ORA (g:Profiler)

Three plain text files were written (one gene per line, no header):
- `all_degs.txt` — all significant DEGs (FDR < 0.05, |log2FC| > 1)
- `up_genes.txt` — upregulated genes
- `down_genes.txt` — downregulated genes

Note: the exact gene counts will depend on which version of Ensembl biomaRt resolves at run time, as gene symbol mapping can differ slightly between Ensembl mirror and cache state. In this analysis the rendered notebook reported 1,791 total DEGs (973 up, 818 down) from the cached biomaRt mapping, not the 2,867 / 1,543 / 1,324 originally estimated. Always check the inline R values in the rendered output rather than relying on hardcoded counts.

```r
dir.create("results", showWarnings = FALSE)
writeLines(sig_genes$gene, "results/all_degs.txt")
writeLines(up_genes,       "results/up_genes.txt")
writeLines(down_genes,     "results/down_genes.txt")
```

### Ranked gene list for GSEA

The ranking metric was `sign(log2FC) × -log10(PValue)`. This is preferred over fold-change alone because it incorporates both effect size and statistical confidence. The file must be tab-separated with **no column headers** and two columns: gene symbol and score.

```r
write.table(
  data.frame(Gene = names(rank_vector), Score = rank_vector),
  file      = "results/ranked_gene_list.rnk",
  sep       = "\t",
  quote     = FALSE,
  row.names = FALSE,
  col.names = FALSE   # ← critical: GSEA will fail if headers are present
)
```

**Tip:** GSEA is very strict about the `.rnk` file format. No headers, no extra columns, tab-separated, gene symbols in the first column. If the file has a header row or extra whitespace, GSEA will either error or silently misread the scores.

---

## Step 2: Thresholded ORA with g:Profiler

**Tool:** g:Profiler web application
**URL:** https://biit.cs.ut.ee/gprofiler/gost

### What I did

The three gene lists were pasted into the g:Profiler web interface and queried with identical settings:

| Parameter | Value |
|---|---|
| Organism | Homo sapiens |
| Data sources | GO Biological Process, Reactome, WikiPathways |
| Significance threshold | Benjamini-Hochberg FDR |
| User threshold | 0.05 |
| Exclude IEA (electronic annotations) | Yes |
| Statistical domain scope | Only annotated genes |

Results were exported as CSV files using the **"Export as CSV"** button in the g:Profiler interface and saved as `ora_all.csv`, `ora_up.csv`, `ora_down.csv`.

### Loading results in R

The CSVs were loaded and filtered by gene set size (5–200) at read time:

```r
read_gprofiler_csv %
    filter(adjusted_p_value < ORA_FDR,
           term_size >= ORA_GENESET_MIN,
           term_size <= ORA_GENESET_MAX) %>%
    arrange(adjusted_p_value)
}
```

### Tips and things learned

- **The exported CSV column is `adjusted_p_value`, not `p_value`.** The web app's export and the R package `gprofiler2::gost()` use different column names. If you're loading web app CSVs into R and filtering programmatically, make sure to use `adjusted_p_value`.

- **Run upregulated and downregulated gene lists separately.** If you only query all DEGs together, the upregulated signal (which was much larger in this dataset: 91 terms vs. 21) dominates and the downregulated programme is invisible. Splitting the lists reveals that the two directions are enriched for completely different biological programmes — in this case, metabolic upregulation vs. integrin adhesion downregulation.

- **Gene set size filtering matters a lot.** Without restricting to 5–200 genes, the results are flooded with very broad, uninformative GO parent terms (e.g. "cellular process", "metabolic process") that technically pass FDR but have no interpretive value. Applying the size filter at load time (not after) keeps the results clean.

- **IEA exclusion is important for cleaner results.** Electronically inferred annotations are computationally predicted rather than experimentally verified. Including them adds noise, especially in GO:BP where many genes get IEA annotations by homology. Excluding them keeps results to higher-confidence associations.

- **Annotation database versions** can be retrieved programmatically in R using `gprofiler2::get_version_info(organism = "hsapiens")`, which returns the exact Ensembl, GO, Reactome, and WikiPathways versions used. This is useful for reproducibility reporting.

- **GO:BP dominated the results**, but a small number of Reactome terms also reached significance in the upregulated gene set. WikiPathways returned no significant terms. The dominance of GO:BP over curated pathway databases likely reflects that the differentially expressed genes are distributed broadly across many interconnected biological processes rather than concentrated in a single mechanistic Reactome pathway — GO:BP's hierarchical breadth captures distributed signals more effectively.

---

## Step 3: Non-Thresholded GSEA

**Tool:** GSEA Desktop Software v4.4.0 (Broad Institute)
**Download:** https://www.gsea-msigdb.org/gsea/downloads.jsp
**Documentation:** https://www.gsea-msigdb.org/gsea/doc/GSEAUserGuideFrame.html

### Gene set collection

The Bader Lab Human GO Biological Process gene set file was used:

`Human_GOBP_AllPathways_noPFOCR_no_GO_iea_September_01_2025_symbol.gmt`

**Download page:** https://download.baderlab.org/EM_Genesets/

This collection was chosen because:
1. It excludes IEA annotations (consistent with the ORA settings)
2. It excludes PFOCR (predicted functional orthologs), keeping annotations to experimentally supported associations
3. It is the standard input for the Cytoscape EnrichmentMap pipeline, making the GSEA → EnrichmentMap workflow seamless

The GMT file can be downloaded automatically in R:

```r
gmt_url  <- "https://download.baderlab.org/EM_Genesets/September_01_2025/Human/symbol/"
page     <- readLines(gmt_url)
rx       <- gregexpr(
  "(?<=<a href=\")(.*GOBP_AllPathways_noPFOCR_no_GO_iea.*\\.gmt)(?=\">)",
  page, perl = TRUE
)
gmt_file <- unlist(regmatches(page, rx))
download.file(paste0(gmt_url, gmt_file), destfile = dest_gmt_file)
```

### GSEA parameters

| Parameter | Value |
|---|---|
| Analysis type | GSEAPreranked |
| Collapse | No_Collapse (gene symbols used directly) |
| Permutations | 1000 |
| Scoring scheme | Weighted |
| Gene set min size | 5 |
| Gene set max size | 200 |
| Random seed | 99 |

**Note on min size:** The minimum gene set size for GSEA was set to 5, consistent with the ORA settings, to allow direct comparison between the two methods. Some analyses use a higher minimum (e.g. 15) on the grounds that very small gene sets produce less stable permutation-based enrichment scores, but matching the ORA threshold keeps the two methods comparable.

### Tips and things learned

- **GSEAPreranked does not require a phenotype label file** — just the `.rnk` file and a GMT file. This is different from standard GSEA which requires expression data and a phenotype file.

- **The output folder name includes a timestamp** (e.g. `GSEA_Post_vs_Baseline.GseaPreranked.1773200293196`). When loading results into R, either use the exact filename or use `list.files()` with a pattern to find it dynamically rather than hardcoding the path.

- **Two separate TSV files are produced**: one for positively enriched gene sets (`gsea_report_for_na_pos_...tsv`) and one for negatively enriched sets (`gsea_report_for_na_neg_...tsv`). Both need to be loaded and combined for a full picture of results.

- **Use `No_Collapse` when your `.rnk` file already uses gene symbols.** If your ranking file contains Ensembl IDs, use the collapse option with a chip file. Using `No_Collapse` on a symbol file avoids a common source of errors where GSEA tries to map IDs it can't find in the chip file.

- **NES (Normalized Enrichment Score) is the key statistic**, not the raw ES. NES corrects for gene set size, making scores comparable across gene sets of different sizes. A rule of thumb: |NES| > 1.5 with FDR < 0.25 is considered meaningful; |NES| > 2.0 with FDR < 0.05 is a very strong signal.

- **GSEA is more sensitive to the upregulated direction in this dataset** because it rewards gene sets where members are consistently distributed at the top of the ranked list. A discrete set of strongly downregulated genes may be better captured by thresholded ORA than by GSEA.

---

## Step 4: Cytoscape EnrichmentMap

**Tool:** Cytoscape v3.10 with EnrichmentMap and AutoAnnotate plugins
**Cytoscape download:** https://cytoscape.org/download.html
**EnrichmentMap plugin:** Install via Apps → App Manager → search "EnrichmentMap"
**AutoAnnotate plugin:** Install via Apps → App Manager → search "AutoAnnotate"
**EnrichmentMap documentation:** https://enrichmentmap.readthedocs.io/

### Building the EnrichmentMap

In Cytoscape: **Apps → EnrichmentMap**

Files loaded:
- GSEA positive results TSV
- GSEA negative results TSV
- Ranked gene list (`.rnk`)
- GMT file (same Bader Lab file used in GSEA)

Parameters used:

| Parameter | Value |
|---|---|
| FDR q-value cutoff | 0.1 |
| p-value cutoff | 1.0 |
| Similarity metric | Jaccard + Overlap Combined |
| Similarity cutoff | 0.375 |

**Why FDR 0.1 and not 0.05?** The negatively enriched gene sets (baseline-enriched) did not reach FDR < 0.05 in GSEA. Using FDR < 0.05 would have produced a map with only positively enriched nodes and no representation of the baseline programme at all. FDR < 0.1 is an accepted exploratory threshold for EnrichmentMap visualization — it does not affect the interpretation of individual gene sets, only which sets are included in the network.

The resulting map had **33 nodes** and **143 edges**.

### AutoAnnotate for cluster labelling

**Apps → AutoAnnotate → Create Annotation Set**

Parameters:

| Parameter | Value |
|---|---|
| Cluster algorithm | MCL (Markov Cluster) via clusterMaker2 |
| Label algorithm | WordCloud: Adjacent Words |
| Label column | GS_DESCR |
| Max words per label | 3 |
| Minimum word occurrence | 1 |
| Adjacent word bonus | 8 |
| Create singleton clusters | No |

MCL clustering groups nodes by edge density, which corresponds to gene set membership overlap. WordCloud generates labels from the most frequently co-occurring adjacent words in gene set descriptions within each cluster, producing readable biological theme names.

Three clusters were identified:
1. **Respiratory electron transport** — dominant cluster (~28 nodes), all OXPHOS/ETC gene sets
2. **Purine ribonucleotide catabolic** — 2-node cluster linked to Theme 1 via ATP metabolism
3. **HIV Tat elongation** — 3-node cluster (Reactome transcriptional elongation gene sets, not HIV biology)

### Tips and things learned

- **The collapsed network is not always worth showing.** With only three clusters, the collapsed view is sparse and adds little beyond what the annotated map already shows. If your network has many clusters (10+), collapsing is very useful for high-level interpretation; with few clusters, stick to the annotated view.

- **All nodes were orange/red (post-treatment enriched) — no blue nodes.** This is an informative result, not a failure. It means the pre-treatment fibrotic baseline programme is not concentrated in coherent, co-regulated pathway clusters that survive FDR < 0.1. The baseline transcriptional state is heterogeneous and dispersed across many gene sets, none of which form a dominant cluster.

- **"HIV Tat elongation" is not actually about HIV.** The Reactome gene sets labelled with Tat/HIV describe the general P-TEFb transcriptional elongation machinery (CDK9, CCNT1) using HIV Tat as a model system. AutoAnnotate picked up "Tat" and "elongation" from the gene set names. The actual biology is RNAPII pause release and transcriptional elongation, which is a genuinely interesting post-treatment signal.

- **Node colour in EnrichmentMap** encodes `-log10(p-value) × sign(NES)`. Deep red/orange = strongly post-treatment enriched; blue = strongly baseline enriched; white/pale = weakly enriched or absent. Make sure the legend is included in any exported figure.

- **Export figures at high resolution.** In Cytoscape: File → Export → Network to Image → PNG, set width to at least 2000px. The default export is often too small for a report figure.

- **Jaccard + Overlap Combined** is the recommended similarity metric for EnrichmentMap as it handles both large and small gene sets well. Pure Jaccard penalizes small gene sets that are perfect subsets of large ones; pure Overlap inflates similarity for small gene sets. The combined metric balances these.

---

## Key Results Summary

| Method | Direction | Top theme | Significant terms |
|---|---|---|---|
| ORA (g:Profiler) | Upregulated | Oxidative phosphorylation / ATP biosynthesis | 91 terms |
| ORA (g:Profiler) | Downregulated | Integrin-mediated cell adhesion | 21 terms |
| GSEA (Bader Lab GMT) | Positive (post-tx) | Respiratory electron transport chain | 10 at FDR < 0.05 |
| GSEA (Bader Lab GMT) | Negative (baseline) | Chromosome organisation / IL-2 signalling | 0 at FDR < 0.05 |
| EnrichmentMap | — | 3 clusters: ETC, purine catabolism, Tat elongation | 33 nodes, 143 edges |

Both ORA and GSEA independently converged on mitochondrial oxidative phosphorylation as the dominant post-treatment signal. ORA additionally recovered integrin adhesion downregulation — a signal too discrete and concentrated to be detected by GSEA's ranked approach. The cross-method convergence on the metabolic theme is the most robust finding.

---

## Useful Links

| Resource | URL |
|---|---|
| g:Profiler web app | https://biit.cs.ut.ee/gprofiler/gost |
| g:Profiler R package (gprofiler2) | https://cran.r-project.org/package=gprofiler2 |
| GSEA desktop download | https://www.gsea-msigdb.org/gsea/downloads.jsp |
| GSEA user guide | https://www.gsea-msigdb.org/gsea/doc/GSEAUserGuideFrame.html |
| Bader Lab gene set files | https://download.baderlab.org/EM_Genesets/ |
| Cytoscape download | https://cytoscape.org/download.html |
| EnrichmentMap documentation | https://enrichmentmap.readthedocs.io/ |
| EnrichmentMap protocol paper (Reimand et al. 2019) | https://doi.org/10.1038/s41596-018-0103-9 |
| GEO dataset (GSE255359) | https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE255359 |
| Original paper (Quintela-Fandino et al. 2024) | https://doi.org/10.1158/1078-0432.CCR-24-1518 |
