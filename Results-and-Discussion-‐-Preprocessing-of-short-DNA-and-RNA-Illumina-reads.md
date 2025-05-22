
***
Quality control of the short DNA and RNA sequences was carried out through FASTQC. Plot and basic results statistics are the following:

# FASTQC results prior to trimming
## DNA reads
Regarding the FASTQC analytics of DNA sequences prior to trimming, all three strains produced adequate per base sequence quality plots for the forward DNA sequence, with reliable distributions of quality scores that fell on the higher scoring interval (28 <) for the majority of nucleotide positions (< 264th bp).

![R7_foward_Seq_Quality](https://github.com/user-attachments/assets/1b729daf-029c-40fe-8238-77cdd3d820b7)
![HP126_forward_Seq_Quality](https://github.com/user-attachments/assets/c489e1d2-dc3b-42ac-9974-e61e843f55dc)
![DV3_foward_Seq_Quality](https://github.com/user-attachments/assets/4d405e63-9a5b-48d7-b45a-c4f6eaa5be45)

However, all three strains produced lower quality plots for the reverse DNA sequence. A longer portion of the final nucleotide positions of the reverse read (214th bp <) showed a distribution of quality scores that fell on the lower scoring interval (< 20).

![R7_reverse_Seq_Quality](https://github.com/user-attachments/assets/882a9b91-4793-44c2-a0e9-12858da0dcc1)
![HP126_reverse_Seq_Quality](https://github.com/user-attachments/assets/5c306f50-01c0-4e87-af8a-f3b7ddf4ef89)
![DV3-reverse-Seq_Quality](https://github.com/user-attachments/assets/6b1fa317-5fa5-4fbe-8a47-e5ad6820da05)

## RNA reads

# TRIMMOMATIC results
## DNA reads

## RNA reads

# FASTQC results post trimming
## DNA reads

## RNA reads

# De Novo Genome Assembly - Flye
## _S. rimosus_ R7 (wild-type)

## _S. rimosus_ HP126 (oxytetracycline hyperproducer)

## _S. rimosus_ DV3 (wild-type)

# Genome Assembly Evaluation - Quast
## _S. rimosus_ R7 (wild-type)

## _S. rimosus_ HP126 (oxytetracycline hyperproducer)

## _S. rimosus_ DV3 (wild-type)

# PROKKA Structural Annotation
Structural annotation of the polished genomes was performed for the three strains with the following results:

|----------------------|
|Strain                |
|_S. rimosus_ R7       |
|_S. rimosus_ HP126    |
|_S. rimosus_ DV3      |
|----------------------|

## _S. rimosus_ R7 (wild-type)
contigs: 2
bases: 9653987
CDS: 8423
rRNA: 21
tRNA: 94
tmRNA: 1

## _S. rimosus_ HP126 (oxytetracycline hyperproducer)
contigs: 4
bases: 8772043
CDS: 7649
rRNA: 21
tRNA: 90
tmRNA: 1

## _S. rimosus_ DV3 (wild-type)
contigs: 4
bases: 8783893
CDS: 7656
rRNA: 21
tRNA: 90
tmRNA: 1