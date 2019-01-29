![Splice-ICGS](images/SpliceICGS.png)

A novel approach to identify sample subtypes based on splicing data. Using known and novel machine learning techniques, the pipeline identifies distinct sample subtypes using the splicing PSI values. The three techniques used are:  

**Splice-ICGS**: Identify splicing events (features) that represent dynamic splicing patterns.  

**Sparse-NMF**: Using  Sparse Non-Negative Matrix Factorization to identify discrete and overlapping sample clusters associated with distinct splicing patterns.  

**Linear SVM**: To refine splicing patient subtype associations in the query and other test datasets. 

Brief Description of the technique:

To identify known and novel subtypes in splicing datasets, we develop an automated workflow that handles the various complexities presented (eg: high dimensionality, missing values and confounding signatures). The pipeline consists of four major sections: feature selection (splice-ICGS), feature reduction and subtype identification (NMF), subtype refinement (SVM) and confounding signature depletion (correlation). 

For feature selection, we use an enhanced version of ICGS (previously published novel technique that successfully identifies rare and transitional states in single cell RNA-Seq datasets by finding the most correlated and cohesive genes clusters). In splice-ICGS, to address the missing values present and avoid imputation, the pairwise correlations are restricted to only samples with values for both the samples, thereby providing a restrictive correlation value. Thus, splice-ICGS identifies the most correlated splicing clusters in the dataset that are representative of the subtypes present in the data.  

To identify the sample clusters from these filtered set of splicing events, the dataset is further reduced using NMF based techniques. To perform NMF analyses, the user usually needs to provide the number of ranks (features) to be reduced to. We use the results from splice-ICGS to calculate this rank. Splice-ICGS uses HOPACH clustering to perform clustering on the features (splicing events), however its been noticed that the clusters that are highly correlated to each other visually are subdivided sometimes to multiple clusters, thus to improve the cluster detection, we correlate all the splicing events and cluster highly correlated HOPACH subclusters into single clusters. This resultant clusters are used by NMF to estimate the ranks. If the number of clusters=2, then NMF rank=2 (implies a confounding signature) and if number of clusters >2, rank=30 (NMF default) else, if the number of cluster2=1, Kmeans clustering is used to identify two clusters. Upon running NMF, we obtain the reduced basis matrix whose dimensions are n x k, where n is the number of samples and k is the number of ranks (features) provided. To identify sample clusters, we binarize this resultant basis matrix. For each feature, we assign 1s to the samples values > mean+2std. The samples with 1s are considered as representors of each feature of k.   

To find valid and cohesive samples clusters, we identify the differential spliced events for the representors of the features and prune out features that do not have atleast 100 differential splicing events (feature can be considered an artifact of NMF). Using these differential splicing events calculated for all the remaining features, a centroid is calculated for each remaining feature by taking the average of the specific representors of the feature. These centroids and the differentially splicing events are used as training data for an one vs rest Linear SVM classifier which then is applied to the entire dataset to re-classify samples for each feature. Thus, we obtain highly interrelated sample clusters that have double validations (SVM and NMF).   

To remove these signatures from the data, we use the actual values from the NMF w matrix for the selected features with valid sample clusters and remove the splicing events correlated to the values of the features. This step helps in removing the major confounding signatures that are present in large datasets and identify rare populations in the later iterations. 

The last step of the pipeline, is to remove these identified signatures from the data and iterate through the workflow till the number of clusters is 1 or 0. At this step, Kmeans clustering is performed with rank=2 to identify two clusters. Further differential analyses are performed to validate these clusters.


