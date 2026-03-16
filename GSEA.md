# GSEA Practice — Mesenchymal vs Immunoreactive Ovarian Cancer
 
**Dataset:** [Mesenchymal vs Immunoreactive ovarian cancer subtypes](https://github.com/bcb420-2020/Student_Wiki/blob/master/MesenvsImmuno_RNASeq_ranks.rnk) (TCGA high-grade serous ovarian carcinoma)

**Tool:** GSEA Desktop v4.4.0 (Broad Institute)

**Analysis type:** GSEAPreranked
 
---
 
## Overview
 
This analysis uses a pre-ranked gene list comparing the mesenchymal and immunoreactive subtypes of high-grade serous ovarian carcinoma. Genes with positive rank scores are more highly expressed in the mesenchymal subtype; genes with negative scores are more highly expressed in the immunoreactive subtype. Pre-ranked GSEA identifies which biological pathways are systematically enriched at either end of this ranked list, without applying a significance threshold to individual genes.
 
---
 
## Parameters Used
 
| Parameter | Value | Rationale |
|---|---|---|
| Ranked list | MesenvsImmuno_RNASeq_ranks.rnk | Pre-ranked by a signed metric capturing both direction and magnitude of differential expression between subtypes |
| Gene set collection | Human_GOBP_AllPathways_noPFOCR_no_GO_iea_September_01_2025_symbol.gmt | Bader Lab collection combining GO:BP and curated pathways; excludes IEA annotations and PFOCR to retain only experimentally supported gene sets |
| Maximum gene set size | 200 | Removes very large, uninformative parent terms (e.g. "biological process") that match too broadly to be interpretable |
| Minimum gene set size | 15 | Removes very small gene sets that produce unreliable enrichment scores under permutation — too few genes yield an unstable null distribution |
| Permutation type | Gene set | Appropriate for a pre-ranked analysis where phenotype labels are not available; permutes gene set membership rather than sample labels |
| Collapse | No_Collapse | The ranked list already uses gene symbols, so no ID mapping is required |
| Scoring scheme | Weighted | Standard GSEA weighting; enrichment score is weighted by the rank metric so that genes at the extremes of the list contribute more than genes near the centre |
| Permutations | 1000 | Standard number for stable FDR estimation |
 
### Why this gene set collection?
 
The Bader Lab GMT file was chosen over MSigDB alone because it combines GO:BP with multiple curated pathway databases (Reactome, WikiPathways, NCI-PID, and others) into a single file optimized for the EnrichmentMap pipeline. Excluding IEA (electronically inferred annotations) keeps results to higher-confidence, experimentally supported associations. Excluding PFOCR (pathway figures from the literature) avoids redundancy with the curated pathway sources already included.
 
### Why pre-ranked GSEA rather than standard GSEA?
 
Pre-ranked GSEA (GSEAPreranked) is appropriate here because we are starting from a ranked list derived from an external differential expression analysis, rather than from raw expression data with phenotype labels. This avoids re-running the expression analysis inside GSEA and allows us to use a custom ranking metric that incorporates both fold-change and statistical confidence.
 
---
 
## Results
 
### Total enriched gene sets
 
| Direction | Gene sets tested | Significant at FDR < 0.05 |
|---|---|---|
| Positive (Mesenchymal) | 3,236 | Multiple |
| Negative (Immunoreactive) | 2,500 | Multiple |
 
---
 
### Top Gene Set — Mesenchymal Subtype
 
**HALLMARK_EPITHELIAL_MESENCHYMAL_TRANSITION**
 
| Metric | Value |
|---|---|
| ES | 0.863 |
| NES | 2.571 |
| NOM p-value | 0.0 |
| FDR q-value | 0.0 |
| Gene set size | 152 |
| Leading edge genes | 85 |
| Leading edge summary | tags=56%, list=7%, signal=59% |
| Top gene | FBN1 (rank 4, score = 32.40) |
 
The top mesenchymal gene set is the Hallmark Epithelial-Mesenchymal Transition (EMT) signature. The leading edge of 85 genes (56% of the gene set) is concentrated in the top 7% of the ranked list, indicating a very strong and coherent enrichment signal at the most mesenchymal end of the ranking.
 
The top gene, **FBN1** (Fibrillin-1), encodes a large ECM glycoprotein that is a structural component of microfibrils and a key regulator of TGF-β bioavailability in the stroma. Its position at rank 4 in the full ranked list confirms it as one of the most differentially expressed genes in the mesenchymal direction, consistent with the known role of fibrillin-rich ECM in tumour fibrosis and stromal stiffness.
 
---
 
### Top Gene Set — Immunoreactive Subtype
 
**HALLMARK_INTERFERON_ALPHA_RESPONSE**
 
| Metric | Value |
|---|---|
| ES | −0.853 |
| NES | −2.975 |
| NOM p-value | 0.0 |
| FDR q-value | 0.0 |
| Gene set size | 82 |
| Leading edge genes | 59 |
| Leading edge summary | tags=72%, list=8%, signal=78% |
| Top gene | GBP4 (rank 15,192, score = −17.97) |
 
The top immunoreactive gene set is the Hallmark Interferon Alpha Response signature, with a NES of −2.975 — the strongest enrichment score in the entire analysis. The leading edge of 59 genes represents 72% of the gene set membership, concentrated in the bottom 8% of the ranked list, indicating that interferon response genes are among the most strongly and coherently expressed genes in the immunoreactive direction.
 
The top gene, **GBP4** (Guanylate Binding Protein 4), is an interferon-stimulated gene encoding a GTPase that plays a role in innate immune defence against intracellular pathogens and in inflammasome activation. Its position at rank 15,192 (the most immunoreactive end of the ~15,000-gene ranked list) and its rank metric score of −17.97 confirm it as one of the most strongly immunoreactive genes in the dataset.
 