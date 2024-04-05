# Objective

The object for this assignment is to take the normalized expression data from the previous Assignment #1 and rank the genes according to differential expression. Once this list ranked, thresholded over-representation analysis will be performed to highlight the dominant similarities in the top set of genes. For more information about the dataset of choice and previous work done to normalize the data, this [link](https://github.com/bcb420-2024/Kevin_Zhu/wiki/Assignment-1) contains the Journal entry for Assignment 1. 

# Brief Overview of Assignment 1
In [Assignment 1](https://github.com/bcb420-2024/Kevin_Zhu/wiki/Assignment-1), a dataset with GEO ID GSE206102 was downloaded, cleaned, and normalized for subsequent analysis in the following assignments. The final dataset coverage is 14244 genes; each condition ended up having four total replicates following normalization.

The RNA-seq experiment associated with this dataset was conducted over six biological replicates of induced neuronal cells. There were three treatments: control (0.6% DMSO), DAPT(40 uM), and LY411575(2.5 uM). The latter two treatments were used to chronically inhibit γ-secretase. γ-secretase inhibition is known to lowered cellular cholesterol ester levels and reduce endocytosis of the low-density lipoprotein receptor (LDLR). However, No studies were carried out in human neurons. A more detailed overview about the dataset in the analysis can be found in the full write-up for Assignment #1.

# Analysis Steps

1. Differential gene expression  ✅
   * There are three treatments: control, LY411575, and DAPT. This makes our subsequent analysis more difficult. However, both LY411575 and DAPT are used to pharmaceutically induce chronic γ-secretase inhibition.  Decided to combine the LY411575, and DAPT samples under “γ-secretase inhibition” to see if there are any obvious changes in the RNA-seq data compared to the control.
   * Chose the typical significance threshold α=0.05; 437 genes exhibited statistically significant differential expression (their p-values < 0.05).
   * Used False Discovery Rate (FDR) correction to address multiple hypotheses in this analysis. The preference for FDR over Bonferroni’s correction stems from its relatively less stringent nature, which allows us to keep a broader set of significant genes. Threshold for FDR was set to 0.1 in this analysis, as it was the value the authors used in the original paper (Essayan-Perez & Südhof 2024). Identified 91 genes exhibiting significant differential expression.
   * Visualize amount of differentially expressed genes using an MA Plot or a Volcano plot; highlight genes of interest.
   * Visualize top hits using a heatmap. Samples treated with DAPT and LY411575 all seem to cluster together, separate from the control samples. This behavior was expected as both treatments were intended to pharmaceutically induce chronic γ-secretase inhibition;

2. Thresholded overrepresentation analysis  ✅
   * Choose method for thresholded gene set enrichment analysis. `g:Profiler` allows us to deduce enriched biological pathways and functional annotations associated with top hits, enhancing the interpretation of our analysis.
   * Choose annotation set to perform analysis. This analysis incorporates GO biological process, Reactome, and WikiPathways as annotation databases. Electronic GO annotations were exluded to ensure that only high-quality annotations were being used in our analysis.
   * Re-run analysis separately for up-regulated and down-regulated genes.
 
3. Interpretation  ✅
   * Results seem to closely match the results from the original paper (Essayan-Perez & Südhof 2024). Notably, the authors observed that all the unregulated genes induced by chronic γ-secretase inhibition in human neuronal cells were associated with cholesterol biosynthesis pathways.
   *  In “Inhibition of Cholesterol Biosynthesis Reduces γ-Secretase Activity and Amyloid-β Generation,” (Kim et al., 2016) the authors of the paper depleted cholesterol using AY49944, which blocks the final step of cholesterol biosynthesis. Thus, a relationship between γ-secretase and cholesterol biosynthesis is similarly identified, although in the inverse direction.

Final output of this Assignment is an [Rmd](https://github.com/bcb420-2024/Kevin_Zhu/blob/main/A2_KevinZhu.Rmd) and [html](https://github.com/bcb420-2024/Kevin_Zhu/blob/main/A2_KevinZhu.html) file.

# Conclusions

Overall, this assignment was a good opportunity to use the tools introduced in this class, especially `g:Profiler`. In the end, I was able to complete the objective for this task and the thresholded over-representation analysis seemed to recapitulate the results published in the original paper. This was also the first time that I've used a design matrix for DE analysis; the statistical and mathematical intricacies of this process are still a bit fuzzy for me, so I will have to look closer into this technique in the future. 

# Citations

Bache S, Wickham H (2022). magrittr: A Forward-Pipe Operator for R. R package version 2.0.3, https://github.com/tidyverse/magrittr, https://magrittr.tidyverse.org/.

Davis, S. and Meltzer, P. S. GEOquery: a bridge between the Gene Expression Omnibus (GEO) and BioConductor. Bioinformatics, 2007, 14, 1846-1847

Essayan-Perez, Sofia, and Thomas C Südhof. “Neuronal γ-Secretase Regulates Lipid Metabolism, Linking Cholesterol to Synaptic Dysfunction in Alzheimer’s Disease.” Neuron, vol. 111, no. 20, 1 Oct. 2023, pp. 3176-3194.e7, https://doi.org/10.1016/j.neuron.2023.07.005.

Gu Z, Eils R, Schlesner M (2016). “Complex heatmaps reveal patterns and correlations in multidimensional genomic data.” Bioinformatics. doi:10.1093/bioinformatics/btw313.

Gu Z (2022). “Complex Heatmap Visualization.” iMeta. doi:10.1002/imt2.43.

Gu Z, Gu L, Eils R, Schlesner M, Brors B (2014). “circlize implements and enhances circular visualization in R.” Bioinformatics, 30, 2811-2812.

Kim, Y., Kim, C., Jang, H. Y., & Mook-Jung, I. (2016). Inhibition of cholesterol biosynthesis reduces γ-secretase activity and amyloid-β generation. Journal of Alzheimer’s Disease, 51(4), 1057–1068. https://doi.org/10.3233/jad-150982

Kolberg L, Raudvere U, Kuzmin I, Vilo J, Peterson H (2020). “gprofiler2– an R package for gene list functional enrichment analysis and namespace conversion toolset g:Profiler.” F1000Research, 9 (ELIXIR)(709). R package version 0.2.3.

Martin, Fergal J., et al. “Ensembl 2023.” Nucleic Acids Research, vol. 51, no. D1, 6 Jan. 2023, pp. D933–D941, pubmed.ncbi.nlm.nih.gov/36318249/, https://doi.org/10.1093/nar/gkac958.

Robinson MD, McCarthy DJ and Smyth GK (2010). edgeR: a Bioconductor package for differential expression analysis of digital gene expression data. Bioinformatics 26, 139-140

Wickham H (2016). ggplot2: Elegant Graphics for Data Analysis. Springer-Verlag New York. ISBN 978-3-319-24277-4, https://ggplot2.tidyverse.org/.

Wickham H, Henry L (2023). purrr: Functional Programming Tools. R package version 1.0.2, https://github.com/tidyverse/purrr, https://purrr.tidyverse.org/.

Wickham H, François R, Henry L, Müller K, Vaughan D (2023). dplyr: A Grammar of Data Manipulation. R package version 1.1.4, https://cran.r-project.org/package=dplyr.

Yihui Xie (2015) Dynamic Documents with R and knitr. 2nd edition. Chapman and Hall/CRC. ISBN 978-1498716963

Mapping identifiers for the integration of genomic datasets with the R/Bioconductor package biomaRt. Steffen Durinck, Paul T. Spellman, Ewan Birney and Wolfgang Huber, Nature Protocols 4, 1184-1191 (2009).

