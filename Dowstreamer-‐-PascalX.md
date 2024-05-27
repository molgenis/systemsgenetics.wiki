In order to run Downstreamer the GWAS summary statistics need to be converted to gene p-values using PascalX. 

# Using PascalX to prepare a GWAS for Downstreamer

@Carlos can you please put the command and links to scripts here

You can now continue with the [Downstreamer manual](https://github.com/molgenis/systemsgenetics/wiki/Downstreamer)

# Downstreamer reference data
Additionally Downstreamer needs to know how gene p-values can be correlated by chance. This happens if genes are in close proximity and share variant within the PascalX window or if there is LD between the variants of the 2 genes. Therefor we created a GWAS summary statistics to empirically determine this. These can be downloaded here #TODO

Because this data needs to be using the same PascalX settings as used for the GWAS, it needs to be regenerated if other settings are needed. This can be done using the steps below.

## creating a custom reference set

@Carlos can you also include these command and scripts