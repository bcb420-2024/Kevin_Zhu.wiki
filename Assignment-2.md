# Objective

The object for this assignment is to take the normalized expression data from the previous Assignment #1 and rank the genes according to differential expression. Once this list ranked, thresholded over-representation analysis will be performed to highlight the dominant similarities in the top set of genes. For more information about the dataset of choice and previous work done to normalize the data, this [link](https://github.com/bcb420-2024/Kevin_Zhu/wiki/Assignment-1) contains the Journal entry for Assignment 1. 

# Analysis Steps

1. Differential gene expression
   * Calculate p-values for each of the genes.
   * Multiple hypothesis testing - correct p-values using a multiple hypothesis correction method.
   * Visualize amount of differentially expressed genes using an MA Plot or a Volcano plot; highlight genes of interest.
   * Visualize top hits using a heatmap.

2. Thresholded overrepresentation analysis
   * Choose method for thresholded gene set enrichment analysis
   * Choose annotation set to perform analysis.
   * Re-run analysis separately for up-regulated and down-regulated genes.
 
3. Interpretation
   * Do the over-representation results support conclusions or mechanism discussed in the original paper?
   * Find additional evidence to support the results. 

Final output of this Assignment is an Rmd and html file found [here](https://github.com/bcb420-2024/Kevin_Zhu/tree/main/A2).

# Citations

