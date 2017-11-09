![workflow](images/workflow.png)

A pipeline to identify splicing dysregulation using RNA-Seq data. The pipeline consists of four major aspects:
1) **MultiPath-PSI**: A novel splicing detection algorithm that outperforms all other tested approaches.
2) **splice-ICGS**: A novel and accurate unsupervised splicing-subtype detection algorithm.
3) **Bridger**: Integrated de novo splicing subtypes with variant and fusion detected subtypes (GATK, FusionCatcher, STAR).
4) **RBP-Finder**: Identification of high probability splicing regulators through integrated motif, CLIP-Seq and gene expression analyses. 