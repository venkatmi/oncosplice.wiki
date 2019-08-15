The OncoSplice unsupervised pipeline components in the source code are detailed below. 

  **Input**: EventAnnotation, rho, strategy, seq, filter, mode, Mutationref

  **EventAnnotation**: Input file

  **rho**: Correlation cutoff for splice-ICGS (default:0.3)

  **strategy**: Consider all samples with overlapping subtypes(conservative) or limit(stringent) (default: stringent)

  **filter**: Remove splicing events with 75% missing values (default:Stringent)

  **mode**: iterative or single run (default:iterative)

  **Mutationref**: Mutation reference file
  
1. OncoSplice Main module:  
   1. CompleteWorkflow()   
      1. Input: EventAnnotation file, iteration  
      2. Output: Depleted PSIfile, Depleted Event Annotation

### Modules called within CompleteWorkflow  
1) Running splice- ICGS  
   1. RNASeq.singleCellRNASeqWorkflow()  
      1. Input: species, platform, PSIfile, expression_threshold, rpkm_threshold, parameters  
      2. Output: List of links to all the output files generated 

2) Running Block Identification  
   1. RNASeq_blockIdentification.correlateClusteredGenesParameters()  
      1. Input: Guidefile (Guide3 splice-ICGS file), rho_cutoff, hits_cutoff, hits_to_report, ReDefinedClusterBlocks,filter  
      2. Output: BlockID File

3) Filtering the PSI File for Guide 3 events  
   1. NMF_Analysis.FilterFile()  
      1. Input: Guide3 file, BlockID File , PSIfile  
      2. Output: NMF Input, Rank

4) Run NMF Analysis  
   1. NMF_Analysis.NMFAnalysis()  
      1. Input: NMF Input, Rank, iteration  
      2. Output: NMF Result, Binarized Output, Metadata, Annotation

5) Filtering the Event Annotation file to Input file events  
   1. FilterEventAnnotation.FilterFile()  
      1. Input: PSIfile, Event Annotation, iteration  
      2. Output: Filtered Event Annotation 

6) Running meta data analyses to find most differentially spliced events  
   1. metaDataAnalysis.importMetaDataDescriptions()  
      1. Input: Annotation  
      2. Output: metadata_filters  
   2. metaDataAnalysis.prepareComparisonData()  
      1. Input: Metadata, metadata_filters,all_groups_db, all_comps_db  
      2. Output: all_groups_db, all_comps_db  
   3. metaDataAnalysis.performDifferentialExpressionAnalysis()  
      1. Input: species, platform, Filtered Event Annotation ,groups_db, comps_db, CovariateQuery, splicingEventType  
      2. Output= rootdir, splicingEventTypes 

7) Find top unique events for each comparison  
   1. CompleteWorkflow.FindTopUniqueEvents()  
      1. Input: Metadata PSI file, PSI comparison name, Metadata Events comparison Directors  
      2. Output: Unique events for the comparison (upd_guides)  

8) Running SVM and refine sample cluster definitions  
   1. ExpandSampleClusters.filterRows()  
      1. Input: PSIfile, PSIfile filtered path, filterDB=upd_guides, logData=False  
      2. Output: NA  
   2. ExpandSampleClusters.header_file()  
      1. Input: PSIfile filtered file(output_file)  
      2. Output= header row(header)  
   3. ExpandSampleClusters.TrainDataGeneration()  
      1. Input: PSI File filtered, BinarizedOutput, name  
      2. Output: Training matrix(train)  
   4. ExpandSampleClusters.Classify()  
      1. Input: header, train, output_file, Sample clusters filtered, Name of clusters selected (name)  
      2. Output: Finalclusters, FinalCentroids  

9)  Deplete the signatures identified  
    1. Correlationdepletion.header_file()  
       1. Input: NMFResult  
       2. Output: header row  
    2. sampleIndexSelection.filterFile()  
       1. Input: PSI File, PSI Filtered path, header  
    3. Correlationdepletion.FindCorrelations()  
       1. Input: NMFResult, output_file  
       2. Output: commonkeys, count  
    4. Correlationdepletion.DepleteSplicingevents()  
       1. InputFile: commonkeys, output_file, count  
       2. Output: Depleted PSI File
