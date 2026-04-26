# DNA-seq Preprocessing

## Illumina short reads 
The Illumina reads are paired end which allows for a better accuracy during read alignment and better assembly of repetative regions. 
The Illumina short reads were trimmed using the software Trimmomatic, and the quality of the reads were checked using the software FastQC before and after trimming. 

The reads were trimmed using the following threasholds: 
* Leading 20: cuts of bases from the begining of the quality score is below 20 
* Trailing 20: cuts of bases from the end of the quality score is below 20 
* Slidingwindow 4:15: scans the read with a sliding window of size 4 and cuts once the quality score within the window is below 15 
* Milen 50: drops the read if the total length is shorter than 50 bp

### Result
Both the forward and reverse reads were of very high quality, but the reverse reads had a slightly lower quality. The table below presents the results of the forward read. Based on the pre-trimming results, the reads appear to have been trimmed beforehand, as the adapters typically attached to the beginning of each read are not present. However, in an attempt to further improve the quality, the reads were trimmed again.

_Table 1: Overview of the comparison of forward Illumina short read sequences before and after trimming_
| *Pre trimming* | *Post trimming*|
|------|-------|
| <img src="https://github.com/user-attachments/assets/703961d9-7170-4c13-8e21-8a218b6026ba" height="250"/> | <img src="https://github.com/user-attachments/assets/095054ab-1a68-4f25-abcb-963f42ea431f" height="250"/> |
| <img src="https://github.com/user-attachments/assets/91ebc25a-a56d-4369-a081-ff79d2896c49" width="300"/> | <img src="https://github.com/user-attachments/assets/38c39bd7-95fc-449c-885e-3770b13d954f" width="300"/> |
| <img src="https://github.com/user-attachments/assets/723269de-f6ea-4a96-a0fb-1b32e535343d" width="300"/> | <img src="https://github.com/user-attachments/assets/bdf235f0-7424-4449-b3cd-828be023baf6" width="300"/> |
| <img src="https://github.com/user-attachments/assets/be51543d-8130-4b16-9ef7-3774f913bbb7" width="300"/> | <img src="https://github.com/user-attachments/assets/765282f1-05c7-4928-9435-000d69f0b34c" width="300"/> |
| <img src="https://github.com/user-attachments/assets/5be600c6-ee19-49c9-a490-9fb1d9e63a55" width="300"/> | <img src="https://github.com/user-attachments/assets/765b76a8-8744-4974-9567-ac82c71ef944" width="300"/> |
| <img src="https://github.com/user-attachments/assets/5eb9c1a0-e546-46c3-9c23-bb02e0d43917" width="300"/> | <img src="https://github.com/user-attachments/assets/90c3c6a8-f85e-4abe-be79-3623fdc9b94f" width="300"/> |

As shown in the basic statistics, reads shorter than 50 bp have been removed, and the overall quality of the reads have slightly been improved. However, the same orange warnings remain. These indicate a slight imbalance in nucleotide composition (A/T and C/G differing by more than 10%), an uneven distribution of sequence lengths, and the presence of certain sequences that are overrepresented in the dataset.

The result of the revers reads follows the same trend.

_Table 2: Overview of the comparison of reverse Illumina short read sequences before and after trimming_
| *Pre trimming* | *Post trimming*|
|------|-------|
| <img src="https://github.com/user-attachments/assets/2579184e-1aa3-4160-ae79-121317a33e08" height="250"/> | <img src="https://github.com/user-attachments/assets/ccb9d707-f5f2-46db-b417-84c4d3837efe" height="250"/> |
| <img src="https://github.com/user-attachments/assets/b70894b6-29bf-4b83-a180-7b03b21cb0b9" width="300"/> | <img src="https://github.com/user-attachments/assets/5bf7a07f-65ef-4619-a7ad-94716a576b13" width="300"/> |
| <img src="https://github.com/user-attachments/assets/a26de6bf-7d6f-4f8c-b54a-7b9c6f8b85e7" width="300"/> | <img src="https://github.com/user-attachments/assets/b314da6f-9af9-47e9-8dcb-084c83de9793" width="300"/> |
| <img src="https://github.com/user-attachments/assets/d89db842-a2de-439f-945b-0159266c3647" width="300"/> | <img src="https://github.com/user-attachments/assets/de464a9e-47c8-4364-8c0f-75d99bbdab9c" width="300"/> |
| <img src="https://github.com/user-attachments/assets/9555d761-6882-4b5b-a076-5dcce8666bba" width="300"/> | <img src="https://github.com/user-attachments/assets/35e85cf7-81d7-46b6-a571-a9eb63a31a21" width="300"/> |
| <img src="https://github.com/user-attachments/assets/2114ae70-221d-4fe9-8fe9-3836d67d869b" width="300"/> | <img src="https://github.com/user-attachments/assets/4de2406f-e492-4fb5-bb47-87e4482857a0" width="300"/> |


## Nanopore long reads

The nanopore long reads were not trimmed

# Genome Assembly

## Long read assembly
The nanopore long reads were assembled using the software flye. The assembly consists of 43 contigs, the total lenght is 16,823,629 bp and N50  is 2,073,827 bp. The size of the assembly seems to correspond well to the original article where the size is approximately 17 Mbp.  
| Nr contigs | sum of length | min length|avg length|max length|N50|
| :--- | :--- |:--- |:--- |:--- |:--- |
| 43 | 16,823,629 |2,389  |391,247.2 |5,054,216 |2,073,827 |

The mail output files from flye was: 
* assembly_graph.gfa
* assembly_info.txt
* assembly.fasta

The assembly graph was visualised using Bandage. The graph contained one big loop and several smaller ones, that are likely the result of repetative regions in the assembly.  
<img width="615" height="419" alt="Skärmavbild 2026-04-26 kl  13 49 14" src="https://github.com/user-attachments/assets/aa48b650-d75a-4674-8bfa-53114c70c957" />

## DNA mapping


## Polishing 

# Assembly Evaluation

## BUSCO 

## Quast
<img width="913" height="445" alt="Skärmavbild 2026-04-26 kl  13 13 53" src="https://github.com/user-attachments/assets/49a703f8-eba6-4e1b-952d-9d3abd456814" />

# Annotation 

## RNA mapping

## Genome masking 

## Structural annotation

## Functional annotation 

# Differential Expression Analysis

## Read counting

## Expression analysis