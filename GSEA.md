# Objective

The objective of this task is to perform a GSEA preranked analysis, given a ranked list comparing mesenchymal and immunoreactive ovarian cancer subtypes.

# Tasks completed
1. Successfully performed a local [download](https://www.gsea-msigdb.org/gsea/index.jsp) of GSEAS.

2. The mesenchymal vs immuno rank file was downloaded from [here](https://github.com/bcb420-2020/Student_Wiki/blob/master/MesenvsImmuno_RNASeq_ranks.rnk). The genesets used for this analysis were taken [from](https://download.baderlab.org/EM_Genesets/March_01_2021/Human/symbol/Human_GOBP_AllPathways_no_GO_iea_March_01_2021_symbol.gmt) the Bader lab. It contains GO biological process, no IEA and pathways.
3. Performed GSEA using the following parameters:
   * Maximum geneset size: 200
   * Minimum geneset size: 15
   * Gene set permutation

# Results and Questions

1. Explain the reasons for using each of the above parameters.

The maximum geneset size was set to 200 in order to reduce instances of detecting false-positives; this increases the robustness of our analysis by limiting the number of genes we use to determine the results. Setting a limit also reduces the computation time needed for this analysis. 

The minimum geneset size was set to 15 because genesets that are too small may lack the statistical power to detect subtle but biologically relevant changes in gene expression. This can lead to false negatives, where meaningful biological signals are overlooked.

The parameter "no collapse" was used because the rank fule already contained the correct gene symbols, so we did not need to probe for names a second time. 

<ol start="2" style="box-sizing: border-box; padding-left: 2em; margin-top: 0px; margin-bottom: 16px; color: rgb(230, 237, 243); font-family: -apple-system, &quot;system-ui&quot;, &quot;Segoe UI&quot;, &quot;Noto Sans&quot;, Helvetica, Arial, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;; font-size: 16px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(13, 17, 23); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><br class="Apple-interchange-newline">

2. What is the top gene set returned for the Mesenchymal sub type? What is the top gene set returned for the Immunoreactive subtype? For each of the genesets answer the below questions: What is its pvalue, ES, NES and FDR associated with it. How many genes in its leading edge? What is the top gene associated with this geneset.

* Mesenchymal sub type
   * Top geneset: `HALLMARK_EPITHELIAL_MESENCHYMAL_TRANSITION%MSIGDBHALLMARK%HALLMARK_EPITHELIAL_MESENCHYMAL_TRANSITION`
   * pvalue: 0.000
   * ES: 0.87
   * NES: 2.59, FDR: 0.000
   * 147 genes in the leading edge
   * Top gene: FBN1

* Immunoreactive sub type
   * Top geneset: `HALLMARK_INTERFERON_ALPHA_RESPONSE%MSIGDBHALLMARK%HALLMARK_INTERFERON_ALPHA_RESPONSE`
   * pvalue: 0.000
   * ES: -0.86
   * NES: -2.90, FDR: 0.000
   * 79 genes in the leading edge
   * Top gene: PROCR