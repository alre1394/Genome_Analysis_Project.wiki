# Overview of the article
The original research article carries out a whole multiomics analysis of _S. rimosus_, with the aim of drawing insight into the molecular, metabolic, and regulatory mechanisms involved in high-level biosynthesis of oxytetracycline. Therefore, an initial comparison is performed between a wild-type strain _Streptomyces rimosus_ ATCC 10970 (R7) and a mutagenized oxytetracycline hyperproducing derivative _S. rimosus_ HP126. 

Additionally, the research article aims to apply this new insigth into the overproduction of novel heterologous polyketides. To accomplish this, it performs a comparative metagenomic analysis of the wild-type strain _S. rimosus_ R7 to _S. rimosus_ HP126 Δv3 (DV3), a novel microbial chassis strain obtained as a mutant of R7 by deletion of the oxytetracycline gene cluster. 

# Aims and questions of the project
As such, the general aim of this project is to carry out a genomic and transcriptomic analysis to pinpoint molecular differences in oxytetracycline biosynthesis between the wild-type strain (R7) and the overproducing derivative strain (HP126).
The specific objectives are the following:
* Perform a _de Novo_ genome assembly of three bacterial strains (R7, HP126, DV3) using Nanopore long reads.
* Identify structural differences between the genomes and pinpoint gene expression differences between the strains relative to oxytetracycline biosynthesis

The questions that will be answered during the project are:

•	Which genomic differences (small and large-scale mutations; base substitutions, indels, chromosomal rearrangements; inversions, translocations) can be found between bacterial strains?

•	How is the oxytetracycline gene cluster different from one strain and the other? If so, do differences at the genomic level coincide with transcriptomic differences, regarding differential gene expression of the oxytetracycline biosynthesis gene cluster?

# Methodology
The methodological step-by-step procedure carried out is the following:

•	Preprocessing of reads:

1. Anterior Quality Control (QC) of DNA and RNA Illumina short- and long-reads for each bacterial strain with FastQC.

2. Preprocessing of short DNA and RNA Illumina-reads for each bacterial strain through Trimmomatic. Trimming the original raw data to accelerate the annotation process. Involves removal of adapters and low-quality base calls. 

3. Posterior QC of DNA and RNA Illumina short- and long-reads for each bacterial strain with FastQC.

•	Genomics:

4. Perform a _de novo_ genome assembly with Nanopore long reads using the Flye _de Novo_ assembler.

5. DNA mapping using the short DNA Illumina reads. Aligning assemblies to reference using BWA as a sequence alignment tool.

6. Polish the assembled genomes by using the mapped DNA bam files and short Illumina DNA reads as input to identify inconsistencies and contradictory information with Pilon.

7. Evaluate the assembly (quality assessment) of each bacterial genome, by comparing to its respective reference genome using Quast.

8. Structurally annotate the bacterial genomes using Prokka.

9. Compare the assembles polished genomes and visualizing the comparisons with BLASTN and Artemis Comparison Tool (ACT).

•	Transcriptomic and differential expression analysis:

10.	Mapping bacterial genomes with respective RNA reads using BWA.

11.	Counting RNA reads mapped to the genome assembly with Htseq (as output is easier to load in R to use Desesq2 afterwards).

12.	Running differential expression analysis of the oxytetracycline hyperproducer HP126 compared to the wild-type strain R7 using DESeq2 in Rstudio.

13.	Interpretation and comparison of differential expression results among R7/HP126.

The extra analysis will involve performing every step of the methodology for the mutagenized strain DV3 (lacking the oxytetracycline gene cluster), in addition to the ones performed among R7 and HP126. Genome comparison (step 9) and differential expression analysis (step 12) will be done between strain HP126 and strain DV3.

# Time Frame
![Table Project Management](https://github.com/user-attachments/assets/4c096c4b-4d95-4622-b226-e1b0b6176d8c)

One bottleneck for the analysis is the genome assembly, since the Flye software will take 2 hours per assembly (6h in total) and it requires many preprocessing steps to occur beforehand, while having the most recent soft deadline (07/04) in the _Appendix III: Analyses checkpoints_.

Input and output data of the analyses varies for each software at every step of the process. However, the input and output data for the main analyses are the following:

For the preprocessing the input data corresponds to raw long- and short-reads originating from genomic (DNA reads - Whole genomic sequencing) and transcriptomic (RNA-seq reads) data sequenced through Nanopore and Illumina technologies.
 
For the genomic analysis, the input for the Flye software are filtered and preprocessed ONT long reads, while the output corresponds to a final assembly file per strain containing the contigs and possibly scaffolds, an assembly graph and assembly info.

For the differential expression analysis using DESeq2, the input data corresponds to a dataset/matrix with  the number of RNA reads mapped to each annotated gene (output of Htseq), while the output data corresponds to a metadata matrix where statistical results are stored.

## Data Management Plan
As files from raw data are heavy, data will be drawn from the general UPPMAX subdirectory for Paper2 /proj/uppmax2025-3-3/Genome_Analysis/2_Beganovic_2023 at each sub step of the main analyses. A general genome analysis subdirectory will be created containing three subdirectories, one per each analysis: Preprocessing, Genomics, Transcriptomics. For each sub step analysis, the output files will be saved in its respective subdirectory.
Shell files (.sh) that are executed in terminal are scripted and stored for the overall analysis at each one of the mains steps.
Metadata will be collected from the original research article and stored on a spreadsheet as a .csv file.
The data will be organized in the working directory as follows:

![Data Organization 1](https://github.com/user-attachments/assets/ea4e3cfe-d4ba-4b52-8666-14b022c5d1f8)
![Data Organization 2](https://github.com/user-attachments/assets/ff559d66-df66-454d-9d33-5ccf73b182e8)

## Reference
Beganovic, S., Rückert-Reed, C., Sucipto, H., Shu, W., Gläser, L., Patschkowski, T., Struck, B., Kalinowski, J., Luzhetskyy, A. & Wittmann, C. (2023). Systems biology of industrial oxytetracycline production in Streptomyces rimosus: the secrets of a mutagenized hyperproducer. Microbial cell factories, 22(1), 222. doi: https://doi.org/10.1186/s12934-023-02215-x