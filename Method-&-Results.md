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
The Illumina short reads were aligned against the flye assembled genome using the software BWA. 

Alignment statistics were obtained using SAMtools flagstat, depth and stats. There was a total of 41,217,915 reads in the data set that were analyzed, of which 99.54% successfully was mapped to the assembly. 98.09% of reads were properly paired, meaning that both the both paired ends reads mapped to the assembly with expected orientation and distance, which indicates a high level of consistency between the sequencing data and the assembled genome. Overall, the results, see table XXX indicate that the assembly is well supported by the sequencing data and suitable for downstream polishing. The average depth of coverage is 362 which means that on average each base of the assembly was covered 362 times, which make it a stable foundation for polishing with pilon.

reads: 41217915
mapping rate: 99.54%
properly paired: 98.09%
average depth of coverage: 362.849


## Polishing 
The software Pilon was used to polish the Flye assembly using the mapped Illumina reads. The polished output will be evaluated using both BUSCO and QUAST.

Mean frags coverage: 302
Mean total coverage: 302

# Assembly Evaluation
The polished assembly was evaluated using both BUSCO and QUAST. 
## BUSCO 
BUSCO evaluates the completness of a genome based on the gene content found in the input genome. It compares the assembled genome to known annotated genomes from similar organisms to asses the completness of the the genome by comparing what genes are present. Therefore, it is expected that this assembly will have a low BUSCO score this assmebly consists of one chromosome out of 14. 

For this assembly BUSCO looked for conserved gene orthologs from the embryophyta_odb10 lineage datase which was created 2024-01-08 and consists of 50 genomes and 1614 BUSCO groups, which is a set of genes. Out of the 1614 BUSCO  groups 152 were completed (9.4%), which means that it found 152 genes in the assembled genome that is well conserved in the assembly. 146 of the genes found was single copy and 6 was duplicated, BUSCO also found 7 fragmented BUSCO groups. As exptected a majority of the genes,1455 , were not found in the assembly. 

| Metric | Value | Percentage |
| :--- | :--- | :--- |
| **Lineage Dataset** | embryophyta_odb10 | - |
| **Total BUSCO groups searched** | 1614 | 100% |
| **Complete BUSCOs (C)** | **152** | **9.4%** |
| — *Complete and single-copy (S)* | 146 | 9.0% |
| — *Complete and duplicated (D)* | 6 | 0.4% |
| **Fragmented BUSCOs (F)** | 7 | 0.4% |
| **Missing BUSCOs (M)** | 1455 | 90.1% |

## Quast
The Quast evaluation is based on several statistical metrics that provides a better picture of the assemblys continuity and base composition in contrast to BUSCO that focuses more on the biology aspect.

The final length of the assembly is 16.9 Mbp and is composted of 43 contigs. The largest contig is 5064073 bp and the N50 value is 2078041. L50 is 3, meaning that at least 3 contigs is needed to cover at least 50% of the assembly. The GC content is 41.90%.  <-- **är detta rimligt eller ej? skriv en mening  **

| Metric | Value | Description |
| :--- | :--- | :--- |
| **Total length** | 16906993 bp |Total length of the assembly |
| **# Contigs** | 43 | Nr contigs in the assembly|
| **Largest contig** | 5064073 bp |Length of the longest contig |
| **N50** | 2078041 bp | Statistical metric for continuity  |
| **L50** | 3 | Nr contigs to cover 50% of the assembly |
| **GC (%)** | 41.9 % | Proportion of GC-content |
| **# N's per 100 kbp** | 0 | Nr uncertain bases per 100 000 bp |


# Annotation 

## RNA mapping
The RNA sequences from controls 1-3 and the three heat-treated samples were aligned against the polished assembly using the software HISAT2. Using samtools stats and flagstat, core statistical metrics were obtained from the results. Approximately 19.2 million reads (8.91%) were mapped to the assembly and 8.40% were properly paired when taking into account the orientation and distance of the paired end reads. The average Phred score of 36.1 indicates high sequencing quality despite the poor mapping. This suggests that not all the expressed genes in the collected samples were present in the assembly which is expected seeing as it represents only one chromosome rather than the entire genome.

| Metric | Value | 
| :--- | :--- |
| **Total Raw Sequences** | 215,632,658 |  
| **Overall Mapping Rate** | **8.91%** | 
| **Properly Paired Rate** | **8.40%** |
| **Unmapped Reads** | 196,415,259 |
| **Quality Score** | 36.1|

## Genome masking  

## Structural annotation

## Functional annotation 

# Differential Expression Analysis

## Read counting

## Expression analysis