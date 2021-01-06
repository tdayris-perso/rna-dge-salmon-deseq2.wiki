# Complete black-box

Use: `bash /path/to/rna-dge-salmon-deseq2/run.sh`. You'll see, it's magic.
On GR's Flamingo, just copy paste:

```{sh}
bash -i /mnt/beegfs/pipelines/rna-dge-salmon-deseq2/pipeline/rna-dge-salmon-deseq2/run.sh
```

Wow! Such a pipeline! Many time to wait! Good time for a coffee break!


# Automatic (Gencode's GRCh38)

You have red and followed the one-line installation-command, and have a dedicated environment for this pipeline. We want to activate it, and launch the analysis.

You have your reads quantified with salmon in your current directory ? You have your experimental design named `exp-design.tsv` under TSV format with the column `Sample_id` ? Your reference condition is named `A` while your testing condition is named `B` within a column called `Condition` in your design file ? You're ready for the *grand tour*!

```{sh}
conda activate rna-dge-salmon-deseq2
python3 ${DGE_LAUNCHER} flamingo
```

Yes dear, that's all. You wanted a single-line launcher ? You have it.

## Semi-Automatic (Change your reference genome)

Okay, okay, maybe you have a real and meaningful RNA-Seq analysis to run. Then read the help available at:

```{sh}
conda activate rna-dge-salmon-deseq2
GTF="/path/to/annotation.gtf"
export GTF
python3 ${DGE_LAUNCHER} flamingo --help
```

You can choose your salmon directory, your analysis design and your models to analyze. Yes, you're right! This is still a single-line launcher. You have three parameters to fill, I know you can do it!

## Manual (Full custom analysis)

You have red and followed the one-line-for-all installation command, and have a dedicated environment for this pipeline. We want to activate it, and launch the analysis.

The pipeline is shipped with a launcher:

```{sh}
conda activate rna-dge-salmon-deseq2
python3 ${DGE_LAUNCHER} --help
```

Four options are available:

| Subcommand | Purpose                                                |
| ---------- | ------------------------------------------------------ |
| config     | Prepare your config file                               |
| design     | Prepare your design file                               |
| snakemake  | Run the pipeline with YOUR parameters                  |
| report     | Build a report based on your previous run              |
| flamingo   | Ignore this. It is here for automated pipeline launch. |

At each step, use `--help` to have a dedicated list of options, alongside with examples.
