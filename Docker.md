# Objective

The objective of this task is to build my own Docker image based on the course Docker image.

# Tasks completed

1. Created a new text file named `Dockerfile`
2. Added the following `FROM risserlin/bcb420-base-image:winter2024-arm64` to the file.
3. Added the following lines to the file to install the [DESeq2](https://bioconductor.org/packages/release/bioc/html/DESeq2.html) and [pheatmap](https://cran.r-project.org/web/packages/pheatmap/pheatmap.pdf) libraries:
```
RUN R -e 'install.packages(c("pheatmap"))'
RUN R -e 'BiocManager::install(c("DESeq2"))'
```
4. Ran `docker build -t kevqyzhu/bcb420_image-arm64 .` to build the new image.
5. Ran `docker run -e PASSWORD=changeit -v "$(pwd)":/home/rstudio/projects -p 8787:8787 kevqyzhu/bcb420_image-arm64` to launch a new container.
6. Created new Rmarkdown file `docker_testing.Rmd`. The code creates a 5x10 matrix of random integers, defines column and row names, and then calculates the fold change for each gene.
7. Pushed Dockerfile and Rmarkdown file to repo.

# Conclusions

Overall, using Docker has been a very eye-opening experience, as it provides a good introduction to containerized technology. This versatility and compatibility of Docker containers with various environments and platforms inspire confidence in utilizing this tool for future projects, even beyond this class. 

# Citations
Merkel, D. (2014). Docker: lightweight linux containers for consistent development and deployment. Linux Journal, 2014(239), 2.