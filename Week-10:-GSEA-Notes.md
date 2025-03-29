## Journal Entry: Notes from Week 10 GSEA Lecture

Date: 29th March, 2025
Estimated time taken: 3 hours
Actual time taken: 

### Recap

1. Retrieving data from GEO/other databases
2. Explore the data to see its nature/spread
3. Clean
4. Normalize
5. Score

At each of these steps, we used several plots to help visualize and characterize our data.

1. Preliminary data exploration:
- Explored data distribution with **line plot of density** - observed abundance of low count genes with high variance, which can confound our analysis despite being biologically insignificant and is often a technical artifact. Should clean up these low counts in the next step.
- Explored relationship between variation in data and sample/patient information or disease type using **MDS Plots**

2. Post data cleanup:
- Used **line plots** once again to visualize spread of data -> checked if low counts have been removed: **Yes!**
- **MDS Plot**: Does our cleanup affect the sample relationship in the data?
- **Key insight**: it's important to visualize our data before and after any processing step, to investigate whether the data fits the assumptions made by the processing step (pre-processing visualization - this will become more important in the DE analysis step) and whether processing has had its intended effect (post-processing visualization)

3. Normalization
- calcNormFactors - TMM - for RNASeq / normalizeQuantile - for microarray
- **Line plot** again to visualize change in distribution of data: not much of a change observed (but the lines have been brought closer together)
- **Box-and-whisker-plots**: better visualization for observing the effects of normalization. We see that the boxes (and the data points) have been "tightened" i.e. the variance in each individual sample is now similar across samples.
- **Key insight**: Different plots are able to convey the same information at differing levels of clarity, and some plots are better than others to communicate a particular piece of information (in this case, the effect of normalization on the spread of our data was better represented in the box-and-whisker plot rather than the line plot). 

4. Scoring our data
- The choice of the model depends on the assumptions each model makes and whether our data fit those assumptions.
- Limma: assumes data is normally dist (for microarray data and uses linear models to fit the data. calculates a moderated t-statistic using empirical bayes.
- edgeR: assumes negative binomial dist
- mean-variance plot: compare with negative binomial line - does the data fit edgeR's assumption of negative binomial distribution?
- Estimating dispersion: plot biological coefficient of variation against average log CPM
- Quasi-likelihood model and QL F-test to test for DE

5. Summarizing differential expression

- MA Plot/Volcano Plot
- Heatmap

Next, we want to look at patterns of gene expression in this data -> How do we do this? We can obtain a list of differentially expressed genes and associate these gene lists with pathways enriched in them. Some ways of doing this are:

1. Thresholded enrichment analysis (ORA)
2. Non-Thresholded enrichment analysis (GSEA)

They both involve the following workflow: extract gene list from omics experiment -> perform pathway enrichment analysis -> visualize -> interpret. However, they differ in the genes that are considered for enrichment analysis. 

### GSEA

- Non-thresholded
