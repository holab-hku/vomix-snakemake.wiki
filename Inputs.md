vOMIX-MEGA employs three distinct input formats tailored to its diverse modules. Each format adheres to specific guidelines while maintaining flexibility to accommodate user-defined variations. The three different inputs are:
1. [Sample List](#1-sample-list-configsample_listtsv)
2. [Single Sample FASTA Sequence File](#2-single-sample-fasta-sequence-file-configfasta)
2. [Multi-sample FASTA Directory](#3-multi-sample-fasta-directory-configfastadir)

***
### 1. Sample List (`config[sample_list.tsv]`)
**Example Use**
```bash
snakemake --config \
    module="end-to-end" \
    outdir="sample/results" \
    datadir="sample/fastq" \    # Points to data directory where pair end files exist or will be downloaded
    samplelist="sample/sample_list.tsv" \    # Points to valid sample_list.tsv file
    cores=4 \
    --use-conda -j 4
```
The `sample_list.tsv` file maps paired-end sample data to assemblies or co-assemblies. It is a tab-delimited file with four main columns:

- **sample_id:** The name of the sample
- **accession:** The SRA accession to the sample for downloading (if not locally available)
- **assembly:** The assembly name (if using co-assembly or mix-assembly)
- **R1:** The path to the local forward read of raw FASTQ files (if locally available)
- **R2:** The path to the local reverse read of raw FASTQ files (if locally available)
 
> You can use `--config datadir="path/to/fastqdir"` to specify the path where the data will be downloaded or already resides. The default directory is `./fastq`.

**Example 1: Remotely Downloaded Samples**

```tsv
sample_id       accession       assembly        R1      R2
        SRR5898936
        SRR5898937
        SRR5898934
```

vOMIX-MEGA will automatically download paired-end files and retrieve all metadata from NCBI. This is the preferred approach for rapid analysis.

**Example 2: Remotely Downloaded Co-assemblies**

```tsv
sample_id       accession       assembly        R1      R2
        DRR093002       mouse-A
        DRR093003       mouse-A
        SRR7716469      mouse-B
        SRR7716465      mouse-B
        SRR7716471      mouse-B
        SRR5716301      mouse-C
        SRR5716302      mouse-C
```

To co-assemble samples (currently supported by `megahit` assembler), assign the same assembly name to different sample names. This will be used consistently in downstream analysis.

**Example 3: Locally Stored Files**

```tsv
sample_id       accession       assembly        R1      R2
Sample-A
Sample-B
Sample-C
WhateverNameSamp                        Sample-D_whatevername8.fastq.gz        Sample-D_whatevername2.fastq.gz
      SRR7716469
```

For local files, you can either:

1. Provide full file paths in the R1 and R2 columns of `sample_list.tsv`.
2. Place the FASTQ files in the `config['datadir']` path with the `<sample_id>_{1,2}.fastq.gz` naming format.

In the example above, you can either directly provide the path to your reads or use the `<sample_id>_{1,2}.fastq.gz` format in your `--config datadir="./fastq"` configuration. If using the latter approach, remote files will be automatically downloaded and adopt the same naming system.

***

### 2. Single Sample FASTA Sequence File (`config['fasta']`)
**Example Use**
```bash
snakemake --config \
    module="checkv-pyhmmer" \
    outdir="sample/results" \
    fasta="sample/contigs/phage.fa" \    # points to a valid fasta file for analysis
    cores=4 \
    --use-conda -j 4
```
Sometimes you'd want to analyze only a single fasta file (e.g., a fasta file with viral contigs for taxonomy). This input would allow you to do exactly that and takes the name of the sample from its file base name. 

***

### 3. Multi-sample FASTA Directory (`config['fastadir']`)
**Example Use**
```bash
snakemake --config \
    module="viral-identify" \
    outdir="sample/results" \
    fastadir="sample/contigs" \   # points to valid directory with fasta files file for analysis
    cores=4 \
    --use-conda -j 4
```
For independent analysis of multiple FASTA files within an analysis module that doesn't require paired-end reads, utilize the `config['fastadir']` parameter. This is particularly useful when employing your assembly software and aiming to identify viral contigs within assembled sequences.

To facilitate this process, consolidate all FASTA files into a single directory and provide its path as input to Snakemake.


***


### Further Information:
