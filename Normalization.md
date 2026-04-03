
**Exercise repo:** in_class_exercises/normalization  
**Primary GEO records:** GSE119732 and GSE122380

---

## Goal

Complete the normalization exercises by:

1. Plotting raw sample distributions (boxplot + density).
2. Coloring distributions by model-relevant metadata variables.
3. Filtering lowly expressed genes and re-plotting.
4. Checking whether GSE122380 IDs include Ensembl version suffixes.
5. Explaining how the worked example can be generalized for both datasets.

---

## Files updated

- in_class_exercises/normalization/06-exercises.Rmd


---

## Reusable Exercise Pipeline

I replaced placeholder content with a full workflow that runs end-to-end for both GEO records using the same helper-driven process.

Core helpers implemented in the chapter:

- `safe_read()`
: Robust parser selection for mixed delimiter files (TSV, explicit tab, whitespace, CSV).
- `find_expression_file()`
: Downloads supplementary files and picks the most likely count matrix.
- `to_count_matrix()`
: Converts the first-column-ID table to a numeric gene x sample matrix and guards against malformed inputs.
- `get_geo_metadata()`
: Retrieves GEO metadata and picks the best identifier column to match sample names.
- `extract_model_variables()`
: Detects informative grouping variables for colored plots.
- `plot_box_colored()` / `plot_density_colored()`
: Visualization by metadata categories.
- `filter_low_expression()`
: Applies `edgeR::filterByExpr` using group info when available.
- `run_distribution_exercise()`
: Wrapper for running the same process on any GSE accession.

## Exercise Answers

### Exercise 1 (GSE119732)

Question 1: map sample distributions with raw data.

Answer: generated raw boxplot and density plots from unnormalized count matrix.

```r
ex1 <- run_distribution_exercise("GSE119732")
plot_box(ex1$mat, main = "GSE119732 raw counts (all genes)")
plot_density(ex1$mat, main = "GSE119732 raw counts (all genes)")
```

Question 2: color plots by model variables.

Answer: detected informative metadata variables from GEO and used them as color fills/lines.

```r
ex1$model_vars
# example output includes: characteristics_ch1.1, characteristics_ch1.2,
# cell type:ch1, donor:ch1

for (v in ex1$model_vars[1:min(2, length(ex1$model_vars))]) {
  print(plot_box_colored(ex1$mat, ex1$meta, v, main = paste("GSE119732 by", v)))
  print(plot_density_colored(ex1$mat, ex1$meta, v, main = paste("GSE119732 by", v)))
}
```

Question 3: filter lowly expressed genes and re-plot.

Answer: filtered with `filterByExpr`, then regenerated distribution plots to compare before/after.

```r
ex1_filtered <- filter_low_expression(ex1$mat, ex1$meta, ex1$model_vars[1])
tibble(stage = c("Before", "After"), genes = c(nrow(ex1$mat), nrow(ex1_filtered)))
plot_box(ex1_filtered, main = "GSE119732 filtered counts")
plot_density(ex1_filtered, main = "GSE119732 filtered counts")
```

### Exercise 2 (GSE122380)

Do IDs include Ensembl version suffixes?

Answer: no version suffixes were detected in the first 20 IDs.

```r
ex2 <- run_distribution_exercise("GSE122380")
first_ids <- as.character(head(ex2$raw_tbl[[1]], 20))
has_version_suffix <- grepl("^ENS[A-Z]*G[0-9]+\\.[0-9]+$", first_ids)
sum(has_version_suffix)
# 0
```

Questions 1-3 (same as Exercise 1):

Answer: produced raw plots, metadata-colored plots, and filtered re-plots using the same pipeline.

```r
plot_box(ex2$mat, main = "GSE122380 raw counts (all genes)")
plot_density(ex2$mat, main = "GSE122380 raw counts (all genes)")

for (v in ex2$model_vars[1:min(2, length(ex2$model_vars))]) {
  print(plot_box_colored(ex2$mat, ex2$meta, v, main = paste("GSE122380 by", v)))
  print(plot_density_colored(ex2$mat, ex2$meta, v, main = paste("GSE122380 by", v)))
}

ex2_filtered <- filter_low_expression(ex2$mat, ex2$meta, ex2$model_vars[1])
```

### Exercise 3

Question: can the worked example process both records?

Answer: yes. The same function chain was reused for both datasets without manually rewriting per-dataset logic:

1. Download and detect expression file.
2. Parse into a numeric gene x sample matrix.
3. Pull and align metadata.
4. Plot raw and metadata-colored distributions.
5. Filter low-expression genes.
6. Re-plot after filtering.

This is implemented by calling `run_distribution_exercise("GSE119732")` and `run_distribution_exercise("GSE122380")`.

---

## Challenges and How They Were Solved

### 1: package/runtime failures during render

Problem:

- Docker render initially failed due to missing package references and setup inconsistencies.

Fix:

- Corrected package typo and ensured required packages were available in the Docker workflow.

### 2: GSE122380 parsed as a 1-column table

Problem:

- The supplementary count file used mixed delimiter structure, and fallback parsing produced an invalid matrix shape (`genes = 0`, `samples = 1`), causing `dimnames` assignment errors.

Fix:

- Reworked `safe_read()` to score candidate parsers and select the one that yields many numeric sample columns.
- Added explicit zero-sample guard in `to_count_matrix()`.

### 3: no informative model variables detected

Problem:

- Both datasets initially printed: "No informative model variables detected in GEO metadata."
- Root cause: count matrix sample IDs did not match GEO `geo_accession` IDs.

Fix:

- Updated `get_geo_metadata()` to choose the best identifier column for matching (`geo_accession`, `title`, `source_name_ch1`, `description`) based on observed overlap.
- After this change, model variables were detected and colored plots rendered for both exercises.

### 4: potential empty matrix after aggressive NA filtering

Problem:

- Row filtering strategy could remove too much data for malformed parses.

Fix:

- Kept rows with any numeric values and replaced residual `NA` with `0` before downstream filtering.

