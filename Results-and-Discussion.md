
***
# 1.- Data Processing
## 1.1- Quality control pre- and post-trimming - FastQC
Quality control of the short DNA and RNA Illumina reads was carried out through FastQC.

### DNA
Regarding the quality evaluation of the raw DNA sequences, all three strains produced adequate per base sequence quality plots for the forward DNA sequence, with reliable distributions of quality scores that fell on the higher scoring interval (Q28 <) for the majority of nucleotide positions (< 264th bp). Meanwhile, all three strains produced lower quality plots for the reverse DNA sequence. A longer fraction of the reverse read tails, specifically at nucleotide positions over 214th bp, showed a distribution of quality scores that fell on the lower scoring interval of Q20. The per base sequence quality plots for the forward and reverse reads of strain R7 are used as examples and shown in figures 1 and 2.

**Figure 1: Pre-trimming per base sequence quality plot of forward DNA reads**
<img src="https://github.com/user-attachments/assets/1b729daf-029c-40fe-8238-77cdd3d820b7" width=50% height=50%>

**Figure 2: Pre-trimming per base sequence quality plot of reverse DNA reads**
<img src="https://github.com/user-attachments/assets/882a9b91-4793-44c2-a0e9-12858da0dcc1" width=50% height=50%>

After the trimming process there were minor improvements and almost unnoticeable changes on the quality scores of base calls in the short DNA Illumina reads, with most falling on the higher scoring interval.
Once again, the per sequence quality plots for the forward and reverse reads of strain R7 are used as examples and shown in the next figures.

**Figure 3: Post-trimming per base sequence quality plot of forward DNA reads**
<img src="https://github.com/user-attachments/assets/74dd3a84-ccac-41ab-beb5-34e7cbf3cf91" width=50% height=50%>

**Figure 4: Post-trimming per base sequence quality plot of reverse DNA reads**
<img src="https://github.com/user-attachments/assets/c75b06f1-a78f-4a41-b6d8-eb6ff9b1b9a1" width=50% height=50%>

Additionally, the per sequence quality score distribution showed outstanding average quality scores for every strain, both in the forward and reverse reads. According to the average Phred scores of each sequence most reads had an average quality of Q32 or above. Examples for the forward and reverse reads of strain R7 are present in figures 5 and 6. 

**Figure 5: Post-trimming per sequence quality plot of forward DNA reads**
<img src="https://github.com/user-attachments/assets/62bf5aa4-ea0b-464a-bb44-4aecb06933a7" width=50% height=50%>

**Figure 6: Post-trimming per sequence quality plot of reverse DNA reads**
<img src="https://github.com/user-attachments/assets/cb0c8ee3-d15d-47c4-a9bb-be4db6f41feb" width=50% height=50%>

Furthermore, a summary table with the basic quality statistics of the DNA sequences  pre- and post-trimming is shown below in tables 1 and 2. These include the paired-end reads that remained after the trimming process, as these are the only ones relevant for posterior analyses, such as genome polishing.

**Table 1: Summary of DNA sequence statistics pre-trimming**

| _S. rimosus_ strain | Sequence ID   | Total Sequences | % GC | Sequence Length (bp) |
| ------------------- | ------------- | --------------- | ---- | -------------------- |
|          R7         | SRR24413071_1 |    1,433,028    |  71  |        100-300       |
|                     | SRR24413071_2 |    1,433,028    |  72  |        100-300       |
|         HP126       | SRR24413065_1 |    1,183,170    |  71  |        100-300       |
|                     | SRR24413065_2 |    1,183,170    |  72  |        100-300       |
|          DV3        | SRR24413080_1 |    1,073,650    |  72  |        100-300       |
|                     | SRR24413080_2 |    1,073,650    |  72  |        100-300       |

**Table 2: Summary of DNA sequence statistics post-trimming**

| _S. rimosus_ strain |          Sequence ID       | Total Sequences | % GC | Sequence Length (bp) |
| ------------------- | -------------------------- | --------------- | ---- | -------------------- |
|          R7         | SRR24413071_forward_paired |    1,387,404    |  71  |        100-300       |
|                     | SRR24413071_reverse_paired |    1,387,404    |  72  |        100-300       |
|         HP126       | SRR24413065_forward_paired |    1,150,059    |  71  |        100-300       |
|                     | SRR24413065_reverse_paired |    1,150,059    |  72  |        100-300       |
|          DV3        | SRR24413080_forward_paired |    1,039,260    |  72  |        100-300       |
|                     | SRR24413080_reverse_paired |    1,039,260    |  72  |        100-300       |

