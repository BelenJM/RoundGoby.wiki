```
angsd \
	-bam {input.bamlist} -ref {input.ref} \
	-P 8 \
	-out {params.outdir}/{wildcards.chr} \
	-GL 1 -doGlf 2 -doMaf 1 -doMajorMinor 1 \
	-doDepth 1 -doCounts 1 -maxDepth 100000 -dumpCounts 1 \
	-doIBS 1 -makematrix 1 -doCov 1 \
	-setMinDepth 83 -setMaxDepth 113 -minInd 0.5 -setMinDepthInd 1 \
	-SNP_pval 1e-6 -minMaf 0.05 \
	-minQ 20 -minMapQ 20 \
	-remove_bads 1 -only_proper_pairs 1 \
	-rmTriallelic 0.05 2> {log}
```