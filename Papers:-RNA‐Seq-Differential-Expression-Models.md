

## Central Theme
For RNA-seq differential expression, the biggest gains in reliability come from getting assumptions right: using raw counts, modelling biological variability explicitly, choosing normalization that matches RNA composition, and validating model behaviour with diagnostics.

## Notes

- From the DESeq2 vignette: DESeq2 is built for count data with a negative binomial GLM framework, and counts should remain untransformed at input.
- Design formula quality is central because it drives dispersion estimation and fold-change inference.
- Practical emphasis: use appropriate contrasts, inspect transformed-data visualizations for QC, and apply log-fold-change shrinkage for ranking/interpretation.
- Independent filtering and multiple-testing control are not optional details; they directly affect discovery quality.

- From Anders et al. Nature Protocols: A good DE workflow is not just one test command.
- Critical components include count generation choices, replication strategy, QC before and after counting, and correct model setup.
- edgeR and DESeq share core principles but differ in defaults and dispersion handling.
- Raw counts plus explicit normalization factors should be used; pre-normalized inputs can break model assumptions.

- From edgeR 4.0 update: edgeR’s strength is robust inference with small sample sizes via empirical Bayes moderation in NB/QL frameworks.
- Important update themes: better handling of small/fractional counts, revised quasi-likelihood behaviour, and broader support for complex analysis settings.
- Conceptual clarity: technical and biological variation are modelled separately, improving the interpretability of uncertainty.

- From Robinson and Oshlack (TMM): normalization is essential in RNA-seq, especially when library composition differs across samples.
- Library-size-only scaling can bias differential expression when highly expressed subsets consume sequencing real estate.
- TMM addresses composition bias by robustly estimating scaling factors under a majority-not-DE assumption.

- From Evans et al.: normalization methods should be chosen by assumptions, not popularity.
- Different methods answer different expression definitions (for example, absolute mRNA/cell versus proportions of transcriptome).
- Assumption violations can produce systematic false positives/false negatives in downstream DE.
- When global expression shifts or asymmetry are plausible, control-based strategies (for example, spike-ins/validated controls) become more important.

## Useful Strategies

### 1) Pre-analysis assumption checklist

- Confirm the target estimand: absolute expression change, relative transcriptome share, or both.
- Verify replication adequacy before modelling.
- Keep raw counts as model input for DE tools designed for count likelihoods.
- Document plausible assumption risks: global shifts, asymmetric DE, composition bias, batch effects.

### 2) Normalization decision rules

- Start with method assumptions, then select the method.
- Use composition-aware scaling (for example, TMM or DESeq-style size-factor logic) when a subset of genes may dominate counts.
- Treat total-count-only normalization as fragile under composition shifts.
- If assumptions are likely violated, consider control-feature strategies and sensitivity checks.

### 3) Modelling and contrast setup

- Build design formulas to reflect biology and known technical covariates.
- Define contrasts before running tests to prevent post hoc fishing.
- Choose test type to match question structure (pairwise effects versus multi-level/global effects).
- Report effect sizes with uncertainty and adjusted significance together.

### 4) Diagnostic discipline

- Use PCA/MDS/MA and dispersion-style diagnostics to detect model-data mismatch.
- Inspect sample relationships for hidden batch or outlier behaviour.
- Check p-value behaviour and independent-filtering impact before final calls.
- Validate that top findings are stable under reasonable preprocessing and normalization alternatives.

### 5) Interpretation and reporting standards

- Separate statistical significance from biological relevance.
- Use fold-change shrinkage or robust ranking approaches for prioritization.
- Track every parameter and software version affecting count generation and DE.
- Keep outputs reproducible: one entrypoint, auditable intermediate files, and explicit provenance.

## Key Takeaways

- Differential expression quality depends on assumption alignment more than on tool branding.
- Normalization is a modelling decision, not a cosmetic preprocessing step.
- Composition bias can strongly distort DE if not addressed explicitly.
- Dispersion/QL frameworks and empirical Bayes moderation are especially valuable when replicates are limited.
- Reliable RNA-seq claims require an integrated workflow: assumptions -> normalization -> modelling -> diagnostics -> interpretation.

## Areas For Future Improvement

- Standardize normalization sensitivity analysis for all projects.
- Expand routine use of control features in experiments with likely global shifts.
- Improve reporting of uncertainty from quantification through final DE tables.
- Harmonize QC and diagnostic checkpoints across DESeq2 and edgeR workflows for easier cross-method comparison.

## References

- Love MI, Anders S, Huber W. Analyzing RNA-seq data with DESeq2. Bioconductor vignette. 2025; DESeq2 v1.50.2. Available at: https://www.bioconductor.org/packages/release/bioc/vignettes/DESeq2/inst/doc/DESeq2.html.
- Anders, S., McCarthy, D. J., Chen, Y., Okoniewski, M., Smyth, G. K., Huber, W., & Robinson, M. D. (2013). Count-based differential expression analysis of RNA sequencing data using R and Bioconductor. Nature protocols, 8(9), 1765–1786. https://doi.org/10.1038/nprot.2013.099
- Chen, Y., Chen, L., Lun, A. T. L., Baldoni, P. L., & Smyth, G. K. (2025). edgeR v4: powerful differential analysis of sequencing data with expanded functionality and improved support for small counts and larger datasets. Nucleic acids research, 53(2), gkaf018. https://doi.org/10.1093/nar/gkaf018
- Robinson, M. D., & Oshlack, A. (2010). A scaling normalization method for differential expression analysis of RNA-seq data. Genome biology, 11(3), R25. https://doi.org/10.1186/gb-2010-11-3-r25
- Evans, C., Hardin, J., & Stoebel, D. M. (2018). Selecting between-sample RNA-Seq normalization methods from the perspective of their assumptions. Briefings in bioinformatics, 19(5), 776–792. https://doi.org/10.1093/bib/bbx008
