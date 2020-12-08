# Introduction

To run any analysis, you need to set up the configuration file, `gwastoolkit.conf`. Below I will take you through the setup of the configuration file and break it down for you.

We do have some assumptions:

* `GWASToolKit` works on a `Simple Linux Utility for Resource Management (SLURM)` system which is `CentOS7+` based.
* You should have installed [QCTOOL v1.5](https://www.well.ox.ac.uk/~gav/qctool/index.html); currently `QCTOOL` is on v2, older versions can be found on the [BitBucket](https://bitbucket.org/gavinband/qctool/downloads/?tab=branches).
* You should have installed [SNPTEST v2.5.4beta3+](https://www.well.ox.ac.uk/~gav/snptest/#frequentist_tests).
* You should have installed [PLINK v1.9](https://www.cog-genomics.org/plink2/).
* You should have [LocusZoom v1.3 stand-alone](https://genome.sph.umich.edu/wiki/LocusZoom_Standalone) installed. 

# Configuration file

In the top part you set up some general things, which should never change between analyses.

You can use the `#`-sign to comment out lines in the configuration file, these will not be read by the `bash`-based scripts.

## Software
You will need to set the directory where you installed all your software, for instance:
`SOFTWARE="/hpc/local/CentOS7/dhl_ec/software"`.

You should indicate where you cloned this repository, for instance:
``

You should indicate where you have the software described above installed, for instance:
```
SNPTEST="${SOFTWARE}/snptest_v2.5.4-beta3_linux_x86_64_static/snptest_v2.5.4-beta3"
PLINK2="${SOFTWARE}/plink_v1.9"
LOCUSZOOM13="/hpc/local/CentOS7/dhl_ec/software/locuszoom_1.3/bin/locuszoom"
```

## Memory & Time
Since we are using the `SLURM` system we need to provide memory and time settings for various steps in the process. For instance, for a GWAS we split the analyses per chromosome, which works for us with n = 2,000 samples. You will probably have to edit this, if your sample is larger. In our case the time and memory for the analysis of one chromosome is as follows:
```
QMEMGWAS="8G" # '8Gb' for GWAS
QTIMEGWAS="12:00:00" # 12 hours for GWAS
```
I have provided these memory and timing settings for all steps, you probably don't have to change these.

## Notifications
You can be notified when (sub)-analytical steps are beginning or ending, or worse, are aborted. You can set this as follows:
```
# REQUIRED: mailing settings
# you're e-mail address; you'll get an email when the job has ended or when it was aborted
# 'BEGIN' Mail is sent at the beginning of the job;
# 'END' Mail is sent at the end of the job;
# 'FAIL' Mail is sent when the job fails.
# 'REQUEUE' Mail is sent when the job is re-queued;
# 'ALL' Mail sent for all the above.
YOUREMAIL="s.w.vanderlaan-2@umcutrecht.nl"
MAILSETTINGS="FAIL"
```

The top part of your configuration file should look like the one below.

```
### CONFIGURATION FILE FOR GWASTOOLKIT ###
# Precede your comments with a #-sign.
#
# Set the directory variables, the order doesn't matter.
# Don't end the directory variables with '/' (forward-slash)!

# REQUIRED: Path_to where the software resides on the server.
SOFTWARE="/hpc/local/CentOS7/dhl_ec/software"

# REQUIRED: Path_to where GWASToolKit resides on the server.
GWASTOOLKITDIR="${SOFTWARE}/GWASToolKit"

# REQUIRED: Path_to support programs on the server
# SNPTEST="${SOFTWARE}/snptest_v2.5.2_CentOS6.5_x86_64_static/snptest_v2.5.2"
SNPTEST="${SOFTWARE}/snptest_v2.5.4-beta3_linux_x86_64_static/snptest_v2.5.4-beta3"
PLINK2="${SOFTWARE}/plink_v1.9"
LOCUSZOOM13="/hpc/local/CentOS7/dhl_ec/software/locuszoom_1.3/bin/locuszoom"

# REQUIRED: qsub settings -- these should work universally
# FOR GWAS
QMEMGWAS="8G" # '8Gb' for GWAS
QTIMEGWAS="12:00:00" # 12 hours for GWAS
QMEMGWASCLUMP="164G" # 16Gb needed for clumping
QTIMEGWASCLUMP="12:00:00" # 12 hours for clumping
QMEMGWASPLOT="8G" # 8Gb for snptest plotter
QTIMEGWASPLOT="12:00:00" # 12 hours for plotter
QMEMGWASPLOTQC="8G" # 8gb for plotter qc
QTIMEGWASPLOTQC="12:00:00" # 12 hours for plotter qc
QMEMGWASLZOOM="4G" # 4Gb needed for locuszoom
QTIMEGWASLZOOM="01:00:00" # 1 hour for locuszoom
QMEMGWASCLEANER="4G" # 4Gb needed for cleaner
QTIMEGWASCLEANER="01:00:00" # 1 hour to clean
QMEMVAR="8G" # 8Gb for variants
QTIMEVAR="00:15:00" # 15mins for variants
QMEMVARCLEANER="4G" # 4Gb needed for cleaner
QTIMEVARCLEANER="01:00:00" # 1hours to clean

# FOR VARIANT
QMEMVAR="8G" # 8Gb for variants
QTIMEVAR="00:15:00" # 15mins for variants
QMEMVARCLEANER="4G" # 4Gb needed for cleaner
QTIMEVARCLEANER="01:00:00" # 1hours to clean

# FOR REGION
QMEMREG="8G" # 8Gb for regions
QTIMEREG="00:30:00" # 30mins for regions
QMEMREGCLEANER="4G" # 4Gb needed for cleaner
QTIMEREGCLEANER="01:00:00" # 1hours to clean

# FOR GENE
QMEMGENE="8G" # 8Gb for genes
QTIMEGENE="00:30:00" # 30 minutes for genes
QMEMGENEQC="4G" # 4 Gb for snptest qc
QTIMEGENEQC="00:30:00" # 30 minutes for snptest qc
QMEMGENELZOOM="4G" # 4Gb for locuszoom
QTIMEGENELZOOM="00:15:00" #15mins for locuszoom
QMEMGENECLEANER="4G" # 4Gb needed for cleaner
QTIMEGENECLEANER="01:00:00" # 1hours to clean

# REQUIRED: mailing settings
# you're e-mail address; you'll get an email when the job has ended or when it was aborted
# 'BEGIN' Mail is sent at the beginning of the job;
# 'END' Mail is sent at the end of the job;
# 'FAIL' Mail is sent when the job fails.
# 'REQUEUE' Mail is sent when the job is re-queued;
# 'ALL' Mail sent for all the above.
YOUREMAIL="s.w.vanderlaan-2@umcutrecht.nl"
MAILSETTINGS="FAIL"
```

## Analysis settings

### Folder structure
You have probably organized your work in folders, here you can set these. You should set a `PROJECTDIR` and provide a `PROJECTNAME`. 

These two variables are used to create new folders in the `PROJECTDIR` and to name files, error-logs, and script-names. You should also add an additional name to indicate the study-name: `STUDY_TYPE`; in our case we have prepared 7 datasets for local analyses. This name will also be used to name files.

You can add this to the configuration file:
```
# ANALYSIS SETTINGS
# REQUIRED: Path_to where the main analysis directory resides.
PROJECTDIR="/hpc/dhl_ec/svanderlaan/projects/SOMEDIR"

# REQUIRED: Name of the project.
PROJECTNAME="SOME_FANCY_PROJECTNAME"

# You can choose one of these options [AEGS/AAAGS/CTMM/UCORBIO/MYOMARKER/HELPFULL/RIVM].
STUDY_TYPE="AEGS"
```


### Analysis specifics
There are some settings that try depending on the type of analysis you will run. You can set them in the next section.

#### Analysis types
You can run 4 types of analyses:

* Genome-wide association studies (GWAS)
* Per-variant analyses, based on a list of variants
* Per-gene analyses, based on  a list of genes.
* Regional analyses, indicated by chromosomal start and end.

You can indicate this by the following code:
```
# REQUIRED: Analysis settings.
# You can choose one of these options [GWAS/VARIANT/REGION/GENES].
ANALYSIS_TYPE="VARIANT"
```

#### Genetic data

You should set the location of the genetic data including the first part of the file name up to the chromosome number, _e.g._ the location could be `/hpc/dhl_ec/data/_ae_originals/AEGS_COMBINED_EAGLE2_1000Gp3v5HRCr11`, and the filename of chromosome 22 could be `aegs.qc.1kgp3hrcr11.chr22.vcf.gz`, which you would indicate as `/hpc/dhl_ec/data/_ae_originals/AEGS_COMBINED_EAGLE2_1000Gp3v5HRCr11/aegs.qc.1kgp3hrcr11.chr`.

```
# SPECIFIC DATA SETTINGS
#
# REQUIRED: location of [imputed] data to use
#
# ### AEGS, 1000G phase 3 and HRC r1.1 combined (Michigan Imputation Server) - vcf.gz files
IMPUTEDDATA="/hpc/dhl_ec/data/_ae_originals/AEGS_COMBINED_EAGLE2_1000Gp3v5HRCr11/aegs.qc.1kgp3hrcr11.chr"
IMPUTEDDATA_CHRX="/hpc/dhl_ec/data/_ae_originals/AEGS_COMBINED_EAGLE2_1000Gp3v5HRCr11/_chr23_1kg_gonl5/aegs.1kgp3gonl5.chr"
```

You can provide the location of the `sample`-file in a similar fashion. I have made it a habit to put the sample file in the `PROJECTDIR`, because it is project-specific. As an example I give an example `sample`-file at the same location as the genetic data.

```
# REQUIRED: location of sample file.
#
# ### AEGS
SAMPLE_FILE="/hpc/dhl_ec/data/_ae_originals/AEGS_COMBINED_EAGLE2_1000Gp3v5HRCr11_pheno/20200419.QC.AEGS123.sample"
SAMPLE_FILE_CHRX="/hpc/dhl_ec/data/_ae_originals/AEGS_COMBINED_EAGLE2_1000Gp3v5HRCr11_pheno/20200419.QC.AEGS123.chrX.sample"
```

> Note, that we handle the X-chromosome a bit differently. The reason is very pragmatic: we have used a different reference for imputation of chromosome X and thus the number of samples and data are slightly different. In the near future this will change.


#### File extension
Now that `GWASToolKit` knows where the genetic data is, it also needs to know the file-extension. You can set this depending on what you have:

```
# REQUIRED
# Indicate the file extension used for the genetic data [bgen, gen, gen.gz, vcf, vcf.gz]
GENETICEXTENSION="vcf.gz"
```

#### Phenotypes and covariates

You can provide any number of phenotypes and covariates, `GWASToolKit` will run each phenotype separately and store the results within the `PROJECTDIR` in separate folders. Since the covariates and phenotypes are 

```
# REQUIRED: give a list of covariates in a file
# Example covariate-list format:
# COHORT Age sex PC1_2013 PC2_2013 PC3_2013 PC4_2013 PC5_2013 PC6_2013 PC7_2013 PC8_2013 PC9_2013 PC10_2013
COVARIATE_FILE="${PROJECTDIR}/covariates.txt"

# REQUIRED: give a list of phenotypes to be analyzed
PHENOTYPE_FILE="${PROJECTDIR}/phenotypes.txt"
```

#### Making exclusions
You can set the exclusion criteria now using a flag in SNPTEST 2.5.4beta3 `-[in/ex]clude_samples_where`. We will also indicate this selection in the output filenames using the `EXCLUSION` variable.

```
### DEFAULT
EXCLUSION_CRITERIA="-exclude_samples_where \"SELECTION\"==\"not_selected\" "

# ### AEGS specific exclusion lists
EXCLUSION="EXCL_DEFAULT"
```

#### Variant, gene, and regional lists

Depending on the type of analysis you chose, for you need to provide a list of variants or genes, or indicate a region of interest.

You can do this here.

##### Variant lists

A variant list is given by a variant-identifier, and chromosome-base-pair positions, without headers. `GWASToolKit` will use the `chr:bp` to extract the relevant variants from the genetic data for analysis.

```
# REQUIRED: ANALYSIS SPECIFIC ARGUMENTS
# For per-variant analysis
# EXAMPLE FORMAT
# rs1234 1 12345567
# rs5678 2 12345567
# rs4321 14 12345567
# rs9876 20 12345567
VARIANTLIST="${PROJECTDIR}/variantlist.txt"
```

##### Regions of interest
A regional analysis can currently only be done for one specific region. In a newer version you can provide a list of regions. 

```
# REQUIRED: For regional analysis -- handle this via a file! NEW VERSION
CHR="1" # e.g. 1
REGION_START="154376264" # e.g. 154376264
REGION_END="154476264" # e.g. 154476264
```

##### Gene lists

This is a simple list of genes, but they should exist in the reference (see below), given by the variable `HG19_GENES="${GWASTOOLKITDIR}/RESOURCES/glist-hg19.gz"`.

```
# REQUIRED: For per-gene analysis
GENES_FILE="${PROJECTDIR}/genelist.txt"
```


#### LocusZoom
`GWASToolKit` will automagically make fancy regional association plots, a.k.a. [LocusZoom-plots](http://locuszoom.org).

```
# REQUIRED: For GWAS/REGION/GENE analysis
RANGE="500000" # 500000=500kb, needed for GWAS (LocusZoom plots); and GENE analyses (analysis and LocusZoom plots)
```


#### Statistical methods

You can indicate whether the phenotype is standardised or not.

```
# REQUIRED: For GWAS, GENE, REGIONAL, and VARIANT analyses -- options: [STANDARDIZE/RAW]
STANDARDIZE="RAW"
```

You can also use a couple of the model options that `SNPTEST` provides. 

```
# REQUIRED: You can choose one of these method options [expected/score/newml] -- expected is likely best;
# refer to SNPTEST documentation and more method options.
# If you choose `-method newml`, you must supply the baseline-phenotype to which the other
# discrete phenotypes are compared.
METHOD="expected"
BASELINEPHENOTYPE="control"
```

Lastly, you can condition on a (list of) variant(s). 

```
# REQUIRED: You can indicate to condition on a (list of) variant(s) [NORMAL/CONDITION]; refer to SNPTEST documentation.
CONDITION="NORMAL"
# CONDITIONLIST="${PROJECTDIR}/conditionvariants.rs2521501.txt"
CONDITIONLIST="${PROJECTDIR}/conditionvariants.rs17514846.txt"
```

#### Clumping

For a GWAS results will be clumped using PLINK, you can set some settings here to this end.

```
# REQUIRED: For GWAS -- make PLINK/this work with VCF files NEW VERSION
CLUMP_P2="1"
CLUMP_P1="0.000005" # should be of the form 0.005 rather than 5e-3
CLUMP_R2="0.2"
CLUMP_KB="500"
CLUMP_FIELD="P"
```


## Filtering results
We analyse all the data available, regardless of imputation quality and allele frequencies. In this section you can filter the results using 4 criteria.

* _INFO_: INFO-score, the imputation quality calculated by `SNP-TEST`.
* _MAC_: minor allele counts.
* _CAF_: coded allele frequency, note that `SNPTEST` uses the B-allele as the 'effect' allele, and the B-allele is the coded allele in `IMPUTE2` based `Oxford`-style formatted genetic data.
* _INFO_: effect size and standard errors, _e.g._ these are set by default at 100 but should be edited based on the phenotype you study.


```
# REQUIRED: Filter settings -- specifically, GWAS, GENE and REGIONAL analyses
INFO="0.3"
MAC="6"
CAF="0.005"
BETA_SE="100"
```

## Other things

There are some other variables that need to be set. In future versions these settings will probably be solved otherwise.

```
### SYSTEM REQUIRED | NEVER CHANGE
OUTPUT_DIR=${PROJECT}/snptest_results # review use of this considering the updates to scripts NEW VERSION
VARIANTID="2" # this can handle by parseTable! NEW VERSION
PVALUE="17" # this can handle by parseTable! NEW VERSION
RANGELZ=$(expr "$RANGE" / 1000) # move this to the locuszoom-script! NEW VERSION
```

## References

For the clumping, and per-gene analyses, we make use of references. You can indicate them here, we have several options available. You can create your own version of these references using the `resource.creator.sh` script.

You only need to do this once - obviously.


```
# REQUIRED: References -- these will be created upon installation
# You can choose one of these options [1kGp3v5GoNL5/1kGp1v3/GoNL4].
REFERENCE="1kGp3v5GoNL5"
REFERENCEDATA="${GWASTOOLKITDIR}/RESOURCES/1000Gp3v5_EUR/1000Gp3v5.20130502.EUR"
# You can choose one of these:
# - refSeq based: refseq_GRCh37_hg19_Feb2009.txt.gz
# - GENCODE based: gencode_v19_GRCh37_hg19_Feb2009.txt.gz
# - PLINK-style gene list: glist-hg19.gz
HG19_GENES="${GWASTOOLKITDIR}/RESOURCES/glist-hg19.gz"
```

# Epilogue
That's it, you have made your first `GWASToolKit.conf` file. As you will notice, you can probably copy paste 95% from the example given in [here](https://github.com/swvanderlaan/GWASToolKit/blob/master/gwastoolkit.conf).