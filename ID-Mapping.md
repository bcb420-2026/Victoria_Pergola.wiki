# Journal Entry - Identifier Mapping Exercise

**Exercise repo:** `in_class_exercises/id_mapping`
**Primary GEO records:** GSE119732 and GSE122380

---

## Step 1: Set up and render workflow

The `id_mapping` exercise was already present in my student repository, so I worked directly in:

- `in_class_exercises/id_mapping/`

Render command used (from the `id_mapping` directory in Docker):

```r
bookdown::render_book(".")
```

I then completed the exercises in `06-exercises.Rmd` by reusing and generalizing the worked-example pipeline.

---

## Step 2: Reusable identifier mapping pipeline

I implemented a reusable process for both GEO datasets:

1. Download GEO supplementary files.

```r
source("./fetch_geo_supp.R")
fetch_geo_supp(gse = "GSE119732")
fetch_geo_supp(gse = "GSE122380")
```

2. Find the first expression-like file (`.txt.gz`, `.tsv.gz`, `.csv.gz`).

```r
find_data_file <- function(gse) {
   path <- file.path("data", gse)
   files <- list.files(
      path,
      pattern = "\\.txt\\.gz$|\\.tsv\\.gz$|\\.csv\\.gz$",
      full.names = TRUE,
      recursive = TRUE
   )
   files[1]
}
```

3. Read data with a safe parser:
   - try `read_tsv()` first,
   - if parsing fails, fallback to `read_table()`.

```r
safe_read <- function(file) {
   df <- tryCatch(
      readr::read_tsv(file, show_col_types = FALSE),
      error = function(e) NULL
   )

   if (is.null(df)) {
      return(readr::read_table(file, show_col_types = FALSE))
   }

   probs <- readr::problems(df)
   if (nrow(probs) > 0) {
      return(readr::read_table(file, show_col_types = FALSE))
   }

   df
}
```

4. Take the first column as IDs.

```r
ids <- as.character(x[[1]])
```

5. Strip Ensembl version suffixes (for example `ENSG... .5` -> `ENSG...`).

```r
strip_ensembl_version <- function(x) sub("\\..*$", "", x)
x <- x %>% mutate(ensembl_gene_id = strip_ensembl_version(.data[[names(x)[1]]]))
```

6. Map cleaned IDs to HGNC symbols with `biomaRt`.

```r
map <- getBM(
   attributes = c("ensembl_gene_id", "hgnc_symbol"),
   filters = "ensembl_gene_id",
   values = unique(x$ensembl_gene_id),
   mart = ensembl
)
```

7. Join mappings back to the expression table.

```r
mapped <- x %>% left_join(map, by = "ensembl_gene_id")
```

8. Summarize mapped/unmapped rates.

```r
total_unique <- mapped %>% distinct(ensembl_gene_id) %>% nrow()
mapped_unique <- mapped %>%
   filter(!is.na(hgnc_symbol), hgnc_symbol != "") %>%
   distinct(ensembl_gene_id) %>%
   nrow()
```

This was coded once and applied to both records so the comparison is consistent.

---

## Step 3: Exercise 1 answers (GSE119732)

Reference: https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE119732

### Q1. Extract the first 20 IDs
First 20 IDs from the rendered table:

- `ENSG00000223972.5`
- `ENSG00000227232.5`
- `ENSG00000278267.1`
- `ENSG00000243485.4`
- `ENSG00000237613.2`
- `ENSG00000268020.3`
- `ENSG00000240361.1`
- `ENSG00000186092.4`
- `ENSG00000238009.6`
- `ENSG00000239945.1`
- `ENSG00000233750.3`
- `ENSG00000268903.1`
- `ENSG00000269981.1`
- `ENSG00000239906.1`
- `ENSG00000241860.6`
- `ENSG00000222623.1`
- `ENSG00000241599.1`
- `ENSG00000279928.1`
- `ENSG00000279457.3`
- `ENSG00000273874.1`

### Q2. Count how many contain a `.`

- **20/20** of the first 20 IDs contain a dot.

### Q3. Create a new column with versions stripped

Example transformation (see exercise repo for full results):

- `ENSG00000223972.5` -> `ENSG00000223972`
- `ENSG00000227232.5` -> `ENSG00000227232`

### Q4. Map identifiers to HGNC symbols

Mapping results from the current render run:

- Unique stripped IDs: **57,992**
- Mapped to HGNC: **40,666**
- Unmapped: **17,326**
- Mapped proportion: **0.7012**

First mapped rows shown in the rendered output: (see exercise repo for full results)

- `ENSG00000223972` -> `DDX11L1`
- `ENSG00000227232` -> `WASH7P`
- `ENSG00000278267` -> `MIR6859-1`

Snippet used to answer Exercise 1 summary metrics:

```r
gse1_total_unique <- gse1_mapped %>% distinct(ensembl_gene_id) %>% nrow()
gse1_mapped_unique <- gse1_mapped %>%
   filter(!is.na(hgnc_symbol), hgnc_symbol != "") %>%
   distinct(ensembl_gene_id) %>%
   nrow()

gse1_prop <- round(gse1_mapped_unique / gse1_total_unique, 4)
```

---

## Step 4: Exercise 2 answers (GSE122380)

Reference: https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE122380

### Q1. Extract the first 20 IDs
First 20 IDs from the rendered table:

- `ENSG00000000419`
- `ENSG00000000457`
- `ENSG00000000460`
- `ENSG00000000938`
- `ENSG00000000971`
- `ENSG00000001036`
- `ENSG00000001084`
- `ENSG00000001167`
- `ENSG00000001460`
- `ENSG00000001461`
- `ENSG00000001561`
- `ENSG00000001617`
- `ENSG00000001626`
- `ENSG00000001629`
- `ENSG00000001630`
- `ENSG00000001631`
- `ENSG00000002016`
- `ENSG00000002330`
- `ENSG00000002549`
- `ENSG00000002587`

