

## Central Theme
Pathway enrichment reliability depends on two things that are often treated separately but should be managed together: statistically appropriate enrichment methods and continuously updated annotation resources. A good method choice can be nullified by stale knowledge bases.

## Notes

- From Geistlinger et al.: enrichment-method evaluation has often been ad hoc because true enriched sets are unknown in real datasets.
- Their framework builds a reproducible benchmark across 75 datasets (microarray and RNA-seq), linked to disease-specific GO/KEGG relevance rankings.
- A practical insight is that many legacy microarray-era enrichment methods can be applied to RNA-seq after variance-stabilizing transformation (VST), avoiding unnecessary complexity.
- The paper emphasizes that the null hypothesis type matters in practice: self-contained and competitive tests can produce dramatically different numbers of significant gene sets on the same data.
- Their recommendations are task-specific: ORA is useful for simple lists, PADOG is strong for competitive full-expression analyses, and ROAST/GSVA are preferred self-contained options in many settings.

- From Wadi et al.: pathway databases evolve quickly, while many enrichment tools and analyses use outdated annotations for years.
- They reported that many tools were several years out of date at the time of the survey, and a large fraction of publications cited outdated resources.
- Their case studies (breast cancer essential genes and glioblastoma mutated genes) show large losses of detectable biology when older annotations are used.
- A key operational point is that update cadence and version transparency are methodological requirements, not administrative details.
- Reproducibility requires both current annotations and access to historical versions so results can be recreated exactly.

## Useful Strategies

### 1) Treat method choice and annotation versioning as one workflow

- Decide enrichment method based on hypothesis and design.
- In the same protocol step, lock and record annotation source/version/date.
- Report both method assumptions and annotation currency in results.

### 2) Choose the method by analysis question, not by popularity

- Use ORA for exploratory testing on a well-defined differential gene list.
- Use competitive full-matrix approaches (for example, PADOG-style workflows) when prioritization against background behaviour is central.
- Use self-contained methods (for example, ROAST/GSVA) when the question is whether any gene in the set is associated with the phenotype.
- Interpret significant-set counts in light of null type before biological conclusions.

### 3) Make RNA-seq adaptation explicit for legacy methods

- If applying microarray-era approaches to RNA-seq, apply VST/log-scale transformations consistently.
- Document gene-level statistic choices and whether permutation procedures were adapted.
- Prefer simpler, validated adaptations when heavier adaptations do not materially improve conclusions.

### 4) Build an annotation freshness protocol

- Require at least semiannual checks for GO/Reactome/other core resources.
- Flag tools whose backend annotation dates are not stated.
- Re-run key enrichment analyses when major annotation releases occur.
- Archive annotation snapshots used for every release/report.

### 5) Add a reanalysis trigger for high-impact findings

- Revisit prior pathway results when they were generated on clearly outdated resources.
- Prioritize reanalysis for clinically actionable or translational claims.
- Compare overlap between old and current results to quantify annotation-driven drift.

## Key Takeaways

- Reproducible enrichment analysis requires both statistical benchmarking and annotation lifecycle management.
- The null hypothesis class (competitive versus self-contained) strongly shapes what appears enriched.
- For RNA-seq, many established methods remain practical with appropriate transformation steps.
- Outdated annotations can hide substantial biology and bias interpretation in real datasets.
- Versioned, update-aware enrichment workflows should be treated as baseline quality control.

## Areas For Future Improvement

- Add mandatory annotation version/date reporting fields to all enrichment outputs.
- Introduce routine "annotation drift" audits for projects spanning long timelines.
- Standardize side-by-side reruns (old versus current annotations) for major conclusions.
- Expand benchmark panels beyond current disease concentrations to test broader generalizability.
- Encourage tool ecosystems to expose historical annotation snapshots by default.

## References

- Geistlinger, L., Csaba, G., Santarelli, M., Ramos, M., Schiffer, L., Turaga, N., Law, C., Davis, S., Carey, V., Morgan, M., Zimmer, R., & Waldron, L. (2021). Toward a gold standard for benchmarking gene set enrichment analysis. Briefings in bioinformatics, 22(1), 545–556. https://doi.org/10.1093/bib/bbz158
- Wadi, L., Meyer, M., Weiser, J., Stein, L. D., & Reimand, J. (2016). Impact of outdated gene annotations on pathway enrichment analysis. Nature methods, 13(9), 705–706. https://doi.org/10.1038/nmeth.3963