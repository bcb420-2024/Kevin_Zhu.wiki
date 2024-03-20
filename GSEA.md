# Objective

The objective of this task is to perform a GSEA preranked analysis, given a ranked list comparing mesenchymal and immunoreactive ovarian cancer subtypes.

# Tasks completed
1. Successfully performed a local [download](https://www.gsea-msigdb.org/gsea/index.jsp) of GSEAS.

2. The mesenchymal vs immuno rank file was downloaded from [here](https://github.com/bcb420-2020/Student_Wiki/blob/master/MesenvsImmuno_RNASeq_ranks.rnk). The genesets used for this analysis were taken [from](https://download.baderlab.org/EM_Genesets/March_01_2024/Human/symbol/Human_GOBP_AllPathways_noPFOCR_no_GO_iea_March_01_2024_symbol.gmt) the Bader lab. It contains GO biological process, no IEA and pathways, no PFOCR, and was updated on March 1, 2024. This geneset was suggested by Prof. Isserlin in an announcement.
3. Followed the [tutorial](https://baderlab.github.io/CBW_Pathways_2023/gsea-lab.html) and performed GSEA using the following parameters:
   * Maximum geneset size: 200
   * Minimum geneset size: 15
   * Gene set permutation

# Results and Questions

1. Explain the reasons for using each of the above parameters.

The maximum geneset size was set to 200 in order to reduce instances of detecting false-positives; this increases the robustness of our analysis by limiting the number of genes we use to determine the results. Setting a limit also reduces the computation time needed for this analysis. 

The minimum geneset size was set to 15 because genesets that are too small may lack the statistical power to detect subtle but biologically relevant changes in gene expression. This can lead to false negatives, where meaningful biological signals are overlooked.

The parameter "no collapse" was used because the rank file already contained the correct gene symbols, so we did not need to probe for names a second time. 

We also opted to dable the Inferred from Electronic Annotation (IEA) category due to its indirect nature and inherent unreliability.

2. What is the top gene set returned for the Mesenchymal sub type? What is the top gene set returned for the Immunoreactive subtype? For each of the genesets answer the below questions: What is its pvalue, ES, NES and FDR associated with it. How many genes in its leading edge? What is the top gene associated with this geneset.

* Mesenchymal sub type
   * Top geneset: `HALLMARK_EPITHELIAL_MESENCHYMAL_TRANSITION%MSIGDBHALLMARK%HALLMARK_EPITHELIAL_MESENCHYMAL_TRANSITION`
   * pvalue: 0.000
   * ES: 0.8654
   * NES: 2.5478, FDR: 0.000
   * 146 genes in the leading edge
   * Top gene: FBN1

* Immunoreactive sub type
   * Top geneset: `HALLMARK_INTERFERON_ALPHA_RESPONSE%MSIGDBHALLMARK%HALLMARK_INTERFERON_ALPHA_RESPONSE`
   * pvalue: 0.000
   * ES: -0.8558
   * NES: -3.0092, FDR: 0.000
   * 79 genes in the leading edge
   * Top gene: PROCR