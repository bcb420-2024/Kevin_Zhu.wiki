# Objective

The objective of this task is to use a provided list of [genes](https://github.com/bcb420-2020/Student_Wiki/blob/master/genelist.txt) and run a [g:profiler](https://biit.cs.ut.ee/gprofiler/gost) enrichment analysis. 

# Tasks completed

1. Entered the provided parameters in the g:profiler [website](https://biit.cs.ut.ee/gprofiler/gost): 
* Data sources : Reactome, Go biologoical process, and Wiki pathways
* Multiple hypothesis testing - Benjamini Hochberg

2. Unfortunately, some of the genes were ambiguous, so the ones with the most GO annotations were selected. After doing so, the query was re-run. 

# Results and Questions

These were the Overview results obtained after completing running the g:profiler query:

![Screenshot 2024-03-07 at 10 55 30 PM](https://github.com/bcb420-2024/Kevin_Zhu/assets/60412774/c626b2d2-dd51-4228-81e4-ab112178076c)


1. What is the top term returned in each data source?
* GO: immune system process
* REAC: Immune System
* WP: Allograft rejection

2. How many genes are in each of the above genesets returned? (hint, in the Detailed results tab of g:profiler results if you click on the arrows next to the stats heading you will be able to see the number of genes in a term, number of genes in your query and number of genes in your query that are also in your term)
* Total GO: 21031
   * GO: immune system process - 2776
* Total REAC: 10842
   * REAC: Immune System - 2052
* Total WP: 8286
   * WP: Allograft rejection - 88

3. How many genes from our query are found in the above genesets?

* GO: immune system process - 259/415
* REAC: Immune System - 222/337
* WP: Allograft rejection - 32/296

4. Change g:profiler settings so that you limit the size of the returned genesets. Make sure the returned genesets are between 5 and 200 genes in size. Did that change the results?

The results indeed changed. These were the highest terms and their respective number of genes from the query:
* GO: antigen processing and presentation - 39/415
* REAC: Immunoregulatory interactions between a Lymphoid and a non-Lymphoid cell - 47/337
* WP: Allograft rejection - 32/296

5. Which of the 4 ovarian cancer expression subtypes do you think this list represents?

The 4 subtypes of ovarian cancer are: mesenchymal, proliferative, immunoreactive, and differentiated ([Y Hu et al., 2020](https://www.frontiersin.org/articles/10.3389/fcell.2020.00647/full)). The most likely ovarian expression subtype that the gene list represents is immunoreactive, as most of the top query results suggest that the pathway is related to the immune system. 

6. Bonus: The top gene returned for this comparison is TFEC (ensembl gene id:`ENSG00000105967`). Is it found annotated in any of the pathways returned by g:profiler for our query? What terms is it associated with it g:profiler?

When querying TFEC, it reveals annotations with GO terms related to heat response, RNA metabolism, and transcription. It seems that TFEC is associated with response to stress (`GO:0006950`), response to stimulus (`GO:0050896`), and positive regulation of biological process (`GO:0048518`).

# Conclusions:

This task served as straightforward introduction to using G:Profiler. I appreciated the user-friendly GUI, which facilitated easy navigation and exploration, alongside the helpful tutorial tailored to meet the requirements of the assignment. Overall, this assignment showcases how I can use this tool in my analysis for A2.  

# Citations

Hu, Y., Taylor-Harding, B., Raz, Y., Haro, M., Recouvreux, M. S., Taylan, E., Lester, J., Millstein, J., Walts, A. E., Karlan, B. Y., & Orsulic, S. (2020). Are epithelial ovarian cancers of the mesenchymal subtype actually intraperitoneal metastases to the ovary? Frontiers in Cell and Developmental Biology, 8. https://doi.org/10.3389/fcell.2020.00647 

Jüri Reimand, Meelis Kull, Hedi Peterson, Jaanus Hansen, Jaak Vilo: g:Profiler — a web-based toolset for functional profiling of gene lists from large-scale experiments. (2007) Nucleic Acids Research 35 Web Server issue [doi.org/10.1093/nar/gkm226](https://doi.org/10.1093/nar/gkm226)[[PDF](https://biit.cs.ut.ee/gprofiler/Reimand_Vilo_gProfiler_NARws2007.pdf)].