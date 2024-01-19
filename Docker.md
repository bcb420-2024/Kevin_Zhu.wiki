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