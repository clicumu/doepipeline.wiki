# Genetic variant calling

This example case performs a sequential optimization using *doepipeline*. We optimize parameters of GATK's HaplotypeCaller and VariantFiltration tools for the purpose of calling indels. The optimization is performed on chromosome 1.

## Before you start

This example runs through SLURM on a linux based compute cluster.

If you want to follow this example, make sure to have the following softwares installed:

- [GATK] (version 3.8-1 was used in the publication)
- [Hap.py]
- [Picard]
- [BWA-mem]

## Data preparation

The sequence data used for this case is available under the ENA study accession [ERP001960] (run accession [ERR194147]).

#### Download sequence data from the ENA
```
wget -P ~/case_4/data ftp://ftp.sra.ebi.ac.uk/vol1/fastq/ERR194/ERR194147/ERR194147_1.fastq.gz
wget -P ~/case_4/data ftp://ftp.sra.ebi.ac.uk/vol1/fastq/ERR194/ERR194147/ERR194147_2.fastq.gz
```

#### Download truth variant call set

The truth set along with the confident regions is available from the Platinum Genomes:

```
# Truth set:
wget -P ~/case_4/data https://platinum-genomes.s3-eu-central-1.amazonaws.com/2017-1.0/hg19/hybrid/hg19.hybrid.vcf.gz
wget -P ~/case_4/data https://platinum-genomes.s3-eu-central-1.amazonaws.com/2017-1.0/hg19/hybrid/hg19.hybrid.vcf.gz.tbi

# Confident regions:
wget -P ~/case_4/data https://platinum-genomes.s3-eu-central-1.amazonaws.com/2017-1.0/hg19/hybrid/hg19.hybrid.bed.gz
wget -P ~/case_4/data https://platinum-genomes.s3-eu-central-1.amazonaws.com/2017-1.0/hg19/hybrid/hg19.hybrid.bed.gz.tbi
```

Hap.py provides a normalization script (pre.py) that we apply to the truth set variants:
```
srun -A PROJECT -t 02:00:00 -n 1 -c 2 pre.py \
	-r ~/case_4/data/ucsc.hg19.fasta \
	~/case_4/data/hg19.hybrid.vcf.gz \
	~/case_4/data/hg19.hybrid_decomposed.vcf.gz
```

Subset to chr 1 using GATK's SelectVariants:

```
srun -A PROJECT -t 02:00:00 -n 1 -c 2 \
	java -jar ~/case_4/bin/GenomeAnalysisTK-3.8-1-0/GenomeAnalysisTK.jar \
	-T SelectVariants \
	-R ~/case_4/data/ucsc.hg19.fasta \
	-V ~/case_4/data/hg19.hybrid_decomposed.vcf.gz \
	-L chr1 \
        -o ~/case_4/hg19.hybrid_decomposed_chr1.vcf
```

#### Download human reference genome and supporting files from the GATK bundle

As per the instructions at the [GATK bundle documentation], to access the bundle on the FTP server, use the following login credentials in your favorite FTP client:
```
	location: ftp.broadinstitute.org/bundle
	username: gsapubftp-anonymous
	password:
```
Or, if you use your browser as FTP client, make sure to include the login information in the address. This should work as a direct link (leave password empty):

