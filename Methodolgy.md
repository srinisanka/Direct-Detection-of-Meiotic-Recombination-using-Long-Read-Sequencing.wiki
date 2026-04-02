# Methodology

## Data Collection
Long-read sequencing data was used to capture genomic information from flatfish species.

Long reads are important because they allow detection of structural variation and recombination signals more reliably than short reads.

## Data Preprocessing
The raw sequencing data was:
- Quality filtered
- Aligned to a reference genome
- Cleaned to remove low-confidence reads

## Recombination Detection
Recombination events were identified by:
- Detecting changes in haplotype structure
- Identifying crossover points in aligned reads

This allows inference of where meiotic recombination occurred.

## Analysis of Recombination Landscape
After detection:
- Recombination frequency was calculated across genomic regions
- Patterns were analyzed across chromosomes

## Evaluation
The results were validated by:
- Checking consistency across samples
- Comparing detected patterns with expected biological behavior