## Motivation

For this project, I wanted to work with a dataset that felt both personally interesting and scientifically meaningful. Cancer drug research is an area that I have been working in for my BCB430 project, and I was interested in exploring some similar datasets. With that in mind, my goal was to find an RNAseq dataset from a cancer drug study that met all the assignment criteria.

## Finding the Dataset

I started by searching the [NCBI GEO database](https://www.ncbi.nlm.nih.gov/geo/) using the query `cancer drug treatment RNAseq human`, then browsed through the results to find an interesting dataset that would fit the assignment criteria.

The first dataset I investigated was [GSE277096](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE277096), a bulk RNAseq study on engineered T cells designed to treat acute myeloid leukemia. While the biology was interesting, it only had 6 samples total (3 per condition), which might make it difficult to perform a robust differential expression analysis.

The dataset I ultimately selected was [GSE255359](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE255359), titled ["High mechanical conditioning by tumor extracellular matrix stiffness is a predictive biomarker for anti-fibrotic therapy in HER2-negative breast cancer"]([10.1158/1078-0432.CCR-24-1518](https://doi.org/10.1158/1078-0432.ccr-24-1518)). This dataset comes from a neoadjuvant randomized Phase 2 clinical trial ([NCT01484080](https://clinicaltrials.gov/ct2/show/NCT01484080)) investigating nintedanib, an anti-fibrotic drug, combined with paclitaxel (chemotherapy) in early HER2-negative breast cancer patients.

## Verifying the Criteria

I went through each assignment requirement one by one to confirm GSE255359 was a good fit:

**RNAseq with good coverage** — The dataset was generated using an Illumina NextSeq 550 platform and is labeled as "Expression profiling by high throughput sequencing" on the GEO page. The supplementary count matrix file (`GSE255359_RAW_RNAseq_counts.csv.gz`) confirmed this.

**Not older than 10 years** — The dataset was submitted February 2024.

**Sufficient replicates** — There are 108 samples in total

**Interesting conditions** — The study examines the effect of an anti-fibrotic drug (nintedanib) in combination with chemotherapy (paclitaxel) on breast cancer, using a MeCo score to stratify patients by mechanical conditioning status.

**At least 2 classes for differential expression** — After downloading and inspecting the count matrix, I identified two clear groups from the sample naming convention: baseline samples (prefixed with "mjb-") and post-treatment samples (suffixed with "POST"). This gives a clean before/after comparison for differential expression. There are 76 baseline and 32 post-treatment samples.

**Mapped to unique human gene identifiers** — I downloaded and unzipped the count matrix file and confirmed that the gene IDs are Ensembl identifiers (e.g. ENSG00000223972.5), which are standard unique human gene identifiers.

## Conclusion

GSE255359 satisfied all of the assignment criteria and offers an interesting biological context rooted in a real clinical trial. I am looking forward to exploring the gene expression differences between baseline and post-treatment samples in this breast cancer drug study.