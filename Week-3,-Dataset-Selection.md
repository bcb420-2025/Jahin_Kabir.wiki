# Selecting a dataset for gene expression analysis

Expected time to complete: 2 hours

Actual time taken: ~2.5 hours

In this journal entry, I will outline my steps in selecting a dataset for analysis for this course, specify my selection criteria and motivation for using this dataset, and summarize some key characteristics of the data that may be relevant to my downstream analysis.

## Dataset
GEO Accession Number: GSE232825

Dataset title: Transcriptomics of Chronic Active Antibody-Mediated Rejection of Human Kidney Allografts and Identification of Intragraft Overexpression of Natural Kill Cell Cytotoxicity Gene Set

Paper title: Transcriptomic signatures of chronic active antibody-mediated rejection deciphered by RNA sequencing of human kidney allografts 

## Background

Since I work in a transplant immunology lab and am currently working on characterizing natural killer (NK) cell biology in transplant-rejection-specific contexts for BCB430, I am interested in analyzing kidney tissue samples from kidney transplant recipients (this will likely be a comparison between healthy non-rejecting samples and samples from patients undergoing different kinds of rejection). 

However, because I do not want my course project to be the exact same as my own research, I have chosen to analyze a bulk RNA-seq dataset, as opposed to the single-cell RNA-seq datasets that I am using for my BCB430 research. This will introduce a novel aspect to my overall research trajectory while also allowing me to explore a field I am already interested in. Moreover, since many modern single-cell techniques are inspired by bulk RNA-seq methodologies, I believe that gaining a deep understanding of bulk analysis is important for thinking carefully about the single-cell approach. Since I have never worked with bulk RNA-seq data before, I therefore think analyzing bulk RNA-seq data may be the most useful for my own learning objectives.

## Selection Criteria

Below is the GEO search term that I used to find human RNA-seq samples from kidney transplant recipients undergoing transplant rejection:

`(((("kidney"[Description] OR "renal"[Description]) AND ("rna"[Description] OR "transcriptome"[Description]) AND ("allograft"[Description] OR "transplant"[Description] OR "graft"[Description]) AND ("rejection"[Description] OR "failure"[Description] OR "dysfunction"[Description] OR "rejection-related"[Description])))) AND homo sapiens[Organism]`

From the results I got, I looked for datasets that met the following requirements:

1. RNA-seq, preferrably of total RNA (high breadth of coverage) (This dataset is total RNA)

2. Counts data available (Yes, for this dataset)

3. Sufficiently high number of samples - for this dataset, n = 57

4. Interesting comparator groups - for the paper I selected, these were chronic active antibody-mediated rejection (CA-ABMR) (n=15), active antibody-mediated rejection (n=7), T-cell mediated rejection (TCMR) (n=17), non-rejection (n=8)

5. Sufficient number of biological replicates for each comparator group (see above)

6. Recent publication

## References

1. Shah, Y., Yang, H., Mueller, F. B., Li, C., Gul Rahim, S. E., Varma, E., Salinas, T., Dadhania, D. M., Salvatore, S. P., Seshan, S. V., Sharma, V. K., Elemento, O., Suthanthiran, M., & Muthukumar, T. (2024). Transcriptomic signatures of chronic active antibody-mediated rejection deciphered by RNA sequencing of human kidney allografts. Kidney International, 105(2), 347–363. https://doi.org/10.1016/j.kint.2023.11.012

