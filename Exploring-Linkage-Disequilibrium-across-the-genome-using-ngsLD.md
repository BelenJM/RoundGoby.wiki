#### LD decay
We first explore LD decay to set up boundaries on distance for calculating LD between pair of SNPs (i.e. to avoid calculating LD between very close SNPs that are not necessary to do). Script edited based on one from Danny's.

```
module purge
module load tools
module load gcc/15.1.0
module load intel/perflibs/2019_update2
module load gsl/2.8 # this one is important for running ngsLD

# For R:
module unload intel/perflibs/2019_update2
module load intel/basekit/INITIALIZE
module load tbb/2022.1
module load intel/basekit/mkl/2023.0.0
module load R/4.5.0

# directories
ANGSD_DIR="/home/projects/dp_00007/people/bmen/RoundGoby/steps/ANGSD"
ngsLD_DIR="/home/projects/dp_00007/people/bmen/RoundGoby/steps/ngsLD"

# setting depth limits
# based on the get_depth in ANGSD
minDepth=75
maxDepth=120

## Files
BEAGLE=$ANGSD_DIR/ALL.beagle.gz
MAF=$ANGSD_DIR/ALL.mafs.gz

# Prepare stripped BEAGLE and POS files for ngsLD
zcat "$BEAGLE" | tail -n +2 | cut -f 4- | gzip > "$ANGSD_DIR/ALL.stripped.beagle.gz"
zcat "$MAF" | tail -n +2 | cut -f 1,2 | sed 's/:/_/g' | gzip > "$ANGSD_DIR/ALL.stripped.pos.gz"

# Extract number of individuals and sites for ngsLD
n_inds=$(zcat "$ANGSD_DIR/ALL.stripped.beagle.gz" | head -n 1 | awk '{print NF/3}')
n_sites=$(zcat "$ANGSD_DIR/ALL.stripped.beagle.gz" | wc -l)

# Run sampled ngsLD, tried with 2, 5, 10 and 20Kb
# I ran it through iqsub so changed the max_kb_dist manually

ngsLD="/home/projects/dp_00007/apps/ngsLD/ngsLD"

/home/projects/dp_00007/apps/ngsLD/ngsLD \
--geno "$ANGSD_DIR/ALL.stripped.beagle.gz" \
--pos "$ANGSD_DIR/ALL.stripped.pos.gz" \
--probs \
--n_ind "$n_inds" \
--n_sites "$n_sites" \
--max_kb_dist 20 \
--min_maf 0.05 \
--n_threads 20 \
--rnd_sample 0.05 \
--out "$ngsLD_DIR/ALL_samp_20k.ld"

echo "$ngsLD_DIR/ALL_samp_20k.ld" > "$ngsLD_DIR/ld_file_list_20k.txt"

# Run LD_decay script
Rscript --vanilla /home/projects/dp_00007/apps/ngsLD/scripts/fit_LDdecay.R \
  --ld_files="$ngsLD_DIR/ld_file_list_20k.txt" \
  --out="$ngsLD_DIR/ALL_samp_ld_plot_20k.pdf" \
  --ld=r2 \
  --fit_level=3

# Clean temp files
rm "$ANGSD_DIR/ALL.stripped.beagle.gz" "$ANGSD_DIR/ALL.stripped.pos.gz"

echo "LD Decay estimated"

# Visually exploring the LD plots and selecting the distance based on this.
```


#### Calculating LD across pairs of SNPs
Script edited from Danny's.

```
#!/bin/bash
module purge
module load tools
module load parallel/20220422
module load gsl/2.8 # this one is important for running ngsLD


########################
## Directories
########################
# directories
ANGSD_DIR="/home/projects/dp_00007/people/bmen/RoundGoby/steps/ANGSD"
ngsLD_DIR="/home/projects/dp_00007/people/bmen/RoundGoby/steps/ngsLD"

# setting depth limits
minDepth=75
maxDepth=120

## Files
BEAGLE=$ANGSD_DIR/ALL.beagle.gz
MAF=$ANGSD_DIR/ALL.mafs.gz

########################
## Software
########################
ngsLD="/home/projects/dp_00007/apps/ngsLD/ngsLD"
prune_graph="/home/projects/dp_00007/data/BlueBioClimate/Data/Software/prune_graph"

########################
## Stripped BEAGLE and POS files
########################
# Strip header and first three columns from Beagle file
zcat $ANGSD_DIR/ALL.beagle.gz | tail -n +2 | cut -f 4- | gzip > $ngsLD_DIR/ALL_pruned.beagle.gz

# Prepare positions file from MAF file
zcat $ANGSD_DIR/ALL.mafs.gz | tail -n +2 | cut -f 1,2 | sed 's/:/_/g' | gzip > $ngsLD_DIR/ALL_pruned.pos.gz

########################
## Number of individuals and sites
########################
n_inds=$(zcat $ngsLD_DIR/ALL_pruned.beagle.gz | head -n 1 | awk '{print NF/3}')
n_sites=$(zcat $ngsLD_DIR/ALL_pruned.beagle.gz | wc -l)

########################
## Run ngsLD
########################
MAX_DIST=10000
MAX_KB_DIST=$((MAX_DIST/1000))

$ngsLD \
  --geno $ngsLD_DIR/ALL_pruned.beagle.gz \
  --pos $ngsLD_DIR/ALL_pruned.pos.gz \
  --probs \
  --n_ind $n_inds \
  --n_sites $n_sites \
  --max_kb_dist $MAX_KB_DIST \
  --min_maf 0.05 \
  --n_threads 20 \
  --rnd_sample 0.05 \
  --out "$ngsLD_DIR/ALL_pruned.ld"

# Looks like the header does not have r2 so I included it
sed -i '1isnp1\tsnp2\tdist\tD\tDprime\tr2\tX' "$ngsLD_DIR/ALL_pruned.ld"

########################
## Prune linked SNPs
########################
$prune_graph/target/release/prune_graph --header \
  --in "$ngsLD_DIR/ALL_pruned.ld" \
  --weight-field "r2" \
  --weight-filter "dist <= $MAX_DIST && r2 >= 0.2" \
  -n 20 \
  --out "$ngsLD_DIR/ALL_unlinked.pos" \
  --verbose

echo "LD analysis completed."
```

We now generated a list of prunned SNPs which I will be filtering for the beagle file to create a new file for PCAngsd.