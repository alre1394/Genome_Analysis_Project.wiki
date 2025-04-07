# Systems biology of industrial oxytetracycline production in _Streptomyces rimosus_: the secrets of a mutagenized hyperproducer

The original research article carries out a whole multiomics analysis of _S. rimosus_, with the aim of drawing insight into the molecular, metabolic, and regulatory mechanisms involved in high-level biosynthesis of oxytetracycline. Therefore, an initial comparison is performed between a wild-type strain _Streptomyces rimosus_ R7 and the hyperproducer _S. rimosus_ HP126. 

Additionally, the research article aims to apply this new insigths drawn into the overproduction of novel heterologous polyketides. To accomplish this, it performs a comparative metagenomic analysis of the wild-type strain _S. rimosus_ R7 to _S. rimosus_ HP126 Δv3 (DV3), a novel microbial chassis strain obtained as a mutant of the original strain without the oxytetracycline biosynthesis gene cluster. 

Therefore, the aim of this project is to carry out a genomic and transcriptomic analysis to pinpoint molecular differences in oxytetracycline biosynthesis between the wild-type strain (R7) and the overproducing derivative strain (HP126).

The questions that will be answered during the project are:

•	Which genomic differences (small and large-scale mutations; base substitutions, indels, chromosomal rearrangements; inversions, translocations) can be found between found bacterial strains?

•	How is the oxytetracycline gene cluster different from one strain and the other? If so, do differences at the genomic level coincide with transcriptomic differences, regarding differential gene expression of the oxytetracycline biosynthesis gene cluster?

The methodological step-by-step procedure, including basic analysis and the extra comparative analysis, is the following:

•	Preprocessing of reads:

1. Anterior Quality Control (QC) of DNA and RNA Illumina short- and long-reads for each bacterial strain with FastaQC.

2. Preprocessing of short DNA and RNA Illumina-reads for each bacterial strain through Trimmomatic. Trimming the original raw data to accelerate the annotation process. Involves removal of adapters and low-quality base calls. 

3. Preprocessing Oxford Nanopore Technologies (ONT) long-read data using Porechop.

4. Posterior QC of DNA and RNA Illumina short- and long-reads for each bacterial strain with FastaQC.

•	Genomics:

5. For each strain (R7, HP126, DV3), perform a _de novo_ genome assembly with Nanopore long reads using Flye.

6. DNA mapping using the Illumina DNA short reads. Aligning assemblies to reference using BWA.

7. Assembly polishing using DNA mapping output (.bam file) and short Illumina DNA reads as input to identify inconsistencies and contradictory information with Pilon.

8. Assembly evaluation (quality assessment) for each bacterial genome and its respective reference genome using Quast.

9. Genome annotation of each bacterial genome using Prokka.

10. Synteny Comparison of DV3 and HP126 genomes to R7 using MUMmerplot.

11. Genome comparison of DV3 vs R7 and HP126 vs R7, using BLAST and visualization with Artemis Comparison Tool (ATC).

•	Transcriptomic and differential expression analysis:

12.	Mapping bacterial genomes with respective RNA reads using BWA.

13.	Counting RNA reads mapped to the genome assembly with Htseq (as output is easier to load in R to use Desesq2 afterwards).

14.	Running differential expression analysis of the oxytetracycline hyperproducer HP126 and the mutant DV3 (without the gene cluster) compared to the wild-type strain R7, using DESeq2.
15.	Interpretation and comparison of differential expression results between HP126/R7 and DV3/R7.

The extra analysis involves a genome comparison, QC and differential expression between strains R7 and DV3, in addition to the ones performed for and among R7 and HP126. 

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