As shown on the tables, the total sequence length for each read was almost similar and above 1,000,000 after trimming, probably because of the low stringency of the parameters used for Trimmomatic (ILLUMINACLIP and MINLEN), which may explain the lack of noticeable improvements to the quality statistics of most DNA reads. Including the LEADING and TRAILING parameters could help remove low quality base calls at the begining and at end of the sequences, respectively, while adding SLIDINGWINDOW:4:20 would help deal with low quality base calls located in the middle of the sequences. The lack of major improvements could also be explained by the preprocessed nature of the raw reads used by the original research article. However, forward and reverse reads showed good quality metrics overall which guarantees it's use in subsequent steps, such as genome polishing and mapping.

### RNA
In the case of RNAseq data, the quality of forward and reverse across all samples and strains was high even before trimming, and once again showed minor to no improvements after filtering the reads. These produced quality plots as the ones presented below for sample ID SRR24516464 of strain R7. In general, there was high per base quality scores across all bases, as shown by their per base quality distributions (Figures 8, 9, 10, 11), and almost all sequences reached high average quality scores equal or above Q34, as shown by their per sequence quality distribution after trimming (Figure 11 and 12). For both forward and reverse reads, base calls at the majority of nucleotide positions had average quality scores that fell on the higher scoring interval (Q28 <). Notably, the quality score variation per base was larger for reverse reads than for forward reads across all samples, with some samples having base quality scores that fell on the mid or lower range interval (Q20 - Q28, < Q20). Furthermore, despite the low stringency of the trimming process, it slightly evened out the variation in the quality distribution of base calls for this specific sample of strain R7 (Figures 8 and 10), which, however, wasn't consistent across all samples.

**Figure 7: Pre-trimming per base sequence quality plot of forward RNA reads**
<img src="https://github.com/user-attachments/assets/c4515bbb-2a6f-4e2e-9699-448f9ff4856e" width=50% height=50%>

**Figure 8: Pre-trimming per base sequence quality plot of reverse RNA reads**
<img src="https://github.com/user-attachments/assets/30ba624a-3595-4006-8607-88427d4d8994" width=50% height=50%>

**Figure 9: Post-trimming per base sequence quality plot of forward RNA reads**
<img src="https://github.com/user-attachments/assets/6fb72760-cabf-4d1d-978f-a23723e70ec1" width=50% height=50%>

**Figure 10: Post-trimming per base sequence quality plot of reverse RNA reads**
<img src="https://github.com/user-attachments/assets/0dcc13f2-871a-4ebc-a688-25f9be98fe70" width=50% height=50%>

Again, the per sequence quality score distribution of forward and reverse reads for strain R7 are shown in figures XX and XX.

**Figure 11: Post-trimming per sequence quality plot of forward RNA reads**
<img src="https://github.com/user-attachments/assets/7dd8e985-ac73-4763-83c1-5cf8e7ddfb73" width=50% height=50%>

**Figure 12: Post-trimming per sequence quality plot of reverse RNA reads**
<img src="https://github.com/user-attachments/assets/f3a665b2-0c8f-42b3-ba56-11ec7b1c493f" width=50% height=50%>

Finally, basic statistics were verified, showing that all samples per strain had initial RNA sequence length of 25 - 75 bases, total sequence count within 9,000,000 - 11,000,000, %GC content of ~60% and 0 sequences flagged as poor quality. Across the different samples and strains, trimming caused a small drop in sequence count, while sequence lengths changed to 36 - 75 bases.

***
# 2.- Genomic Analyses
## 2.1- _De Novo_ Genome Assembly - FLYE
Long read genome assemblies were constructed for each strain with Flye and the main statistics can be seen in table 3. As presented, the assembly of strain R7 had a total length of 9,647,712 bp across 2 contigs and an N50 of 9,355,310, strain HP126 had a total length of 8,766,746 spanning 4 contigs and an of N50 6,991,808, while the assembled genome of strain DV3 had a total length of 8,779,498 along 4 contigs and an N50 of 7,004,539.

According to the statistics, every assembly was highly contiguous, with the largest contigs covering almost the entire assembly length, as shown by N50 values close to the total length. Additionally, the assembled genomes had high coverage, with a mean of x222 and most of them over x100, indicating that on average each base in the assembled genome is covered at least 100 times by the sequenced reads. Since the expected bacterial genomes are simpler and shorter than eukaryotic genome, and the obtained coverage levels are comparatively higher than the level expected for good quality long read assemblies (x35), it can be considered that the resulting assemblies are highly accurate and reliable for further downstream analyses.

