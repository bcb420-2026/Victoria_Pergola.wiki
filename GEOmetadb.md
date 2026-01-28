## Setup

Following the tutorial instructions in the [directory](https://github.com/bcb420-2026/Victoria_Pergola/tree/main/in_class_exercises/using_geometadb), I was able to download the required packages and connect to the database using the following: 

```
library(DBI)
library(RSQLite)
con <- dbConnect(SQLite(), 'GEOmetadb.sqlite')
```

I was also able to recreate the figures from the tutorial successfully.

## GEO Datatypes

**Gene Expression Omnibus (GEO):** https://www.ncbi.nlm.nih.gov/geo/

Data is organized into several related entities:

* **GSE (Series):** Links related samples together and describes the overall study. Contains metadata about the experiment, publication info, and may include archives of raw/processed data files.

* **GSM (Sample):** Individual sample description and data. Each GSM represents one biological sample and belongs to exactly one GPL platform.

* **GPL (Platform):** Describes the array or sequencing platform used (e.g., Illumina HiSeq 4000, Affymetrix arrays). Multiple GSMs can be measured on the same GPL.

* **GDS (Dataset):** Curated collections of comparable samples from the same platform with uniform processing. Not all GSE have corresponding GDS entries.

**Relationships:**
- One GSE contains multiple GSM
- Multiple GSM can share the same GPL
- GSE may link to one or more GDS (curated subsets)

## Q&A

1. What type of data is it? Describe it. (platform technology; e.g., high-throughput sequencing, array)
2. What disease or model is it using? (infer from series title/summary/platform organism)
3. How many samples are there? What type of data is associated with the record?
4. How many control and how many disease?




### Load Libraries

```{r load-libraries}
library(DBI)
library(RSQLite)
```

### Connect to the Database
```{r connect-database}
con <- dbConnect(SQLite(), 'GEOmetadb.sqlite')
```

---

### Inspecting Specific GEO Series

#### GSE201427

**Data type:** 

```{r}
dbGetQuery(con, "
  SELECT gse, type
  FROM gse
  WHERE gse = 'GSE201427';
")
```

Expression profiling (RNA-seq by high-throughput sequencing)


**Disease/model:**

```{r}
dbGetQuery(con, "
  SELECT title, summary
  FROM gse
  WHERE gse = 'GSE201427';
")
```

SF3B1 promotes glycolysis and tumor malignancy through splicing-independent activation of HIF1α.

**Number of samples:**

```{r}
dbGetQuery(con, "
  SELECT COUNT(DISTINCT gsm) AS num_samples
  FROM gse_gsm
  WHERE gse = 'GSE201427';
")
```
8 samples


**How many controls and how many diseases:**

```{r}
dbGetQuery(con, "
  SELECT gsm, title, source_name_ch1, characteristics_ch1
  FROM gse_gsm
  JOIN gsm USING (gsm)
  WHERE gse = 'GSE201427';
")
```

Based on sample inspection: 5 control and 3 disease samples.

---

#### GSE166530

**Data type:**

```{r}
dbGetQuery(con, "
  SELECT gse, type
  FROM gse
  WHERE gse = 'GSE166530';
")
```

Expression profiling by high throughput sequencing


**Disease/model:**

```{r}
dbGetQuery(con, "
  SELECT title, summary
  FROM gse
  WHERE gse = 'GSE166530';
")
```

Deciphering the host transcriptional response to SARS-CoV-2 infection



**Number of samples:**

```{r}
dbGetQuery(con, "
  SELECT COUNT(DISTINCT gsm) AS num_samples
  FROM gse_gsm
  WHERE gse = 'GSE166530';
")
```
41 samples.


**How many controls and how many diseases:**

```{r}
dbGetQuery(con, "
  SELECT gsm, title, source_name_ch1, characteristics_ch1
  FROM gse_gsm
  JOIN gsm USING (gsm)
  WHERE gse = 'GSE166530';
")
```

Based on sample titles: 5 controls (COVID-19 Negative), 36 disease (COVID-19 Positive)

---

#### GSE162183

**Data type:**

```{r}
dbGetQuery(con, "
  SELECT gse, type
  FROM gse
  WHERE gse = 'GSE162183';
")
```

Expression profiling by high throughput sequencing (single-cell RNA-seq)

**Disease/model:**

```{r}
dbGetQuery(con, "
  SELECT title, summary
  FROM gse
  WHERE gse = 'GSE162183';
")
```

Single cell transcriptional zonation of human psoriasis whole skin

**Number of samples:**

```{r}
dbGetQuery(con, "
  SELECT COUNT(DISTINCT gsm) AS num_samples
  FROM gse_gsm
  WHERE gse = 'GSE162183';
")
```
6 samples.


**How many controls and how many diseases:**

```{r}
dbGetQuery(con, "
  SELECT gsm, title, source_name_ch1, characteristics_ch1
  FROM gse_gsm
  JOIN gsm USING (gsm)
  WHERE gse = 'GSE162183';
")
```

Based on sample titles: 3 controls (skin control), 3 disease (psoriasis)

---

#### GSE186458

**Data type:**

```{r}
dbGetQuery(con, "
  SELECT gse, type
  FROM gse
  WHERE gse = 'GSE186458';
")
```

Methylation profiling by high throughput sequencing



**Disease/model:**

```{r}
dbGetQuery(con, "
  SELECT title, summary
  FROM gse
  WHERE gse = 'GSE186458';
")
```

A human DNA methylation atlas reveals principles of cell type-specific methylation and identifies thousands of cell type-specific regulatory elements

**Number of samples:**

```{r}
dbGetQuery(con, "
  SELECT COUNT(DISTINCT gsm) AS num_samples
  FROM gse_gsm
  WHERE gse = 'GSE186458';
")
```
253 samples.


**How many controls and how many diseases:**

```{r}
dbGetQuery(con, "
  SELECT gsm, title, source_name_ch1, characteristics_ch1
  FROM gse_gsm
  JOIN gsm USING (gsm)
  WHERE gse = 'GSE186458';
")
```

This is a reference atlas study with 253 samples representing different healthy cell types (Adipocytes, Endothelium, etc.). Not a control vs disease design.

---

#### GSE264108

**Can you find information about GSE264108? Why or why not?**

```{r}
dbGetQuery(con, "
  SELECT gse, title, submission_date
  FROM gse
  WHERE gse = 'GSE264108';
")
```
Returns "Error: Invalid or closed connection"


```{r}
# Check database creation date
dbGetQuery(con, "
  SELECT * FROM metaInfo;
")
```

This GSE accession number was not found in the database. This could be because the GEO series was submitted after the GEOmetadb SQLite file was last updated. Performing a search on the GEO web browser, I was able to locate more information for [GSE264108](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE264108).

# Cleanup

```{r}
dbDisconnect(con)
```


