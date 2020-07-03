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
    pytest -vv /path/to/rna-dge-salmon-deseq2/scripts/prepare_config.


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


    # A list of paths to cold storage mount points:
    cold_storage:
    - ' '

    # A single path to this configuration file
    config: /path/to/config.yaml

    # A Single path to the design file (see content below)
    design: /other/path/to/design.tsv

    # A hash table in which {key: value} equals {model_name: statistical formula}
    # Multiple models may be passed as well as a single one
    models:
      Model1: ~Factor1
      Model2: ~Factor2
      ComplexModel: ~Factor1*Factor2

    # A hash table with extra parameters for each step of the pipeline
    params:
      DESeq2_estimateDispersions_extra: fitType='local', quiet=FALSE
      DESeq2_estimateSizeFactors_extra: type='ratio', quiet=FALSE
      DESeq2_nbinomWaldTest_extra: quiet=FALSE
      DESeq2_rlog_extra: blind=FALSE, fitType=NULL
      DESeq2_vst_extra: blind=FALSE, fitType=NULL
      copy_extra: --verbose
      limmaquickpca2go_extra: organism = "Hs", pca_ngenes=100, loadings_ngenes=90
      pcaexplorer_distro_expr: plot_type='density'
      pcaexplorer_pair_corr: use_subset=TRUE, log=FALSE
      pcaexplorer_pcacorrs: pc=1
      pcaexplorer_scree: type='pev', pc_nr=10
      tximport_extra: type='salmon', ignoreTxVersion=TRUE, ignoreAfterBar=TRUE
      use_rlog: true

    # A path to the GTF file
    ref:
      gtf: /home/tdayris/Documents/Developments/rna-dge-salmon-deseq2/test/annotation.chr21.gtf

    # Singularity/Docker image in which to run the pipeline
    singularity_docker_image: docker://continuumio/miniconda3:4.4.10

    # Maximum number of threads used in this pipeline for each single step
    # (as for now, most of the DESeq2 steps are single threaded)
    threads: 1

    # Alpha and fold change thresholds as single int/floats
    thresholds:
      alpha_threshold: 0.05
      fc_threshold: 1.0

    # Single path to the working directory
    workdir: .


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