Compared to the article, all genome assemblies should have resulted in two contigs, one for the linear chromosome and one for the circular plasmid, however, the only one that produced this result was the wild-type strain, while the assemblies of strains HP126 and DV3 had double the amount. One explanation could be disparities in the strategies and software employed. While the present results were obtained with one long read assembler, FLYE, the article used a combination of long and short read assemblers, including FLYE, CANU and NEWBLER. Also, even though the genome assemblies of strains HP126 and DV3 are divided in a higher number of contigs than the wild-type counterpart, showing greater fragmentation, this may inevitably be an effect of genetical manipulation of their genomes, which involved the introduction and deletion of specific gene clusters for oxytetracycline and bhimamycin biosynthesis. Cutting the genome in different sites may introduce errors and inconsistencies, like unintended breaks or rearrangements, that may challenge the overlap identification and assembly process. 

**Table 3: Metrics of each _de novo_ genome assembly**
| _S. rimosus_ strain | Contig ID |    Length   |   Cov.   |  Circular.  |   Repetitive.  |  Multiplic.  |    Alt. group     | Graph path |
| ------------------- | --------- | ----------- | -------- | ----------- | -------------- | ------------ | ----------------- | ---------- |
|          R7         | Contig_3  |  9,355,310  |   227    |      No     |       No       |      1       |         *         | *,2,3,-2,* |
|                     | Contig_1  |   292,402   |   377    |      No     |       No       |      2       |         *         |   *,1,*    |
|         HP126       | Contig_1  |  6,991,808  |   168    |      No     |       No       |      1       |         *         |   *,3,1    |
|                     | Contig_4  |  1,053,786  |   167    |      No     |       No       |      1       |         *         |   *,3,4    |
|                     | Contig_3  |   550,785   |   340    |      No     |       Yes      |      2       |         *         |    *,3     |
|                     | Contig_2  |   170,367   |   244    |      No     |       No       |      1       |         *         |    2,*     |
|          DV3        | Contig_2  |  7,004,539  |    93    |      No     |       No       |      1       |         *         |  -3,2,4,*  |
|                     | Contig_3  |  1,032,000  |   197    |      No     |       Yes      |      2       |         *         |     3      |
|                     | Contig_4  |   550,827   |   291    |      No     |       Yes      |      2       |         *         |    4,*     |
|                     | Contig_1  |   192,132   |   118    |      No     |       No       |      1       |         *         |   *,1,3    |

## 2.2- Assembly Polishing - Pilon

The Pilon tool aims to find inconsistencies in the draft long-read assemblies by filling gaps through overlapping mapped alignments of short Illumina reads to the draf assembly. For each strain, the corrections from lengthier to shorter contig were the following:

R7:
* Contig_3: 66 SNPs, 0 ambiguous bases, 5754 small insertions, 16 small deletions. Fixed 77 contig continuity breaks.
* Contig_1: 1 SNP, 0 ambiguous bases, 159 small insertions, 1 small deletion. Fixed 3 contig continuity breaks.
* Total: 5997 small-scale structural variants (67 SNPs, 0 ambiguous bases, 5913 small insertions, 17 small deletions), 80 contig continuity corrections without changing contig number.

HP126:
* Contig_1: 45 SNPs, 0 ambiguous bases, 3990 small insertions, 8 small deletions. Fixed 65 contig continuity breaks
* Contig_4: 2 SNPs, 0 ambiguous bases, 585 small insertions, 3 small deletions. Fixed 3 contig continuity breaks.
* Contig_3: 4 SNPs, 0 ambiguous bases, 327 small insertions, 0 small deletions. Fixed 1 contig continuity breaks.
* Contig_2: 3 SNPs, 0 ambiguous bases, 92 small insertions, 1 small deletion. Fixed 1 contig continuity breaks.
* Total: 5960 small-scale structural variants (54 SNPs, 0 ambiguous bases, 4994 small insertions, 12 small deletions), 70 contig continuity corrections without changing contig number.

DV3:
* Contig_2: 31 SNPs, 0 ambiguous bases, 3208 small insertions, 19 small deletion. Fixed 51 contig continuity breaks.
* Contig_3: 1 SNPs, 0 ambiguous bases, 566 small insertions, 2 small deletions. Fixed 7 contig continuity breaks.
* Contig_4: 3 SNPs, 0 ambiguous bases, 298 small insertions, 0 small deletions. Fixed 0 contig continuity breaks.
* Contig_1: 3 SNPs, 0 ambiguous bases, 77 small insertions, 0 small deletions. Fixed 1 contig continuity breaks.
* Total: 4208 small-scale structural variants (38 SNPs, 0 ambiguous bases, 4149 small insertions, 21 small deletions), 59 contig continuity corrections without changing contig number.

