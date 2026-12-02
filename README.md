## eCLASH: Supporting Analysis of Small RNA-seq Data

Overview

This repository contains analysis scripts supporting the processing and quality assessment of MIWI-associated small RNA sequencing (small RNA-seq) data used in the eCLASH study.

The analyses were performed using publicly available bioinformatics tools, including Cutadapt, Bowtie2, SAMtools, and Python-based data processing libraries. No new standalone software or computational algorithm was developed specifically for this study.

The repository provides scripts for:

1. Adapter trimming and quality filtering of small RNA-seq reads.
2. Collapsing identical sequences and recording their read counts.
3. Alignment against known small RNA reference sequences.
4. Alignment of small RNA sequences to the mouse reference genome.
5. Classification of genomic alignments according to sequence mismatches.
6. Calculation of basic small RNA quality-control metrics, including read-length distributions, 1U preference, and 10A preference.

These scripts support the computational analyses described in the manuscript.

Repository Structure

eCLASH-supporting-analysis/
├── README.md
├── LICENSE
├── config.example.env
├── environment.yml
├── small_rna/
│   ├── run.sh
│   └── summary.py
├── QC_Fig/
└── docs/

Main analysis scripts

small_rna/run.sh

Performs small RNA-seq preprocessing and alignment, including:

* Adapter trimming using Cutadapt.
* Quality filtering and read-length selection.
* Collapsing identical sequences into unique sequences with read counts.
* Alignment against known small RNA references using Bowtie2.
* Alignment against the mouse reference genome using Bowtie2.
* Classification of aligned sequences based on the number of mismatches.
* Generation of a sequence annotation table.

small_rna/summary.py

Generates sequence-weighted quality-control summaries from the annotation table, including:

* Total read counts represented by selected genomic alignment records.
* Number of unique sequence records.
* Fraction of sequences with a 5′ uridine (1U).
* Fraction of sequences with adenine at position 10 (10A).
* Read-length distributions.

By default, the summary includes sequences between 26 and 33 nucleotides with genomic alignments classified as having zero or one mismatch.

System Requirements

Operating system

The analysis scripts are designed for a Unix-like environment with Bash and standard command-line utilities.

The exact operating system and version used for testing should be documented before submission.

Software dependencies

The following software is required:

Software	Purpose
Bash	Execution of the preprocessing pipeline
Cutadapt	Adapter trimming and read filtering
Bowtie2	Alignment to small RNA references and the mouse genome
SAMtools	Processing alignment files
Python 3	Execution of the summary script
pandas	Data processing and summary statistics
GNU awk or compatible awk	Sequence processing and alignment classification
gzip, sort, uniq	Sequence compression and collapsing

Software versions used for the analyses should be recorded in the repository’s environment configuration.

Hardware requirements

The scripts do not require specialized hardware or GPU acceleration.

Memory usage and computational time depend on the sequencing depth and the size of the reference indices.

The minimum tested hardware configuration and recommended memory requirements should be specified before submission.

Installation

Clone the repository:

git clone https://github.com/KaiLi-bioinfo/eCLASH-supporting-analysis.git
cd eCLASH-supporting-analysis

If the provided environment.yml contains the required dependencies, create the analysis environment using:

conda env create -f environment.yml

Activate the environment using the environment name defined in environment.yml.

Alternatively, the required software can be installed individually.

Verify that the following commands are available:

cutadapt --version
bowtie2 --version
samtools --version
python --version

The Python environment must also contain pandas.

Installation time: To be specified based on testing.

Reference Data

The preprocessing pipeline requires two prebuilt Bowtie2 indices:

1. A reference index containing known small RNA sequences.
2. A mouse genome reference index.

Known small RNA references may include rRNA, tRNA, snoRNA, snRNA, and miRNA sequences obtained from appropriate reference databases, including RNAcentral.

The reference sequences, genome assembly, and annotation versions should be selected consistently with the analysis described in the manuscript.

Reference paths and analysis parameters are provided through a configuration file.

Configuration

The pipeline requires a configuration file containing the following variables:

SMRNA_INDEX="/path/to/small_rna_bowtie2_index"
SMRNA_GENOME_INDEX="/path/to/mouse_genome_bowtie2_index"
SMRNA_ADAPTER="ADAPTER_SEQUENCE"
THREADS=4
SMRNA_GENOME_MODE="unmatched"

Configuration parameters

Parameter	Description
SMRNA_INDEX	Bowtie2 index for known small RNA reference sequences
SMRNA_GENOME_INDEX	Bowtie2 index for the mouse reference genome
SMRNA_ADAPTER	3′ adapter sequence used for trimming
THREADS	Number of CPU threads; default: 4
SMRNA_GENOME_MODE	Controls which sequences are aligned to the mouse genome

Two genome alignment modes are supported:

* unmatched: Only sequences not aligned to the known small RNA reference are subsequently aligned to the mouse genome.
* all: All collapsed sequences are aligned to the mouse genome, regardless of their alignment to the known small RNA reference.

The default mode is unmatched.

When all mode is selected, the annotation table may contain multiple records for the same sequence from the different alignment steps.

Small RNA-seq Processing

Step 1. Adapter trimming and quality filtering

Raw sequencing reads are processed using Cutadapt.

The pipeline applies the following parameters:

