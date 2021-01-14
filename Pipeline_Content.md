# Pipeline content

## Global workflow

This workflows takes fastq files, genome sequences and annotations as input, and returns abundance estimates along side with optional quality metrics.

If you use this pipeline, cite them all, please!


### MultiQC

[MultiQC](https://multiqc.info/), just like FastQC, do not have any other purpose than quality metrics. It gathers all Flagstat and all FastQC individual metrics into one single report.

Citation:

*   Ewels, Philip, et al. "MultiQC: summarize analysis results for multiple tools and samples in a single report." Bioinformatics 32.19 (2016): 3047-3048.


### Salmon

[Salmon](https://salmon.readthedocs.io/) is a tool for transcript quantification from RNA-seq data. It uses pseudo-mapping to compute quantification estimates on transcripts.

Citation:

*   Patro, Rob, et al. “Salmon provides fast and bias-aware quantification of transcript expression.” Nature Methods (2017).

### tximport

[tximport](https://bioconductor.org/packages/release/bioc/vignettes/tximport/inst/doc/tximport.html) is a tool designed to import transcript quantifications from Salmon into genes quantification for DESeq2.

Citation:

*   Love, Michael I., Charlotte Soneson, and Mark D. Robinson. ["Importing transcript abundance datasets with tximport."](https://bioconductor.statistik.tu-dortmund.de/packages/3.8/bioc/vignettes/tximport/inst/doc/tximport.html) dim (txi. inf. rep $ infReps $ sample1) 1.178136 (2017): 5.
*   Soneson, Charlotte, Michael I. Love, and Mark D. Robinson. ["Differential analyses for RNA-seq: transcript-level estimates improve gene-level inferences."](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC4712774/) F1000Research 4 (2015).

### DESeq2

[DESeq2](https://bioconductor.org/packages/release/bioc/html/DESeq2.html) is a very famous tool amon the field of bioinformatics that performs differential gene expression.

Citation:

*   Love, Michael I., Wolfgang Huber, and Simon Anders. ["Moderated estimation of fold change and dispersion for RNA-seq data with DESeq2."](https://link.springer.com/article/10.1186/s13059-014-0550-8) Genome biology 15.12 (2014): 550.
*   Love, Michael, Simon Anders, and Wolfgang Huber. ["Differential analysis of count data–the DESeq2 package."](https://www.researchgate.net/profile/Luezhen_Yuan/post/Need_help_with_RNA-seq_software/attachment/59d632c879197b80779907ba/AS:371758940082176@1465645646394/download/DESeq2.pdf) Genome Biol 15.550 (2014): 10-1186.

### PCAExplorer

[PCAExplorer](https://www.bioconductor.org/packages/release/bioc/vignettes/pcaExplorer/inst/doc/pcaExplorer.html) is a program that aims to ease the analysis and exploration of PCA, their axes and the genes counts.

Citation:

*   Marini, Federico, and Harald Binder. ["pcaExplorer: an R/Bioconductor package for interacting with RNA-seq principal components."](https://bmcbioinformatics.biomedcentral.com/articles/10.1186/s12859-019-2879-1) BMC bioinformatics 20.1 (2019): 1-8.

### EnhancedVolcano

[EnhancedVolcano](https://github.com/kevinblighe/EnhancedVolcano) is a program that eases the construction and annotation of Volcano Plots.

Citation:

*   Blighe, K, S Rana, and M Lewis. 2018. [“EnhancedVolcano: Publication-ready volcano plots with enhanced colouring and labeling.”](https://github.com/kevinblighe/EnhancedVolcano).


### Bioinfokit

[Bioinfokit](https://github.com/reneshbedre/bioinfokit) is a python library designed to perform many graphs and usual processes in bioinformatics.

Citation:

*   Renesh Bedre.(2020, July 29). [bioinfokit: Bioinformatics data analysis and visualization toolkit](https://github.com/reneshbedre/bioinfokit). Zenodo. [doi](http://doi.org/10.5281/zenodo.3965241)


### Snakemake

[Snakemake](https://snakemake.readthedocs.io) is a pipeline/workflow manager written in python. It is used to handle the tools interaction, dependencies, command lines and cluster reservation. It is the skeleton of this pipeline. This pipeline is powered by the [Snakemake-Wrappers](https://snakemake-wrappers.readthedocs.io), the [Snakemake Workflows](https://github.com/snakemake-workflows), and the [conda](https://anaconda.org) project.

Citation:

* Köster, Johannes, and Sven Rahmann. "Snakemake—a scalable bioinformatics workflow engine." Bioinformatics 28.19 (2012): 2520-2522.

## Understanding methodology

If you want to understand the whole ideas behind this pipeline, please read the following (tools above are not repeated):

1. Roberts, Adam, et al. [Improving RNA-Seq expression estimates by correcting for fragment bias.](https://genomebiology.biomedcentral.com/articles/10.1186/gb-2011-12-3-r22) Genome Biology 12.3 (2011): 1.
1. Love, Michael I., Hogenesch, John B., Irizarry, Rafael A. [Modeling of RNA-seq fragment sequence bias reduces systematic errors in transcript abundance estimation.](https://www.nature.com/articles/nbt.3682) Nature Biotechnology 34.12 (2016).
1. Varet, Hugo, et al. ["SARTools: a DESeq2-and edgeR-based R pipeline for comprehensive differential analysis of RNA-Seq data."](https://journals.plos.org/plosone/article?id=10.1371/journal.pone.0157022) PloS one 11.6 (2016): e0157022.
1. Srivastava A, Sarkar H, Gupta N, Patro R; [RapMap: a rapid, sensitive and accurate tool for mapping RNA-seq reads to transcriptomes](https://academic.oup.com/bioinformatics/article/32/12/i192/2288985), Bioinformatics, Volume 32, Issue 12, 15 June 2016, Pages i192–i200
1. Bray N.L. et al. . ( 2016) [Near-optimal probabilistic RNA-seq quantification.](https://www.nature.com/articles/nbt.3519) Nature Biotech., 34(5), 525-527.
1. Ceppellini, r., Siniscalco, M. & Smith, C.A. [The estimation of gene frequencies in a random-mating population](https://onlinelibrary.wiley.com/doi/abs/10.1111/j.1469-1809.1955.tb01360.x) Ann. Hum. Genet. 20, 97–115 (1955)
1. Dempster, A.P., Laird, N.M. & rubin, D.B. J. R. [Maximum Likelihood from Incomplete Data via the EM Algorithm](https://www.jstor.org/stable/2984875) Stat. Soc. Ser. B 39, 1–38 (1977)
1. Chambers, John M., and Trevor J. Hastie, eds. [Statistical models in S.](https://sksznwbat01.storage.googleapis.com/MDQxMjA1MzAxMg==01.pdf) Vol. 251. Pacific Grove, CA: Wadsworth & Brooks/Cole Advanced Books & Software, 1992.
1. Harold J. Pimentel, Nicolas Bray, Suzette Puente, Páll Melsted and Lior Pachter, [Differential analysis of RNA-Seq incorporating quantification uncertainty](https://www.nature.com/articles/nmeth.4324), Nature Methods (2017)
1. Kanitz, A., Gypas, F., Gruber, A. J., Gruber, A. R., Martin, G., & Zavolan, M. (2015). [Comparative assessment of methods for the computational inference of transcript isoform abundance from RNA-seq data.](https://genomebiology.biomedcentral.com/articles/10.1186/s13059-015-0702-5) Genome biology, 16(1), 150.
1. Dillies, M. A., Rau, A., Aubert, J., Hennequet-Antier, C., Jeanmougin, M., Servant, N., … & Guernec, G. (2013).[ A comprehensive evaluation of normalization methods for Illumina high-throughput RNA sequencing data analysis.](https://academic.oup.com/bib/article/14/6/671/189645) Briefings in bioinformatics, 14(6), 671-683.
1. Storey, J. D., & Tibshirani, R. (2003). [Statistical significance for genomewide studies.](http://www.pnas.org/content/100/16/9440.short) Proceedings of the National Academy of Sciences, 100(16), 9440-9445.