Pilon was successful in correcting small structural variants for each genome without major alterations in structure integrity, as contig number for all strains was mantained.
 
## 2.3- Genome Comparison and Visualization - BLASTN and ACT
In order to pinpoint genomic differences between strains, two pairwise sequence alignments were carried out. These allowed comparisons between the polished genomes of strains R7 and DV3 against strain HP126, which were later visualized through ACT. Initial inspection pointed to some assemblies having inverted orientations, since almost the entirety of the genomes matched opposite positions with high identity percentages (Figures 13 and 14).

**Figure 13: Visualization of BLASTN comparison between genome assemblies of strains R7 and HP126**
<img src="https://github.com/user-attachments/assets/80da4c46-f2df-4e15-9db3-1cfe792192f1" width=50% height=50%>

**Figure 14: Visualization of BLASTN comparison between genome assemblies of strains DV3 and HP126**
<img src="https://github.com/user-attachments/assets/2e0b8402-4084-4b9b-9385-74309e9032b9" width=50% height=50%>

Then, to identify which assemblies had inverted orientations, comparisons were carried out between the polished assembly of each strain against its respective raw reference assembly (provided by the original research article), which yielded the results obtained in Figures 15, 16 and 17.

**Figure 15: Visualization of BLASTN comparison for strain R7**

<img src="https://github.com/user-attachments/assets/421620ad-c789-43e9-bebf-f4ce08a53e20" width=50% height=50%>

**Figure 16: Visualization of BLASTN comparison for strain HP126**

<img src="https://github.com/user-attachments/assets/2f540ec0-6872-4201-b1fb-df58e458fdaa" width=50% height=50%>

**Figure 17: Visualization of BLASTN comparison for strain DV3**

<img src="https://github.com/user-attachments/assets/66df1dad-b04a-44a8-a512-b42e9b0bb3b4" width=50% height=50%>

As shown by the ACT visualizations, the genomes of strains R7 and DV3 were completely inverted when aligned to their respective raw reference, as almost the whole span of the assemblies matched opposite positions. Therefore, both assemblies were reversed through SEQio tools and used in downstream analyses. Finally, sequence alignments between the flipped genomes of strain R7 and DV3 against the unflipped genome of HP126 produced the following schematics:

**Figure 18: Visualization of BLASTN comparison between genome assemblies of strains R7 and HP126**
<img src="https://github.com/user-attachments/assets/fb733cda-8b02-43c4-833a-42606c1bf2c6" width=50% height=50%>

**Figure 19: Visualization of BLASTN comparison between genome assemblies of strains DV3 and HP126**
<img src="https://github.com/user-attachments/assets/bbf66580-4941-4390-aa11-8f6a91ba684e" width=50% height=50%>

Here, the genomes of strains R7 and HP126 are located on top and bottom of the graph. As observed on the ACT alignment maps, there are large-scale structural rearrangements in the genome of strain HP126, including duplicated and repetitive sequences as well as inversions. For instance, many segments from contig 3 in strain R7 overlap the initial region of contig 1 in strain HP126, as there are many crossed alignments of large sequence blocks to one particular region in the genome of strain HP126. Also, an inverted and translocated DNA sequence, representing a long inverted repeat, of 699.19 kb is present at the start of it's linear chromosome (blue diagonal line), which was originally positioned at the terminal region of strain's R7 chromosome. Additionally, strain HP126 has a considerably smaller genome size with many segments on contig 1 having been deleted, originally present on strain R7. These results coincide with the discoveries made by the authors, including many deleted segments of intermediate regions, as well as inversions and duplications of large sequences blocks, including one termed region 5 of 700.2 kb. Meanwhile, as expected for strain DV3, the overall genomic structure remains similar to strain HP126, with scattered small indels and no major rearrangements. 

Going forward, the reversed assemblies of strains R7 and DV3 were used for downstream analyses, including genome evaluation, structural annotation, and transcriptomic analyses.

## 2.4- Assembly Evaluation - Quast
The quality of both polished and unpolished genome assemblies were assessed through QUAST, by comparing them against the assemblies obtained in the research article. The resulting metrics and statistics are shown in table 4. Consistently, every assembly had a LG50 value of 1 and an unchanged genome fraction percentage above 80%, indicating great assembly contiguity and completeness, as the achieved contigs cover the reference genome in almost its entirety. Meanwhile, the GC content approximates 72%, which is the standard for the linear chromosome of _S. rimosus_.

