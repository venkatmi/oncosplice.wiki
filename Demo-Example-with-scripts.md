**Running the oncosplice pipeline on the a demo event annotation file**

`python path/oncosplice/scripts/OncoSplice.py --EventAnnotation fullpath*/oncosplice/demo/Hs_RNASeq_top_alt_junctions-PSI_EventAnnotation.txt`

*fullpath: please provide the full path for the filename to avoid errors  


**Expected Outputs from Oncosplice**  

Round1 splice-ICGS Guide1 results  
![Round1-Guide1.png](https://github.com/venkatmi/oncosplice/wiki/images/round1-Guide1.png)  

Round1 splice-ICGS Guide2 results  
![Round1-Guide2.png](https://github.com/venkatmi/oncosplice/wiki/images/round2-Guide2.png)  

Round1 splice-ICGS Guide3 results  
![Round1-Guide3.png](https://github.com/venkatmi/oncosplice/wiki/images/round3-Guide3.png)  

Round1 NMF subtype identification (subtypes ordered in increasing order of the number of samples per subtype)  
![Initial NMF.png](https://github.com/venkatmi/oncosplice/wiki/images/round1-initialNMF.png)  

Round1 SVM subtype identification (subtypes ordered in increasing order of the number of samples per subtype)
  ![Round1-SVM.png](https://github.com/venkatmi/oncosplice/wiki/images/round1-SVM.png)  

**Running the oncosplice pipeline on the a demo event annotation file and with a mutation file for identifying subtypes enriched in known mutations**

`python path/oncosplice/scripts/OncoSplice.py --EventAnnotation path/oncosplice/demo/Hs_RNASeq_top_alt_junctions-PSI_EventAnnotation.txt --Mutationref path/oncosplice/Mutation.txt`  

Consolidated Oncosplice subtype identification with annotations of enriched mutations  

subtypes ordered in increasing order of the number of samples per subtype  
![Consolidated Increasing.png](https://github.com/venkatmi/oncosplice/wiki/images/Consolidated-Increasing.png)

subtypes ordered in Decreasing order of the number of samples per subtype
![Consolidated Decreasing.png](https://github.com/venkatmi/oncosplice/wiki/images/Consolidated-Decreasing.png)

**Running Splice enricher to identify correlated splicing events to specific splicing factors based on their gene expression**

`python SpliceEnricher.py --PSI path/oncosplice/demo/Hs_RNASeq_top_alt_junctions-PSI_EventAnnotation.txt  --geneExp path/oncosplice/demo/GeneExpressionexample.txt  --geneList path/oncosplice/demo/SFlistexample.txt --o Tophot_0.4_all --rho 0.4`

**Running Bridger to merge results from Clipseq, Homer denovo and known Cisbp results and gene expression to perform logistic regression to identify RBP regulators.**

`python path/oncosplice/scripts/Bridger.py --motifAnalysisdir path/oncosplice/demo/Exons_MotifAnalyses --GEadjpdir path/oncosplice/demo/GE_differential --SFlist path/oncosplice/demo/SplicingFactor.txt`