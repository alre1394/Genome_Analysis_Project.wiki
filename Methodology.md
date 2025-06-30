# Step-by-step 

## 1.- Preprocessing of short Illumina reads
* FastQC: Performed to asses the quality of short DNA and RNA Illumina reads before and after trimming. No specific parameters were included for this software more than for input and output naming.
* Trimmomatic: Trimming the original raw data to accelerate the annotation process, it involves the removal of adapters and low-quality base calls. The parameters specified were ILLUMINACLIP:/path/to/adapters and MINLEN of 100 and 36 for DNA and RNA respectively, in order to remove sequences with number of bases equal or lower than this thresholds.

## 2.- Genome Assembly, Evaluation and Annotation
* Flye was used to assemble the genomes of strains R7, HP126 and DV3 with Nanopore long reads and standard parameters.
* Polishing with Pilon by using the mapped DNA bam files with short Illumina DNA reads as input to identify inconsistencies and contradictory information.
* Comparing polished assemblies to the reference genomes through BLASTN, sequence alignment tool, and visualizing the output comparisons with ACT.
* Genomes of _S. rimosus_ R7 and DV3 were flipped due to reverse orientation of their assemblies with SeqIO in Biopython.
* Prokka was used for structural annotation of the three genomes, by using the mapped RNA reads (BWA output) to the polished assemblies. Additional parameters specified in the code to fine tune the annotation were were --proteins, which allows the inclusion of a curated reference of protein sequences of _S. rimosus_ ATCC 10970, --kingdom Bacteria, --genus Streptomyces, --species rimosus, and --gram pos which specify respectively the bacterial kingdom, the genus, species and Gram type of the bacterial species used.
## 3.- Transcriptomic Analysis
* BWA for mapping both forward and reverse short Illumina RNA reads of three samples to a reference genome annotation (.gff file) obtained through Prokka. The flipped polished genome of strain R7 was used as a reference for indexing as it is to be the most complete of the three, while HP126 and DV3 are mutants of the former.
* Htseq was used specifying the parameters for --mode union, to consider the union of all sets of features that overlap a specific position (considered to be useful for most cases according to the documentation), -f -bam to indicate the input format for the mapped file, -t CDS to specify the feature type to be used (since annotation of most features by PROKKA was of CDS), -i ID to specify the feature ID. All mapped files of RNA reads to R7s polished genome were used against the R7 annotation of the flipped polished genome (.gff file).
* DESeq2 was used to analyze the differential expression of the correctly counted features from the previous step. The code provided is also provided in the repository. DESeq2 receives raw data counts, for which the read count text files for each sample were loaded in Rstudio. Data matrixes were created for both comparative analyses (R7 vs HP126 and HP126 vs DV3). DESeq2 object matrixes were then created by asigning the gene ID to the row names and sample ID of each strain to the column name, specifying a condition in which three samples per strain are labeled according to the strain name as factors. For visual analysis of the differential expression, a PCA, heatmap and volcano plot were included. 

