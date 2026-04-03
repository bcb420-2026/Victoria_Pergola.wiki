**Dataset:** [GSE255359](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE255359) (Quintela-Fandino et al. 2024, *Clin Cancer Res*)
 
## 1: Defining the Biological Question
 
The most important thing I did before building any slides was writing out a single central question that the presentation would answer. I wanted my presentation to tell a story with a clear goal rather than just showing my results and figures.
 
The question I landed on was:
 
> *What pathways are remodelled by nintedanib, and do they match the expected mechanism of ECM stiffness reversal?*
 
This works as a framing device because it has a clear biological premise (MeCo score reduction = ECM softening = withdrawal of mechanosensing), a testable prediction (integrin adhesion down, OXPHOS up, immune signalling up), and a definitive answer that the results either support or contradict.
 
**Background Research**
 
I started from what the paper already concluded clinically, which was that nintedanib reduces MeCo score and improves prognosis. However, the study did not discuss the molecular mechanism(s) behind that clinical observation. The gap between the clinical finding and the molecular mechanisms is what I want to explore in this assignment.
 
---
 
## 2: Building the Pipeline Diagram in Lucidchart
 
**Tool:** Lucidchart (https://www.lucidchart.com)
 
I built the pipeline diagram in Lucidchart rather than directly in PowerPoint because it is purpose-built for flowcharts. It includes features for boxes, connecting arrows, and swim lanes, which were quite effective to visualize my workflow across assignments 1 and 2.
 
### Layout
 
I used a **two-row horizontal layout** with swimlanes:
 
- **Row 1 (Assignment 1):** GEO Download → ID Mapping → Filter & Normalize → Differential Expression
- **Row 2 (Assignment 2):** ORA, GSEA, EnrichmentMap — all fed from the DE output
 

Each box contains four things: the step name, the tool and version, the key function or parameter, and the output. For example: *Filter & Normalize / edgeR v4 / filterByExpr + TMM / 16,413 genes*. 


<img width="1440" height="700" alt="image" src="https://github.com/user-attachments/assets/adaefdbd-f419-450f-ae4a-2e941edad025" />

 
---
 
## Step 3: Answering the Biological Question
 
**1. Did we see the predicted downregulation of mechanosensing?**
* ORA identified negative regulation of integrin-mediated cell adhesion as the top downregulated term (FDR = 3.2×10⁻³)
* Integrins are the primary sensors of ECM stiffness, so their transcriptional withdrawal is direct evidence that the MeCo-driving mechanosensing cascade is being reversed (Zhang, M., & Zhang, B. 2025).
 
**2. Did we see the predicted metabolic shift?**
* ORA, GSEA, and EnrichmentMap all independently recovered mitochondrial oxidative phosphorylation as the dominant post-treatment signal.
  * Mechanistically explained by the integrin–FAK–YAP–HIF-1α axis: stiff ECM suppresses OXPHOS via HIF-1α stabilization, so ECM softening relieves that suppression (Zhang, M., & Zhang, B. 2025).
* Cross-method convergence — three independent frameworks pointing to the same answer — strong evidence rather than noise.
 
**3. Where did predictions fail or diverge?**
* The immune activation signal was weaker than expected
   * Inflammatory response terms appeared in the combined ORA analysis but were not among the top results. 
* GSEA did not recover immune gene sets at FDR < 0.05.
   * Suggests that immune infiltration may not yet be a dominant transcriptional feature at the run-in timepoint sampled.


---

## References

Zhang, M., & Zhang, B. (2025). Extracellular matrix stiffness: mechanisms in tumor progression and therapeutic potential in cancer. Experimental hematology & oncology, 14(1), 54. https://doi.org/10.1186/s40164-025-00647-2

---
 
## Useful Links
 
| Resource | URL |
|---|---|
| Lucidchart | https://www.lucidchart.com |
| GEO dataset (GSE255359) | https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE255359 |
| Original paper (Quintela-Fandino et al. 2024) | https://doi.org/10.1158/1078-0432.CCR-24-1518 |
 