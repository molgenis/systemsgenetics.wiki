This supplement for eQTLGen cookbook gives instructions for additional analyses which are proposed in the framework of eQTLGen Consortium. It is expanded when new initiatives are agreed.

# 1. Tissue specifity of eQTL effects

This analysis was proposed and is conducted by Holger Kirsten and Markus Scholz from Leipzig LIFE study (Leipzig University).

The purpose of this analysis is to investigate the tissue specificity of the eQTLs identified in eQTLGen consortium and replicate/investigate those in published tissue-specific eQTL datasets, such as GTEx. This will help to investigate the relationship between the expression level of the gene and detected eQTL effects.

To achieve this, we collect the summary information about expression levels of the genes measured by each cohort. In the report are descriptive statistics for each probe in your expression dataset (such as mean, median and standard deviation) and in how many samples the gene was actually detected. Latter is determined with the help of detection P-value determined by "pseudocontrol" probes corresponding to genes not expressed in blood, based on datab from public databases. The summary is collected only for the samples used in the final cis/trans-eQTL analyses. Several files from previous steps are needed for defining this overlap.

The script for extracting the expression information and file with pseudocontrol information is downloadable from here: 

Script: https://www.dropbox.com/s/qbz3n4m9d3ngu0a/script_extract_expression_statistics.R?dl=0

Pseudocontrol file: https://www.dropbox.com/s/ibihiasfnr0swwt/blood_pseudocontrols.txt?dl=0

Needed arguments:

- Raw, un-preprocessed expression matrix, the input of Step 3 in main cookbook (default name ExpressionData.txt.gz and it is by default in the main expression data folder). Please use **unzipped** copy of this file in the command below. We refer to this file as `raw_expression_data`.

- Genotype-expression file used for the cis/trans-eQTL analyses. We refer to this file as `gte_file`. This file was needed in Step 5 of the main cookbook (PC-correction of expression matrix). If you have the same sample IDs in genotype and expression data, you can construct this file by supplying the same IDs twice. Format is explained here: https://github.com/molgenis/systemsgenetics/wiki/File%20descriptions#genotype---phenotype-coupling

- PhenotypeInformation.txt file which is in the harmonized TriTyper folder (output of Step 2). We refer to this file as `PhenotypeInformation`.

- Included expression samples from Step 3A of the main cookbook (default name: includedExpressionSamples.txt). We refer to this file as `IncludedExpressionSamples`.

- Pseudocontrol file which consists negative "pseudocontrol" probes for each Illumina array type. These were collected from GTEx and TiGER databases. File name: blood_pseudocontrols.txt. We refer to this files as `BloodPseudoControlFile` and it is downloadable from here: https://www.dropbox.com/s/ibihiasfnr0swwt/blood_pseudocontrols.txt?dl=0

- Argument defining your cohort name in the format like: Fehrmann/LIFEa1/LIFEb3/ALSPAC/etc. We refer to this argument as `CohortName`.

- Argument defining your Illumina expression platform name in the format: HT12v3, HT12v4, HT12v4_WGDASL, H8v2ConvToHT12. We refer to this argument as `PlatformName`.

- Argument defining the full path to your output directory defined as `outdir`.

### Commands needed to run:

```{shell}
Rscript script_extract_det_P_values.R \ 
{raw_expression_data} \
{gte_file} \
{PhenotypeInformation} \
{includedExpressionSamples} \
{BloodPseudoControlFile} \
{CohortName} \
{PlatformName} \
{outdir} 2>&1 | tee ExpressionStatistics.log
```

This command produces the file in the form: `[CohortName]_[PlatformName]_expression_statistics.txt`
and `ExpressionStatistics.log` into specified output directory. Please upload both files.

After extracting the expression statistics, please upload the files into separate folder (named: expression_statistics) on your cher-ami sharing account.

```
Updated folder structure is:

|--LIFEa1
   |--trans_eQTL_results
      |--trans_eQTL_results_PC_corrected
      |--trans_eQTL_results_PC_uncorrected
   |--PRS_eQTL_results
      |--PRS_eQTL_results_PC_corrected
      |--PRS_eQTL_results_PC_uncorrected
  |--expression_statistics
|--LIFEb3
   |--trans_eQTL_results
      |--trans_eQTL_results_PC_corrected
      |--trans_eQTL_results_PC_uncorrected
   |--PRS_eQTL_results
      |--PRS_eQTL_results_PC_corrected
      |--PRS_eQTL_results_PC_uncorrected
   |--expression_statistics
```

The upload instructions are here: http://wiki.gcc.rug.nl/wiki/DataSharing

If the instructions below do not work for your cluster setup, please consult with the extended manual: https://github.com/molgenis/systemsgenetics/wiki/Using-sharing-server-for-eQTLGen-analyses

```
        ## one possibility is to use lftp, if this is installed in your environment
        ## use these commands to upload/download data from cher-ami server

        # go to the local folder where data is stored:

        cd local/folder/with/your/data/

        # start lftp

        lftp

        # connect with your guest account:

        lftp :~> open -u [your_guest_accountname],none -p 22 sftp://cher-ami.hpc.rug.nl

        # make additional directory for the corresponding dataset e.g:

        lftp :~> mkdir cd LIFEa1
        lftp :~> mkdir LIFEa1/expression_statistics

        # go to the folder where you upload the results. e.g:

        lftp :~> cd LIFEa1/expression_statistics         

        # use put command for uploading the individual files and/or mirror command for uploading whole directories

        lftp :~> put individual_result_file_in_local_server
        lftp :~> mirror -R result_folder_in_local_server

        # exit from the remote server when uploaded all necessary files:

        lftp :~> exit
        
```

Please send additional e-mail to urmo.vosa @ gmail.com when the expression file has finished uploading.
