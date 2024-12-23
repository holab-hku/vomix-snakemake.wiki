# Table of Contents
* 🛠️ Pre-processing
* 🛠️ Assembly & Co-assembly 
* 🦠 Viral Identification (100X Faster)
* 🦠 Viral Taxonomy 
* 🦠 Viral Host Analysis
* 🦠 Viral Metabolism 
* 🦠 Viral Community
* 🧫 Prokaryotic Community 
* 🧫 Prokaryotic Binning
* 🧫 Prokaryotic Metabolism
* 💻 End-to-end 
* 📑 Logs 
* 📑 Benchmarking
* 📑 .vomix Directory


### General Output Structure
You can set a relative output directory using the `outdir` configuration in the `config/config.yml` file or pass it on to snakemake as `--config outidr="results"`. By default, `./results/` is used. All outputs of vOMIX-MEGA will be written in a structured, hierarchal manner, relative to this directory. 

```bash 
{OUTDIR}
├── {MODULE NAME}
│   └── viral
│       ├── benchmarks # Stores all benchmarking parameters 
│       ├── logs # Keeps all the most recent logs for jobs
│       ├── samples # Sample-based analysis is done here
│       ├── assemblies # Assembly-based analysis is done here
│       ├── intermediates # Any intermediate analysis is stored here
│       └── tmp # All temporary files are stored here and deleted upon the completion of the module
│   └── prokaryotic
│       └── output
│       ├── benchmarks
│       ├── logs
│       ├── samples
│       ├── assemblies
│       ├── intermediates
│       └── tmp
```
At times where appropriate, instead of `viral` and `prokaryotic` folders, the name of the software is used (e.g. `megahit` and `SPAdes`), or no parent directory is used. 

Since vOMIX-MEGA is a large pipeline, a tidy and accessible file structure was necessary! Here we will break down the main output files for each module, not including the `tmp`, `log`, and `benchmarks` directories that are universal to all modules. 

### 🛠️ Pre-processing
The pre-processing module can either be done with host-decontamination, or without. The final outputs of the module are 
```bash
```

ADD NOTE ABOUT HOST DECONTAMINATION
ADD NOTE ABOUT SYMBOLIC LINKS

### 🛠️ Assembly & Co-assembly


ADD NOTE ABOUT HOST DECONTAMINATION


### 🦠 Viral Contig Identification

### 🦠 Viral Taxonomy

### 🦠 Viral Host Analysis

### 🦠 Viral Metabolism

### 🦠 Viral Abundance

### 🧫 Prokaryotic Community

### 🧫 Prokaryotic Binning

### 🧫 Prokaryotic Metabolism

### 💻 End-to-end 

### 📑 Logs 

### 📑 Benchmarking

