#### Grenepipe
We run Grenepipe to process all samples in parallel. The yaml file used with all parameters can be found [here](https://github.com/BelenJM/RoundGoby/blob/main/config.yaml).

```
# first activate the mamba environment
# run this command from the folder where you have installed grenepipe
# in my case: /home/projects/dp_00007/people/bmen/grenepipe-dev
mamba activate grenepipe 

# running first a test with a test folder where I have only 3 individuals
snakemake --latency-wait 120 --directory /home/projects/dp_00007/people/bmen/RoundGoby/test --jobs 500 --executor cluster-generic --cluster-generic-submit-cmd "qsub -A dp_00007 -V -N {rule}.{jobid} -l nodes=1:ppn=40,mem=150gb,walltime=75:00:00 -e logs/{jobid}_snakemake.err -o logs/{jobid}_snakemake.log" all_bams -nq

# On the whole dataset
# 1. Request of a screeen
screen -S grenepipe
# 2. Request of an iqsub
iqsub # As many hours as possible
# 3. Activate environment as above
mamba activate grenepipe # see above
# 4. Running grenepipe through snakemake 
snakemake --latency-wait 120 --directory /home/projects/dp_00007/people/bmen/RoundGoby/steps --jobs 500 --executor cluster-generic --cluster-generic-submit-cmd "qsub -A dp_00007 -V -N {rule}.{jobid} -l nodes=1:ppn=40,mem=150gb,walltime=150:00:00 -e logs/{jobid}_snakemake.err -o logs/{jobid}_snakemake.log" all_bams -nq
```