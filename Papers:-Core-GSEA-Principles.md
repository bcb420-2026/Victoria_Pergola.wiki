

## Central Theme
GSEA reframes differential analysis from isolated genes to coordinated pathway-level behaviour, improving interpretability and sensitivity for subtle but consistent biological shifts.

## Notes

- From Subramanian et al.: the main motivation is that single-gene workflows can miss coherent pathway shifts, produce long, hard-to-interpret hit lists, or show weak overlap across studies.
- GSEA addresses this by evaluating predefined gene sets against a ranked genome-wide list instead of imposing an early cutoff on individual genes.
- The method uses a running-sum enrichment score (ES) over the ranked list and identifies whether set members accumulate near the top or bottom.
- Statistical significance is estimated with phenotype-label permutation so gene-gene correlation structure is preserved, then adjusted for multiple testing using FDR.
- The paper highlights an important method revision: weighted running-sum steps reduce artifacts where uninformative mid-ranked clusters appear falsely important.
- Normalized enrichment score (NES) enables cross-set comparison across different set sizes.
- Leading-edge genes (members up to the ES maximum) are treated as the core signal driving pathway enrichment.
- The initial MSigDB framing (cytogenetic, functional, motif, neighbourhood sets) emphasizes that enrichment quality depends strongly on meaningful set definitions.

## Useful Strategies

### 1) Start with ranking quality, not just downstream statistics

- Use a ranking metric aligned with your biological contrast.
- Check whether the effect direction is represented so that the top and bottom enrichment have an interpretable meaning.
- Avoid premature hard-threshold filtering if a full ranked list is available.

### 2) Use GSEA when weak but coordinated effects are expected

- Prefer pathway-level tests when per-gene signals are modest but potentially concerted.
- Treat enrichment as evidence of collective behaviour, not proof that every pathway member is altered.
- Compare studies at the pathway level to improve reproducibility of biological interpretation.

### 3) Handle significance with permutation plus FDR discipline

- Use phenotype permutations when design supports them to preserve correlation structure.
- Interpret NES jointly with FDR, not in isolation.
- Keep in mind that conservative controls can erase signal; match error control to analysis goals.

### 4) Prioritize leading-edge interpretation

- For each enriched pathway, extract and review leading-edge genes first.
- Use overlap among leading-edge subsets to group related pathways into shared biological programs.
- Build follow-up hypotheses around recurring leading-edge drivers rather than entire broad sets.

### 5) Curate gene set sources intentionally

- Mix pathway, regulatory, and data-driven sets only when each category answers a specific question.
- Record gene set database version and category selection.
- Re-evaluate conclusions when moving between different set collections.

## Key Takeaways

- GSEA is most useful when biology is distributed across many modest gene-level effects.
- Running-sum ES, NES normalization, and FDR control form a coherent interpretation framework.
- Preserving correlation via phenotype permutation is a major strength when feasible.
- Leading-edge analysis is essential for turning significant pathways into actionable hypotheses.
- Gene set curation is part of the method, not an afterthought.

## Areas For Future Improvement

- Add a standard pre-run checklist for ranking metric choice and directionality.
- Formalize leading-edge overlap analysis as a required post-processing step.
- Track how pathway conclusions change under alternative gene set collections.
- Integrate pathway-level replication checks across cohorts earlier in analysis.
- Document all enrichment parameters and database versions in one reproducibility table.

## References

- Subramanian, A., Tamayo, P., Mootha, V. K., Mukherjee, S., Ebert, B. L., Gillette, M. A., Paulovich, A., Pomeroy, S. L., Golub, T. R., Lander, E. S., & Mesirov, J. P. (2005). Gene set enrichment analysis: a knowledge-based approach for interpreting genome-wide expression profiles. Proceedings of the National Academy of Sciences of the United States of America, 102(43), 15545–15550. https://doi.org/10.1073/pnas.0506580102
