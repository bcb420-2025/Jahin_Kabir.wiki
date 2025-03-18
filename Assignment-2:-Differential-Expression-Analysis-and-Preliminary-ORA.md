## Journal Entry: Differential Gene Expression Analysis and Preliminary ORA

Date: 

Expected Time Taken: 4 days

Estimated Actual Time Taken: 4 days

### Introduction and Dataset Overview

My analysis will focus on exploring differential gene expression in human kidney allografts affected by chronic active antibody-mediated rejection (caABMR) versus non-rejection controls. The dataset (GEO Accession: GSE232825) was originally downloaded via GEO’s NCBI-generated RNA-seq count data feature, as detailed in Assignment 1. This project builds on our previous work by normalizing the raw counts and performing downstream analyses that include data quality assessment, differential expression testing using edgeR, and a preliminary over-representation analysis (ORA).

The paper associated with the dataset is "Transcriptomic signatures of chronic active antibody-mediated rejection deciphered by RNA sequencing of human kidney allografts."

### Data Normalization and Quality Control

- We began by loading our preprocessed count matrix and the sample metadata. 

- The boxplot revealed aligned sample medians with similar spreads, while the density plot demonstrated an approximate normal distribution of the log2-transformed data.

- These results indicated that our normalization procedures rendered the data suitable for further analysis.

### Sample Separation Analysis

- To verify that our samples segregate by biological condition, we created an MDS plot using edgeR’s DGEList and limma’s plotMDS() functions. The MDS plot clearly showed that samples were separated by disease state (caABMR vs. non-rejection), supporting our decision to focus on these two groups for differential expression analysis. 

- However, we did not look at sample separation by any other potential factors that could be contributing to differences in gene expression, since the sample info table only had information about disease state.

- This means that there could be hidden confounding variables affecting our analysis, which we should be aware of going forward.

### Differential Expression Analysis with edgeR

For the differential gene expression analysis, we opted for edgeR due to its strengths in handling RNA-seq count data with a negative binomial model. This approach allowed us to:

- Accurately estimate gene-wise dispersion (using estimateDisp).
- Fit a quasi-likelihood generalized linear model (glmQLFit) that accounts for variability in dispersion estimates.
- Conduct robust quasi-likelihood F-tests (glmQLFTest) for determining differential expression.
- We constructed our design matrix using the treatment variable (identical to genotype in our sample table) based on the insights from our MDS plot.
- Given the high number of genes tested, we employed the Benjamini-Hochberg (BH) method to adjust for multiple hypothesis testing. This approach controls the false discovery rate (FDR), ensuring that the proportion of false positives remains acceptably low.
- Our analysis showed that while a certain number of genes were significant based solely on the p-value threshold, fewer genes remained significant after BH correction. This indicates that the more stringent FDR control filtered out potential false positives, leaving a more robust set of differentially expressed genes.

### Visualization of Differential Expression

- We generated a volcano plot to visualize the top 30 differentially expressed genes. In this plot:
- Notably, several genes such as chemokines (e.g., CCL3, CCL4) and cytokine receptors (e.g., IL12RB) were markedly upregulated in caABMR. This suggests that the inflammatory response plays a central role in the rejection process, with the majority of significant genes showing upregulation in the caABMR group.

### Heatmap

A heatmap of the top differentially expressed genes was constructed to assess sample clustering based on gene expression profiles. The heatmap revealed:

A broad upregulation of specific gene clusters in the caABMR samples.
Some caABMR samples, however, clustered more closely with the non-rejection group, hinting at underlying heterogeneity within the rejection cases.
This pattern suggests that while a core set of genes is consistently upregulated in caABMR, there may be additional factors influencing gene expression patterns across samples.
Preliminary Over-Representation Analysis (ORA)
In the final phase, we performed a preliminary ORA using g:Profiler (via the gprofiler2 package) on three gene sets:

Combined Gene Set: Genes significantly differentially expressed with an absolute log fold change > 1.1.
Upregulated Gene Set: Genes with significant upregulation in caABMR.
Downregulated Gene Set: Genes with significant downregulation (though the current code appears to query the same set as upregulated; this will be revisited in subsequent analyses).
The ORA, corrected using FDR, aimed to identify enriched biological processes, molecular functions, and KEGG pathways. Early results indicate an enrichment in immune response pathways, consistent with our observation of increased expression of inflammatory genes in caABMR.

### Conclusions and Future Directions
Today's analysis robustly demonstrates that:

- The RNA-seq data are well normalized and quality-controlled.
- The samples separate by disease state (caABMR vs. non-rejection).
- Differential expression analysis via edgeR, with BH correction for multiple testing, identified a set of robust differentially expressed genes.
- Visualization through volcano plots and heatmaps supports the hypothesis that caABMR is associated with a pronounced upregulation of genes involved in inflammatory and immune responses.
- Preliminary ORA suggests significant pathway enrichment of immune-related pathways in caABMR, warranting further detailed exploration.
- Future work will aim to refine the ORA (e.g. performing GSEA) and integrate additional clinical variables to uncover further insights into the molecular underpinnings of antibody-mediated rejection.