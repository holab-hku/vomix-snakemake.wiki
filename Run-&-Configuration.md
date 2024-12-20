# Table of Contents
* 🛠️ Pre-processing
* 🛠️ Assembly & Co-assembly 
* 🦠 Viral Contig Identification 
* 🦠 Viral Taxonomy 
* 🦠 Viral Host Analysis
* 🦠 Viral Metabolism 
* 🦠 Viral Abundance
* 🧫 Prokaryotic Community 
* 🧫 Prokaryotic Binning
* 🧫 Prokaryotic Metabolism
* 💻 End-to-end 

### config.yml 
All the parameters of vOMIX-MEGA are configured using the `config/config.yml` file. You can create a custom `config.yml` by downloading the template from our GitHub page, altering the parameters, and passing it to the `--configfile config.yml` parameter. 

* NOTE: The config.yml file needs to maintain the correct formatting. We check the format of the config file using JSON schemas and will throw warnings if the proper formatting is not maintained. You can always reference the original correct formatting here (INSERT REFERENCE). 

Alternatively, you can pass individual parameters to snakemake using the `--config` flag, which we will demonstrate in this tutorial per module. Even though vOMIX-MEGA is rigorously benchmarked and we use the best standard settings for all modules, we've made it entirely adjustable to your use. 

### 🛠️ Pre-processing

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
##### Host Decontamination [Optional]
##### Generating Custom Host Index 

### 🛠️ Assembly & Co-assembly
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
### 🦠 Viral Identify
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
### 🦠 Viral Taxonomy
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