Finally, error rates recorded from the resulting Quast report are visible in table 5. Notably, polishing reduced both the rate of mismatches and indels per 100 kbs for all genomes, being especially effective in reducing the amount of indels. In general, duplication rates were low (~ 1) for unpolished and polished assemblies, indicating that the contigs have low redundancy and reliably cover different sections of each genome. Overall, Pilon properly corrected inconsistencies in the draft long-read assemblies without major changes in contig structure.

**Table 4: Summary of Quast evaluation statistics**
| _S. rimosus_ strain |  Quality   | Contigs | Total Length (bp) |   NGA/NG/NA50   | LGA/LG/LA50 | Genome Fraction (%) | GC (%) | 
| ------------------- | ---------- | ------- | ----------------- |   -----------   | ----------- | ------------------- | ------ |
|          R7         | Polished   |    2    |     9,653,987     |    9,361,409    |      1      |         99.93       |  71.89 |
|                     | Unpolished |    2    |     9,647,712     |    9,355,310    |      1      |         99.93       |  71.87 |
|         HP126       | Polished   |    4    |     8,772,043     |    6,996,068    |      1      |         90.95       |  72.00 |
|                     | Unpolished |    4    |     8,766,746     |    6,991,808    |      1      |         90.95       |  71.99 |
|          DV3        | Polished   |    4    |     8,783,893     |    7,007,948    |      1      |         80.76       |  72.00 |
|                     | Unpolished |    4    |     8,779,498     |    7,004,539    |      1      |         80.76       |  71.89 |

**Table 5: Error rates in genome assemblies**
| _S. rimosus_ strain |  Quality   | Mismatches | Indels | Mismatches/100kbp | Indels/100kbp |  Duplication Ratio  |
| ------------------- | ---------- | ---------- | ------ | ----------------- | ------------- |  -----------------  |
|          R7         | Polished   |     17     |   183  |        0.18       |      1.9      |          1          |
|                     | Unpolished |     61     |  5988  |        0.63       |     62.03     |        0.999        |
|         HP126       | Polished   |     173    |   387  |        1.98       |      4.42     |        1.003        |
|                     | Unpolished |     217    |  5280  |        2.48       |     60.35     |        1.002        |
|          DV3        | Polished   |     424    |   794  |        4.84       |      9.07     |        1.003        |
|                     | Unpolished |     452    |  4873  |        5.16       |     55.67     |        1.003        |

## 2.5- Structural Annotation - Prokka
Structural annotation of the polished genomes was performed using Prokka, leading to an output annotation file (.GFF) and summary table file (.txt) that includes the results observed in table 6. Here, the amount of annotated features per genome are displayed including the number of coding sequences, ribosomal, transfer and messenger RNA, as well as total features. There are similarities to the results obtained by the reference article, in which the wild-type strain had a total of 8365 entries as coding sequences genes. As observed, the total genome length and number of annotated features was lower for both strains HP126 and DV3.

**Table 6: Annotated features for each genome assembly**
| _S. rimosus_ strain |  Contigs   | Total Genome Length (bp) | Coding Sequences (CDS) | rRNAs | tRNA | mRNA | Total Features |
| ------------------- | ---------- | ------------------------ | ---------------------- | ----- | ---- | ---- | -------------- |
|         R7          |     2      |         9,653,987        |          8,422         |   21  |  94  |   1  |      8538      |
|         HP126       |     4      |         8,772,043        |          7,649         |   21  |  90  |   1  |      7761      |
|         DV3         |     4      |         8,783,893        |          7,656         |   21  |  90  |   1  |      7768      |


***

# 3.- Transcriptomic Analyses

As contemplated in the methodology, the transcriptomic analyses involved three steps: mapping RNAseq data of the various strains to a reference genome, feature counting in the respective annotated genome file, and a differential gene expression analysis between strains.

## 3.1- Mapping of RNAseq reads - BWA
In order to determine the genomic features expressed in each strain, their trimmed RNAseq data was aligned to the assembled genome of strain R7, then sorted by coordinates and indexed. The quality statistics of this results are observed in table 7.
As HTSeq filters out reads with low alignment quality (MAPQ ≤ 10) by default, the amount of mapped RNA reads with a MAPQ score higher than 10 were recorded for each sample. Additional alignment metrics, such as Mapped and Properly paired reads, resulted in values higher than 90%, which reflects good alignment quality and orientation of the sequences.

