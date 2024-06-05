Downstreamer can be used to to perform key gene prioritization using GWAS summary statistics. We do this using 57 tissue specific co-expression networks derived from the Recount3 data.

# Content  
[1️⃣ Getting started](#1-getting-started)  
[2️⃣ Running PascalX to obtain gene p-values](#2-Running-PascalX-to-obtain-gene-p-values)  
[3️⃣ Key gene enrichment analysis](#3-Key-gene-enrichment-analysis)  
[4️⃣ Most important output files](#4-most-important-output-files)  
[5️⃣ Code availability](#5-Code-availability)


# 1. Getting started
Download tool and reference data here: 

# 2. Running PascalX to obtain gene p-values
Downstreamer needs gene level p-values for the analysis. PascalX can be used to convert the variant level summary statistics of GWAS to gene level summary statistics. 

The instruction to do so are listed here: [PascalX for Downstreamer](https://github.com/molgenis/systemsgenetics/wiki/Dowstreamer-%E2%80%90-PascalX)

Note. in principle Downstreamer can also use gene p-values from another source. This is however not recommend as you would then also need to create a new null distribution for the gene p-values. 

# 3. Tissue enrichments
First we use Downstreamer to determine which tissue express the genes implicated by the GWAS, ie a tissue enrichment. By doing this we make sure that the key genes predictions are driven by relevant co-expression instead of cell tissue specific expression.

# 4. Most important output files
Among the different intermediate files, two files contain the primary output. 

## TraitName_enrichtments.xlsx
This file contains the results of the different enrichment analysis. Each sheet contains the results of single enrichment source. By default we run enrichment on the following types of datasets. But in principle it can be done on any genes times X matrix.

### Gene co-regulation enrichments 
As an input we use a gene by gene matrix to expression the relation between genes. We typically use co-regulation to do this (see introduction above). This means that for each gene we have a metric how it relates to all other genes, there scores are then correlated to the GWAS gene scores. The idea being that genes that are co-regulated with many genes that are picked up by the GWAS are more important to the studied trait. Since this is done in a genome wide manner we can prioritize trans acting genes outside of the GWAS loci.

### Pathway enrichments
The pathways enrichment are performed using the predicted pathways assignments from [1]. Here we test if the predicted gene assignments to a pathway are correlate to GWAS gene signal. 

### Sample & tissue enrichments
The sample enrichment (in the expression tab) indicate the correlation between expression levels of each of the 31,499 samples in our gene-network and the GWAS gene p-values. We found that to top enriched samples are often very relevant for the trait studied trait. 

The GTEx sheet is used to determine the enrichment of primary tissues by correlating the GWAS to the average expression profile of each tissue in GTEx.

## TraitName_cisPrio.xlsx
The co-regulation scores can also be used to prioritize candidate genes within the loci identified by the GWAS. In this file we list all the genes within a window around the independent top variants and we prioritize these variants based on the overall gene prioritization. These prioritization scores do not necessarily have to be very strong since they these genes might only have a small effect on the overall outcome of the traits. We do however suspect that the causal genes within a cis locus will, on average, have higher scores. We are currently investigating this further.

## TraitName_[KeyGene]_Enrichment.xlsx
This file is created using the `PRIO_GENE_ENRICH` mode and contains the enrichment of the Bonferroni significant and FDR 5% significant key genes. The bracketed part of the file name is arbitrary and depends on the name you have used for these predictions in the `--pathwayDatabase` argument. This file can contain multiple sheets, one for each database specified using `--pathwayDatabase2`.

Additionally, there will also be a file with GenePvalues instead of a database name. These are the enrichment when using the PASCAL based gene p-values directly.

# 5. Code availability

https://github.com/molgenis/systemsgenetics/tree/master/Downstreamer

# References
