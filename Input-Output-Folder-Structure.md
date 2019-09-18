![File Structure](https://github.com/venkatmi/oncosplice/wiki/images/Filestructure.png)

## Description of the folders and files they contain

**ExpressionInput**: Contains all the input files and folders used for processing by oncosplice to generate ICGS plots and identify subtypes using NMF and SVM
  
  _OncoInputs_: Contains the input files for NMF, SVM and the resulting Correlation Depleted input file  
  
  _NMF_: Contains the NMF initial subtype identification files and associated ordered heatmaps for each round 
  
  _SubtypeAnalyses_: Contains the metadata and annotation input files for the metadata based differential analyses performed to identify the top features(Events) for the SVM classifier  
 
  **ICGS**: Contains the generated heatmaps for each round of splice-ICGS  
  
  **SubtypeAnalyses-Results**: Contains the results of the metadata analyses including the diferential analyses results     
  
  **SVMOutputs**: Contains the results from SVM subtype identification for each round and the combined subtypes of all rounds   

  _MergedResult.txt_ file which contains the sample cluster assignment combined across multiple rounds.

  _MutationEnrichment_: if MutationAnnotation input is provided, contains the enrichment of the mutations for the subtypes identified       
  
  **Results**: Contains the consolidated subtypes visualized in an orderly manner based on the number of samples per subtype. Annotations are provided for the subtypes based on the mutation enrichment if a MutationAnnotation is provided.

  
     