# vOMIX-MEGA Input Options

## 📑 Sample List TSV
```bash
snakemake --config module="end-to-end" datadir="sample/fastq" samplelist="sample/sample_list.tsv" outdir="sample/results" --use-conda -j 4 -c 4 --latency-wait 30
```
_Options_:
```bash
--config 
   datadir 
   Points to data directory where pair end files exist or will be downloaded
   samplelist  
   Points to valid sample_list.tsv file
```
The `sample_list.tsv` file maps paired-end sample data to assemblies or co-assemblies. It is a tab-delimited file with four main columns:

- **sample_id:** The name of the sample
- **accession:** The SRA accession to the sample for downloading (if not locally available)
- **assembly:** The assembly name (if using co-assembly or mix-assembly)
- **R1:** The path to the local forward read of raw FASTQ files (if locally available)
- **R2:** The path to the local reverse read of raw FASTQ files (if locally available)
 
You can use `--config datadir="path/to/fastqdir"` to specify the path where the data will be downloaded or already resides. The default directory is `./fastq`.

>_1. Example A: Remotely Downloaded Samples_. vOMIX-MEGA will automatically download paired-end files and retrieve all metadata from NCBI. This is the preferred approach for rapid analysis.



```tsv
sample_id       accession       assembly        R1      R2
        SRR5898936
        SRR5898937
        SRR5898934
```

>_2. Example B: Remotely Downloaded Co-assemblies_. To co-assemble samples (currently supported by `megahit` assembler), assign the same assembly name to different sample names. This will be used consistently in downstream analysis.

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


>_3. Example C: Locally Stored Files_. To configure local files you can either directly provide the path to your reads or use the `<sample_id>_{1,2}.fastq.gz` format in your `--config datadir="./fastq"` configuration. If using the latter approach, remote files will be automatically downloaded and adopt the same naming system.
```tsv
sample_id       accession       assembly        R1      R2
Sample-A
Sample-B
Sample-C
WhateverNameSamp                        Sample-D_whatevername8.fastq.gz        Sample-D_whatevername2.fastq.gz
      SRR7716469
```


>For local files, you can either:
>1. Provide full file paths in the R1 and R2 columns of `sample_list.tsv`.
>2. Place the FASTQ files in the `config['datadir']` path with the `<sample_id>_{1,2}.fastq.gz` naming format.



## 📑 2. Single Sample FASTA Sequence File 
```bash
snakemake --config module="checkv-pyhmmer" fasta="sample/contigs/phage.fa" outdir="sample/results" --use-conda -j 4 -c 4
```
_Modules that accept this input_
1. Viral-Identify
2. Viral-Taxonomy
3. CheckV-PyHMMER
4. Clustering-Fast

## 📑 3. Multi-sample FASTA Directory
```bash
snakemake --config module="viral-identify" fastadir="sample/contigs" outdir="sample/results" fastadir="sample/contigs" --use-conda -j 4 -c 4
```

## Further Information:
We have a trouble-shooting section with common mistakes coming soon. Please meanwhile ask any questions to our GitHub Issues page.