cutadapt \
    -a "$SMRNA_ADAPTER" \
    -q 20 \
    -m 18 \
    -M 45 \
    --discard-untrimmed

These parameters perform:

* Removal of the specified 3′ adapter.
* Quality trimming with a Phred quality threshold of 20.
* Retention of reads between 18 and 45 nucleotides.
* Removal of reads without the specified adapter.

Step 2. Sequence collapsing

Identical sequences are collapsed into unique sequence records.

The number of occurrences of each sequence is recorded in the FASTA header.

This step reduces redundant alignment operations while retaining sequence abundance information.

Step 3. Identification of known small RNAs

Collapsed sequences are aligned to a reference containing known small RNA sequences using Bowtie2.

Sequences that do not align to this reference are written to a separate FASTA file.

Step 4. Genome alignment

Depending on the selected configuration, either unmatched sequences or all collapsed sequences are aligned to the mouse genome using Bowtie2.

The alignment uses the following parameters:

bowtie2 \
    --very-sensitive \
    -L 16

Step 5. Sequence annotation

Alignment records are processed to generate a sequence annotation table.

Genomic alignments are classified according to the reported edit distance (NM tag):

* genome_0mm: NM = 0.
* genome_1mm: NM = 1.
* genome_2plus: NM ≥ 2 or an unavailable NM value.

Known small RNA alignments are labeled smRNA.

Unmapped genomic records are labeled unmapped.

For mapped genomic records, the pipeline reports:

* Sequence.
* Read count.
* Alignment class.
* Reference sequence or chromosome.
* Strand-specific 5′ genomic coordinate.
* Mapping quality.

The annotation table is generated as a gzip-compressed TSV file.

Usage

1. Run small RNA-seq preprocessing

The preprocessing script accepts four positional arguments:

bash small_rna/run.sh \
    config.env \
    SAMPLE_NAME \
    reads.fastq.gz \
    output_directory

Arguments:

Argument	Description
config.env	Configuration file containing reference paths and parameters
SAMPLE_NAME	Sample identifier used as the output prefix
reads.fastq.gz	Input FASTQ file
output_directory	Directory for output files

Example:

bash small_rna/run.sh \
    config.env \
    sample01 \
    sample01.fastq.gz \
    results/sample01

2. Expected preprocessing outputs

The preprocessing script generates the following files:

results/sample01/
├── sample01.trim.fq.gz
├── sample01.cutadapt.log
├── sample01.collapsed.fa
├── sample01.unmatched.fa
├── sample01.smallrna.sam
├── sample01.smallrna.log
├── sample01.genome.sam
├── sample01.genome.log
└── sample01.seq_annot.tsv.gz

The main downstream analysis file is:

sample01.seq_annot.tsv.gz

The annotation table contains the following columns:

sequence
count
class
chrom
pos5
strand
mapq

3. Generate small RNA quality-control summaries

Run:

python small_rna/summary.py \
    results/sample01/sample01.seq_annot.tsv.gz \
    results/sample01/sample01.summary.tsv

The default sequence-length range is 26–33 nucleotides.

Alternative length thresholds can be specified:

python small_rna/summary.py \
    results/sample01/sample01.seq_annot.tsv.gz \
    results/sample01/sample01.summary.tsv \
    --min-length 26 \
    --max-length 33

4. Expected summary output

The summary script produces a tab-separated file containing quality-control metrics.

The output includes:

metric                         value
reads                          ...
unique_sequences               ...
fraction_1U                    ...
fraction_10A                   ...
length_26_fraction             ...
length_27_fraction             ...
...
length_33_fraction             ...

The reads metric represents the sum of sequence counts from the selected genomic alignment records.

The 1U and 10A fractions are calculated using sequence counts as weights.

Length fractions are calculated relative to the total count of selected records.

These statistics are intended as basic quality-control summaries and should not be interpreted as a complete piRNA annotation or quantification workflow.

Demonstration and Runtime

The scripts can be executed using a small FASTQ dataset together with compatible Bowtie2 reference indices.

The demonstration should use the same commands described in the Usage section.

Expected outputs include:

1. Adapter-trimmed FASTQ reads.
2. Collapsed FASTA sequences.
3. Small RNA and genome alignment files.
4. A sequence annotation table.
5. A quality-control summary table.

Demo dataset: To be provided or linked.

Expected demo runtime: To be specified after testing.

Computational requirements for the demo: To be specified after testing.

The runtime for full datasets depends on sequencing depth, reference index size, and available computational resources.

Reproducibility and Scope

This repository provides supporting analysis scripts for MIWI-associated small RNA-seq data.

The scripts were reorganized from analysis steps used in the project and are not a complete copy of the original analysis pipeline.

Additional piRNA quality-control and IgG-background filtering steps are not included in the current repository.

The included scripts therefore reproduce the documented preprocessing, alignment, annotation, and basic sequence-summary operations, but do not independently reproduce every computational result presented in the manuscript.

Reference settings and analysis parameters should be verified against the corresponding experimental datasets and the Methods section of the manuscript.

Code Availability

The analysis scripts are publicly available at:

https://github.com/KaiLi-bioinfo/eCLASH-supporting-analysis

The repository contains supporting scripts based on publicly available bioinformatics tools. No new standalone software was developed specifically for this study.

License

Please refer to the LICENSE file in this repository for the applicable terms of use.
