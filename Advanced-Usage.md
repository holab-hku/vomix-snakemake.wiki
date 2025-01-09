# HPC Job Scheduling
One great thing about vOMIX-MEGA is that is can automatically schedule jobs for you if you use a cluster system. To do that, you will need to download and install a few extra steps through the [Snakemake Plug-in Catalouge](https://snakemake.github.io/snakemake-plugin-catalog/). Here we will take you through a few common systems, but Snakemake has a general cluster manager that will allow virtually any method to be used. 

## SLURM

## PBS
```bash
# install 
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

# Updating vOMIX-MEGA