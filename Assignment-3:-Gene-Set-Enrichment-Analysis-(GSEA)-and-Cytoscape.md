## Journal Entry: Non-Thresholded Gene Set Enrichment Analysis (GSEA) and Cytoscape

**Date:**  
**Expected Time Taken:** 5 days  
**Estimated Actual Time Taken:** 5 days  

### Introduction

While our preliminary over-representation analysis (ORA) provided useful biological insight, it relied on an arbitrary threshold for defining differentially expressed genes. To avoid this limitation, I performed **non-thresholded Gene Set Enrichment Analysis (GSEA)** to consider ranked gene expression data without the need to predefine significance cutoffs.

This approach allows for the detection of subtle but coordinated changes in biological pathways, which may be missed by traditional thresholded approaches. This is especially relevant in our dataset, where chronic active antibody-mediated rejection (caABMR) may involve broad, systemic immune activation that isn’t fully captured by analyzing only the most extreme genes.

### Methods

- **Ranking Metric:** Genes were ranked based on -log10(FDR)*sign(FC) from the edgeR differential expression analysis.
- **Tool Used:** The GSEA software was run on the fly using a command line executed from the R Notebook to perform the enrichment analysis in R.
- **Gene Set Database:** I used the **WikiPathways 2024 human collection**, downloaded in GMT format. This collection includes a comprehensive set of manually curated pathways relevant to immune responses, signaling, and disease mechanisms (among other pathways).
- **Gene Identifier Mapping:** Since WikiPathways uses Entrez IDs, the gene list was converted from HUGO symbols to Entrez IDs using the `mapIds` function from the `AnnotationDbi` package.
- **Statistical Correction:** Adjusted p-values (FDR) were used to determine significance of pathway enrichment, ensuring control over false discovery.

### Results

#### Overall Summary

- GSEA revealed that several immune-related pathways were **significantly enriched** in caABMR samples, and, most importantly the allograft rejection pathway was enriched as expected.
- Most significantly enriched pathways had **positive normalized enrichment scores (NES)**, indicating **upregulation** in the caABMR group.
- A smaller number of pathways were negatively enriched, suggesting their **relative downregulation** in rejection compared to non-rejection controls.

### Annotation Source Review

- The **WikiPathways 2024 human database** was chosen due to its regular monthly updates, community curation model, and availability of pathways relevant to transplant immunology.
- One potential caveat is that community contributions to WikiPathways may vary in quality, requiring critical interpretation of results. Nevertheless, it remains a robust resource for this exploratory stage.
- More detailed notes about my annotation source can be found in the corresponding journal entry.

#### Top Positively Enriched Pathways (Upregulated in caABMR)


#### Top Negatively Enriched Pathways (Downregulated in caABMR)

- A small set of metabolic and homeostatic pathways showed negative enrichment, which may reflect **tissue dysfunction** or **loss of normal cellular processes** in rejecting grafts.

### Visualization

For my report, I presented the following figures from the GSEA output:
- **Enrichment Plots** for key pathways (e.g., “Antigen processing and presentation”) illustrated the distribution of gene ranks and how core enrichment genes contributed to the NES.
