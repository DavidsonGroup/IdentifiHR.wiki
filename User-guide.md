# How to predict HR status in HGSC quickly:
IdentifiHR can predict HR status in a single HGSC sample or across many samples. It requires only a matrix or data frame of raw gene expression counts, collected through bulk or pseudobulked single-cell RNA sequencing, with samples given as columns and genes given by rows (in rownames). To use the trained IdentifiHR model, counts must first be transformed and scaled by "processcounts()", after which "predictHr()" can be used to predict the discrete HR status, being HR deficient ("HRD") or proficient ("HRP"), in addition to the probability that a sample is HRD. 

### Load example data: 

To load an example data frame of raw gene expression counts, please use the following R code:

```
data(rawCounts)
```

### Process counts and predict HR status:

For basic IdentifiHR HR status prediction, please use the following code in R:

```
processedCounts <- processCounts(y = rawCounts, geneIds = "ENSEMBL")
predictions <- predictHr(processedCounts)
```
# Detailed user guide:

### Load example data: 

To see what your input matrix or data frame should look like, and to test  package functions, we have included an example dataset, containing 10 HGSC samples.
To load this example data frame of raw gene expression counts, please use the following R code:

```
data(rawCounts)
```

### Processing raw gene expression counts
Raw gene expression counts must be processed using the "processCounts()" function. 

IdentifiHR requires raw, integer counts as input (y = rawCounts), and HR status prediction should not be performed if the input data has been transformed or scaled in any way. Genes can be annotated using ensembl identifiers (geneIds = "ENSEMBL"), hgnc symbols (geneIds = "HGNC") or entrez identifiers ("geneIds = "ENTREZ"), though ensembl identifiers are preferred. 

IdentifiHR uses the expression of 2604 genes for normalisation, and further, uses only 209 of these genes when predicting HR status in HGSC.  The "processCounts()" function will first subset the input data down to just the genes required for normalisation and model predictions. These genes will then be transformed into log2 counts-per-million (cpm) values to account for differences in library size between the input data and the data used to train the model. The transformed counts are then scaled into z scores using the mean expression and standard deviation of expression for the required genes, derived from the training cohort. This is why processing must be performed using this function, as a z score calculated across the input data will not yield the same values required for model predictions. 

Please use the following code as an example for **how to process raw counts:**

```
processedCounts <- processCounts(y = rawCounts, geneIds = "ENSEMBL")
```
### Investigating missing genes in the input data

All genes are needed to ensure optimal model accuracy, however, if a sample is "missing" some of the required genes, the processCounts() will produce warning messages detailing the percentage of missing genes and the ensembl identifier of the missing genes. The function will have set the counts of these missing genes to zero, and proceeded to transform and scale them, in preparation for HR status prediction. This means that regardless of missingness in the input, HR status can still be predicted for a sample. However, we recommended that any missing genes be investigated, to determine their use and contribution to IdentifiHR. The missing genes will either only be used for normalisation or will be used for both normalisation and model predictions, though in either instance, will impact the accuracy of IdentifiHR.

The package includes functions to allow this missingness to be investigated, including "interrogateMissingness()" and "plotMissingness()". The "interrogateMissingness()" function requires the input matrix or data frame of raw gene expression counts (y = rawCounts) and will produce a data frame detailing all genes required by the model and their associated beta coefficient (or weight towards prediction), in addition to whether the gene was "missing" or "present" from the input data. The "plotMissingness()" function will allow you to visualise the beta coefficients of genes weighted toward predictions, colouring those that are missing in red. 

**It is up to the user to decide whether to use the model's predictions regardless of missingness, though we do advise that caution be applied to any conclusions drawn, particularly if the missing gene/s are weighted toward model prediction.**

We can appreciate the output of these functions by removing a model gene (for example, ENSG00000160959) from our example counts matrix.

Any missing genes should be investigated using the following R code:

```
rawCountsMissing <- rawCounts[rownames(rawCounts) != "ENSG00000160959", ]
missingGenes <- interrogateMissingness(y = rawCountsMissing, geneIds = "ENSEMBL")
plotMissingness(missingGenes)
```

### Predicting HR status using IdentifiHR
The output of the "processCounts()" function, being transformed and scaled gene abundances is required to predict HR status in HGSC samples using the "predictHr()" function. The raw gene expression count matrix should not be used directly, and counts should not have been processed using any other means. The "predictHr()" function will output a data frame with columns detailing the sample identifier included in the input data, a sample's discrete HR status, being HR deficient ("HRD") or proficient ("HRP"), in addition to the probability that a sample is HRD.

To predict the HR status of a HGSC sample, please use the following R code:

```
predictions <- predictHr(processedCounts)
```

### Comparing the probability of the input sample/s being HRD to another cohort

The Cancer Genome Atlas (TCGA) cohort of n = 361 HGSCs was used to train and test the IdentifiHR model. In our [manuscript](https://www.biorxiv.org/content/10.1101/2024.08.15.608185v1), we explore the distribution of the probabilities predicted for samples in the TCGA testing cohort against the genomic HRD score assigned to that sample. We observe a strong positive correlation between these variables. To visualise the probabilities predicted for input samples, against those of the TCGA testing cohort, please use the "plotProb()" function. 

The following R code will support this visualisation:

```
plotProb(predictions)
```