**Table 7: Total RNA reads and sequences with MAPQ scores over 10**
| _S. rimosus_ strain |  Sample ID  | Total RNA Sequences  |  MAPQ > 10  | Mapped (%) | Properly Paired (%) |
| ------------------- | ----------- | -------------------- | ----------- | ---------- | ------------------- |
|         R7          | SRR24516462 |      10,112,198      |  8,824,373  |    96.64   |        93.05        |
|                     | SRR24516463 |      10,119,993      |  8,603,428  |    96.59   |        92.23        |
|                     | SRR24516464 |      10,820,014      |  9,633,178  |    95.64   |        91.16        |
|         HP126       | SRR24516459 |      11,113,529      |  7,856,496  |    98.11   |        96.08        |
|                     | SRR24516460 |      10,833,753      |  7,362,076  |    96.26   |        92.33        |
|                     | SRR24516461 |       9,877,685      |  7,042,813  |    96.11   |        92.10        |
|         DV3         | SRR24516456 |       9,471,324      |  4,881,626  |    97.17   |        94.29        |
|                     | SRR24516457 |       7,701,805      |  4,601,647  |    97.57   |        94.42        |
|                     | SRR24516458 |       7,037,345      |  5,977,398  |    95.97   |        92.34        |

## 3.2- Feature Counting - HTSeq
For each sample and strain, the feature counting process carried out through HTSeq involved determining the amount of RNA reads that mapped to the annotated features, mainly CDS, in the genome of strain R7. A table with the HTSeq results showcases the percentages of reads that were assigned or unassigned (special counters) to features found in the annotation file. Percetages were calculated as a ratio between the number of reads of each category divided by the total amount of RNA sequences of each sample. The special counters include:

* No feature - number of mapped reads that couldn't be assigned to any features in the annotation file.
* Ambiguous - number of mapped reads were assigned to more than one feature and were therefore not counted.
* Too low aQual - number of skipped reads that were of low alignment quality, _not aligned_ being the number of RNA reads that produced were not aligned in the BAM file.
* Alignment not unique - indicating the RNA reads mapped with more than one alignment to the annotation.

As presented, a really low percentage of reads were unaligned or mapped to multiple features found in the annotation file, however, many reads were filtered by HTSeq for having alignment quality scores lower than 10. As the Ambiguous percentage is low for most samples, this problem is unlikely to be caused by multimapping of reads, and alternatively originated because of poor read quality or the presence of many intergenic reads, which align to regions outside of annotated genes.

**Table 8: Proportion of assigned and unassigned reads**
| _S. rimosus_ strain |  Sample ID  | Total Feature Counts (%) | No Feature (%) | Ambiguous (%) | Too low aQual (%) | Not Aligned (%) |
| ------------------- | ----------- | ------------------------ | -------------- | ------------- | ----------------- | --------------- |
|         R7          | SRR24516462 |           27.86          |      12.61     |      1.67     |       57.88       |       0.16      |
|                     | SRR24516463 |           27.31          |      11.67     |      1.68     |       59.18       |       0.16      |
|                     | SRR24516464 |           27.32          |      13.81     |      1.38     |       57.26       |       0.23      |
|         HP126       | SRR24516459 |           17.66          |      16.20     |      0.79     |       65.27       |       0.07      |
|                     | SRR24516460 |           18.15          |      13.46     |      0.92     |       67.36       |       0.10      |
|                     | SRR24516461 |           20.46          |      12.60     |      1.06     |       65.65       |       0.24      |
|         DV3         | SRR24516456 |           13.22          |      11.36     |      0.52     |       74.61       |       0.28      |
|                     | SRR24516457 |           17.04          |      10.92     |      0.99     |       71.00       |       0.05      |
|                     | SRR24516458 |           29.22          |       9.86     |      1.66     |       58.77       |       0.49      |


## 3.3- Differential Expression - DESeq2
Analyzing the RNA-seq data through DESeq2 reveals the CDS that are differentially expressed between strains, accounting for the variation among three samples. DESeq2 detects differentially expressed genes between strains using the raw count data. Comparisons between strains R7 vs HP126 and strains HP126 vs DV3 are showcased in the form of three graphs: PCA plot, heatmap and enhanced volcano plot.

### 3.3.1- Principal Component Analysis (PCA)
The PCA plots capture the contribution of each sample to the variation in gene expression data (log2FoldChange) and helps verify the relationships among strains. Here, the multidimensional data is simplified into linear expression, that captures the weight that each sample contributes to the overall variance in gene expression. Results for both comparisons are observed in the figures below. As expected, samples coming from the same strain clustered together along PC1, which accounts for 99 and 90% of variance in gene expression data for both plot. Taken together, strains contribute strongly to explain transcriptional differences of genes across their genomes, contributing with similar magnitude and opposing direction in the variation of gene expression. Although it is visible in both plots that strain HP126 and DV3 samples scatter across PC2, this accounts for 1 and 6% of variance in gene expression, indicating that individual differences among samples are not the driving force of differential gene expression among strains. Therefore, biological replicates are consistent, with low intra-group variation, and strains are distinct from each other in explaining gene expression variance.

