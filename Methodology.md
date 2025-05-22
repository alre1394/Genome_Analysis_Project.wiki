# Step-by-step 

## 1.- Preprocessing of short Illumina reads
* FASTQC: Performed to asses the quality of short DNA and RNA Illumina reads before and after trimming
* Trimmomatic: To trim adapters and low quality base calls from the short raw reads. The parameters included were ILLUMINACLIP:/path/to/adapters, Although leading and trailing parameters could have been used to remove low quality base calls at the begining and end of sequences, 

## 2.- Genome Assembly, Evaluation and Annotation
* FLYE was used to assemble the genomes of strains R7, HP126 and DV3
* Genomes of _S. rimosus_ R7 and DV3 were flipped due to reverse orientation of their assemblies (observe PASTE LINK) 
* Prokka Used for structural annotation of the three genomes, by using the mapped RNA reads (BWA output) and polished assemblies ()
## 3.- 
