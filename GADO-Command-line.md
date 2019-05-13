The command line version of GADO can be used to prioritize genes based on the HPO terms of a patient. It yields the same results as our online version available at: http://genenetwork.nl/gado

When using our method please cite: https://www.biorxiv.org/content/10.1101/375766v4

# Downloads

## GADO Command line

## Datasets

### Predicted associations appended with known disease-gene associations
This dataset is recommended for most uses

[hpo_predictions_sigOnly_spiked_01_02_2018](https://ndownloader.figshare.com/files/15135821)

### Predicted associations only


# Workflow

## Input data

The input file with HPO terms per case is tab separated. The first column is the sample ID and the subsequent columns contain the HPO terms per case. The number of columns can be different per case if the number of supplied HPO terms is different. 

## Process input HPO terms

First the HPO terms per case are checked. For terms for which the GeneNetwork predictions are not reliable alternative parent terms are suggested. For details of this process please see: https://www.biorxiv.org/content/10.1101/375766v4

This step will create a file with 6 columns:

| Column                      | Description |
|-----------------------------|-------------|
| Sample                      | The case ID, if there are multiple HPO terms they are now distributed over multiple lines
| SelectedHpo                 | The HPO term to be used in the prioritization |
| SelectedHpoDescription      | Description of the HPO term | 
| OriginalHpo                 | If an alternative HPO term was selected, then here the original term is listed |
| OriginalHpoDescription      | Description of the original HPO term | 
| ExcludeFromPrioritisation   | This column is by default empty. It can be manually set to non empty to ignore a term. |

## Prioritize genes

The prioritization step uses the output file of the process HPO terms step. It will rank all genes in GeneNetwork using the selected HPO terms based on the prioritization Z-scores of these HPO terms. 



## Output file

# Command line arguments overview

#Source code