# Master Version Log for EpiDB Pipeline

For each required component in the EpiDB pipelines, specify the version of each software component, including a link to the source or binary used to obtain it. This list should be kept up to date, as it will become the basis for a Docker container used to support EpiDB.

## tophat2
* TopHat v2.0.9
* https://ccb.jhu.edu/software/tophat/downloads/tophat-2.0.9.Linux_x86_64.tar.gz

## bowtie
* Bowtie 2.2.3
* http://sourceforge.net/projects/bowtie-bio/files/bowtie2/2.2.3/bowtie2-2.2.3-source.zip

## fastqc
* FastQC v0.10.1
* http://www.bioinformatics.babraham.ac.uk/projects/fastqc/fastqc_v0.10.1.zip

## samtools
* Version: 0.1.19-44428cd

## tabix
* Version: 0.2.5 (r1005)

## java
* java 1.7

`java -version
java version "1.7.0_71"
Java(TM) SE Runtime Environment (build 1.7.0_71-b14)
Java HotSpot(TM) 64-Bit Server VM (build 24.71-b01, mixed mode)`

## gatk
* GATK3.4
* Have to accept license agreement so no open access link
* https://www.broadinstitute.org/gatk/download/auth?package=GATK-archive&version=3.4-0-g7e26428

## tabix
* tabix-0.2.6

## sickle
* sickle version 1.210

## vcftools
* vcftools_0.1.12b

## R
* R version 3.0.2 (2013-09-25) -- "Frisbee Sailing"

## BioConductor- I don't think we are using BioConductor

## ASE
* ASE.analysis_auto_V1.R

## REQUIRED R PACKAGES for ASE.analysis_auto_V1.R
* lme4  version 1.40.0
* qvalue  verison 1.1.7