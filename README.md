# Sus scrofa Variant Calling and Functional Annotation

## Project Overview
This project focuses on the identification and functional annotation of genetic variants within the *Sus scrofa* (wild boar/domestic pig) genome using High-Throughput Sequencing (HTS) data. The analysis pipeline covers the entire workflow from reference genome preparation and raw read processing to variant calling and biological impact assessment.

The main objective was to process whole-genome sequencing data to identify Single Nucleotide Polymorphisms (SNPs) and Indels, followed by filtering and annotating them to understand their potential functional consequences.

## Workflow

### 1. Reference Genome Preparation
* Downloaded individual FASTA files for the 18 autosomal chromosomes and X/Y sex chromosomes from the Ensembl database.
* Merged files into a single reference sequence, excluding unplaced scaffolds to ensure high-quality mapping.
* Indexed the reference genome using `samtools` and `bwa`.

### 2. Data Preprocessing
* **Quality Control:** Initial assessment of raw sequencing reads.
* **Read Mapping:** Alignment of reads to the *Sus scrofa* reference genome using `bwa mem`.
* **File Conversion:** Converting SAM files to BAM format, sorting, and indexing via `samtools`.

### 3. Variant Calling
* Identification of SNPs and Indels.
* Utilized `bcftools` for generating genotype likelihoods and calling variants from the aligned data.

### 4. Functional Annotation & Filtering
* **Variant Effect Predictor (VEP):** Used to determine the biological impact of the identified variants.
* **Impact Filtering:** Extraction of variants with **"HIGH"** or **"MODERATE"** impact (e.g., missense, stop-gain, or frameshift mutations) using `awk` scripts.
* **Gene Analysis:** Mapping variants to specific gene symbols to investigate their roles in porcine biology, such as olfactory receptor gene families and adaptation traits.

## Tools & Technologies
* **Alignment:** `bwa`
* **Processing:** `samtools`
* **Variant Calling:** `bcftools`
* **Annotation:** `Ensembl VEP`
* **Scripting:** `Bash`, `Python`, `awk`

## Results
The pipeline successfully identified a set of high-confidence variants. By filtering for high and moderate impact, we narrowed down the results to mutations most likely to affect protein function, providing insights into the genetic diversity and functional landscape of the *Sus scrofa* genome.
