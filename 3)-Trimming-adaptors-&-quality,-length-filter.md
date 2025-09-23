#### Trimming
Based on fastQC reports, we trim adaptors and beginning of reads, among others:
```
trimmomatic PE -threads 40 ../SK14_GB02a9/SK14_GB02a9_MKDL250009521-1A_235MKYLT3_L5_1.fq.gz ../SK14_GB02a9/SK14_GB02a9_MKDL250009521-1A_235MKYLT3_L5_2.fq.gz SK14_GB02a9_1_paired.fq.gz SK14_GB02a9_1_unpaired.fq.gz SK14_GB02a9_2_paired.fq.gz SK14_GB02a9_2_unpaired.fq.gz ILLUMINACLIP:/home/projects/dp_00007/people/bmen/Sandeel2/data/data_scripts/adaptors_all.fa:2:30:10:2:True TRAILING:5 HEADCROP:15 SLIDINGWINDOW:4:20 MINLEN:35
```
