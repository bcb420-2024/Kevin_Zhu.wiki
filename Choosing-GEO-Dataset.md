# Objective

The objective of this task is to identify an RNAseq dataset on GEO for Assignment 1. 

# Tasks completed

1. I am very interested in Alzheimer's disease (AD); it is the most common cause of dementia but there haven't been any successful therapeutic solutions to this issue. 
2. Looked on GEO to identify potential RNAseq datasets that I could use. The criteria were: multiple biological replicates, recent experiemnt (within the last 3 years), the existence of an associated peer-reviewed paper, and data that was in the correct format for analysis. 
3. This dataset was chosen: https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE206102. The experiment looked at the effects of long-term suppression of γ-secretase on cholesterol and synaptic function. 6 biological replicates were used, each with three treatments: control, DAPT (40 µM), and LY411575 (2.5 µM). DAPT and LY411575 are both γ-secretase inhibitors.
4. Added this dataset to the main student [wiki](https://github.com/bcb420-2024/Student-wiki/wiki/BCB420--2024-Student-Wiki).
5. There were a few concerns raised by Prof. Isserlin about the lack of counts data. However, the abundance data was actually included in the GEO submission. The issue is that the output files were separated per sample; they will need to be merged into one dataset file. Furthermore, the data was also captured on the transcript, and not gene level. Prof. Isserlin mentioned that this [tool](https://bioconductor.org/packages/devel/bioc/vignettes/tximport/inst/doc/tximport.html) could help collapse the data. 

# Alzheimer's Disease background and Paper Overview

γ-Secretase is a protease known to cleave the CTFs of amyloid-beta precursor protein (APP) at its gamma site. γ-Secretase cleavage of APP CTFs generates secreted Aβ and p3 peptides as well as the APP intracellular domain (AICD) that may act in transcriptional regulation. Aβ forms soluble oligomers that are neurotoxic and accumulate into characteristic amyloid plaques observed in the brains of patients with AD. It has also been shown that mutations to key catalytic subunits of gamma-secretase is associated with familial AD (early onset). 

γ-Secretase is known to cleave other protein substrates. For example, it seems to be important for Notch signalling. Notch signalling is involved in the differentiation of cells into neurons as well as controlling cancer cell division. We still don't have a full understanding of what γ-Secretase does to non-proliferating cells (such as neurons).

ApoE4 variant is a genetic risk factor for AD. ApoE synthesis is enhanced in astrocytes and microglia during neuroinflammation in AD, and ApoE may act by mediating cholesterol transport. Lipid accumulations containing cholesterol are common in the brains of patients with AD, suggesting a dysfunction of lipid metabolism in neurons in AD. How cholesterol and other lipids contribute to the neuronal impairments in AD and whether they might be related to γ-secretase are poorly studied.

In mouse embryonic fibroblasts (MEFs), γ-secretase inhibition lowered cellular cholesterol ester levels and reduced endocytosis of the low-density lipoprotein receptor (LDLR). However, No studies were carried out in human neurons, whose cholesterol metabolism is uniquely different from that of glia or peripheral cells.

The authors of the paper (Essayan-Perez et al., 2023) show that chronic suppression of γ-secretase, either pharmacologically or genetically, causes a loss of synaptic function that is induced by a decrease in cholesterol, revealing a direct causal relationship between γ-secretase, cholesterol, and synapses.

# Dataset Overview

Essayan-Perez et al. trans-differentiated human embryonic stem (ES) cells into induced neurons (iNeurons), producing a population of relatively homogenous forebrain neurons. RNA-seq experiments were conducted on each of the six biological replicates, following three treatment protocols: **Control**, **DAPT**, and **LY411575**. Specifically, DAPT and LY411575 treatments pharmaceutically induced chronic inhibition of γ-secretase. 

The authors seem to conclude that the upregulated genes induced by the γ-secretase inhibition in human neurons are associated with the synthesis or transport of cholesterol. 

# Conclusions:

Overall, this task was a good introduction to using the GEO database, and I am certain I will be using this tool in my future projects. The paper and dataset I ultimately selected appear particularly intriguing; given the ever-evolving nature of research in Alzheimer's Disease, investigating the pathways linking cholesterol metabolism is an area of significant interest.


# Citations

Essayan-Perez, Sofia, and Thomas C Südhof. “Neuronal γ-Secretase Regulates 
Lipid Metabolism, Linking Cholesterol to Synaptic Dysfunction in Alzheimer’s 
Disease.” Neuron, vol. 111, no. 20, 1 Oct. 2023, pp. 3176-3194.e7, 
https://doi.org/10.1016/j.neuron.2023.07.005.

Love, Michael I., Wolfgang Huber, and Simon Anders. 2014. “Moderated estimation of fold change and dispersion for RNA-seq data with DESeq2.” Genome Biology 15 (12): 550. http://dx.doi.org/10.1186/s13059-014-0550-8.

Robinson, Mark D., Davis J. McCarthy, and Gordon K. Smyth. 2010. “edgeR: a Bioconductor package for differential expression analysis of digital gene expression data.” Bioinformatics 26 (1): 139. http://dx.doi.org/10.1093/bioinformatics/btp616.
