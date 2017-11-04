



Function calls for the workflow

Main function: CompleteWorkflow()
Input: PsiFile, EventAnnotation file, iteration
Output: Depleted PsiFile, Depleted Event Annotation

Modules called within CompleteWorkflow
1)	Running splice- ICGS
	RNASeq.singleCellRNASeqWorkflow()
                Input: species, platform, PsiFile, expression_threshold, rpkm_threshold, parameters
		Output: List of links to all the output files generated 
2)	Running Block Identification
        RNASeq_blockIdentification.correlateClusteredGenesParameters()
                Input: Guidefile (Guide3 splice-ICGS file), rho_cutoff, hits_cutoff, hits_to_report, ReDefinedClusterBlocks 
                , filter
                Output: BlockID File
3)	Filtering the Psi File for Guide 3 events
NMF_Analysis.FilterFile()
Input: Guide3 file, BlockID File , PsiFile
Output: NMF Input, Rank
4)	Run NMF Analysis
                    	NMF_Analysis.NMFAnalysis()
 	       	Input: NMF Input, Rank, iteration
Output: NMF Result, Binarized Output, Metadata, Annotation
5)	Filtering the Event Annotation file to Input file events
FilterEventAnnotation.FilterFile()
Input: PsiFile, Event Annotation, iteration
Output: Filtered Event Annotation 
6)	Running meta data analyses to find most differentially spliced events
            		metaDataAnalysis.importMetaDataDescriptions()
	Input: Annotation 
	Output: metadata_filters
metaDataAnalysis.prepareComparisonData()
Input: Metadata, metadata_filters,all_groups_db, all_comps_db
Output: all_groups_db, all_comps_db
metaDataAnalysis.performDifferentialExpressionAnalysis()
Input: species, platform, Filtered Event Annotation ,groups_db, comps_db, CovariateQuery, splicingEventTypes 
Output= rootdir, splicingEventTypes 
7)	Find top unique events for each comparison
                           CompleteWorkflow.FindTopUniqueEvents()
Input: Metadata PSI file, PSI comparison name, Metadata Events comparison Directory
Output: Unique events for the comparison (upd_guides)
8)	Running SVM and refine sample cluster definitions
ExpandSampleClusters.filterRows()
Input: PsiFile, PsiFile filtered path, filterDB=upd_guides, logData=False
Output: NA
            		ExpandSampleClusters.header_file()
		Input: PsiFile filtered file(output_file)
		Output= header row(header)
	ExpandSampleClusters.TrainDataGeneration()
	Input: Psi File filtered, BinarizedOutput, name
	Output: Training matrix(train)
	ExpandSampleClusters.Classify()
Input: header, train, output_file, Sample clusters filtered, Name of clusters selected (name)
	Output: Finalclusters, FinalCentroids
9)	Deplete the signatures identified
            		Correlationdepletion.header_file()
		Input: NMFResult
		Output: header row
sampleIndexSelection.filterFile()
Input: Psi File, Psi Filtered path, header
 		Correlationdepletion.FindCorrelations()
		Input: NMFResult, output_file
		Output: commonkeys, count
Correlationdepletion.DepleteSplicingevents()
InputFile: commonkeys, output_file, count
Output: Depleted Psi File
