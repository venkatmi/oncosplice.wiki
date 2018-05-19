**Running the oncosplice pipeline on the a demo event annotation file**

`python path/oncosplice/scripts/OncoSplice.py --EventAnnotation path/oncosplice/demo/Hs_RNASeq_top_alt_junctions-PSI_EventAnnotation.txt`

**Running the oncosplice pipeline on the a demo event annotation file and with a mutation file for identifying subtypes enriched in known mutations**

`python path/oncosplice/scripts/OncoSplice.py --EventAnnotation path/oncosplice/demo/Hs_RNASeq_top_alt_junctions-PSI_EventAnnotation.txt --Mutationref path/oncosplice/Mutation.txt`

**Classifying a test dataset for subtypes identified in a reference dataset**

**Running Splice enricher to identify correlated splicing events to specific splicing factors based on their gene expression**

`python SpliceEnricher.py --PSI /Volumes/Pass/GeneSplicingCOrrelations/exp.splicing-filtered.txt --geneExp /Volumes/Pass/GeneSplicingCOrrelations/Tophat_Exp.txt --geneList /Volumes/Pass/GeneSplicingCOrrelations/SplicingFactor-Symbol1.txt --o Tophot_0.4_all --rho 0.4`

**Running Bridger to merge results from Clipseq, Homer denovo and known Cisbp results and gene expression to perform logistic regression to identify RBP regulators.**