#### Download genome from NCBI repository into Computerome
`wget -i https://ftp.ncbi.nlm.nih.gov/genomes/all/GCA/007/210/695/GCA_007210695.1_RGoby_Basel_V2/`

#### Prepare file extensions compatible with softwares you will be using (e.g. fna or fasta or fa)

#### Index genome
`module load ngs, tools, bwa/0.7.17` # needed to run the command at Computerome

`bwa index GCA_007210695.1_RGoby_Basel_V2_genomic.fasta`