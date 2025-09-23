### Download genome from NCBI repository into Computerome
```
wget -i https://ftp.ncbi.nlm.nih.gov/genomes/all/GCA/007/210/695/GCA_007210695.1_RGoby_Basel_V2/
```

#### Prepare file extensions compatible with softwares you will be using (e.g. fna or fasta or fa)
If needed, make sure you have a copy of your genome in the format .fna, .fa or .fasta and index that version.


#### Index genome
```
module load ngs # Needed modules to run the command at Computerome
module load tools
module load bwa/0.7.17

# Index the fasta file
bwa index GCA_007210695.1_RGoby_Basel_V2_genomic.fasta
```