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


<img width="2000" height="850" alt="image" src="https://github.com/user-attachments/assets/adaefdbd-f419-450f-ae4a-2e941edad025" />

 
---
 
## Useful Links
 
| Resource | URL |
|---|---|
| Lucidchart | https://www.lucidchart.com |
| GEO dataset (GSE255359) | https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE255359 |
| Original paper (Quintela-Fandino et al. 2024) | https://doi.org/10.1158/1078-0432.CCR-24-1518 |
 