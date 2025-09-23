#### Create labels file for all samples:

Create a label file for all samples:
```
awk -F'/' '{split($NF,b,"."); print b[1]}' /home/projects/dp_00007/people/bmen/RoundGoby/data/metadata/bamlists/bamlist.txt > /home/projects/dp_00007/people/bmen/RoundGoby/data/metadata/bamlists/ALL.labels
```

#### Coverage per individual
```
# Calculate the coverage per individual, using the counts:
zcat /home/projects/dp_00007/people/bmen/RoundGoby/steps/ANGSD/ALL.depth.counts.gz \
| tail -n +2 \
| awk '{
    for(i=1;i<=NF;i++){ sum[i]+=$i; count[i]++ }
    if(NF>maxNF) maxNF=NF
}
END{
    for(i=1;i<=maxNF;i++) printf "%.6f\n", sum[i]/count[i]
}' \
| paste /home/projects/dp_00007/people/bmen/RoundGoby/data/metadata/bamlists/ALL_bam.labels - \
> /home/projects/dp_00007/people/bmen/RoundGoby/steps/scripts_results/ALL.GL-RealCoverage.txt
```

#### Missingness per individual
```
# Total number of sites
N_SITES=$(zcat /home/projects/dp_00007/people/bmen/RoundGoby/steps/ANGSD/ALL.beagle.gz | tail -n +2 | wc -l)

# Count missing genotypes per individual and attach labels
paste \
  /home/projects/dp_00007/people/bmen/RoundGoby/data/metadata/bamlists/ALL_bam.labels \
  <(zcat /home/projects/dp_00007/people/bmen/RoundGoby/steps/ANGSD/ALL.beagle.gz \
    | tail -n +2 \
    | perl /home/projects/dp_00007/apps/Scripts/call_geno.pl --skip 3 \
    | cut -f 4- \
    | awk -v N="$N_SITES" '{
        for(i=1;i<=NF;i++){ if($i==-1) x[i]++ }
        if(NF>maxNF) maxNF=NF
      }
      END{
        for(i=1;i<=maxNF;i++){
          if(x[i]=="") x[i]=0
          printf "%d\t%.0f\t%.2f\n", i, x[i], x[i]*100/N
        }
      }'
  ) \
| awk 'BEGIN{OFS="\t"} {print $1, $2, $3, $4}' \
> /home/projects/dp_00007/people/bmen/RoundGoby/steps/scripts_results/all.GL-MissingData.txt
```