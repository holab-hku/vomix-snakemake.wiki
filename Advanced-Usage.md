# HPC Job Scheduling
One great thing about vOMIX-MEGA is that is can automatically schedule jobs for you if you use a cluster system. To do that, you will need to download and install a few extra steps through the [Snakemake Plug-in Catalouge](https://snakemake.github.io/snakemake-plugin-catalog/). Here we will take you through a few common systems, but Snakemake has a general cluster manager that will allow virtually any method to be used. 

## SLURM

## PBS
```bash
# install into your pre-existing conda environment
conda activate vomix
conda install -c bioconda snakemake-executor-plugin-cluster-generic=1.0.9
```
To run anything with PBS, you need to add `--retries 3 --executor cluster-generic --cluster-generic-submit-cmd "qsub -N {log} -l nodes=1:ppn={threads} -l mem={resources.mem_mb}m -l walltime=120:00:00 -M eshekar@connect.hku.hk -q cgsd -o qsub.log -e qsub.log -m a" ` to the end of your snakemake run:

```bash
# Local Machine Run
snakemake --config module="viral-taxonomy" fasta="sample/contigs/contigs_simulated_viral_nonviral.fasta" outdir="sample/results"  --use-conda -j 4 --latency-wait 20
# Cluster Execution
snakemake --config module="viral-taxonomy" fasta="sample/contigs/contigs_simulated_viral_nonviral.fasta" outdir="sample/results"  --use-conda -j 4 --latency-wait 20 --retries 3 --executor cluster-generic --cluster-generic-submit-cmd "qsub -N {log} -l nodes=1:ppn={threads} -l mem={resources.mem_mb}m -l walltime=120:00:00 -M eshekar@connect.hku.hk -q cgsd -o qsub.log -e qsub.log -m a
# Check Job Scheudling
qstat
```

## General Cluster

# Cloud Execution 

# Docker & Containerization

# Snakemake Back-end

# Quick Updating vOMIX-MEGA

While we're working on a stable version of vOMIX-MEGA, we've made it easy to update the development version to facilitate quick bug fixes for your analysis. 

```bash
# 1) Enter your vOMIX-MEGA directory
cd vOMIX-MEGA
conda activate vomix

# 2) Copy update script to the environment bin
cp workflow/scripts/vomix_update.sh $CONDA_PREFIX/bin/
chmod +x $CONDA_PREFIX/bin/vomix_update.sh

# 3) Check the usage guide and if the script is in $PATH
vomix_update.sh -h

# 4) Run script to update current directory 
vomix_update.sh . 
```

> NOTE: The `vomix_update.sh` command will ONLY update the i) Snakefile ii) config.yml file iii) rules iv) environments v) scripts IF they have changed since your current version. It will not affect any other file in your directory including analysis. 
 

# Troubleshooting Guide

 To troubleshoot a certain job on vOMIX-MEGA, please follow our recommended protocol. 

_1. Look at the standard output printed on your screen for any errors_

_2. Check the log file of the specific job that is raising the error_

_3. Read the documentation of the software with the error to seek solutions_

_4. Check the issues section on GitHub to see whether a similar problem has been brought up_ 

_5. If you still cannot find a solution, raise an issue with us with the log file_
