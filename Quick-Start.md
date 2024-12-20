1. Install the vOMIX-MEGA base environment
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

2. Download the GitHub repository 
```bash
# clone from GitHub
git clone https://github.com/holab-hku/vOMIX-MEGA
cd vOMIX-MEGA
```

You will run all your commands from this directory, but the input and output file paths can be customized to be anywhere!


# Simple End-to-End Usage

```bash 
snakemake --config \
    module="end-to-end" \
    outdir="sample/results" \
    datadir="sample/fastq" \
    samplelist="sample/sample_list.tsv" \
    cores=4 \
    --use-conda -j 4
```
> NOTE: Conda environments for each module will be installed manually at the beginning of the command. Databases will be downloaded for each software automatically before the command is run. To check out the full documentation for each module visit our full wiki.  



# Default Modular Usage 

vOMIX-MEGA is a beast of a pipeline. Each module can be used individually or with the "End-to-End". The modules are wrapped up in one or multiple Snakemake `.smk` files stored in the `workflow/rules/` directory. You can edit their parameters users the `--config` parameter in the `snakemake --config` command, or directly change the code of each module if you are an advanced user.

vOMIX-MEGA Modules
#### Pre-processing & Assembly Modules
```bash
# 1) Pre-processing Module - preprocess.smk
snakemake --config module="preprocess" outdir="sample/results" datadir="sample/fastq" samplelist="sample/sample_list.tsv" cores=4 --use-conda -j 4 

# 2) Assembly - assembly.smk
snakemake --config module="assembly" outdir="sample/results" datadir="sample/fastq" samplelist="sample/sample_list.tsv" cores=4 --use-conda -j 4 
```

#### Viral Modules
```bash
# 1) Viral Contig Identification - viral-identify.smk
snakemake --config module="viral-identify" outdir="sample/results" datadir="sample/fastq" samplelist="sample/sample_list.tsv" cores=4 --use-conda -j 4 

# 2) Viral Quantification - viral-community.smk
snakemake --config module="abundance" outdir="sample/results" datadir="sample/fastq" samplelist="sample/sample_list.tsv" cores=4 --use-conda -j 4 

# 3) Viral Taxonomy - viral-taxonomy.smk
snakemake --config module="taxonomy" outdir="sample/results" datadir="sample/fastq" samplelist="sample/sample_list.tsv" cores=4 --use-conda -j 4 

# 6) Viral Host Analysis - viral-host.smk
snakemake --config module="host" outdir="sample/results" datadir="sample/fastq" samplelist="sample/sample_list.tsv" cores=4 --use-conda -j 4 

# 7) Viral Metabolism - viral-metabolism.smk 
snakemake --config module="metabolism" outdir="sample/results" datadir="sample/fastq" samplelist="sample/sample_list.tsv" cores=4 --use-conda -j 4 
```

#### Prokaryotic Modules [Optional]
```
# 1) Prokaryotic Community
snakemake --config module="prok-community" outdir="sample/results" datadir="sample/fastq" samplelist="sample/sample_list.tsv" cores=4 --use-conda -j 4 

# 2) Prokaryotic Binning
snakemake --config module="prok-binning" outdir="sample/results" datadir="sample/fastq" samplelist="sample/sample_list.tsv" cores=4 --use-conda -j 4 

# 3) Prokaryotic Annotate 
snakemake --config module="prok-annotate" outdir="sample/results" datadir="sample/fastq" samplelist="sample/sample_list.tsv" cores=4 --use-conda -j 4 

```

#### Utility Modules
```bash
# 1) Clustering Fast
# 2) CheckV PyHMMMER
# 3) Viral Benchmark Tools
```


While vOMIX-MEGA is made for rapid viral analysis, we offer comprehensive support in the prokaryotic area. 


# Advanced Usage
Almost every parameter in the vOMIX-MEGA pipeline can be customized using the `config/config.yml` file or the `--config` flag in the command line. To read the full advance guide, visit our page. 

### Alternative Input

By default, vOMIX-MEGA checks for the following types of input:
```bash
```
### Cluster Usage
```bash
# Slurm Use
# General Cluster
```