**Figure 20: PCA plot of DESeq2 analysis between strains R7 and HP126**
<img src="https://github.com/user-attachments/assets/77383649-1fc9-43d3-a94f-0ad419dab2e1" width=80% height=80%>

**Figure 21: PCA plot of DESeq2 analysis between strains DV3 and HP126**
<img src="https://github.com/user-attachments/assets/84cfe24c-9039-41d9-9a3d-b94babb6f68d" width=80% height=80%>

### 3.3.2- Heatmap
Next, the heatmap provides a visual representation of the expression levels and patterns of the top 50 most variable differentially expressed genes obtained from both analyses. The maps obtained for both DESeq2 results are shown below, including three samples per strain, and the normalized gene expression levels for each gene in a specific sample are designated with colours, where blue and red indicate lower- and higher-than-average expression, respectively.

Figure 22 shows that, when comparing strains R7 and HP126, gene expression levels were consistent among samples and patterns of gene expression were distinct between strains. Although approximately 90% of genes exhibited higher expression levels in strain R7, only a few were upregulated in strain HP126 compared to strain R7. Overall, gene expression patterns consistently clustered among replicates, indicating that differences are mainly driven by the strain factor. Therefore, the quality of the data is highly reliable and gene regulation is strain-specific.
Similar results were obtained when comparing strains HP126 and DV3, as shown in Figure 23. Though some features show slight differences in gene expression levels among biological replicates, noticeable gene expression clusters still exist among strains. Approximately 36% of the most variable genes had higher expression in strain HP126, while the rest were relatively upregulated in DV3. This suggests that gene expression variation is shared between DV3 and HP126 and is driven by a balanced number of genes. However, in strain HP126, it is driven by a small portion of upregulated genes compared to strain R7.

**Figure 22: Heatmap of DESeq2 analysis between strains R7 and HP126**
<img src="https://github.com/user-attachments/assets/56448d09-8c30-4eb4-adf6-78e45af2d5c1" width=70% height=70%>

**Figure 23: Heatmap of DESeq2 analysis between strains DV3 and HP126**
<img src="https://github.com/user-attachments/assets/b567f2b5-ef07-4e96-974b-62820ce23897" width=70% height=70%>

### 3.3.3- Enhanced Volcano Plot
Finally, the volcano plots offer a simplified way to identify the differentially expressed genes between strains. The CDS ID dispersion resulting from both DESeq2 analyses is shown in figure 24, for comparisons between strain R7 and HP126, and in figure 25, for comparisons between strain DV3 and HP126. In both plots, the CDS with greater statistical support and significance for their results, according to their p-value (< 0.05), are present higher up on the y-axis and are considered differentially expresed among the strains, reflecting their biological significance. Meanwhile, IDs with a negative and positive log2FoldChange are located, respectively, on the left and right side from the center of the x-axis. The total number of differentially expressed genes was 3583 between strains R7 and HP126 and 1388 between strains HP126 and DV3, which represents 45.54 and 16.48% of the total annotated CDS in the genomic repertoire of strain R7. 

Since the experimental set up in DESeq2 considered strain HP126 as the control, all genes with positive log2FoldChange are downregulated for strain HP126 while upregulated for strains R7 and DV3 in their respective analyses. Accordingly, upregulated genes in strain HP126 are located on the left panel of the enhanced volcano plot (Figure 24), and upregulated genes in strain DV3 are shown on the right panel of it's corresponding volcano plot (Figure 25).
 
**Figure 24: Enhanced Volcano Plot of DESeq2 analysis between strains R7 and HP126**
<img src="https://github.com/user-attachments/assets/09fd5f0c-069c-49ae-a6e5-7f2c7f8d3f6c" width=80% height=80%>

**Figure 25: Enhanced Volcano Plot of DESeq2 analysis between strains DV3 and HP126**
<img src="https://github.com/user-attachments/assets/d67f79e4-835e-4cc7-8f07-44004087c390" width=80% height=80%>

Regarding the DESeq2 results between strains R7 and HP126, upregulated genes in strain HP126 comprised 17.8% of the total CDS annotated in the genome of strain R7, and product predictions for some of the most highly upregulated genes are found in table 9. Overall, the annotated proteins relate to metabolic routes that promote oxytetracycline biosynthesis, including the oxidative phenylacetate and brandched-chain amino acid degradation pathways, as well as catabolic routes involved in acyl-, acetyl- and malonyl-CoA formation. Additionally, genes encoding polyketide biosynthetsis-related enzymes were highly upregulated, including two enzymes present in the oxytetracycline cluster (OxyA and OxyQ) and one polyketide cyclase. Furthermore, multiple transcriptional regulators outside of the oxytetracycline gene cluster were upregulated, which according to the article, may explain the enhanced oxytetracycline production in strain HP126 when compared to the wild-type strain.