[ftp://gsapubftp-anonymous@ftp.broadinstitute.org/bundle/hg19](ftp://gsapubftp-anonymous@ftp.broadinstitute.org/bundle/hg19)

Download the following files:

- [ucsc.hg19.fasta.gz](ftp://gsapubftp-anonymous@ftp.broadinstitute.org/bundle/hg19/ucsc.hg19.fasta.gz)
- [ucsc.hg19.fasta.fai.gz](ftp://gsapubftp-anonymous@ftp.broadinstitute.org/bundle/hg19/ucsc.hg19.fasta.fai.gz)
- [ucsc.hg19.dict.gz](ftp://gsapubftp-anonymous@ftp.broadinstitute.org/bundle/hg19/ucsc.hg19.dict.gz)
- [1000G_phase1.indels.hg19.sites.vcf.gz](ftp://gsapubftp-anonymous@ftp.broadinstitute.org/bundle/hg19/1000G_phase1.indels.hg19.sites.vcf.gz)
- [1000G_phase1.indels.hg19.sites.vcf.idx.gz](ftp://gsapubftp-anonymous@ftp.broadinstitute.org/bundle/hg19/1000G_phase1.indels.hg19.sites.vcf.idx.gz)
- [dbsnp_138.hg19.vcf.gz](ftp://gsapubftp-anonymous@ftp.broadinstitute.org/bundle/hg19/dbsnp_138.hg19.vcf.gz)
- [dbsnp_138.hg19.vcf.idx.gz](ftp://gsapubftp-anonymous@ftp.broadinstitute.org/bundle/hg19/dbsnp_138.hg19.vcf.idx.gz)

Decompress the files for the scripts in the next section to work.

### Getting to analysis ready reads

This section provides scripts that perform the data preprocessing. We go from the downloaded FASTQ files to analysis ready reads.

#### 1. Convert fastq files to unmapped bam (uBAM)

<details><summary>case_4_data_prep_1_fastq2uBAM.sbatch</summary><p>

```bash
#!/bin/bash -l

#SBATCH -A PROJECT
#SBATCH -n 1
#SBATCH -c 2
#SBATCH -t 12:00:00
#SBATCH -J fastq2uBAM
#SBATCH -o fastq2uBAM.out
#SBATCH -e fastq2uBAM.error

set -e
set -x

_PICARD="~/case_4/bin/picard-2.18.1/picard.jar"
_DATA="~/case_4/data"
_TMP="/scratch"

java -Xmx8G -jar ${_PICARD} FastqToSam \
    FASTQ=${_DATA}/ERR194147_1.fastq.gz \
    FASTQ2=${_DATA}/ERR194147_2.fastq.gz \
    OUTPUT=${_DATA}/ERR194147_unmapped.bam \
    READ_GROUP_NAME=RG1 \
    SAMPLE_NAME=NA12878 \
    LIBRARY_NAME=LIB1 \
    PLATFORM_UNIT=L1 \
    PLATFORM=ILLUMINA \
    TMP_DIR=${_TMP}
```
</p>
</details>

#### 2. Mark Illumina adapters

<details><summary>case_4_data_prep_1_markAdaptorSequences.sbatch</summary><p>

```bash
#!/bin/bash -l

#SBATCH -A PROJECT
#SBATCH -n 1
#SBATCH -c 2
#SBATCH -t 12:00:00
#SBATCH -J markAdaptorSequences
#SBATCH -o markAdaptorSequences.out
#SBATCH -e markAdaptorSequences.error

set -e
set -x

_PICARD="~/case_4/bin/picard-2.18.1/picard.jar"
_DATA="~/case_4/data"
_TMP="/scratch"
_INBAM="${_DATA}/ERR194147_unmapped.bam"
_OUTBAM="${_DATA}/ERR194147_markIlluminaAdapters.bam"
_OUTMETRICS="${_DATA}/ERR194147_markIlluminaAdapters_metrics.txt"

java -Xmx8G -jar ${_PICARD} MarkIlluminaAdapters \
    I=${_INBAM} \
    O=${_OUTBAM} \
    M=${_OUTMETRICS} \
    TMP_DIR=${_TMP}
```
</p>
</details>

#### 3. Create clean BAM file

This step is three steps in one.

-   1: Create a FASTQ from the uBAM (Picard SamToFastq)
-   2: Map the FASTQ to the reference genome (BWA MEM)
-   3: Merge the mapped BAM with the unmapped BAM (Picard MergeBamAlignment)

<details><summary>case_4_data_prep_3_mapAndMerge.sbatch</summary><p>

```bash
#!/bin/bash -l

#SBATCH -A PROJECT
#SBATCH -n 1
#SBATCH -c 14
#SBATCH -t 24:00:00
#SBATCH -J mapAndMerge
#SBATCH -o mapAndMerge.out
#SBATCH -e mapAndMerge.error

set -e
set -x
set -o pipefail

_BWA="~/case_4/bin/bwa/bwa"
_PICARD="~/case_4/bin/picard-2.18.1/picard.jar"
_DATA="~/case_4/data"
_REF="${_DATA}/ucsc.hg19.fasta"
_TMP="/scratch"
_MAPPEDBAM="${_DATA}/ERR194147_markIlluminaAdapters.bam"
_UNMAPPEDBAM="${_DATA}/ERR194147_unmapped.bam"
_MERGEDBAM="${_DATA}/ERR194147_merged.bam"
_BWATHREADS=12

# Overview of command structure:
# [SamToFastq] | [BWA-MEM] | [MergeBamAlignment]

java -Xmx8G -jar ${_PICARD} SamToFastq \
    I=${_MAPPEDBAM} \
    FASTQ=/dev/stdout \
    CLIPPING_ATTRIBUTE=XT \
    CLIPPING_ACTION=2 \
    INTERLEAVE=true \
    TMP_DIR=${_TMP} | \
${_BWA} mem -M -t ${_BWATHREADS} -p ${_REF} /dev/stdin | \
java -Xmx16G -jar ${_PICARD} MergeBamAlignment \
    ALIGNED_BAM=/dev/stdin \
    UNMAPPED_BAM=${_UNMAPPEDBAM} \
    OUTPUT=${_MERGEDBAM} \
    R=${_REF} \
    CREATE_INDEX=true \
    ADD_MATE_CIGAR=true \
    CLIP_ADAPTERS=false \
    CLIP_OVERLAPPING_READS=true \
    INCLUDE_SECONDARY_ALIGNMENTS=true \
    MAX_INSERTIONS_OR_DELETIONS=-1 \
    PRIMARY_ALIGNMENT_STRATEGY=MostDistant \
    ATTRIBUTES_TO_RETAIN=XS \
    TMP_DIR=${_TMP}
```
</p>
</details>

#### 4. Mark duplicates

<details><summary>case_4_data_prep_4_markDuplicates.sbatch</summary><p>

```bash
#!/bin/bash -l

#SBATCH -A PROJECT
#SBATCH -n 1
#SBATCH -c 2
#SBATCH -t 24:00:00
#SBATCH -J markDuplicates
#SBATCH -o markDuplicates.out
#SBATCH -e markDuplicates.error

set -e
set -x

_BWA="~/case_4/bin/bwa/bwa"
_PICARD="~/case_4/bin/picard-2.18.1/picard.jar"
_DATA="~/case_4/data"
_MERGEDBAM="${_DATA}/ERR194147_merged.bam"
_DEDUPPEDBAM="${_DATA}/ERR194147_markDuplicates.bam"
_METRICS="${_DATA}/ERR194147_markDuplicates.metrics"

java -Xmx8G -jar ${_PICARD} MarkDuplicates \
    INPUT=${_MERGEDBAM} \
    OUTPUT=${_DEDUPPEDBAM} \
    METRICS_FILE=${_METRICS}

java -jar ${_PICARD} BuildBamIndex \
    INPUT=${_DEDUPPEDBAM}
```
</p>
</details>

#### 5. Base Quality Score Recalibration (BQSR)

Run BQSR for chromosome 1.

<details><summary>case_4_data_prep_5_BQSR.sbatch</summary><p>

```bash
#!/bin/bash -l

#SBATCH -A PROJECT
#SBATCH -n 16
#SBATCH -t 2-00:00:00
#SBATCH -J baseQualityScoreRecalibration
#SBATCH -o baseQualityScoreRecalibration.out
#SBATCH -e baseQualityScoreRecalibration.error

set -e
set -x

_GATK="~/case_4/bin/GenomeAnalysisTK-3.8-1-0/GenomeAnalysisTK.jar"
_DATA="~/case_4/data"
_DEDUPPEDBAM="${_DATA}/ERR194147_markDuplicates.bam"
_1000G="${_DATA}/1000G_phase1.indels.hg19.sites.vcf"
_REF="${_DATA}/ucsc.hg19.fasta"
_CHROM="chr1"
_THREADS=16
_BQSRTABLEONE="${_DATA}/ERR194147_markDuplicates_bqsr-pass-1.table"
_BQSRTABLETWO="${_DATA}/ERR194147_markDuplicates_bqsr-pass-2.table"
_BQSRPLOTS="${_DATA}/ERR194147_markDuplicates_BQSR.pdf"
_RECALIBRATEDBAM="${_DATA}/ERR194147_markDuplicates_BQSR_chr1.bam"
_DBSNP="${_DATA}/dbsnp_138.hg19.vcf"
_INTERMEDIATECSV="${_DATA}/ERR194147_markDuplicates_BQSR.csv"


### BASE QUALITY SCORE RECALIBRATION

# First run of BaseRecalibrator
java -Xmx32G -jar ${_GATK} \
  -T BaseRecalibrator \
  -R ${_REF} \
  -I ${_DEDUPPEDBAM} \
  -knownSites ${_DBSNP} \
  -knownSites ${_1000G} \
  -bqsrBAQGOP 30 \
  -nct ${_THREADS} \
  -o ${_BQSRTABLEONE}

# Second run of BaseRecalibrator
java -Xmx32G -jar ${_GATK} \
  -T BaseRecalibrator \
  -R ${_REF} \
  -I ${_DEDUPPEDBAM} \
  -knownSites ${_DBSNP} \
  -knownSites ${_1000G} \
  -bqsrBAQGOP 30 \
  -nct ${_THREADS} \
  -BQSR ${_BQSRTABLEONE} \
  -o ${_BQSRTABLETWO}

# Produce plots
java -jar ${_GATK} \
  -T AnalyzeCovariates \
  -R ${_REF} \
  -l DEBUG \
  -csv ${_INTERMEDIATECSV} \
  -before ${_BQSRTABLEONE} \
  -after ${_BQSRTABLETWO} \
  -plots ${_BQSRPLOTS}

# Apply base recalibration
java -Xmx32G -jar ${_GATK} \
  -T PrintReads \
  -R ${_REF} \
  -I ${_DEDUPPEDBAM} \
  -L ${_CHROM} \
  -nct ${_THREADS} \
  -BQSR ${_BQSRTABLEONE} \
  -o ${_RECALIBRATEDBAM}
```
</p>
</details>

## YAML configuration files

Please make sure that the file paths and SLURM details in the YAML file are in line with your own setup.

<details><summary>case_4_step1.yaml</summary><p>

```yml
# Specify the experimental design
design:
    type: ccf

    # Each factor to vary is specified here.
    # Min/max: the smallest/largest values allowed
    # Low_init/high_init: the initial design space min and max. Is only used when not running the GSD screening step in the beginning.
    # Type: ordinal (integer), qualitative (categorical), quantitative (float)
    factors:

        # Factor 'GMQ' is varied between 20 and 55
        GMQ:
            min: 20
            max: 55
            low_init: 40
            high_init: 50
            type: ordinal

        # Factor 'MBQ' is varied between 5 and 25
        MBQ:
            min: 5
            max: 25
            low_init: 5
            high_init: 15
            type: ordinal

        # Factor 'RAS' is varied between 5 and 25
        RAS:
            min: 5
            max: 25
            low_init: 5
            high_init: 15
            type: ordinal

        # Factor 'SCC' is varied between 5 and 25
        SCC:
            min: 5
            max: 25
            low_init: 5
            high_init: 15
            type: quantitative

    # Define the responses
    responses:

        # Response 'F1' is the harmonic mean between precision and recall
        # Should be maximized
        F1:
            criterion: maximize

# Set the working directory (all output goes here)
working_directory: "~/case_4/doepipeline_output_step1"

# The name of the results file (containing the response values). This file should be structured like:
# RESPONSE1,VALUE
# RESPONSE2,VALUE
results_file: "results.txt"

# Specify the names of the different pipeline steps to be run
pipeline:
    - HaplotypeCaller
    - SelectVariants
    - VariantFiltration
    - Happy
    - SummarizeResponse

# The first pipeline step
# Here, HaplotypeCaller is executed with varying values for the parameters globalMAPQ, mbq, minReadsPerAlignStart, and stand_call_conf
HaplotypeCaller:

    # Define the script that should be run for this step.
    script: >
        java -jar ~/case_4/bin/GenomeAnalysisTK-3.8-1-0/GenomeAnalysisTK.jar \
            -T HaplotypeCaller \
            -R ~/case_4/data/ucsc.hg19.fasta \
            -I ~/case_4/data/ERR194147_markDuplicates_BQSR_chr1.bam \
            -L chr1 \
            -nct 16 \
            -globalMAPQ {% GMQ %} \
            -mbq {% MBQ %} \
            -minReadsPerAlignStart {% RAS %} \
            -stand_call_conf {% SCC %} \
            --genotyping_mode DISCOVERY \
            -o ERR194147_chr1_HC-RAW.vcf

    # Specify the factors that are used in this script.
    # We substitute these factors in the script with the values given by the experimental design.
    factors:
        GMQ:
            substitute: true
        MBQ:
            substitute: true
        RAS:
            substitute: true
        SCC:
            substitute: true

    # If running through SLURM, specify the SLURM details you need.
    SLURM:
        A: PROJECT
        n: 1
        c: 16
        t: 06:00:00
        o: case_4_step1_HaplotypeCaller_slurm.out
        e: case_4_step1_HaplotypeCaller_slurm.error

# The second pipeline step
# Note that no factors are substituted in this pipeline step, and so we only specify the script and SLURM details.
SelectVariants:

    # Define the script that should be run for this step.
    script: >
        java -jar ~/case_4/bin/GenomeAnalysisTK-3.8-1-0/GenomeAnalysisTK.jar \
            -T SelectVariants \
            -R ~/case_4/data/ucsc.hg19.fasta \
            -V ERR194147_chr1_HC-RAW.vcf \
            -selectType INDEL \
            -o ERR194147_chr1_HC-RAW_indels.vcf

    # If running through SLURM, specify the SLURM details you need.
    SLURM:
        A: PROJECT
        n: 1
        t: 00:20:00
        o: case_4_step1_SelectVariants_slurm.out
        e: case_4_step1_SelectVariants_slurm.error

# The third pipeline step
# Here we use the default settings for the filter expressions
VariantFiltration:

    # Define the script that should be run for this step.
    script: >
        java -jar ~/case_4/bin/GenomeAnalysisTK-3.8-1-0/GenomeAnalysisTK.jar \
            -T VariantFiltration \
            -R ~/case_4/data/ucsc.hg19.fasta \
            -V ERR194147_chr1_HC-RAW_indels.vcf \
            --filterExpression "QD < 2.0" \
            --filterName "QD_Filter" \
            --filterExpression "FS > 200.0" \
            --filterName "FS_Filter" \
            --filterExpression "ReadPosRankSum < -20.0" \
            --filterName "RPRS_Filter" \
            --filterExpression "SOR > 10.0" \
            --filterName "SOR_Filter" \
            -o ERR194147_chr1_HC-RAW_indels_filtered.vcf

    # If running through SLURM, specify the SLURM details you need.
    SLURM:
        A: PROJECT
        n: 1
        t: 00:40:00
        o: case_4_step1_VariantFiltration_slurm.out
        e: case_4_step1_VariantFiltration_slurm.error

# The fourth pipeline step
Happy:

    # Define the script that should be run for this step.
    script: >
        hap.py \
            -r ~/case_4/data/ucsc.hg19.fasta \
            -o ERR194147_chr1_HC-RAW_indels_filtered__vs__hg19_hybrid_decomposed_chr1.vcf \
            --threads 4 \
            -f ~/case_4/data/hg19.hybrid.bed.gz \
            ~/case_4/data/hg19.hybrid_decomposed_chr1_indels.vcf \
            ERR194147_chr1_HC-RAW_indels_filtered.vcf

    # If running through SLURM, specify the SLURM details you need.
    SLURM:
        A: PROJECT
        n: 1
        c: 4
        t: 02:00:00
        o: case_4_step1_Happy_slurm.out
        e: case_4_step1_Happy_slurm.error

# The fifth pipeline step
SummarizeResponse:

    # Define the script that should be run for this step.
    script: >
        cut -d"," -f14 ERR194147_chr1_HC-RAW_indels_filtered__vs__hg19_hybrid_decomposed_chr1.vcf.summary.csv \
        | head -n 3| tail -n 1 | (read pipe; echo F1,$pipe) > {% results_file %}
```
</p>
</details>


<details><summary>case_4_step2.yaml</summary><p>

```yml
# Specify the experimental design
design:
    type: ccf

    # Each factor to vary is specified here.
    # Min/max: the smallest/largest values allowed
    # Low_init/high_init: the initial design space min and max. Is only used when not running the GSD screening step in the beginning.
    # Type: ordinal (integer), qualitative (categorical), quantitative (float)
    factors:

        # Factor 'QD' is varied between 0 and 10
        QD:
            min: 0
            max: 10
            low_init: 2
            high_init: 6
            type: quantitative

        # Factor 'RPRS' is varied between -40 and 0
        RPRS:
            min: -40
            max: 0
            low_init: -30
            high_init: -10
            type: quantitative

        # Factor 'FS' is varied between 0 and 250
        FS:
            min: 0
            max: 250
            low_init: 100
            high_init: 200
            type: quantitative

        # Factor 'SOR' is varied between 0.1 and 20
        SOR:
            min: 0.1
            max: 20
            low_init: 8
            high_init: 12
            type: quantitative

    # Define the responses
    responses:

        # Response 'F1' is the harmonic mean between precision and recall
        # Should be maximized
        F1:
            criterion: maximize

# Set the working directory (all output goes here)
working_directory: "~/case_4/doepipeline_output_step2"

# The name of the results file (containing the response values). This file should be structured like:
# RESPONSE1,VALUE
# RESPONSE2,VALUE
results_file: "results.txt"

# Specify the names of the different pipeline steps to be run
pipeline:
    - VariantFiltration
    - Happy
    - SummarizeResponse

# The first pipeline step
# Here, VariantFiltration is executed with varying values for the parameters QD, FS, ReadPosRankSum, and SOR
VariantFiltration:

    # Define the script that should be run for this step.
    script: >
        java -jar ~/case_4/bin/GenomeAnalysisTK-3.8-1-0/GenomeAnalysisTK.jar \
            -T VariantFiltration \
            -R ~/case_4/data/ucsc.hg19.fasta \
            -V [VCF FROM STEP1].vcf \
            --filterExpression "QD < {% QD %}" \
            --filterName "QD_Filter" \
            --filterExpression "FS > {% FS %}" \
            --filterName "FS_Filter" \
            --filterExpression "ReadPosRankSum < {% RPRS %}" \
            --filterName "RPRS_Filter" \
            --filterExpression "SOR > {% SOR %}" \
            --filterName "SOR_Filter" \
            -o ERR194147_chr1_HC-RAW_indels_filtered.vcf

    # Specify the factors that are used in this script.
    # We substitute these factors in the script with the values given by the experimental design.
    factors:
        QD:
            substitute: true
        FS:
            substitute: true
        RPRS:
            substitute: true
        SOR:
            substitute: true

    # If running through SLURM, specify the SLURM details you need.
    SLURM:
        A: PROJECT
        n: 1
        t: 00:15:00
        o: case_4_step2_VariantFiltration_slurm.out
        e: case_4_step2_VariantFiltration_slurm.error

# The second pipeline step
Happy:

    # Define the script that should be run for this step.
    script: >
        hap.py \
            -r ~/case_4/data/ucsc.hg19.fasta \
            -o ERR194147_chr1_HC-RAW_indels_filtered__vs__hg19_hybrid_decomposed_chr1.vcf \
            --threads 4 \
            -f ~/case_4/data/hg19.hybrid.bed.gz \
            ~/case_4/data/hg19.hybrid_decomposed_chr1_indels.vcf \
            ERR194147_chr1_HC-RAW_indels_filtered.vcf

    # If running through SLURM, specify the SLURM details you need.
    SLURM:
        A: PROJECT
        n: 1
        c: 4
        t: 00:10:00
        o: case_4_step2_Happy_slurm.out
        e: case_4_step2_Happy_slurm.error

# The third step of the pipeline
SummarizeResponse:

    # Define the script that should be run for this step.
    script: >
        cut -d"," -f14 ERR194147_chr1_HC-RAW_indels_filtered__vs__hg19_hybrid_decomposed_chr1.vcf.summary.csv \
        | head -n 3| tail -n 1 | (read pipe; echo F1,$pipe) > {% results_file %}
```
</p>
</details>

## Executing *doepipeline*

The following scripts (case_4_step1.sbatch, case_4_step1.sbatch) is used to run the first and second steps of the *doepipeline* optimization, in a SLURM environment. Please make sure that the file paths and SLURM details are in line with your own setup.

<details><summary>case_4_step1.sbatch</summary><p>

```bash
#!/bin/bash -l

#SBATCH -A PROJECT
#SBATCH -n 1
#SBATCH -t 7-00:00:00
#SBATCH -J case_4_step1_doepipeline
#SBATCH -o case_4_step1_doepipeline.out
#SBATCH -e case_4_step1_doepipeline.error

set -e
set -x

# Changes here
_WORKDIR="~/case_2"
_OUTDIR="${_WORKDIR}/doepipeline_output_step1"
_YAML="${_WORKDIR}/yaml/case_4_step1.yaml"
_LOG="${_OUTDIR}/case_4_step1.log"
_REDUCTION_FACTOR=8
_SHRINKAGE="0.9"

# Create output directory if needed
if [ ! -d ${_OUTDIR} ]; then
  echo "Creating working directory: ${_OUTDIR}"
  mkdir ${_OUTDIR}
fi

# Run doepipeline
doepipeline -e slurm --screening_reduction ${_REDUCTION_FACTOR} -m greedy -l ${_LOG} -s ${_SHRINKAGE} ${_YAML}
```
</p>
</details>

<details><summary>case_4_step2.sbatch</summary><p>

```bash
#!/bin/bash -l

#SBATCH -A PROJECT
#SBATCH -n 1
#SBATCH -t 18:00:00
#SBATCH -J case_4_step2_doepipeline
#SBATCH -o case_4_step2_doepipeline.out
#SBATCH -e case_4_step2_doepipeline.error

set -e
set -x

# Changes here
_WORKDIR="~/case_2"
_OUTDIR="${_WORKDIR}/doepipeline_output_step2"
_YAML="${_WORKDIR}/yaml/case_4_step2.yaml"
_LOG="${_OUTDIR}/case_4_step2.log"
_REDUCTION_FACTOR=8
_SHRINK="0.9"

# Create output directory if needed
if [ ! -d ${_OUTDIR} ]; then
  echo "Creating working directory: ${_OUTDIR}"
  mkdir ${_OUTDIR}
fi

# Run doepipeline
doepipeline -e slurm --screening_reduction ${_REDUCTION_FACTOR} -m greedy -l ${_LOG} -s ${_SHRINK} ${_YAML}
```
</p>
</details>

[Hap.py]: https://github.com/Illumina/hap.py
[GATK]: https://software.broadinstitute.org/gatk/documentation/quickstart?v=3
[ERP001960]: https://www.ebi.ac.uk/ena/data/view/PRJEB3381
[ERR194147]: https://www.ebi.ac.uk/ena/data/view/ERR194147
[Picard]: https://broadinstitute.github.io/picard/
[BWA-mem]: http://bio-bwa.sourceforge.net/
[GATK bundle documentation]: https://software.broadinstitute.org/gatk/download/bundle