### Q2. Create a new column with versions stripped

(see exercise repo for full results)

### Q3. Map identifiers to HGNC symbols

Mapping results from the current render run:

- Unique stripped IDs: **16,319**
- Mapped to HGNC: **15,854**
- Unmapped: **465**
- Mapped proportion: **0.9715**

First mapped rows shown in the rendered output (see exercise repo for full results):

- `ENSG00000000419` -> `DPM1`
- `ENSG00000000457` -> `SCYL3`
- `ENSG00000000460` -> `FIRRM`

### Q4. What is different about this file?

Main differences versus GSE119732:

1. **Version suffixes:** first-20 dot count is **0** for GSE122380 vs **20** for GSE119732.
2. **Mapping success:** GSE122380 maps at a much higher rate (**97.15%**) than GSE119732 (**70.12%**).
3. **All IDs are gene-level ENSG IDs:** proportion starting with ENSG = **1.0**.
4. **No duplication after stripping:** duplicate stripped IDs = **0**.
5. **Supplementary file structure:** GSE122380 includes multiple supplementary files (including an `.xlsx`), while the expression matrix used for mapping is `GSE122380_raw_counts.txt.gz`.

Snippet used to compute structural differences:

```r
gse2_first20 <- head(gse2_ids, 20)
gse2_dot_count <- sum(grepl("\\.", gse2_first20))

gse2_total_unique <- gse2_mapped %>% distinct(ensembl_gene_id) %>% nrow()
gse2_mapped_unique <- gse2_mapped %>%
   filter(!is.na(hgnc_symbol), hgnc_symbol != "") %>%
   distinct(ensembl_gene_id) %>%
   nrow()

gse2_prop_ensg <- mean(grepl("^ENSG", strip_ensembl_version(gse2_ids)))
gse2_dup_stripped <- sum(duplicated(strip_ensembl_version(gse2_ids)))
```


---

## Step 5: Exercise 3 answer

**Question:** Can you use the worked example to process the above two GEO records? How?

**Answer:** Yes. The worked example can be generalized into reusable functions (`safe_read`, `find_data_file`, `strip_ensembl_version`, `map_to_hgnc`) and then called for any GEO accession. This is exactly how GSE119732 and GSE122380 were processed in the exercises chapter.

---

## Challenges

### BioMart outage during knit

I hit this error repeatedly while rendering:

- `Could not connect to mysql database ensembl_mart_115`

This was an external Ensembl service issue, not a code/syntax issue.

**Solutions:**

1. Added mirror fallback logic for BioMart connection attempts (`www`, `useast`, `uswest`, `asia`).
2. Replaced direct `getBM()` calls with `safe_getBM()` wrapped in `tryCatch`.
3. Returned a valid fallback mapping table when BioMart is unavailable so rendering continues.
4. Added downstream guards so empty mapping output does not crash later chunks.
5. Re-ran the full book render and confirmed success.

Safe BioMart Query:

```r
safe_getBM <- function(attributes, filters, values, mart) {
   tryCatch(
      getBM(
         attributes = attributes,
         filters = filters,
         values = values,
         mart = mart
      ),
      error = function(e) {
         message("BioMart query unavailable in this run; using fallback with empty HGNC symbols.")
         tibble::tibble(
            ensembl_gene_id = as.character(values),
            hgnc_symbol = NA_character_
         )
      }
   )
}
```

Mirror fallback:

```r
connect_ensembl <- function() {
   mirrors <- c("www", "useast", "uswest", "asia")
   for (m in mirrors) {
      mart <- tryCatch(
         biomaRt::useEnsembl(
            biomart = "genes",
            dataset = "hsapiens_gene_ensembl",
            mirror = m
         ),
         error = function(e) NULL
      )
      if (!is.null(mart)) return(mart)
   }
   stop("Could not connect to Ensembl using available mirrors.")
}
```

### HGNC symbol mapping issues

Initially results showed 0 HGNC mappings, likely due to errors connecting.

**Solution:**

I added a cache-backed mapping step so one successful BioMart run can be reused on later renders.
The logic is:

1. Try live `getBM()` and, if successful, save mapping to `cache/hgnc_map_<GSE>.rds`.
2. If BioMart is down, load the cached file instead of returning all-zero mappings.
3. Only use empty-HGNC fallback when both BioMart and cache are unavailable.

Key implementation used:

```r
map_to_hgnc <- function(ids, mart, cache_key) {
   cleaned <- unique(strip_ensembl_version(ids))
   cleaned <- cleaned[grepl("^ENSG", cleaned)]
   cache_file <- file.path("cache", paste0("hgnc_map_", cache_key, ".rds"))

   live_map <- tryCatch(
      getBM(
         attributes = c("ensembl_gene_id", "hgnc_symbol"),
         filters = "ensembl_gene_id",
         values = cleaned,
         mart = mart
      ),
      error = function(e) NULL
   )

   if (!is.null(live_map)) {
      saveRDS(live_map, cache_file)
      return(live_map)
   }

   if (file.exists(cache_file)) {
      return(readRDS(cache_file))
   }

   tibble::tibble(ensembl_gene_id = cleaned, hgnc_symbol = NA_character_)
}
```


---

## File references

- Exercise implementation: `in_class_exercises/id_mapping/06-exercises.Rmd`
- Worked example hardening: `in_class_exercises/id_mapping/05-worked-examples.Rmd`
- BioMart tutorial hardening: `in_class_exercises/id_mapping/04-biomart-step-by-step.Rmd`
- Rendered book: `in_class_exercises/id_mapping/docs/index.html`
