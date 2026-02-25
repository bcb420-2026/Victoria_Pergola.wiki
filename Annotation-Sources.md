# PharmGKB — The Pharmacogenomics Knowledge Base

**Website:** https://www.pharmgkb.org  

---

## 1. What sort of data is it? What information does it offer?

PharmGKB is a pharmacogenomics annotation database that annotates human genes with their relationships to drugs, genetic variants, diseases, and drug response phenotypes. It is curated from thousands of peer-reviewed publications. Examples of key annotation types include:

- **Gene-drug relationships:** which genes influence response to which drugs
- **Variant annotations:** specific SNPs/haplotypes linked to altered drug efficacy or toxicity, with evidence levels
- **Clinical annotations:** genotype-phenotype associations with clinical significance ratings
- **Dosing guidelines:** actionable prescribing recommendations based on genotype
- **Drug label annotations:** FDA, EMA, and Health Canada drug labels that include PGx information
- **Very Important Pharmacogene (VIP) summaries:** expert-curated narratives about key pharmacogenes such as *BRCA1*, *CYP3A4*, and *TPMT*
- **Drug-centered pathways:** pharmacokinetic (PK) and pharmacodynamic (PD) pathway diagrams

As of April 2021, the content spans 715 drugs, 1,761 genes, 227 diseases, 165 clinical guidelines, and 784 drug labels, with data manually curated from more than 9,000 published papers.

---

## 2. When and where was it published?

PharmGKB originated from a 1999 NIH initiative and has been continuously documented in the literature:

- **Established:** April 2000, by Stanford University (Department of Genetics / Stanford Medical Informatics), funded by the NIH Pharmacogenetics Research Network (PGRN)
- **Key publications:**
  - Klein, T.E. et al. (2001), *The Pharmacogenomics Journal*, 1(3):167–170 — project overview
    DOI: [10.1038/sj.tpj.6500035](https://doi.org/10.1038/sj.tpj.6500035)
  - Hewett, M. et al. (2002), *Nucleic Acids Research*, 30(1):163–165 — founding database paper
    DOI: [10.1093/nar/30.1.163](https://doi.org/10.1093/nar/30.1.163)
  - Whirl-Carrillo, M. et al. (2012), *Clinical Pharmacology & Therapeutics*, 92(4):414–417
    DOI: [10.1038/clpt.2012.96](https://doi.org/10.1038/clpt.2012.96)
  - Whirl-Carrillo, M. et al. (2021), *Clinical Pharmacology & Therapeutics*, 110(3):563–572
    DOI: [10.1002/cpt.2350](https://doi.org/10.1002/cpt.2350)
- Developed and maintained at **Stanford University**, California, USA

---

## 3. Is it updated regularly or static?

PharmGKB is **actively and continuously updated.** It has recently implemented an automated natural language processing (NLP) tool to broaden coverage of the pharmacogenomic literature, supplementing its ongoing manual curation. New clinical guidelines, drug labels, and variant annotations are added on a rolling basis as new evidence is published.

---

## 4. Where can I find this data?

- **Main site:** https://www.pharmgkb.org
- **Downloads page:** https://www.pharmgkb.org/downloads
- **REST API:** https://api.pharmgkb.org


---

## 5. How is the data formatted and released?

Data is distributed as zipped packages of spreadsheets covering literature relationships, variant annotations, clinical annotations, and pathway relationships. Specifically, downloads are available as:

- **TSV** — the primary flat file format for all annotation tables
- **JSON** — via the REST API for programmatic access
- **BioPAX / GPML** — for pathway data
- **VCF-style variant files** — for genomic variant annotations

The data is organized into clearly separated packages: relationships, clinical annotations, variant drug annotations, gene-drug-disease relationships, pathways, and drug labels.

---

## 6. What identifiers are associated with these annotations?

| Entity | Identifier(s) Used |
|---|---|
| Genes | PharmGKB Accession ID, HGNC gene symbol, NCBI Entrez Gene ID, Ensembl ID |
| Variants | dbSNP rsID, HGVS notation, genomic coordinates (GRCh38) |
| Drugs | PharmGKB Drug ID, DrugBank ID, PubChem CID, RxNorm |
| Diseases/Phenotypes | MeSH, OMIM, MedDRA |
| Publications | PubMed ID (PMID) |
| Guidelines | CPIC guideline identifiers |

