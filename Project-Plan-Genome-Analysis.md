The original research article carries out a whole multiomics analysis of Streptomyces rimosus, with the aim of drawing insight into the molecular, metabolic and regulatory, mechanisms involved in high-level biosynthesis of oxytetracycline. Therefore, an initial comparison is carried out between a wild-type strain Streptomyces rimosus R7 and the hyperproducer S. rimosus HP126. 

Additionally, the research article aims to apply this new insigths drawn into the overproduction of novel heterologous polyketides. To accomplish this, it performs a comparative metagenomic analysis of the wild-type strain Streptomyces rimosus R7 to S. rimosus HP126 Δv3 (DV3), a novel microbial chassis strain obtained as a mutant of the original strain without the oxytetracycline biosynthesis gene cluster. 

Therefore, the aim of this project is to carry out a genomic and transcriptomic analysis to pinpoint molecular differences in oxytetracycline biosynthesis between the wild-type strain (R7) and the overproducing derivative strain (HP126).

The questions that will be answered during the project are:

•	Which genomic differences (small and large-scale mutations; base substitutions, indels, chromosomal rearrangements; inversions, translocations) can be found between found bacterial strains?

•	How is the oxytetracycline gene cluster different from one strain and the other? If so, do differences at the genomic level coincide with transcriptomic differences, regarding differential gene expression of the oxytetracycline biosynthesis gene cluster?

The methodological step-by-step procedure, including basic analysis and the extra comparative analysis, is the following:

•	Preprocessing of reads:
1.	Anterior Quality Control of DNA and RNA Illumina short- and long-reads for each bacterial strain with FastaQC. 15min for RNA, 2 cores. 1 min for DNA, 2 cores.
2.	Preprocessing of short DNA and RNA Illumina-reads for each bacterial strain through Trimmomatic. <5 min per DNA sample, 2 cores. <15 min per RNA sample, 2 cores.
Trimming the original raw data to accelerate the annotation process. Involves removal of adapters and low-quality base calls. 
3.	Preprocessing of long-read of Oxford Nanopore Technologies (ONT) data using Porechop 1.5h, 2 cores.
4.	Posterior Quality Control of DNA and RNA Illumina short- and long-reads for each bacterial strain with FastaQC. 15 min for RNA, 2 cores. 1 min for DNA, 2 cores.

•	Genome assembly: 
5.	For each strain (S. rimosus R7, S. rimosus HP126, S. rimosus DV3), perform de novo genome assembly of Nanopore long reads using Flye 2 h, 2 cores.
6.	DNA mapping using the Illumina DNA short reads. Aligning assemblies to reference using BWA. < 10 min, 2 cores for DNA paired end reads.
7.	Assembly polishing using DNA mapping output (.bam file) and short Illumina DNA reads as input to identify inconsistencies and contradictory information with Pilon. < 5 min, 2 cores.
8.	Assembly evaluation (quality assessment) for each bacterial genome and its respective reference genome using Quast < 1 min, 2 cores
9.	Genome annotation of each bacterial genome using Prokka. < 10 min, 2 cores.
10.	Synteny Comparison of DV3 and HP126 genomes to R7 using MUMmerplot. < 1 min, 2 cores.
11.	Genome comparison of DV3 vs R7 and HP126 vs R7, using BLAST and visualization with Artemis Comparison Tool (ATC). <1 min, 2 cores.

•	Transcriptomic and differential expression analysis:
12.	Mapping bacterial genomes with respective RNA reads using BWA. RNA pair-end reads < 15min/sample, 2 cores.
13.	Counting RNA reads mapped to the genome assembly with Htseq (as output is easier to load in R to use Desesq2 afterwards). ~30 min/sample, 2 cores.
14.	Running differential expression analysis of the oxytetracycline hyperproducer S. rimosus HP126 and the mutant S. rimosus DV3 (without the gene cluster) compared to the wild-type strain R7, using DESeq2.
15.	Interpretation and comparison of differential expression results between HP126/R7 and DV3/R7.



Data Management Plan

As files from raw data are big, data will be drawn from the general UPPMAX subdirectory for Paper2 /proj/uppmax2025-3-3/Genome_Analysis/2_Beganovic_2023 at each sub step of the main analyses. A general genome analysis subdirectory will be created containing three subdirectories, one per each analysis: Preprocessing, Genomics, Transcriptomics. For each sub step analysis, the output files will be saved in its respective subdirectory.
Shell files (.sh) that are executed in terminal are scripted and stored for the overall analysis at each one of the mains steps.

