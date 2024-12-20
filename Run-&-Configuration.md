# Table of Contents

* 🛠️ Pre-processing
* 🛠️ Assembly & Co-assembly 
* 🦠 Viral Identify 
* 🦠 Viral Taxonomy 
* 🦠 Viral Host Analysis
* 🦠 Viral Metabolism 
* 🦠 Viral Abundance
* 🧫 Prokaryotic Community 
* 🧫 Prokaryotic Binning
* 🧫 Prokaryotic Metabolism
* 💻 End-to-end 
* ⚙️ Cluster Fast
* ⚙️ CheckV PyHMMER
* ⚙️ Viral Benchmark Tools

### config.yml 
All the parameters of vOMIX-MEGA are configured using the `config/config.yml` file. You can create a custom `config.yml` by downloading the template from our GitHub page, altering the parameters, and passing it to the `--configfile config.yml` parameter. 

> NOTE: The config.yml file needs to maintain the correct formatting. We check the format of the config file using JSON schemas and will throw warnings if the proper formatting is not maintained. You can always reference the original correct formatting here (INSERT REFERENCE). 

Alternatively, you can pass individual parameters to snakemake using the `--config` flag, which we will demonstrate in this tutorial per module. Even though vOMIX-MEGA is rigorously benchmarked and we use the best standard settings for all modules, we've made it entirely adjustable to your use. 

##### Universal Configuration `config.yml`
```yaml
module: "end-to-end"    || Set the module to run vOMIX-MEGA
workdir : "."           || Set the working directory for Snakefile (We recommend not changing this)
outdir : "results/"     || Set the relative output directory for depositing all files 
latest_run : ""         || [Back-end] Annotates the latest run-time of vOMIX-MEGA 
intermediate: False     || Flag to keep LARGE intermediate files generated during analysis
cores: 4                || The MAXIMUM cores to use SIMULTANEOUSLY during execution
```

### 🛠️ Pre-processing

##### Quick Run
```bash
snakemake --config \
    module="preprocess" \
    decontam-host=False \
    outdir="sample/results" \
    datadir="sample/fastq" \
    samplelist="sample/sample_list.tsv" \
    cores=4 \
    --use-conda -j 4
```
##### Configuration `config.yml`
```yaml
preprocess:
        dwnldparams : ""    || Parameters for fasterq-dump for downloading from sra tools https://github.com/ncbi/sra-tools/wiki/HowTo:-fasterq-dump
        pigzparams: ""      || Parameters of pigz for compressing downloaded fastq files https://github.com/madler/pigz
        fastpparams: ""     || Parameters to pass on fastp software https://github.com/OpenGene/fastp
        hostileparams: ""   || Parameters for hostile decontamination https://github.com/bede/hostile
        hostilealigner: "minimap2"    || Which mapper to use for host decontamination- bowtie2 or minimap2 (recommended) 
        alignerparams: "-x sr"        || PLEASE DO NOT change the -x sr for minimap2 to make sure it can accurately map short reads
        indexpath: "workflow/database/hostile/human-t2t-hla.fa.gz"    || Path to host contamination 
```
##### Host Decontamination [Optional]
##### Generating Custom Host Index 

