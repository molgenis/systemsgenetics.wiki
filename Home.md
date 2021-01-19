![UMCG](https://github.com/PatrickDeelen/systemsgenetics/raw/master/umcg.png)  
This Systems Genetics repository contains several of the tools developed by the University Medical Center Groningen at the Genetics Department and the Genomics Coordination Center.

## QTL Mapping

A high speed QTL mapping [tool](https://github.com/molgenis/systemsgenetics/tree/master/eqtl-mapping-pipeline) allowing large scale meta-analysis. We also have an [[Allele Specific Expression]] analysis module.

* Analysis plan eQTL meta analysis: [[eQTL mapping analysis cookbook]]
* Analysis plan eQTL meta analysis: [[meQTL mapping analysis cookbook]]

## Genotype Harmonizer

The [[Genotype Harmonizer]] (GH) is an easy to use command line tool that allows harmonization of genotype data stored using different file formats with different and potentially unknown strands.

Linkage disequilibrium (LD) patterns are used to determine the correct strand GC and AT SNPs and by using the [[Genotype IO]] API we can import and export different file formats.

More info can be found [here](Genotype-Harmonizer)

The GH can be downloaded [here](Genotype-Harmonizer-Download)

## Genotype IO

The [[Genotype IO]] API is a JAVA library that allows accessing genotype data form difference sources in a uniform and fast manner. More information can be found [here](Genotype-IO)

## ASE

The [[ASE]] package is a command line tool to asses allele specific expression in RNA seq data.  More information on ASE can be found [here](Introduction-to-ASE)  and a precompiled tool can be downloaded [here](http://www.molgenis.org/jenkins/job/systemsgenetics/lastStableBuild/nl.systemsgenetics$cellTypeSpecificAlleleSpecificExpression/artifact/nl.systemsgenetics/cellTypeSpecificAlleleSpecificExpression/0.1/cellTypeSpecificAlleleSpecificExpression-0.1-jar-with-dependencies.jar).

## Decon2

Decon2 is a statistical framework for estimating cell counts using molecular profiling such as expression or methylation data from heterogeneous samples (Decon-cell) and consecutive 
deconvolution of expression quantitative trait loci (Decon-eQTL) into each cell subpopulation.  
See [DeconCell](https://github.com/molgenis/systemsgenetics/tree/master/Decon2/DeconCell) and [Decon-eQTL](https://github.com/molgenis/systemsgenetics/tree/master/Decon2/Decon-eQTL) for their documentation.

## GeneNetwork Analysis
The GeneNetwork analysis is a pipeline to predict the gene-pathway scores by using gene expression data. 
More information can be found in the [GeneNetwork analysis](GeneNetwork-Analysis) wiki page.

## PGS-based sample mix-up identification
The PGS-based sample mix-up identification method ([repository](https://github.com/molgenis/pgs_based_sample_mix-up_correction)) 
is a novel tool for identifying sample mix-ups in biobanks. Additional information can be found in the 
[PGS-based sample mix-up identification](PGS-based-mixup-identification).