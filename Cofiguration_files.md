# Configuration

Two configuration files are required for this pipeline:

    - `config.yaml` contains command line arguments, reference paths, and system options. This is a [yaml](https://en.wikipedia.org/wiki/YAML) file.
    - `design.tsv` contains sample's identifiers and paths.

We suggest that you use provided scripts to build configuration files, and then modify them if needed. Most of the time, these scripts will be enough for you.
Just look at:

    - `prepare_config.py`
    - `prepare_design.py`

However, if you want to, you can build them manually: every single part of these files are described below.

## Automatic configuration building

### `config.yaml`

Use `prepare_config.py`, located in the folder `scripts`, to automatically build the `config.yaml` file. It is a command line interfaced python 3 script, which you'll be able to run as soon as you activated the provided conda environment.


    # Activate conda environment
    conda activate rna-dge-salmon-deseq2

    # Get help about command line arguments
    python3 /path/to/rna-dge-salmon-deseq2/scripts/prepare_config.py -h

Please find below some usage examples:


    # Whole pipeline
    python3.7 /path/to/rna-dge-salmon-deseq2/scripts/prepare_config.py /path/to/gtf/annotation/

    # Test this pipeline
    pytest -vv /path/to/rna-dge-salmon-deseq2/scripts/prepare_config.py


### `design.tsv`

Use `prepare_design.py`, located in the folder `scripts`, to automatically build the `design.tsv` file. It is a command line interfaced python 3 script, which you'll be able to run as soon as you activated the provided conda environment.


    # Activate conda environment
    conda activate rna-dge-salmon-deseq2

    # Get help about command line arguments
    python3 /path/to/rna-dge-salmon-deseq2/scripts/prepare_design.py -h


Please find below some usage examples:


    # Single ended reads example:
    python3.7 /path/to/rna-dge-salmon-deseq2/scripts/prepare_design.py /path/to/salmon/quant/results/


## Detailed content of the `config.yaml`

Note: a GTF formatted genome annotation is required, since we start from a salmon quantification.

This is a [yaml](https://en.wikipedia.org/wiki/YAML) file. The following keys are required (in any order):

    cold_storage:  A list of path which are not open for intensive IO process
    config: Path to configuration file
    design: Path to design file
    singularity_docker_image:  Miniconda image
    threads: Maximum number of threads used
    workdir: Path to working directory
    params:
      DESeq2_extra:  Optional parameters for DESeq2::DESeq2 function
      copy_extra:  Extra parameters for bash copy
      limmaquickpca2go_extra:  Optional parameters for pcaExplorer::limmaquickpca2go
      pca_axes_depth:  Number of axes to plot in PCA
      pcaexplorer_distro_expr: Optional parameters for pcaExplorer::distro_expr
      pcaexplorer_pair_corr:  Extra parameters for pcaExplorer pairwise correlation plot
      pcaexplorer_pcacorrs:  PCA axe on which to search for factor correlations
      pcaexplorer_scree:  Extra parameters for pcaExplorer pcascree
      tximport_extra:  Extra parameters for tximport

    pipeline:
      additional_figures:  whether to plot additional figures or not
      deseq2: whether to run deseq2 controles
      gseaapp:  whether to subset the results of DESeq2
      multiqc: whether to run multiqc or not
      pca_explorer: whether to run pcaExplorer or not
    ref:
      gtf: Path to a GTF file

    thresholds:
      alpha_threshold:  Alpha risk thresholds in plots
      fc_threshold:  Fold change thresholds in plots


## Detailed content of the `design.tsv`


This is a [TSV](https://en.wikipedia.org/wiki/Tab-separated_values) file describing our analysis. The column order is not relevant. If you want to build it manually, use your favorite tabular-file editor.

It must contain the following columns:

    * Sample_id: the name of each samples
    * Salmon: path to the quantification directory

The optional columns are:

    * Any experimental design factor you might want
    * Any other information


An minimal example would be:

| Sample_id | Salmon                         | Factor1  |
|:----------|:-------------------------------|:---------|
| Sample 1  | /path/to/salmon/quant/sample1/ | A        |
| Sample 2  | /path/to/salmon/quant/sample1/ | B        |