### 🛠️ Assembly & Co-assembly
##### Quick Run
```bash
snakemake --config \
    module="assembly" \
    assembler="megahit" \ # or spades
    outdir="sample/results" \
    datadir="sample/fastq" \
    samplelist="sample/sample_list.tsv" \
    cores=4 \
    --use-conda -j 4
```
##### Configuration `config.yml`
```yaml
assembly:
        megahit-minlen: 300                  || Minimum length for MEGAHIT to use for contig building
        megahit-params: "--prune-level 3"    || Extra parameters to hand off to MEGAHIT software https://github.com/voutcn/megahit
        spades-params: "--meta"              || Extra parameters to hand off to SPAdes software https://github.com/ablab/spades
        spades-memory: 250                   || Memory in G for SPAdes to use (Will not always apply)
```
### 🦠 Viral Identify
##### Quick Run
```
snakemake --config \
    module="preprocess" \
    outdir="sample/results" \
    datadir="sample/fastq" \
    samplelist="sample/sample_list.tsv" \
    cores=4 \
    --use-conda -j 4
```
> NOTE: You can alternative input an individual fasta file or a directory of fasta files for this module.
##### Configuration `config.yml`
```yaml
viral-identify:
        # setup working directories
        contigfile : ""
        contigdir : "results/assembly/"
        dbdir: "workflow/database/"
        PhaBox2db: "workflow/database/phabox_db_v2"
        genomaddb: "workflow/database/genomad"
        virsorter2db: "workflow/database/virsorter2"

        ### PRE-FILTERING 

        # filter applied BEFORE viral contig identification
        # if it is higher e.g. 1000, it reduces computation time 

        contigminlen: 0

        ### PRIMARY FILTERING 

        # Primary filtering determines which contigs are likely viral from the raw assembly
        # Hits are used for downstream viral-binning or clustering analysis. This filter is usually less stringent 

        genomadminlen: 1500
        dvfminlen: 1500
        phamerminlen: 2000

        genomadparams: "--enable-score-calibration --relaxed"
        dvfparams: ""
        phamerparams: ""
        virsorter2params: ""
        vfparams: ""
        genomadcutoff_p: 0.7
        dvfcutoff_p: 0.7
        dvfpval_p: 0.05
        phamercutoff_p: 0.7
        phamerpred_p: "phage"

        ### SECONDARY FILTERING (Optional)

        # Secondary filtering is turned OFF by default by setting all thresholds to 0 
        # If you would like to do secondary filtering, you may change the parameters

        # The min score to be considered a "hit" by the consensus viral filtering algorithm
        # This score is usually more stringent than primary filtering since it determines whether
        # "Low-completion" and "Not-determined" CheckV sequences should be classified as viral.
        # Use vomix viral-idenitfy `--viral-binning` flag to reduce number of shorter contigs

        genomadcutoff_s: 0
        phamercutoff_s: 0
        dvfcutoff_s: 0

        ### CHECKV-PYHMMER
        checkv-pyhmmer:
                checkvinput: "" # if only using CheckV PyHMMER module, use this to indicate input file
                checkvparams: ""
        ### CLUSTERING
        clustering:
                cdhitpath: "/home/eshekar/pipeline/vomix/workflow/software/cdhit/cd-hit"
                cdhitparams: "-c 0.95 -aS 0.85 -d 400 -M 0 -n 5"
                vOTUani: 95
                vOTUtargetcov: 85
                vOTUquerycov: 0

        ### VIRAL BINNING
        viral-binning:
                minimap2params: "-x sr"
                vrhymeparams: "-m 1000"
                vrhymeminlen: 2000 # WARNING: cannot be set bellow 2000
```
### 🦠 Viral Taxonomy
##### Quick Run
```
snakemake --config \
    module="preprocess" \
    outdir="sample/results" \
    datadir="sample/fastq" \
    samplelist="sample/sample_list.tsv" \
    cores=4 \
    --use-conda -j 4
```
### 🦠 Viral Host Analysis
#### Quick Run
```
snakemake --config \
    module="preprocess" \
    outdir="sample/results" \
    datadir="sample/fastq" \
    samplelist="sample/sample_list.tsv" \
    cores=4 \
    --use-conda -j 4
```
### 🦠 Viral Metabolism
#### Quick Run
```
snakemake --config \
    module="preprocess" \
    outdir="sample/results" \
    datadir="sample/fastq" \
    samplelist="sample/sample_list.tsv" \
    cores=4 \
    --use-conda -j 4
```
### 🦠 Viral Abundance
#### Quick Run
```
snakemake --config \
    module="preprocess" \
    outdir="sample/results" \
    datadir="sample/fastq" \
    samplelist="sample/sample_list.tsv" \
    cores=4 \
    --use-conda -j 4
```
### 🧫 Prokaryotic Community
#### Quick Run
```
snakemake --config \
    module="preprocess" \
    outdir="sample/results" \
    datadir="sample/fastq" \
    samplelist="sample/sample_list.tsv" \
    cores=4 \
    --use-conda -j 4
```
### 🧫 Prokaryotic Binning#### Quick Run
```
snakemake --config \
    module="preprocess" \
    outdir="sample/results" \
    datadir="sample/fastq" \
    samplelist="sample/sample_list.tsv" \
    cores=4 \
    --use-conda -j 4
```
### 🧫 Prokaryotic Metabolism
#### Quick Run
```
snakemake --config \
    module="preprocess" \
    outdir="sample/results" \
    datadir="sample/fastq" \
    samplelist="sample/sample_list.tsv" \
    cores=4 \
    --use-conda -j 4
```
### 💻 End-to-end 
#### Quick Run
```
snakemake --config \
    module="preprocess" \
    outdir="sample/results" \
    datadir="sample/fastq" \
    samplelist="sample/sample_list.tsv" \
    cores=4 \
    --use-conda -j 4
```
