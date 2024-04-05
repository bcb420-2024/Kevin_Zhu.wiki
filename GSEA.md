# Objective

The objective of this task is to perform a GSEA preranked analysis, given a ranked list comparing mesenchymal and immunoreactive ovarian cancer subtypes.

# Tasks completed
1. Successfully performed a local [download](https://www.gsea-msigdb.org/gsea/index.jsp) of GSEA. It is possible to use GSEA through R, whether through the command line or `fgsea`. However, for the sake of this introductory analysis, we will be using its GUI. 

2. The mesenchymal vs immuno rank file was downloaded from [here](https://github.com/bcb420-2020/Student_Wiki/blob/master/MesenvsImmuno_RNASeq_ranks.rnk). The genesets used for this analysis were taken [from](https://download.baderlab.org/EM_Genesets/March_01_2024/Human/symbol/Human_GOBP_AllPathways_noPFOCR_no_GO_iea_March_01_2024_symbol.gmt) the Bader lab. It contains GO biological process, no IEA and pathways, no PFOCR, and was updated on March 1, 2024. This geneset was suggested by Prof. Isserlin in an announcement. The command below was used to download the rank file and geneset:

<pre>
`wget https://raw.githubusercontent.com/bcb420-2020/Student_Wiki/master/MesenvsImmuno_RNASeq_ranks.rnk`

`wget https://download.baderlab.org/EM_Genesets/March_01_2024/Human/symbol/Human_GOBP_AllPathways_noPFOCR_no_GO_iea_March_01_2024_symbol.gmt`
</pre>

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

# Conclusions

GSEA analysis was conducted on the supplied dataset, and the results are displayed above. Significant statistical outcomes were attained for both subtypes. Additionally, prominent top hits were discerned within each subtype, which showcases how GSEA can be used in my future analysis.

# Citations

Korotkevich G., Sukhov V., Sergushichev A. Fast gene set enrichment analysis. bioRxiv (2019), doi:10.1101/060012

Merico, D., Isserlin, R., Stueker, O., Emili, A., & Bader, G. D. (2010). 
Enrichment map: A network-based method for gene-set enrichment visualization 
and interpretation. PLoS ONE, 5(11). 
https://doi.org/10.1371/journal.pone.0013984 

Subramanian, A., Tamayo, P., Mootha, V. K., Mukherjee, S., Ebert, B. L., Gillette, M. A., Paulovich, A., Pomeroy, S. L., Golub, T. R., Lander, E. S., & Mesirov, J. P. (2005). Gene set enrichment analysis: A knowledge-based approach for interpreting genome-wide expression profiles. Proceedings of the National Academy of Sciences, 102(43), 15545–15550. https://doi.org/10.1073/pnas.0506580102 