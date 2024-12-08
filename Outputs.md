# Table of Contents
* 🛠️ Pre-processing
* 🛠️ Assembly & Co-assembly 
* 🦠 Viral Contig Identification 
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


### Introduction

Since vOMIX-MEGA is a large pipeline, a tidy and accessible file structure was necessary! All output files are sorted according to the `--config outdir="results/"` user input from the command line. Here we will break down the structural output of each of the modules. For analyzing the same data, snakemake uses this structure to check if certain analyses have been performed, so please make sure NOT to delete or alter any file names. 

### General Output Structure
Outdir and hierarchal structure

### 🛠️ Pre-processing
```bash
├── samples # Output files for INDIVIDUAL samples
│   ├── {SAMPLE_ID}
│   │   ├── {SAMPLE_ID}_R1.fastq.gz	# Symbolic link to the forward raw sequences either downloaded or by user input
│   │   ├── {SAMPLE_ID}_R2.fastq.gz	# Symbolic link to the reverse raw sequences either downloaded or by user input
│   │   ├── output                     
│   │   │   ├── {SAMPLE_ID}_R1_cut.trim.filt.fastq.gz	# Quality Control + Host Clean Up [optional] forward reads
│   │   │   ├── {SAMPLE_ID}_cut.trim.filt.nodecontam.fastq.gz	# Quality Control + Host Clean Up [optional] forward reads
│   │   │   ├── {SAMPLE_ID}_cut.trim.filt.fastq.gz	# Quality Control + Host Clean Up [optional] reverse reads
│   │   │   └── {SAMPLE_ID}_cut.trim.filt.nodecontam.fastq.gz	# Quality Control + Host Clean Up [optional] reverse reads
│   │   ├── report.fastp.html		# HTML output of MultiQC evaluating pre-processing results
│   │   └── report.fastp.json		# JSON output of MultiQC evaluating pre-processing results
│   ├── {SAMPLE_ID}
│   ├── {SAMPLE_ID}
│   .
├── reports	# Reports generated that summarise the pre-processing with data
│   ├── preprocess_report.html	# HTML output of MultiQC evaluating pre-processing results
│   ├── preprocess_report_data	# Data output of MultiQC evaluating pre-processing results
│   │   ├── multiqc_citations.txt
│   │   ├── multiqc_data.json
│   │   ├── multiqc_fastp.txt
│   │   ├── multiqc_general_stats.txt
│   │   ├── multiqc.log
│   │   └── multiqc_sources.txt
│   └── library_size_stats.csv	# Library size summary of all raw reads
├── logs	# Directory with all log files which include standard errors. 
└── tmp	        # Where all temporary analysis is done. By default $TMPDIR. 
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

