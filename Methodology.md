# Step-by-step 

## 1.- Preprocessing of short Illumina reads
* FastQC: Performed to asses the quality of short DNA and RNA Illumina reads before and after trimming
* Trimmomatic: Trimming the original raw data to accelerate the annotation process, it involves the removal of adapters and low-quality base calls. The parameters specified were ILLUMINACLIP:/path/to/adapters.

## 2.- Genome Assembly, Evaluation and Annotation
* Flye was used to assemble the genomes of strains R7, HP126 and DV3 with Nanopore long reads
* Genomes of _S. rimosus_ R7 and DV3 were flipped due to reverse orientation of their assemblies. 
* Prokka was used for structural annotation of the three genomes, by using the mapped RNA reads (BWA output) to the polished assemblies.
## 3.- Transcriptomic Analysis
* Htseq was used specifying the parameters for --mode union, to consider the union of all sets of features that overlap a specific position, -f -bam to indicate the input format for the mapped file, -t CDS to specify the feature type to be used (since annotation of most features by PROKKA was of CDS), -i ID to specify the feature ID.

