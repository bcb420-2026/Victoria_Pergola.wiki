## Analysis of the Provided [Gene List](https://github.com/bcb420-2020/Student_Wiki/blob/master/genelist.txt)

**Settings used:**
- Data sources: GO Biological Process, Reactome, WikiPathways
- Multiple testing correction: Benjamini-Hochberg FDR
- Significance threshold: FDR < 0.05
- Gene set size: unrestricted (default), then restricted to 5–200 genes (see Q4)

---

### Q1. What is the top term returned in each data source?

| Data Source | Top Term |
|---|---|
| **GO:BP** | Immune system process (GO:0002376) |
| **Reactome** | Immune System (R-HSA-168256) |
| **WikiPathways** | T Cell Receptor Signalling (WP69) |

These top terms are unsurprising given the gene list composition — it is dominated by immune cell markers (CD3D, CD3E, CD4, CD8A, CD247), chemokines (CXCL9, CXCL10, CXCL11, CCL5), checkpoint genes (PDCD1/PD-1, CD274/PD-L1, CTLA4, LAG3, HAVCR2/TIM-3), and complement components (C1QA, C1QB, C1QC). The top terms in all three databases consistently reflect adaptive and innate immune activation.

---

### Q2. How many genes are in each of the top gene sets returned?

| Data Source | Top Term | Total genes in gene set | T $\cap$ Q |
|---|---|---|---|
| GO:BP | Immune system process | 2871 | 291 |
| Reactome | Immune System | 2085 | 217 |
| WikiPathways | T Cell Receptor Signalling | 60 | 27 |

> **Note:** The GO:BP and Reactome top terms are broad parent terms that encompass nearly the entire immune system. This is why gene set size filtering (see Q4) is essential for interpretable results.

---

### Q3. How many genes from the query are found in each top gene set?

The query list contains approximately **390 genes**. For the top terms:

| Data Source | Top Term | Query genes in term (T $\cap$ Q)|
|---|---|---|
| GO:BP | Immune system process | 291 |
| Reactome | Immune System | 217 |
| WikiPathways | T Cell Receptor Signalling | 27 |

The high overlap for GO:BP and Reactome reflects that these top-level terms are so broad they encompass almost the entire query — which reinforces the need for size filtering in Q4.

---

### Q4. Did restricting gene set size to 5–200 genes change the results?

Yes, there were substantial changes observed. When the default unrestricted settings are used, the top terms in GO:BP and Reactome are extremely broad parent categories ("Immune System", "Immune system process") that are not biologically informative — they match because almost every gene in the query is related to immunity and is not specific. Restricting to gene sets of 5–200 genes removes these uninformative broad terms and surfaces specific, mechanistically interpretable pathways. The top terms shift to much more precise terms such as:

- **GO:BP:** T cell activation, leukocyte cell-cell adhesion, regulation of lymphocyte activation, antigen processing and presentation via MHC class I/II
- **Reactome:** Interferon gamma signalling, TCR signalling, NK cell-mediated cytotoxicity, PD-1 signalling, neutrophil degranulation
- **WikiPathways:** T cell receptor signalling, PD-1/PD-L1 immune checkpoint, Natural killer cell signalling


---

### Q5. Which of the 4 ovarian cancer expression subtypes does this list represent?

This gene list represents the **Immunoreactive subtype**.

The four TCGA subtypes of high-grade serous ovarian carcinoma are:

| Subtype | Key Features |
|---|---|
| **Immunoreactive** | High immune infiltration, cytotoxic T cells, chemokines |
| **Mesenchymal** | Stromal remodelling, fibroblast signatures, poor prognosis |
| **Differentiated** | High CA125, differentiated epithelial features |
| **Proliferative** | High proliferation markers, poor prognosis |

The Immunoreactive subtype is defined by high expression of chemokine ligands (CXCL9, CXCL10, CXCL11) and receptors (CXCR3, CXCR6) — these defining genes appear prominently in the query list.

---

### Q6. Bonus — Is TFEC found in any pathways returned by g:Profiler?

TFEC (Transcription Factor EC, ENSG00000105967) is found annotated in the g:Profiler results, appearing in the following GO:BP terms from the query results:

* GO: Response to stress
* GO: Response to stimulus
* GO: Cellular response to stimulus
* GO: Positive regulation of biological process

Notably, TFEC does not appear in the more specific immune pathway terms (such as TCR signalling, chemokine-related terms, or antigen presentation pathways) that dominate the top of the results. Its association with broad stimulus-response and stress-response terms reflects its role as a transcriptional regulator that responds to cellular environmental cues — consistent with its known function in the MiT/TFE family, where members like TFEB and TFE3 are well-characterized sensors of nutrient and stress signals that translocate to the nucleus under stress conditions to drive lysosomal and immune gene expression programs.