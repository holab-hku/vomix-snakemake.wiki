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

### General Configuration

#### Input sample_list.tsv
#### Input SRA Accessions
#### Custom Modular Input
#### Changing Configuration Using config.yml File
#### Changing Configuration Using Command Line
#### Documenting config.yml File & Reproducibility

### 🛠️ Pre-processing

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
#### Host Decontamination [Optional]
#### Generating Custom Host Index 


### 🛠️ Assembly & Co-assembly

### 🦠 Viral Contig Identification

### 🦠 Viral Taxonomy

### 🦠 Viral Host Analysis

### 🦠 Viral Metabolism

### 🦠 Viral Abundance

### 🧫 Prokaryotic Community

### 🧫 Prokaryotic Binning

### 🧫 Prokaryotic Metabolism

### 💻 End-to-end 

