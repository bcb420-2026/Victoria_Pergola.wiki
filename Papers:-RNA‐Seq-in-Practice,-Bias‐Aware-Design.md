

## Central Theme
RNA-seq is no longer just a sequencing task; it is a chain of design decisions where each stage (wet lab + computational) can introduce bias. Reliable conclusions come from choosing methods that match the biological question and explicitly controlling technical variation at every step.

## Notes

- From Dawadi et al. (From bench to bytes): beginner RNA-seq success depends on decision-oriented analysis, not just running default tools.
- Core pipeline logic: QC -> trimming -> alignment/pseudoalignment -> post-alignment QC -> quantification -> normalization/filtering -> DE modeling -> interpretation.
- Preprocessing is not optional cleanup; each upstream choice propagates into DE results.
- Experimental design matters as much as software choice: replicates and sequencing depth set the ceiling on power.
- Useful practical warning: one replicate per condition is exploratory only; robust inference needs replication.

- Normalization is context-dependent, not one-size-fits-all.
- CPM/RPKM/FPKM/TPM are useful in specific contexts, but DE-focused methods (for example, DESeq2/edgeR frameworks) are preferred for inferential testing.
- Method assumptions should be checked (for example, whether most genes are expected not to shift strongly).
- Scaling choices for visualization (log/z-score/VST/rlog) change what patterns become visible in PCA/heatmaps.

- From Stark et al. (RNA sequencing: the teenage years): RNA-seq has matured into a family of methods, not a single protocol.
- Short-read remains dominant for routine DGE, but long-read and direct RNA sequencing address transcript isoform complexity and some library-prep biases.
- Quantification strategy and normalization choice can influence final biological conclusions more than many users expect.
- Multi-mapped/ambiguous reads are a core source of quantification uncertainty and need explicit handling.
- Library strategy should follow study goals: poly(A) enrichment vs rRNA depletion, 3'-tag methods for scale, specialized methods for 5' end or structural questions.
- Beyond bulk: single-cell and spatial transcriptomics answer different biological questions and are not interchangeable with bulk RNA-seq.

## Useful Strategies

### 1) Question-first RNA-seq planning

- Define primary endpoint before choosing tools: gene-level DGE, isoform analysis, cell-state discovery, or spatial context.
- Match sequencing strategy to endpoint.
- For routine DGE, prefer bulk short-read workflows.
- For isoform resolution or transcript structure questions, prioritize long-read or direct RNA approaches.
- For cellular heterogeneity or tissue architecture questions, prioritize single-cell or spatial approaches.
- Set minimum acceptable replicate count and target read depth before library prep.

### 2) Preprocessing decision checklist

- Run initial QC and document failures (adapter contamination, duplication, base-quality decay, composition shifts).
- Trim only as needed; avoid over-trimming that removes informative bases.
- Choose aligner/quantifier based on annotation quality and transcript complexity.
- Perform post-alignment QC (mapping quality, multi-mapping burden, strandedness consistency).
- Keep an auditable record of all filtering thresholds.

### 3) Normalization and modelling rules

- Treat normalization as a model assumption step, not formatting.
- Use DE-oriented frameworks for inference and reporting.
- Check sensitivity of results to plausible normalization/model choices when conclusions are high-stakes.
- Filter consistently and transparently before modelling.
- Report effect size + uncertainty + adjusted p-values together (not p-values alone).

### 4) Validation and interpretation discipline

- Separate statistical significance from biological plausibility.
- Use orthogonal validation for key targets (for example, qPCR/protein-level validation where relevant).
- Confirm that top findings are not driven by obvious technical artifacts (batch, outliers, composition shifts).
- Re-check group separation and replicate consistency with PCA/heatmaps after transformation.

### 5) Reproducible reporting habits

- Save complete parameter settings for each tool stage.
- Keep one analysis entry point and deterministic execution order.
- Preserve intermediate objects needed to audit gene-level decisions.
- Report limitations explicitly (coverage limits, ambiguous mapping, annotation dependence, platform bias).

## Key Takeaways

- RNA-seq quality is determined more by design discipline than by any single tool.
- Quantification + normalization choices can materially change downstream biological interpretation.
- Replication, QC rigour, and transparent assumptions are non-negotiable for trustworthy DGE.
- Short-read, long-read, and direct RNA methods are complementary; "best" depends on the biological question.
- A strong analysis is one that can be explained, rerun, and challenged step-by-step.

## Areas For Future Improvement

- Pre-register analysis decisions (primary endpoint, filtering rules, model contrasts) before running DE.
- Add sensitivity analyses as a standard section (normalization/model robustness checks).
- Expand routine uncertainty reporting for ambiguous reads and transcript-level quantification.
- Build clearer decision trees for when to switch from bulk short-read to long-read/single-cell/spatial methods.
- Standardize validation criteria for moving from statistical hits to biological claims.

## References

- Dawadi, P., Pokharel, B., Shrestha, A., Niraula, D., Naeem, A., Miura, S., Roy, M., & Nepal, S. (2025). From bench to bytes: a practical guide to RNA sequencing data analysis. Frontiers in genetics, 16, 1697922. https://doi.org/10.3389/fgene.2025.1697922
- Stark, R., Grzelak, M., & Hadfield, J. (2019). RNA sequencing: the teenage years. Nature reviews. Genetics, 20(11), 631–656. https://doi.org/10.1038/s41576-019-0150-2
