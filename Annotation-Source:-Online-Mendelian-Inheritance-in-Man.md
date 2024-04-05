# Objective

The objective of this task is to find a functional dataset that adds additional annotation information, such as disease status, to a set of genes.

# Selecting an annotation database
I searched through the NCBI's [libraries](https://www.ncbi.nlm.nih.gov/search/) and focused on databases that specifically focused on human diseases. One of the databases that interested me was the Online Mendelian Inheritance in Man ([OMIM](https://www.omim.org/)) database, which is a comprehensive compilation of genetic phenotypes and diseases. 

## Answering questions about the Online Mendelian Inheritance in Man database:
1. What sort of data is it? What sort of information does it offer us?

OMIM is a comprehensive database that measures the relationships between genes and diseases. It includes details on the molecular basis of genetic disorders, clinical features, and associated genes. Additionally, it offers information on normal gene functions and their roles in health.

2. When and where was it published? Was it published?

OMIM is an online continuation of the work initiated by Dr. Victor A. McKusick in 1966 at the Johns Hopkins University School of Medicine. The twelve editions were published until 1998. Currently, the website of the OMIM is maintained by Johns Hopkins University, with support from hte National Human Genome Research Institute. 

3. Is this annotation set updated regularly or is it a static source?

OMIM is actively curated, and updates are made regularly to incorporate new findings and advancements in the understanding of genetic disorders.

4. Where can I find this data? (link to the download web address or ftp site or publication where it can be found)

The OMIM data can be accessed and explored on the official OMIM website: [OMIM Database](https://www.omim.org/)

5. How is the data formatted and released? Does it exist in some sort of standard file format?

Single-user academic and non-profit agencies can register with OMIM for access to the main download files without license. These download files are: 
* mimTitles.txt: A text file that contains all OMIM numbers and titles. This acts as a useful index file when doing preliminary searches through the database. 
* genemap2.txt: A tab-delimiited file that contains OMIM's Gene Map as well as genomic coordinates and inheritance properties.
* morbidmap.txt: A text file that summarizes the Human Gene Map sorted alphabetically by disorder. 

Note that the most efficient way of querying this database is likely through their REST-based API, where users can make requests over HTTPS for specific genes and their associated diseases/phenotypes. 

6. What identifiers are associated with these annotations?

The primary identifiers associated to genes with annotations are OMIM IDs. these identifiers are assigned to each entry in the database, and represents a specific genetic disorder, phenotype, or gene. So, each gene will typically have an OMIM Gene ID, as well as a set of OMIM Phenotype IDs that represent specific disorders or traits associated with that gene. 

# Conclusions

This task led me to the realization that there are many different annotation sources, each providing different perspectives on characterizing genes and their associated properties/phenotypes. Overall, I am quite interested in using OMIM in my future analysis, especially as there is a rather simple API that I can interface with to automate data processing. 

# Citations

Online Mendelian Inheritance in Man, OMIM®. McKusick-Nathans Institute of Genetic Medicine, Johns Hopkins University (Baltimore, MD), {date}. World Wide Web URL: https://omim.org/