This section outlines the key takeaways from each major phase of my RNA-seq analysis pipeline used to explore chronic active antibody-mediated rejection (caABMR) in kidney transplant samples. It connects analytical methods to broader biological interpretation and future applications.

### Data Processing, Normalization, and Quality Control

Key Insight:
- Normalization is foundational. Boxplots and density plots confirmed that normalization rendered the data suitable for downstream comparisons by aligning expression distributions across samples.
- It is crucial to visualize data plots before (to check assumptions) and after (to ensure processing had expected results)
- Without proper normalization, technical noise can dominate biological signals. This step ensured our findings are driven by biology, not artifacts.

### Sample Separation and Hidden Confounding

- MDS plots revealed clear separation between caABMR and non-rejection samples based on gene expression, suggesting strong biological differences. However, the lack of metadata on other variables (e.g., batch effects) limits our ability to rule out hidden confounders.

- Sample separation is encouraging, but full confidence in results requires consideration of all possible sources of variation—not just the primary variable of interest.

### Differential Gene Expression (DGE) with edgeR

Key Insight:

-DGE analysis identified immune-related genes—like CCL3, CCL4, and IL12RB—as significantly upregulated in caABMR samples. Using the quasi-likelihood method in edgeR provided robust statistical testing even with moderate sample sizes.

- edgeR's framework allows for high-confidence detection of differentially expressed genes, pointing to immune activation as a central feature of chronic rejection.

### Over-Representation Analysis (ORA)

Key Insight:

- ORA highlighted immune system processes and inflammatory signaling pathways as enriched in upregulated gene sets. However, its reliance on arbitrary thresholds may overlook more subtle, coordinated shifts in gene expression.

- ORA provides quick biological context but lacks sensitivity. It's a good first step, but not sufficient for fully understanding complex transcriptional changes.

### Gene Set Enrichment Analysis (GSEA)

- Non-thresholded GSEA captures broader, coordinated upregulation in immune pathways, including T cell activation, antigen presentation, and cytokine signaling.

- GSEA revealed systemic pathway-level alterations in caABMR, not just gene-level changes. This is especially valuable in diseases where multiple small expression shifts can have large biological effects.

### Biological Interpretation: Immune Mechanisms in caABMR

Key Insight:
- Integrated results suggest that caABMR involves both innate and adaptive immune responses. Inflammatory chemokines, cytokine receptors, and antigen processing genes were consistently upregulated.

- This supports the idea that caABMR reflects ongoing immune surveillance and damage. It highlights specific immune processes that may serve as therapeutic or diagnostic targets in transplant settings.

