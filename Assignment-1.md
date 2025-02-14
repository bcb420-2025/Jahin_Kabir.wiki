# Loading, Cleaning, and Normalizing Our Dataset for DE analysis

Objective: Load our chosen dataset into R, explore it and filter the dataset, and normalize the dataset.

Expected time taken: 2 days

Actual time taken: 3-4 days

Much of the extra time was required because I had to figure out how to retrieve the data in the appropriate format -- I highlight the issues I ran into below, under Data Retrieval in R.

(Note: I admittedly did not do the best job at keeping track of time for this journal entry, since it was mostly done in chunks between doing work for other courses. This problem could've been avoided if I had structured my work a bit more and sectioned it off into specific time blocks to work on specific sections, and concurrently added to this journal as I go -- with frequent commits -- rather than committing the entire thing in one go. Something to keep in mind for the future.)

## Dataset Selection

The dataset selected, and the rationale for choosing this dataset, has been explained in my previous journal entry (Week 3, Dataset Selection). To elaborate on it a bit more, below I talk briefly about what the motivation, design, and findings of the study, especially the parts pertinent to my own analysis.

[insert more explanation here]

## Data Retrieval in R

### Initial Attempt - Downloading GEO Supplementary File

`geoid <- "GSE232825"
gse <- GEOquery::getGEO(GEO = geoid, GSEMatrix = FALSE)
gse@header$summary`

`sample_names = GEOquery::getGEOSuppFiles(geoid, fetch_files = FALSE)
sample_names$fname`

`download_dir <- file.path(getwd())

missing_files <- sample_names$fname[!unlist(lapply(sample_names$fname, FUN=function(x){file.exists(file.path(download_dir,geoid,x))}))]

if(length(missing_files) >0){
  for(i in 1:length(missing_files)){
    #get the supplementary files
    sfiles = GEOquery::getGEOSuppFiles(geoid,
                             filter_regex = missing_files[i],
                             baseDir = download_dir,
                             fetch_files = TRUE)
    }
`

`utils::untar("~/projects/Course_Project/GSE232825/GSE232825_RAW.tar")`

`GSM7384016 <- read.table(
  file.path(download_dir, "GSM7384016_10A_S28_fpkm.txt.gz"),
  header=TRUE,
  check.names=TRUE)`

GSM7384016

However, the count matrices in this tarball turned out to contained FPKM-normalized counts, and not raw counts like we needed. Since FPKM-normalization is not good for comparing across samples (it relies on the assumption that the total RNA content is similar across samples, which may not be true), we want to re-normalize by e.g. transcript per million (TPM) and therefore need the raw counts.


### Attempt 2 - Downloading via New GEO Raw Counts Feature

Therefore, I instead used the GEO Raw Counts Feature, which was recently introduced on GEO to assist the acquisition of raw counts without having to align raw sequencing files to the genome every time. This provides a harmonized (i.e. produced through a standard pipeline and meeting shared standards) source of counts data for all sequencing data on GEO (right now, only the more recent datasets have this feature, but they aim to expand to all datasets).

For future reference, I am including this brief description of their workflow here:

`[insert description of GEO counts workflow]`

### Summarizing Sample Information


## Data Processing

### Filtering

### Normalization

### Mapping to HUGO Gene Symbols



