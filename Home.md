## Quick Start
vOMIX-MEGA is a big pipeline, and we know it can feel intimidating, but we'd like to show you otherwise! (vOMIX-MEGA is here to make everything simple to use while maintaining full freedom to tune parameters to your liking). To have a quick start on your analysis, you need to: 

1. Install vOMIX-MEGA
2. Configure a `sample_list.tsv` file 
3. Start your end-to-end viral metagenomic analysis!

> NOTE: The `sample_list.tsv` can take SRA accessions and automatically do the downloading and processing for you!



## Installation and Setup

**1. Install the vOMIX-MEGA base environment:**

```bash
# Set channel priority to strict before running vOMIX-MEGA to ensure reproducibility [IMPORTANT]
conda config --add channels bioconda
conda config --add channels conda-forge
conda config --set channel_priority strict

# Update conda for snakemake compatibility
conda update -n base -c defaults conda

# Install base environment
conda create -n vomix -c conda-forge snakemake=8.25.5 biopython=1.84 -y # does not include cluster execution plugs. See more at https://snakemake.github.io/snakemake-plugin-catalog/index.html
conda activate vomix

# Verify the two essential base tools are running
snakemake -v
```

**2. Download the GitHub repository:**

```bash
# clone from GitHub
git clone https://github.com/holab-hku/vOMIX-MEGA
cd vOMIX-MEGA
```
***
### Simple End-to-End Usage

```bash 
snakemake --config \
    module="end-to-end" \
    outdir="sample/results" \
    datadir="sample/fastq" \
    samplelist="sample/sample_list.tsv" \
    cores=4 \
    --use-conda -j 4
```

**Note:** Conda environments for each module will be installed automatically at the beginning of the command. Databases will be downloaded for each software automatically before the command is run.

***
### Modular Usage

Each module in vOMIX-MEGA can be used independently or in combination with other modules. The modules are defined in Snakemake `.smk` files located in the `workflow/rules/` directory. You can customize their parameters using the `--config` flag in the `snakemake --config` command or directly modify the code of each module.

#### Pre-processing & Assembly Modules

```bash
# Pre-processing Module - preprocess.smk
snakemake --config module="preprocess" outdir="sample/results" datadir="sample/fastq" samplelist="sample/sample_list.tsv" cores=4 --use-conda -j 4 

# Assembly - assembly.smk
snakemake --config module="assembly" outdir="sample/results" datadir="sample/fastq" samplelist="sample/sample_list.tsv" cores=4 --use-conda -j 4 
```

#### Viral Modules

```bash
# Viral Contig Identification - viral-identify.smk
snakemake --config module="viral-identify" outdir="sample/results" datadir="sample/fastq" samplelist="sample/sample_list.tsv" cores=4 --use-conda -j 4 

# Viral Quantification - viral-community.smk
snakemake --config module="viral-community" outdir="sample/results" datadir="sample/fastq" samplelist="sample/sample_list.tsv" cores=4 --use-conda -j 4 

# Viral Taxonomy - viral-taxonomy.smk
snakemake --config module="viral-taxonomy" outdir="sample/results" datadir="sample/fastq" samplelist="sample/sample_list.tsv" cores=4 --use-conda -j 4 

# Viral Metabolism - viral-metabolism.smk 
snakemake --config module="viral-metabolism" outdir="sample/results" datadir="sample/fastq" samplelist="sample/sample_list.tsv" cores=4 --use-conda -j 4

# Viral Host Analysis - viral-host.smk
snakemake --config module="host" outdir="sample/results" datadir="sample/fastq" samplelist="sample/sample_list.tsv" cores=4 --use-conda -j 4 
```

#### Prokaryotic Modules (Optional)

```bash
# Prokaryotic Community - prok-community.smk
snakemake --config module="prok-community" outdir="sample/results" datadir="sample/fastq" samplelist="sample/sample_list.tsv" cores=4 --use-conda -j 4 

# Prokaryotic Binning - prok-binning.smk
snakemake --config module="prok-binning" outdir="sample/results" datadir="sample/fastq" samplelist="sample/sample_list.tsv" cores=4 --use-conda -j 4 

# Prokaryotic Annotate - prok-annotate.smk
snakemake --config module="prok-annotate" outdir="sample/results" datadir="sample/fastq" samplelist="sample/sample_list.tsv" cores=4 --use-conda -j 4 

```

#### Utility Modules

```bash
# Clustering Fast - clustering-fast.smk
# CheckV PyHMMMER - checkv-pyhmmer.smk
# Viral Benchmark Tools - viral-benchmark.smk
```

***
### Advanced Usage

vOMIX-MEGA offers extensive customization options through the `config/config.yml` file or the `--config` flag. For detailed instructions, please refer to the advanced guide on the project page.

### Alternative Input

vOMIX-MEGA supports various input formats, including:

```
```

### Cluster Usage

vOMIX-MEGA can be run on different cluster environments, including Slurm and generic clusters. Refer to the documentation for specific instructions.
