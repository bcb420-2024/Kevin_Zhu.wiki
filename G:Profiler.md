# Objective

The objective of this task is to use a provided list of [genes](https://github.com/bcb420-2020/Student_Wiki/blob/master/genelist.txt) and run a [g:profiler](https://biit.cs.ut.ee/gprofiler/gost) enrichment analysis. 

# Tasks completed

1. Entered the provided parameters in the g:profiler website: 
* Data sources : Reactome, Go biologoical process, and Wiki pathways
* Multiple hypothesis testing - Benjamini Hochberg

2. Unfortunately, some of the genes were ambiguous, so the ones with the most GO annotations were selected. After doing so, the query was re-run. 

# Results and Questions

These were the Overview results obtained after completing running the g:profiler query:

<img width="1108" alt="Screenshot 2024-03-07 at 5 33 58 PM" src="https://github.com/bcb420-2024/Kevin_Zhu/assets/60412774/5a3d581c-d908-497e-b2e3-b1b89bdd3976">

1. What is the top term returned in each data source?

2. How many genes are in each of the above genesets returned? (hint, in the Detailed results tab of g:profiler results if you click on the arrows next to the stats heading you will be able to see the number of genes in a term, number of genes in your query and number of genes in your query that are also in your term)

3. How many genes from our query are found in the above genesets?
Change g:profiler settings so that you limit the size of the returned genesets. Make sure the returned genesets are between 5 and 200 genes in size. Did that change the results?

4. Which of the 4 ovarian cancer expression subtypes do you think this list represents?

5. Bonus: The top gene returned for this comparison is TFEC (ensembl gene id:ENSG00000105967). Is it found annotated in any of the pathways returned by g:profiler for our query? What terms is it associated with it g:profiler?


