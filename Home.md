## Quick Start
vOMIX-MEGA is a big pipeline, and we know it can feel intimidating. Still, we'd like to show you otherwise! vOMIX-MEGA is here to simplify everything, remove tedious ad-hoc coding, and speed up viral metagenomic analysis by miles, all while maintaining full freedom to tune parameters to your liking. To have a quick start on your analysis, you need to: 

1. **Install vOMIX-MEGA**
2. **Configure a `sample_list.tsv` file**
3. **Start your end-to-end viral metagenomic analysis!**

> NOTE: The `sample_list.tsv` takes SRA accessions and automatically downloads and processes the data for you!

> NOTE: vOMIX-MEGA has been designed to use a maximum of 24Gb of memory regardless of the size of data and number of threads used. That's what makes vOMIX-MEGA awesome. You can further reduce this number by introducing the `--config splits=8` which will reduce memory use at the expense of computation time. More on that later.

***

### 1. Install vOMIX-MEGA

**1.1 Install the vOMIX-MEGA base environment:**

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

**1.2 Download the GitHub repository:**

```bash
# clone from GitHub
git clone https://github.com/holab-hku/vOMIX-MEGA
cd vOMIX-MEGA
```

**1.3 Setup conda environments [Optional]**
```
snakemake --config module="end-to-end" --use-conda --sdm conda -j 1 --conda-create-envs-only
```
> Conda environments are set by default when running specific modules


**1.4 Test Viral Contig Identification using Sample Data**
```bash
snakemake --use-conda --config module="viral-identify" outdir="test_res" splits=8  fasta="sample/contigs/contigs_simulated_viral_nonviral.fasta" -j 4 --latency-wait 20                              
```

_Options:_
```
--use-conda
    Prompts snakemake to use conda to run environments [Required]

--sdm conda
    Choose conda as the environment manager [Required]

--latency-wait
    Wait-time to check for files when they are created. Min 20 seconds for CheckV-PyHMMER

--cores 
   Use at most N CPU cores/jobs in parallel. If N is omitted or 'all', the limit is set to the number of available CPU cores. In the case of cluster/cloud execution, this argument sets the maximum number of cores requested from the cluster or cloud

--config

    module
        Chooses the vOMIX-MEGA module to run || default: "end-to-end"
    fasta
        Single-sample fasta input for analysis. Available only in certain modules. Read more in our docs. 
    outdir
        Select the output directory for hierarchal results formatting || default: "./results"
    splits
        Splits data into N chunks to reduce memory usage wherever possible || default: 0
```

***


### 2. Configure a `sample_list.tsv` file

```tsv 
sample_id       accession       assembly        R1      R2
        SRR5898936
        SRR5898937
        SRR5898934
```
The sample_list.tsv is a tab-delimited table noting sample names and their assemblies, and pointing to the location of the paired-end sequencing files if available. The easiest way to run vOMIX-MEGA is by writing NCBI SRA accession names as noted above. For the full tutorial, please visit our [inputs page](https://github.com/holab-hku/vOMIX-MEGA/wiki/Inputs). 

***
### 3. Start your end-to-end viral metagenomic analysis!

**3.1 Dry-run to check which analysis steps will be performed:**

```bash
snakemake --use-conda --configfile config/config.yml --config module="end-to-end" decontam-host=False outdir="sample/results" datadir="sample/fastq" samplelist="sample/sample_list.tsv" -j 4 --dry-run
```
**3.2 Run your pipeline:**

```bash
snakemake --use-conda --configfile config/config.yml --config module="end-to-end" decontam-host=False outdir="sample/results" datadir="sample/fastq" samplelist="sample/sample_list.tsv" -j 4 --latency-wait 20
```

_Options:_
```
--use-conda
    Prompts snakemake to use conda to run environments [Required]

--sdm conda
    Choose conda as the environment manager [Required]

--latency-wait
    Wait-time to check for files when they are created. Min 20 seconds for CheckV-PyHMMER

--cores 
   Use at most N CPU cores/jobs in parallel. If N is omitted or 'all', the limit is set to the number of available CPU cores. In case of cluster/cloud execution, this argument sets the maximum number of cores requested from the cluster or cloud

--dry-run
    Dry-run flag. Show all analysis to be done without running anything

--configfile
    Specify or overwrite the config file of the workflow (see the docs). 

--config 

    decontam-host=False
        Flag to decontaminate host during pre-processing. If set to True it will automatically downloads and uses the human-t2t-hla index
    outdir
        Directory in which results will be written
    datadir
        Directory in which the paired-end fasta files will be downloaded or already reside
    samplelist
        Specify the sample_list.tsv file with sample information 
```

The pipeline handles all processes. To run on a cluster, you can visit XXXX for a detailed setup guide. To change the pipeline configuration, you may change the `config.yml` file or visit XXXX for a detailed run and configuration explanation. 

> **Note:** Conda environments for each module will be installed automatically at the beginning of the command. Databases will be downloaded for each software automatically before the command is run.
