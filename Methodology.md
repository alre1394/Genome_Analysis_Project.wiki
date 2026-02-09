# Step-by-step Workflow

The following section outlines the methodology used to achieve the project's objectives. Each step was conducted using a specific set of publicly accessible bioinformatics tools. The purpose of each step is explained, as are the required input and output files.

***

## 1. Data Processing
The preprocessing of the raw DNA and RNA sequences involved a quality control and filtering step.

1.1. Quality Control
* FastQC was used ([pre_trim_QC.sh](https://github.com/alre1394/Genome_Analysis_Project/blob/main/code/01_processing/pre_trim_QC.sh), [post_trim_QC.sh](https://github.com/alre1394/Genome_Analysis_Project/blob/main/code/01_processing/post_trim_QC.sh)) to assess the quality of the forward and reverse strands of the paired-end Illumina reads. No specific parameters were included in the analysis other than the naming of the input and output files.

1.2. Read Filtering
* Trimmomatic was used ([trimming.sh](https://github.com/alre1394/Genome_Analysis_Project/blob/main/code/01_processing/trimming.sh)) to trim the original raw data files and improve the quality of the reads for downstream analyses such as genome assembly and annotation. In this process, two parameters were specified: ILLUMINACLIP: /path/to/adapters and MINLEN (100 and 36 for DNA and RNA sequences, respectively). These parameters accounted for the removal of adapters and the filtering of sequences with a number of bases equal to or lower than the specified thresholds.

***

## 2.- Genomic Analyses

2.1. Assembly: 
* FLYE was used ([assembly.sh](https://github.com/alre1394/Genome_Analysis_Project/blob/main/code/02_genomics/assembly.sh)) to assemble the genomes of strains R7, HP126 and DV3 using long reads from Oxford Nanopore Technologies. The command was specified using standard parameters.

2.2. Polishing:
* BWA was used ([mapping_DNA.sh](https://github.com/alre1394/Genome_Analysis_Project/blob/main/code/02_genomics/mapping_DNA.sh)) to map trimmed short reads onto long-read draft genomes. BAM files were generated and converted from SAM format, and the mapped reads were sorted by read coordinates. These steps were all achieved by piping the inputs and outputs using BWA mem, samtools View and samtools Sort.

* Pilon facilitated ([polishing.sh](https://github.com/alre1394/Genome_Analysis_Project/blob/main/code/02_genomics/polishing.sh)) polishing of the long-read genome assemblies with the resulting BAM files to identify inconsistencies and contradictory information. The parameters used were:
--genome to specify the long-read draft assemblies of each strain to be polished;
--frags to specify the mapped BAM files of paired-end DNA fragments for each strain;
--output and --outdir to determine the file and folder name of the polished assembly;
--changes and --vcf to generate a list of changes and a variant call format output file.

2.3. Structural Alignment and Comparison:
* The BLASTN sequence alignment tool was used to perform a nucleotide-level homology comparison between the polished genome assemblies of strains R7 and DV3 and the polished genome of strain HP126. Several comparisons were performed ([flipped_comparisons.sh](https://github.com/alre1394/Genome_Analysis_Project/blob/main/code/02_genomics/flipped_comparisons.sh), [unflipped_comparisons.sh](https://github.com/alre1394/Genome_Analysis_Project/blob/main/code/02_genomics/unflipped_comparisons.sh), [ref_comparisons.sh](https://github.com/alre1394/Genome_Analysis_Project/blob/main/code/02_genomics/ref_comparisons.sh)) to verify the orientation of the long-read draft assemblies.
* SeqIO tools, imported from Biopython, were used ([Genome_Inversion.py](https://github.com/alre1394/Genome_Analysis_Project/blob/main/code/Genome_Inversion.py)) to invert the polished genome assemblies of strains R7 and DV3 within the Visual Studio Code environment. The script, which involves opening the FASTQ files for both polished genomes and creating a new FASTQ file with the complementary strand of each.
* The Artemis Comparison Tool (ACT) was used to visualise the alignment files and determine the structural similarities and differences between genomes.

2.4. Evaluation:
* Quast was used ([evaluation.sh](https://github.com/alre1394/Genome_Analysis_Project/blob/main/code/02_genomics/evaluation.sh)) to evaluate the unpolished and polished genome assemblies of the three strains. Parameters included were --threads 8 to increase processing speed with 8 cores, -r and -o to specify a name and directory for the output file.

2.5. Annotation:
* Prokka was used ([annotation.sh](https://github.com/alre1394/Genome_Analysis_Project/blob/main/code/02_genomics/annotation.sh)) to perform a structural annotation of the three genomes, by using the mapped DNA files to the polished assemblies. Parameters used to fine tune the annotation are --proteins, which allows the inclusion of a curated RefSeq file of _S. rimosus_ ATCC 10970 ([ATCC10970_protein_ref.faa](https://github.com/alre1394/Genome_Analysis_Project/blob/main/code/ATCC10970_protein_ref.faa)), as well as --kingdom Bacteria, --genus Streptomyces, --species rimosus, and --gram pos, which further specify the taxonomy and morphology of the categorized bacteria.

***

## 3. Transcriptomic Analyses

3.1. RNA Mapping:
* BWA and samtools were used ([mapping_RNA.sh](https://github.com/alre1394/Genome_Analysis_Project/blob/main/code/03_transcriptomics/mapping_RNA.sh)) a second time to map the paired-end RNA reads of three samples per strain against the genome assembly of strain R7. An FM-index was constructed with strain R7 as the reference, since it was expected to contain the most complete set of genomic features out of the three strains. The bwa mem feature was used to map the forward and reverse reads of each sample to the reference genome. The samtools view feature was used to convert the resulting SAM file into BAM format, which was sorted and finally indexed with samtools sort and index, respectively.

3.2. Feature Counting
* HTSeq was used ([read_count.sh](https://github.com/alre1394/Genome_Analysis_Project/blob/main/code/03_transcriptomics/read_count.sh)) to count the number of mapped RNA reads of each sample that match annotated features in the genome of strain R7. The parameters specified for the algorithm are -f bam, to indicate the input format for the mapped file, -r pos to indicate that reads are ordered by position in the BAM files, -t CDS to specify the predominant feature type present in the annotation file, and -i ID to specify the features identificator in the annotated file. For each strain and all of its samples, mapped RNA files were matched against the annotation file (.GFF) obtained from the flipped, polished genome of strain R7, resulting in tabular format (.txt) files containing the raw data counts of each feature, with special counters at the end.

3.3. Differential Expression:
* DESeq2 was used ([DifferentialExpressionAnalysis.R](https://github.com/alre1394/Genome_Analysis_Project/blob/main/code/DifferentialExpressionAnalysis.R)) to perform a differential expression analysis of the adequately counted features in RStudio. For this, the input consists of the previously obtained .txt files, without the special counters. The script found in the repository involves importing, preparing and analyzing the data. First, the generation of two data matrixes with raw counts for both comparative analyses (R7 vs HP126 and HP126 vs DV3), placing feature IDs in rows and sample IDs in columns. Then, the creation of DESeq2 objects and specifying the experimental designs, in which strain names are categorical variables of type factor for each one of the respective samples and strain HP126 is regarded as the control. Finally, evaluation and identification of differentially expressed CDS was done by wrangling the resulting DESeq2 matrixes, while quality control and visual presentation of the results was carried out by was creating PCA plots, heatmaps and enhanced volcano plots.