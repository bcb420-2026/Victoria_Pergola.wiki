

## Central Theme
High-quality pathway analysis is an end-to-end workflow problem: gene-list construction, statistically appropriate enrichment choice, and map-based interpretation must be aligned, versioned, and reproducible.

## Notes

- From Reimand et al. Nature Protocols: pathway enrichment is organized into three linked stages: define gene list, run enrichment, then visualize/interpret.
- Method choice should depend on the input structure: fixed gene list versus whole-genome ranked list.
- For ranked whole-genome inputs, GSEA is explicitly positioned as threshold-free and preferable to arbitrary cutoffs.
- For fixed lists, over-representation workflows (for example, Fisher-style tests via g:Profiler) are appropriate, but background definition is critical to avoid inflated significance.
- The protocol stresses multiple-testing context: BH-FDR is standard, but assumptions are imperfect because pathways overlap; treat adjusted values as practical filtering tools.
- For GSEA-specific interpretation, NES direction and magnitude plus leading-edge subsets are central, not p-values alone.
- Gene set permutation versus phenotype permutation is framed as a design decision tied to replicate count and computational cost.
- EnrichmentMap-based visualization addresses pathway redundancy by clustering overlapping sets into interpretable themes.
- Interpretation guidance is operational: validate expected themes first, then evaluate novel themes, then inspect pathway-level genes and network context.

## Useful Strategies

### 1) Decide enrichment mode from data geometry

- Use ranked methods when most genes have meaningful scores.
- Use list-based methods when only selected genes are available.
- Avoid forcing partial ranked inputs into whole-genome assumptions.

### 2) Lock background and identifier integrity early

- Define an explicit background set when assay coverage is limited (for example, panels or phosphoproteomics).
- Ensure gene identifiers match between input and gene set database formats (for example, GMT).
- Record all ID conversions and dropped genes before enrichment.

### 3) Separate statistical filtering from biological prioritization

- Use FDR/Q-value thresholds for coarse filtering.
- Rank shortlisted pathways by effect-oriented metrics (for example, NES) and context relevance.
- Inspect leading-edge genes to identify mechanistic drivers.

### 4) Use map-based redundancy reduction as a standard step

- Build enrichment maps to cluster overlapping pathways into themes.
- Tune node and edge filters interactively to remove weak/noisy redundancy.
- Annotate clusters before reporting to keep the interpretation pathway-theme oriented.

### 5) Add interpretation guardrails for discovery claims

- Confirm expected biology as positive controls before highlighting novel findings.
- Prioritize the strongest signals first, then progressively weaker themes.
- For high-impact pathways, inspect gene-level heatmaps and pathway/network context before final claims.

## Key Takeaways

- Pathway analysis quality depends as much on workflow decisions as on test formulas.
- Ranked versus non-ranked input should drive method selection.
- Background definition can be a major source of false positives in list-based enrichment.
- NES/leading-edge interpretation and map-based clustering improve biological readability.
- Reproducible enrichment reporting requires parameter, version, and identifier transparency.

## Areas For Future Improvement

- Build a reusable pre-enrichment checklist (input type, background, ID namespace, database version).
- Standardize dual reporting of statistical significance and effect-oriented ranking metrics.
- Automate enrichment-map annotation and cluster naming rules.
- Add sensitivity runs across alternative pathway databases to quantify conclusion stability.
- Benchmark practical trade-offs between gene set and phenotype permutation settings on local datasets.

## References

- Reimand J, Isserlin R, Voisin V, Kucera M, Tannus-Lopes C, Rostamianfar A, Wadi L, Meyer M, Wong J, Xu C, Merico D, Bader GD. Pathway enrichment analysis and visualization of omics data using g:Profiler, GSEA, Cytoscape and EnrichmentMap. Nature Protocols. 2019;14(2):482-517. doi:10.1038/s41596-018-0103-9.
