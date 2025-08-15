# Step-by-step 

***

## 1.- Quality Control of Illumina Reads
Preprocessing of the raw DNA and RNA sequences comprised a quality control and filtering step:

1.1- Quality Control
* FastQC was used to assess the quality of the forward and reverse strand of the paired-end short Illumina reads. No specific parameters were included for the analysis other than naming input and output files.

1.2- Read Filtering
* Trimmomatic was used to trim the original raw data files and improve the quality of the reads for downstream analyses, such as genome assembly and annotation. Two parameters were specified in this process, specifically ILLUMINACLIP:/path/to/adapters and MINLEN (100 and 36 for DNA and RNA sequences respectively), which accounted for the removal of adapters and filtering of sequences with number of bases equal or lower than the specified thresholds.

***

## 2.- Genomic Analyses

2.1- Assembly: 
- FLYE was used to assemble the genomes of strains R7, HP126 and DV3 with Oxford Nanopore Technology long reads, and the command was specified with standard parameters.

2.2- Polishing:
- BWA was used to map the trimmed short reads to the long read draft genomes. BAM files were generated, converted from SAM to BAM format and mapped reads sorted by read coordinates, with the BWA mem, samtools view and samtools sort features, respectively.
- Pilon was used to polish the long read genome assemblies with the resulting BAM files from the previous step to identify inconsistencies and contradictory information. The parameters were --genome, to specify the long read draft assemblies of each strain to be polished, --frags, to specify the mapped BAM files of paired-end DNA fragments for each strain, --output and --outdir, to determine the file and folder name of the polished assembly, --changes and --vcf to generate a list of changes and variant calling file in the output file.

2.3- Structural Alignment and Comparison:
- BLASTN, sequence alignment tool, was used to perform a nucleotide-level homology comparison between the polished genome assemblies of strains R7 and DV3 against the polished genome of strain HP126.
- SeqIO tools from Biopython were used to invert the polished genome assemblies of strains R7 and DV3 in the Visual Studio Code environment. The script is provided in the code repository, and it involves opening the fasta files for both polished genomes and creating a new fasta file with the complement strand of each, named "strain_genome_polished_flipped.fasta".
- Artemis Comparison Tool (ACT) was used to visualize alignment files and determine structural similarities and difference between the genomes.

2.4- Evaluation:
- Quast was used to evaluate the unpolished and polished genome assemblies of the three strains. Parameters included were --threads 8 to increase processing speed with 8 cores, -r and -o to specify a name and directory for the output file.

2.5- Annotation:
- Prokka was used for structural annotation of the three genomes, by using the mapped DNA files to the polished assemblies. Parameters used to fine tune the annotation are --proteins, which allows the inclusion of a curated RefSeq file of _S. rimosus_ ATCC 10970 (found in the files section of the repository), as well as --kingdom Bacteria, --genus Streptomyces, --species rimosus, and --gram pos, which further specify the taxonomy and morphology of the categorized bacteria.

***

## 3.- Transcriptomic Analyses

3.1- RNA Mapping:
- BWA and samtools were used a second time to map the paired-end RNA reads of three samples per strain against the genome assembly of strain R7. An FM-index was constructed with strain R7 as the reference, since it is the most complete out of the three strains. The bwa mem feature was used to map the forward and reverse reads of each sample to the reference genome. The samtools view feature was used to convert the resulting SAM file into BAM format, which was sorted out with samtools sort, and the sorted file indexed with samtools index.

3.2- Feature Counting
- HTSeq was used to count the number of mapped RNA reads of each sample that match annotated features in the genome of strain R7. The parameters specified for the algorithm are -f bam, to indicate the input format for the mapped file, -r pos to indicate that reads are ordered by position in the BAM files, -t CDS to specify the predominant feature type present in the annotation file, and -i ID to specify the ID of features present in the annotated file. For each strain and all of its samples, mapped RNA files were matched against the annotation file (.GFF) obtained from the flipped, polished genome of strain R7, resulting in tabular format (.txt) files containing the raw data counts of each feature, with special counters at the end.

3.3- Differential Expression:
- DESeq2 was used in the Rstudio environment to perform a differential expression analysis of the adequately counted features in RStudio. For this, the input consists of the previously obtained .txt files, without the special counters. The script found in the repository involves importing, preparing and analyzing the data. First, the generation of two data matrixes with raw counts for both comparative analyses (R7 vs HP126 and HP126 vs DV3), placing feature IDs in rows and sample IDs in columns. Then, the creation of DESeq2 objects and specifying the experimental designs, in which strain names are categorical variables of type factor for each one of the respective samples and strain HP126 is regarded as the control. Finally, evaluation and identification of differentially expressed CDS was done by wrangling the resulting DESeq2 matrixes, while quality control and visual presentation of the results was carried out by was creating PCA plots, heatmaps and enhanced volcano plots.