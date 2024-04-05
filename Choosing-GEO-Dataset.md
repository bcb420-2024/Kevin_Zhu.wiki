# Objective

The objective of this task is to identify an RNAseq dataset on GEO for Assignment 1. 

# Tasks completed

1. I am very interested in Alzheimer's disease (AD); it is the most common cause of dementia but there haven't been any successful therapeutic solutions to this issue. 
2. Looked on GEO to identify potential RNAseq datasets that I could use. The criteria were: multiple biological replicates, recent experiemnt (within the last 3 years), the existence of an associated peer-reviewed paper, and data that was in the correct format for analysis. 
3. This dataset was chosen: https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE206102. The experiment looked at the effects of long-term suppression of γ-secretase on cholesterol and synaptic function. 6 biological replicates were used, each with three treatments: control, DAPT (40 µM), and LY411575 (2.5 µM). DAPT and LY411575 are both γ-secretase inhibitors.
4. Added this dataset to the main student [wiki](https://github.com/bcb420-2024/Student-wiki/wiki/BCB420--2024-Student-Wiki).
5. There were a few concerns raised by Prof. Isserlin about the lack of counts data. However, the abundance data was actually included in the GEO submission. The issue is that the output files were separated per sample; they will need to be merged into one dataset file. Furthermore, the data was also captured on the transcript, and not gene level. Prof. Isserlin mentioned that this [tool](https://bioconductor.org/packages/devel/bioc/vignettes/tximport/inst/doc/tximport.html) could help collapse the data. 

# Citations

Essayan-Perez, Sofia, and Thomas C Südhof. “Neuronal γ-Secretase Regulates 
Lipid Metabolism, Linking Cholesterol to Synaptic Dysfunction in Alzheimer’s 
Disease.” Neuron, vol. 111, no. 20, 1 Oct. 2023, pp. 3176-3194.e7, 
https://doi.org/10.1016/j.neuron.2023.07.005.

Love, Michael I., Wolfgang Huber, and Simon Anders. 2014. “Moderated estimation of fold change and dispersion for RNA-seq data with DESeq2.” Genome Biology 15 (12): 550. http://dx.doi.org/10.1186/s13059-014-0550-8.

Robinson, Mark D., Davis J. McCarthy, and Gordon K. Smyth. 2010. “edgeR: a Bioconductor package for differential expression analysis of digital gene expression data.” Bioinformatics 26 (1): 139. http://dx.doi.org/10.1093/bioinformatics/btp616.