**Table 9: Relevant upregulated genes in strain HP126**
|   Feature ID   |                        Gene Product Annotation                       | Log2FoldChange |
| -------------- | -------------------------------------------------------------------- | -------------- |
| BOCGMJEH_02457 | Acyl-CoA dehydrogenase                                               |     -2.87      |
| BOCGMJEH_04347 | Acyl-CoA dehydrogenase                                               |     -2.62      |
| BOCGMJEH_00407 | Acyl-CoA dehydrogenase                                               |     -1.99      |
| BOCGMJEH_04299 | Alpha-ketoacid dehydrogenase subunit beta                            |     -4.63      |
| BOCGMJEH_06527 | Branched-chain amino acid ABC transporter substrate-binding protein  |     -3.30      |
| BOCGMJEH_04294 | Phenylacetic acid degradation protein PaaN                           |     -3.32      |
| BOCGMJEH_00774 | Tetracycline polyketide synthase beta-ketoacyl synthase subunit OxyA |     -2.42      |
| BOCGMJEH_00789 | 4-dedimethylamino-4-oxo-anhydrotetracycline transaminase OxyQ        |     -2.65      |
| BOCGMJEH_00381 | Polyketide cyclase                                                   |     -3.11      |
| BOCGMJEH_02624 | TetR/AcrR family transcriptional regulator                           |     -2.12      |
| BOCGMJEH_01922 | TetR/AcrR family transcriptional regulator                           |     -2.44      |
| BOCGMJEH_00771 | AfsR/SARP family transcriptional regulator                           |     -2.45      |
| BOCGMJEH_02012 | PucR family transcriptional regulator                                |     -3.08      |
| BOCGMJEH_02046 | Response regulator transcription factor                              |     -2.68      |
| BOCGMJEH_00794 | Response regulator transcription factor                              |     -1.90      |

Finally, regarding the differential expression analysis between strains DV3 and HP126, upregulated genes in strain DV3 were considerably less, corresponding to just 8.55% of the total CDS found on the reference genome. This observation coincides with the research article, in which minor differences were found between the transcriptomics and proteomics profiles of both strains, mainly related to the expression of bhimamyicin biosynthesis-related enzymes, CoA thioester metabolism, as well as lipid and fatty acid degradation. Some relevant upregulated proteins in strain DV3 can be seen in table 10, and are mainly involved in oxytetracycline resistance, as well as CoA thioester, branched-chain amino acid and lipid metabolism. Similar to strain HP126, acyl-CoA carboxylase is relevant for malonyl-CoA production, while both alpha-ketoacid dehydrogenase and 2-oxo acid dehydrogenase are invovled in branched-chain amino acid metabolism. Upregulation of chaplin proteins might be related to morphological differences between both strains. As the study suggests, these proteins are consistent with pellet disintegration, a relevant trait for high oxytetracycline biosynthesis in strain HP126, and irrelevant for strain DV3 as it is incapable of producing this polyketide.

**Table 10: Relevant upregulated genes in strain DV3**
|   Feature ID   |                        Gene Product Annotation                       | Log2FoldChange |
| -------------- | -------------------------------------------------------------------- | -------------- |
| BOCGMJEH_00772 | Oxytetracycline resistance efflux MFS transporter OtrB               |      3.70      |
| BOCGMJEH_00793 | Tetracycline resistance ribosomal protection protein Otr(A)          |     10.20      |
| BOCGMJEH_02624 | TetR/AcrR family transcriptional regulator                           |      2.51      |
| BOCGMJEH_04025 | Chaplin                                                              |      2.93      |
| BOCGMJEH_06931 | Chaplin                                                              |      2.58      |
| BOCGMJEH_05226 | Chaplin                                                              |      4.11      |
| BOCGMJEH_02763 | Cholesterol esterase                                                 |      3.42      |
| BOCGMJEH_02608 | Acyl-CoA carboxylase subunit beta                                    |      2.71      |
| BOCGMJEH_00776 | Acyl carrier protein                                                 |     11.15      |
| BOCGMJEH_04299 | Alpha-ketoacid dehydrogenase subunit beta                            |      2.52      |
| BOCGMJEH_04300 | 2-oxo acid dehydrogenase subunit E2                                  |      2.37      |
