# Objective

The object for this assignment is to conduct non-thresholded gene set enrichment analysis using the ranked set of genes from Assignment #2. We will then compare these findings to the results from the thresholded analysis in the previous assignment.

# Brief Overview of Assignments #1 and #2

In [Assignment #1](https://github.com/bcb420-2024/Kevin_Zhu/wiki/Assignment-1), a dataset with GEO ID GSE206102 was downloaded, cleaned, and normalized for subsequent analysis in the following assignments. The final dataset coverage is 14244 genes; each condition ended up having four total replicates following normalization.

The RNA-seq experiment associated with this dataset was conducted over six biological replicates of induced neuronal cells. There were three treatments: control (0.6% DMSO), DAPT(40 uM), and LY411575(2.5 uM). The latter two treatments were used to chronically inhibit γ-secretase. γ-secretase inhibition is known to lowered cellular cholesterol ester levels and reduce endocytosis of the low-density lipoprotein receptor (LDLR). However, No studies were carried out in human neurons. A more detailed overview about the dataset in the analysis can be found in the full write-up for Assignment #1.

In [Assignment #2](https://github.com/bcb420-2024/Kevin_Zhu/wiki/Assignment-2), the normalized expression data from the previous assignment was used to rank the genes according to differential expression. With this ranked list, we performed over-representation analysis with thresholds to highlight the dominant similarities in the top set of genes. Through this analysis, 91 and 437 genes were identified as being statistically signficant when using FDR < 0.1 and p < 0.05 as a cutoff respectively.

Finally, a thresholded gene set enrichment analysis was performed using G:Profiler. Applying thresholds of FDR < 0.1, we identify 1153 genesets for upregulated genes (logFC > 0), 1330 for downregulated genes (logFC > 0), and 1957 for the combined list. Upon further refinement by filtering for term sizes less than or equal to 200, our analysis yields 678 genesets for upregulated genes, 795 for downregulated genes, and 1333 for the combined list.

# Analysis Steps
Non-thresholded Gene set Enrichment Analysis ✅
* Download Bader geneset file 
* Create rank file 
* Run GSEA on R using `fgsea` as the docker image doesn't work with Macbook
* Convert results from `fgsea` to format that works with Cytoscape

Visualizing network with Cytoscape
* Attempt to run Cytoscape using R. This is currently unsuccessful as docker poses additional challenges to automating Cytoscape.
* Run Cytoscape on Desktop and produce initial network with the following parameters. ✅
   * Analysis type: GSEA
   * FDR qvalue cutoff: 0.0001
   * Similarity edge cutoff: 0.375
* Clean up and annotate ✅
   * Separated neg and pos nodes
   * Performed autoannotations
   * Identified primary groups: "superpathway cholesterol disorders" seems to be the pathway of interest identified by the original paper
* Collapse network and identify important themes ✅
   * Needed to change some of the group settings in order to collapse the network and retain proper node colouring: Enable attribute aggregation
   * Identified interesting verapamil pathway that relates to Ca+ channelling; this has been implicated as a method for improving symptoms of dementia patients

Interpretation and Post-analysis:
* Dark Matter ✅
   * Identified set of significantly differentially expressed genes not included anywhere in the geneset 
   * Identified set of significantly differentially expressed genes not included in the enriched pathways
   * Created Heatmaps
   * Identified some interesting genes (LDLR and VSNL1) from the dark matter set
* Comparison to A2, original paper, and outside literature ✅
   * Results from this analysis seems to be mostly in agreement with the findings from the original paper (Essayan-Perez & Südhof 2024)
   * GSEA results underscore the significant enrichment of pathways related to cholesterol biosynthesis within the γ-secretase inhibition group
   * When looking at the control group, the GSEAS results and Cytoscape visualizations seem to indicate a general enrichment in pathways associated with catabolic pathways, such as glycolysis
   * “β-amyloid monomers drive up neuronal aerobic glycolysis in response to energy stressors” (Santangelo et al., 2021) seems to suggest loss of aerobic glycolysis may accelerate Alzheimer’s disease pathology. 

Final output of this Assignment is an [Rmd](https://github.com/bcb420-2024/Kevin_Zhu/blob/main/A3_KevinZhu.Rmd) and [html](https://github.com/bcb420-2024/Kevin_Zhu/blob/main/A3_KevinZhu.html) file.

# Conclusions

This is the final assignment of the course, so it is a culmination of the outputs we have found using all the techniques learned so far. In particular, building the Cytoscape enrichment maps were particularly interesting, as they seemed to support the findings of the original paper, while also pointing to interesting processes related to catabolism. Overall, the results from this analysis showcase just interconnected nature of biological pathways are, which underscores the complexity of illnesses like Alzheimer's disease. That said, I did struggle with using R in conjunction with the other tools (namely Cytoscape) in Docker, so I will take a closer look into automating these processes in the future.  

# Citations

Bache S, Wickham H (2022). _magrittr: A Forward-Pipe Operator for R_. R package 
version 2.0.3, https://github.com/tidyverse/magrittr, 
<https://magrittr.tidyverse.org>.

Davis, S. and Meltzer, P. S. GEOquery: a bridge between the Gene Expression 
Omnibus (GEO) and BioConductor. Bioinformatics, 2007, 14, 1846-1847

Efron B, Tibshirani R (2022). _GSA: Gene Set Analysis_. R package version 
1.03.2, <http://www-stat.stanford.edu/~tibs/GSA>.

Essayan-Perez, Sofia, and Thomas C Südhof. “Neuronal γ-Secretase Regulates 
Lipid Metabolism, Linking Cholesterol to Synaptic Dysfunction in Alzheimer’s 
Disease.” Neuron, vol. 111, no. 20, 1 Oct. 2023, pp. 3176-3194.e7, 
https://doi.org/10.1016/j.neuron.2023.07.005.

Halbgebauer, S., Steinacker, P., Riedel, D., Oeckl, P., Anderl-Straub, 
S., Lombardi, J., von Arnim, C. A., Nagl, M., Giese, A., Ludolph, A. C., & 
Otto, M. (2022). Visinin-like protein 1 levels in blood and CSF as emerging 
markers for alzheimer’s and other Neurodegenerative Diseases. Alzheimer’s 
Research &amp; Therapy, 14(1). https://doi.org/10.1186/s13195-022-01122-4 

Gu Z, Eils R, Schlesner M (2016). “Complex heatmaps reveal patterns and 
correlations in multidimensional genomic data.” Bioinformatics. 
doi:10.1093/bioinformatics/btw313.

Gu Z (2022). “Complex Heatmap Visualization.” iMeta. doi:10.1002/imt2.43.

Gu Z, Gu L, Eils R, Schlesner M, Brors B (2014). “circlize implements and 
enhances circular visualization in R.” Bioinformatics, 30, 2811-2812.

Kim, J., Castellano, J. M., Jiang, H., Basak, J. M., Parsadanian, M., Pham, 
V., Mason, S. M., Paul, S. M., & Holtzman, D. M. (2009). Overexpression of 
low-density lipoprotein receptor in the brain markedly inhibits amyloid 
deposition and increases extracellular AΒ clearance. Neuron, 64(5), 632–644. https://doi.org/10.1016/j.neuron.2009.11.013 

Kim, Y., Kim, C., Jang, H. Y., & Mook-Jung, I. (2016). Inhibition of 
cholesterol biosynthesis reduces γ-secretase activity and amyloid-β generation. 
Journal of Alzheimer’s Disease, 51(4), 1057–1068. 
https://doi.org/10.3233/jad-150982 

Kolberg L, Raudvere U, Kuzmin I, Vilo J, Peterson H (2020). “gprofiler2– an 
R package for gene list functional enrichment analysis and namespace conversion 
toolset g:Profiler.” F1000Research, 9 (ELIXIR)(709). R package version 0.2.3.

Korotkevich G., Sukhov V., Sergushichev A. Fast gene set enrichment analysis. 
bioRxiv (2019), doi:10.1101/060012

Martin, Fergal J., et al. “Ensembl 2023.” Nucleic Acids Research, 
vol. 51, no. D1, 6 Jan. 2023, pp. D933–D941, pubmed.ncbi.nlm.nih.gov/36318249/, 
https://doi.org/10.1093/nar/gkac958.

Merico, D., Isserlin, R., Stueker, O., Emili, A., & Bader, G. D. (2010). 
Enrichment map: A network-based method for gene-set enrichment visualization 
and interpretation. PLoS ONE, 5(11). 
https://doi.org/10.1371/journal.pone.0013984 

Popović, N., Morales-Delgado, N., Vidal Mena, D., Alonso, A., Pascual Martínez, 
M., Caballero Bleda, M., & Popović, M. (2020). Verapamil and alzheimer’s 
disease: Past, present, and future. Frontiers in Pharmacology, 11. https://doi.org/10.3389/fphar.2020.00562 

Robinson MD, McCarthy DJ and Smyth GK (2010). edgeR: a Bioconductor package for 
differential expression analysis of digital gene expression data. 
Bioinformatics 26, 139-140

Santangelo, R., Giuffrida, M. L., Satriano, C., Tomasello, M. F., Zimbone, S., 
& Copani, A. (2021). Β-amyloid monomers drive up neuronal aerobic glycolysis 
in response to energy stressors. Aging, 13(14), 18033–18050. 
https://doi.org/10.18632/aging.203330 

Temple Lang D (2023). 
_RCurl: General Network (HTTP/FTP/...) Client Interface for R_. R package 
version 1.98-1.13, https://CRAN.R-project.org/package=RCurl>

Wickham H (2016). ggplot2: Elegant Graphics for Data Analysis. Springer-Verlag 
New York. ISBN 978-3-319-24277-4, https://ggplot2.tidyverse.org.

Wickham H (2023). _httr: Tools for Working with URLs and HTTP_. R package 
version 1.4.7, <https://CRAN.R-project.org/package=httr>.
  
Wickham H, Henry L (2023). _purrr: Functional Programming Tools_. R package 
version 1.0.2, https://github.com/tidyverse/purrr, 
https://purrr.tidyverse.org/.

Wickham H, François R, Henry L, Müller K, Vaughan D (2023). _dplyr: A Grammar 
of Data Manipulation_. R package version 1.1.4, 
https://CRAN.R-project.org/package=dplyr.
  
Yihui Xie (2015) Dynamic Documents with R and knitr. 2nd edition. Chapman and 
Hall/CRC. ISBN 978-1498716963

Mapping identifiers for the integration of genomic datasets with the 
R/Bioconductor package biomaRt. Steffen Durinck, Paul T. Spellman, Ewan Birney 
and Wolfgang Huber, Nature Protocols 4, 1184-1191 (2009).


