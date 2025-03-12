## Annotation Source 

**Date Started:** 10th March 2025
**Date Completed:** Completed 12th March 2025

**Objective:** To outline my process and rationale for choosing an annotation source (Edit: WikiPathways) for my analysis

**Expected Time Taken:** 1 hour

**Actual Time:** 3 hours (additional time taken due to having to find another annotation dataset after my initial choice was taken)

---

### My Process

- First, I aimed to look for annotation sources that were curated specifically for analysis of immune-related pathways. To this end, I found two databases: InnateDB, and ImmPort (which InnateDB draws from).
- InnateDB did not have availability of GMT data, and it is too specific to innate immune pathways. I don't want to limit my analysis to innate immunity, and the lack of GMT data makes it challenging to work with this dataset (although there are ways to convert other file formats to GSEA-appropriate formats). Therefore, I chose to go with ImmPort.
- However, ImmPort was taken by another student in the course, so I decided to look for additional annotation sources that may help in my analysis.
- I found WikiPathways, an open-source biological pathway database that relies on community contributions and review to maintain an expansive collection of pathways, and decided to look more into it.

---

### **What Sort of Data Is It? What Sort of Information Does It Offer Us?**

WikiPathways provides **biological pathway annotations** that are manually curated by a community of researchers. These pathways represent molecular interactions, biological processes, and regulatory networks. It offers **gene-level annotations** that are associated with **biological processes**, **signaling pathways**, **metabolism**, and **disease pathways**. For our analysis, we will be focussing on the pathways related to immune responses and immune signalling.

By using WikiPathways, we can map the differentially expressed genes in our RNA-seq dataset to relevant **immune-related pathways**, allowing us to understand the molecular mechanisms of transplant rejection and compare them to healthy controls.

---

### **When and Where Was It Published? Was It Published?**

WikiPathways was **first published in 2009** in:
- [Kelder T, et al. (2009) Mining Biological Pathways Using WikiPathways Web Services. PLoS One](https://doi.org/10.1371%2Fjournal.pone.0006447).

Their most recent publication is:
- [Agrawal A, et al. (2024) WikiPathways 2024: next generation pathway database. NAR](https://doi.org/10.1093/nar/gkad960).

---

### **Is This Annotation Set Updated Regularly or Is It a Static Source?**

WikiPathways is **updated regularly** by community members. New pathways are added, and existing ones are updated monthly. Regular updates ensure that the resource incorporates the latest discoveries and emerging data, which is critical for keeping up with advancements in biological research, especially in cutting-edge fields like transplant immunology.

Updates are assessed for maintenance of community standards and requirements by a rotating team of reviewers, and once approved, is added to the database on a monthly basis. 

However, because this is an open-source database, the onus of reviewing and ensuring biological accuracy of the pathway modifications falls on community members, which can come with its pros and cons. As an advantage, this means that there is a large body of expert who review and modify additions to the existing database, making it robust and up-to-date with new findings in molecular biology. However, a disadvantage is that some of these changes might be erroneous or may have been inferred from inadequate empirical evidence, making post-analysis validation critical. Despite this, I have chosen to go with this database due to its robustness, and will keep these shortcomings in mind when interpreting my results. Specifically, for any claim I make about biological relevance, I will try to support my inferences with published research in the field.

---

### **Where Can I Find This Data?**

WikiPathways data is available for download from the following sources:
- **WikiPathways Download Page:** [https://www.wikipathways.org/#download](https://www.wikipathways.org/#download)
- **REST API for programmatic access:** [https://webservice.wikipathways.org/ui/](https://webservice.wikipathways.org/ui/)

Pathways relevant to immune responses and transplant rejection can be retrieved directly from the website or through the API.

---

### **How Is the Data Formatted and Released? Does It Exist in Some Sort of Standard File Format?**

WikiPathways data is made available in several standard formats, including GMT format which is particularly useful for pathway-based analysis of differentially expressed genes.

Data is also available in other formats, such as GPML (GenMAPP Pathway Markup Language), a custom XML-based format for pathway visualization and editing, JSON, RDF, CSV, and XML. These file formats allow for easy integration with various bioinformatics tools and analyses.

---

### **What Identifiers Are Associated with These Annotations?**

GMT files from WikiPathways pathways are annotated with Entrez Gene IDs, so I will have to convert them to HUGO gene symbols before use.

---

Finally, I checked whether this annotation source contains immune-related pathways that were recently updated by searching "immunology 2024" on their search page. This returned several results for immune pathways. I have therefore chosen to work with this database, as it will help me gain insight into the immune processes associated with chronic rejection in my samples.
