
## Central Theme
Reproducibility is an engineering practice, not a reporting add-on. The goal is to make analysis re-runnable by default through workflow structure, environment control, persistent data, and clear documentation.

## Notes

- From Wratten et al.: workflow managers should be treated as reproducibility infrastructure.
- Core objective: portability + provenance + scalability + re-entrancy (resume without redoing completed steps).
- Practical implication: one-command execution should be preferred over manual multi-script runs.
- Important distinction: language/framework choice is secondary; consistency, logging, and restartability are primary.

- From Ziemann et al.: the five pillars can be converted into an operational checklist.
- Pillar 1 (literate programming): analysis + narrative + figures/tables generated from the same source.
- Pillar 2 (version control and sharing): commit history should explain analytical decisions, not only code changes.
- Pillar 3 (environment control): reproducibility fails fastest at dependency drift.
- Pillar 4 (persistent data sharing): long-term accessible repositories beat ad hoc links or "available on request".
- Pillar 5 (documentation): rerun instructions should be explicit, minimal, and validated.

## Useful Stretegies

### 1) Minimum reproducibility package per project

- `README.md`: what the project does + exact rerun command(s).
- `runbook` section: expected runtime, expected outputs, and where they appear.
- `environment` file(s): package and tool versions pinned.
- `data dictionary`: input file meanings and required columns.

### 2) Workflow design rules

- Break analysis into explicit stages: ingest, QC, transform, model, output.
- Save key intermediate artifacts with stable names.
- Make stages idempotent (safe to rerun).
- Make failures restartable (checkpoint or stage-level resume).
- Keep random processes deterministic where possible (fixed seed + logged seed).

### 3) Environment control rules

- Pin major dependencies and record exact versions.
- Prefer isolated environments (for example, `renv`, conda, container).
- Record system-level dependencies when relevant.
- Snapshot the working environment at release/submission time.

### 4) Documentation rules

- Assume rerun by someone unfamiliar with the project.
- Document inputs, outputs, assumptions, and non-obvious parameters.
- Include a "known failure points" section with common fixes.
- Keep a short changelog for analysis-impacting updates.

### 5) Validation rules

- Add quick sanity checks after each major stage.
- Define expected dimensions/ranges for critical objects.
- Validate that final outputs are regenerated from raw/processed inputs, not manual edits.
- Re-run from a clean environment before finalizing results.

## Key Takeaways

- Reproducibility quality is proportional to how many manual decisions are eliminated.
- Provenance should be machine-captured (logs, reports, commits), not memory-dependent.
- "Executable narrative" (literate reports) is one of the highest ROI practices.
- Workflow managers and five-pillar practices are complementary: one structures execution, the other structures rigor.

## Areas For Future Improvement

- Move from mostly script-based reruns to explicit workflow-managed pipelines where useful.
- Standardize project templates (README, environment, runbook, checks).
- Add lightweight automated checks (input schema checks, output presence checks).
- Improve long-term archival habits for both code snapshots and data assets.
- Reduce dependence on external services at runtime by caching critical resources.

## References

- Wratten, L., Wilm, A., & Göke, J. (2021). Reproducible, scalable, and shareable analysis pipelines with bioinformatics workflow managers. Nature methods, 18(10), 1161–1168. https://doi.org/10.1038/s41592-021-01254-9
- Ziemann, M., Poulain, P., & Bora, A. (2023). The five pillars of computational reproducibility: bioinformatics and beyond. Briefings in bioinformatics, 24(6), bbad375. https://doi.org/10.1093/bib/bbad375
