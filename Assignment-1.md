# Objective

The objective of this task is to analyze the RNAseq dataset that was identified on GEO. The journal entry associated with choosing the dataset can be found [here](https://github.com/bcb420-2024/Kevin_Zhu/wiki/Choosing-GEO-Dataset).

# Overview on Dataset and Paper
### Alzheimer's Disease background and Paper Overview

TODO: add sources

* γ-Secretase is a protease known to cleave the CTFs of amyloid-beta precursor protein (APP) at its gamma site. γ-Secretase cleavage of APP CTFs generates secreted Aβ and p3 peptides as well as the APP intracellular domain (AICD) that may act in transcriptional regulation.

* Aβ forms soluble oligomers that are neurotoxic and accumulate into characteristic amyloid plaques observed in the brains of patients with AD. It has also been shown that mutations to key catalytic subunits of gamma-secretase is associated with familial AD (early onset). 

* γ-Secretase is known to cleave other protein substrates. For example, it seems to be important for Notch signalling. Notch signalling is involved in the differentiation of cells into neurons as well as controlling cancer cell division. We still don't have a full understanding of what γ-Secretase does to non-proliferating cells (such as neurons).

* ApoE4 variant is a genetic risk factor for AD. ApoE synthesis is enhanced in astrocytes and microglia during neuroinflammation in AD, and ApoE may act by mediating cholesterol transport. Lipid accumulations containing cholesterol are common in the brains of patients with AD, suggesting a dysfunction of lipid metabolism in neurons in AD. How cholesterol and other lipids contribute to the neuronal impairments in AD and whether they might be related to γ-secretase are poorly studied.

* In mouse embryonic fibroblasts (MEFs), γ-secretase inhibition lowered cellular cholesterol ester levels and reduced endocytosis of the low-density lipoprotein receptor (LDLR). However, No studies were carried out in human neurons, whose cholesterol metabolism is uniquely different from that of glia or peripheral cells.

* Authors of the paper show that chronic suppression of γ-secretase, either pharmacologically or genetically, causes a loss of synaptic function that is induced by a decrease in cholesterol, revealing a direct causal relationship between γ-secretase, cholesterol, and synapses.

### Dataset Overview

TODO: explain different treatments of neurons to inhibit γ-Secretase. ✅

* Authors trans-differentiated human embryonic stem (ES) cells into induced neurons (iNeurons), producing a population of relatively homogenous forebrain neurons. 
* RNA-seq experiments were conducted on each of the six biological replicates, following three treatment protocols: **Control**, **DAPT**, and **LY411575**. Specifically, DAPT and LY411575 treatments pharmaceutically induced chronic inhibition of γ-secretase. 
* The authors seem to conclude that the upregulated genes induced by the γ-secretase inhibition in human neurons are associated with the synthesis or transport of cholesterol. 


# Analysis Steps V1

TODO:
1. Map data to HUGO symbols ✅
   * Introduction of Dataset 
   * Downloading the Dataset
2. Clean the data (removing outliers) ✅
   * Converting Dataset from Transcript to Gene Level 
   * Filtering the Data
3. Apply Normalization ✅
   * Initial Plotting 
   * Normalization using TMM
4. Initial Analysis and Documentation ✅
   * MDS Plotting 
   * Writing Out the Data 
   * Questions and Answers
4. References ✅

The initial version of this Assignment is an Rmd and html file found [here](https://github.com/bcb420-2024/Kevin_Zhu/tree/main/A1_old).


# Analysis Steps V2

Per Prof. Isserlin's announcements, I decided to redo the analysis using GEO's new beta feature to download gene-level raw RNA-seq counts. Note that the earlier attempt to process the file involved using the supplemental file provided on GEO. This NCBI-generated RNA-seq count data should circumvent this issue. Download link for dataset: https://www.ncbi.nlm.nih.gov/geo/download/?format=file&type=rnaseq_counts

TODO:
1. Map data to HUGO symbols ✅
   * Introduction of Dataset 
   * Downloading the Dataset
2. Clean the data (removing outliers) ✅
   * Filtering Rows with Low Counts C
   * Converting to HGNC symbols
3. Apply Normalization ✅
   * Initial Plotting 
   * Normalization using TMM

Final output of this Assignment is an [Rmd](https://github.com/bcb420-2024/Kevin_Zhu/blob/main/A1_KevinZhu.Rmd) and [html](https://github.com/bcb420-2024/Kevin_Zhu/blob/main/A1_KevinZhu.html) file.

# Conclusions

Overall, I was able to complete the objective of this task, which was to analyze and normalize the RNAseq data set from GEO. That being said, there were certainly some hurdles along the way, such as needing to redo the analysis with gene-level raw RNA-seq counts. Furthermore, mapping genes to HUGO symbols, albeit simple-sounding, proved rather challenging at times. It certainly showcases the confusion that can arise when there are multiple naming/labelling standards for the same genes. 

# Citations

Davis, S. and Meltzer, P. S. GEOquery: a bridge between the Gene Expression 
Omnibus (GEO) and BioConductor. Bioinformatics, 2007, 14, 1846-1847

Essayan-Perez, Sofia, and Thomas C Südhof. “Neuronal γ-Secretase Regulates 
Lipid Metabolism, Linking Cholesterol to Synaptic Dysfunction in Alzheimer’s 
Disease.” Neuron, vol. 111, no. 20, 1 Oct. 2023, pp. 3176-3194.e7, 
https://doi.org/10.1016/j.neuron.2023.07.005.

Robinson MD, McCarthy DJ and Smyth GK (2010). edgeR: a Bioconductor package for 
differential expression analysis of digital gene expression data. 
Bioinformatics 26, 139-140

Mapping identifiers for the integration of genomic datasets with the 
R/Bioconductor package biomaRt. Steffen Durinck, Paul T. Spellman, Ewan Birney 
and Wolfgang Huber, Nature Protocols 4, 1184-1191 (2009).

Martin, Fergal J., et al. “Ensembl 2023.” Nucleic Acids Research, 
vol. 51, no. D1, 6 Jan. 2023, pp. D933–D941, pubmed.ncbi.nlm.nih.gov/36318249/, 
https://doi.org/10.1093/nar/gkac958.
  
Wickham H, Henry L (2023). _purrr: Functional Programming Tools_. R package 
version 1.0.2, https://github.com/tidyverse/purrr, 
<https://purrr.tidyverse.org/>.

Wickham H, François R, Henry L, Müller K, Vaughan D (2023). _dplyr: A Grammar 
of Data Manipulation_. R package version 1.1.4, 
<https://CRAN.R-project.org/package=dplyr>.
  
Yihui Xie (2015) Dynamic Documents with R and knitr. 2nd edition. Chapman and 
Hall/CRC. ISBN 978-1498716963
