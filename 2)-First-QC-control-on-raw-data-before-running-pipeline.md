#### FASTQC on samples

We generated FASTQC reports for a few random samples to check overall quality:

```
# Modules to load in Computerome
module load tools
module load ngs
module load perl/5.36.1
module load jdk/23
module load fastqc/0.11.9

# Command:
fastqc ../SK14_GB02a9/SK14_GB02a9_MKDL250009521-1A_235MKYLT3_L5_1.fq.gz # Few examples
fastqc ../SK14_GB02a9/SK14_GB02a9_MKDL250009521-1A_235MKYLT3_L5_2.fq.gz
fastqc ../SK14_GB28g10/SK14_GB28g10_MKDL250009521-1A_235MKYLT3_L5_1.fq.gz
fastqc ../SK14_GB28g10/SK14_GB28g10_MKDL250009521-1A_235MKYLT3_L5_2.fq.gz
```