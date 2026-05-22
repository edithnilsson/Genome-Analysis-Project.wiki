# 1. Introduction
The aim of this project is to assemble a part of the Niphotrichum japonicum genome, specifically chromosome 3. This will be done using raw data collected in the study performed by Xuping Zhou et al (2023).With the constructed genome I want to get insights about what genomic characteristics make it resilient to heat related stress.
## 1.1 Goals
* Assemble chromosome 3 of the Niphotrichum japonicum genome
* Annotate the assenmbled chromosome
* Evaluate the assembly
* Mapp RNA-seq against the assembled genome 
* Perform a Differntial expression analysis and identify genes that is over- or underexpressed during heat related stress 

# 2. Analysis and Softwares
## 2.1 Workflow

<img src="https://github.com/user-attachments/assets/224ef199-e9b1-46b7-a955-d460f3de6bf2" width="375">



## 2.2 Preprocessing 

Before the assembly the different reads will be trimmed and a quality check will be done both before and after the preprocessing step. The quality control will be done using the software FastQC and the trimming will be done using Trimmomatic.  

## 2.3 Genome Assembly
Chromosome 3 will be assembled using a combination of Illumina short reads and Nanopore long reads, followed by scaffolding with Hi-C data. The Nanopore long reads will be assembled first using the software Flye to obtain a high-quality initial assembly. Flye is a versatile tool capable of assembling genomes ranging from small prokaryotes to large eukaryotes. A long-read assembly is essential for capturing the overall structure of the genome and creating large contigs (Logsdon et al., 2020). Illumina short reads capture details missed by the long reads , this will be used to polish the long read assembly. The Illumina short reads will be mapped against the long read assembly using the software BWA. Based on the BWA output file the long read assembly will be polished with the Pilon software, which is effective at identifying and correcting inconsistencies between the short-read input and the mapped contigs.

## 2.4 Scaffolding 

The generated and polished contigs will be scaffolded into a continuous chromosome sequence using HiC data. The scaffolding will be performed using the software Yahs.
   
## 2.5 Evaluation 

The assembly will be evaluated using the software BUSCO which is used to assess how complete the assembled chromosome is based on evolutionary conserved genes. It gives an estimate of how complete the genome is based on expected gene content. Quast is used to evalueat the newly assembled chromosome which can be done without a reference genome. 

## 2.6 Genome Masking

To detect and mask repetitive sequences in the genome and to accurately annotate genes in the genome the software RepeatMasker will be used. This reduces noice from repetative sequences. 
 
## 2.7 Annotation 
After the assembly assessment the chromosome will be annotated both structural and functional. For the structural annotation BREAKER3 will be used and for the functional annotation EggNOGmapper will be used. Before the structural annotation RNA seq will be mapped against the assembled and polished genome using HISAT2. This output will then be the basis of the structural annotation. 

## 2.8 Differential expression analysis  

Firstly the RNA seq reads will be compared to the assembled genome which is called mapping and this will be done using HISAT2. Then featureCounts will be used to quantify the expression levels by counting the number of reads that map to each specific gene. 

A differential expression analysis will be done base on the result of these tests to identify differences in the transcriptome when the moss cells that were under heat related stress and the control cells.  

## 2.9 Analysis summary

The table below summarizes all analyses to be performed during the project and briefly explains why each is needed. It also contains information about the data required for each analysis, an approximation of the running time, and whether the analysis is mandatory. I have also added some buffer time to each analysis to ensure it is finished within the specified timeframe.  
| Analysis| Type | Purpose | Software| Running Time| Mandatory/Optional|
| :--- | :---: |:---: | :---: | :---:| :---: |
|Read Quality Control | Illumina | Check the quality of the short reads| FastQC | ~30 min (1 core)| Mandatory |
|Short reads preprocessing| Illumina | Remove adapters and low quality basecalls | Trimmomatic | ~ 2h (1 core)| Mandatory|
|DNA assembly| Nanopore | Assemble long read contigs | Flye | ~ 55h (1 core)|Mandatory|
|DNA assembly| Long read assembly | Mapp Illumina short read agaist long read assembly | BWA| ~ 2h (2 cores) | Mandatory|
|DNA assembly| Illumina| Polish the long read assembly | Pilon | ~ 30h (2 cores)|Mandatory|
|Assembly Scaffolding|HiC data| Scaffold the assembly to create one coherent sequence/contig| Yahs | ~ 2h (4 cores)|Optional|
|Read Quality Control | RNA seq data | Check the quality of the RNA seq| FastQC | ~30 min (1 core)| Mandatory |
|Short reads preprocessing|  RNA seq data | Remove adapters and low quality basecalls | Trimmomatic | ~ 2h (1 core)| Mandatory|
|Genome Masking|Polished contigs| Detect and mask repetitive sequences in the genome to accurately annotate genes in the genome | RepeatMasker | ~ 10h (2 cores)|Mandatory|
|Assembly Evaluation|Polished assembly| Evaluate how good the genome assembly is | Quast | ~ 30 min (1 core)|Mandatory|
|Assembly Evaluation|Polished assembly| Compare the assembled gene content compared to known evolutionarily conserved genes - estimates completness| BUSCO | NA |Mandatory|
|RNA mapping|RNA-seq|RNA-seq is mapped to tell which genes are active and how they’re structured |HISAT2| ~ 10h (2 cores)|Mandatory|
|Genome Annotation|Generated Genome Assembly|Structural annotation of genome| BRAKER3 | ~ 30h (1 core) |Mandatory|
|Genome Annotation|Generated Genome Assembly|Functional annotation of genome| EggNOGmapper | ~ 20h (1 core) |Mandatory|
|Read Counting |RNA-seq map|Translate the RNA-seq map to how much each gene is expressed| featureCounts | ~ 16h per 6 RNA samples (1 core)|Mandatory|

# 3. Timeframe & Checkpoints
The time frame of the project is between 27/3 – 26/5.  
I have made sure to have some extra time towards the end incase some activities is delayed. 

| Start Date|End Date|Activity | Software | Running Time| 
| :--- | :---: |:---: | :---: |:---: |
| 6/4 |10/4 |Project Plan| NA | NA |
| 10/4 | 15/4|Genome Assembly| Flye |~ 55h (1 core)|
| 10/4 | 15/4|Read Quality Control| FastQC |~ 30 min (1 core)|
| 10/4 | 15/4|Read Quality Control| Trimomatic |~ 2h (1 core)|
| 10/4 | 15/4|Read Quality Control| FastQC |~ 30 min (1 core)|
| 15/4 | 16/4|DNA Mapping| BWA |~ 2 h (2 core)|
| 16/4 | 18/4|Genome Polishing| Pilon |~ 30h (2 cores)|
| 20/4 | 22/4|Genome Masking| RepeatMasker |~ 10h (2 cores)|
| 21/4 | 24/4|Mapping| HISAT2 |~ 10h (2 cores)|
| 21/4 | 23/4|Assembly Evaluation| Quast |~ 30 min (1 core)|
| 22/4 | 25/4|Assembly Evaluation| BUSCO |NA)|
| 24/4 | 27/4|Annotation| BRAKER3 |~ 30h (1 core)|
| 28/5 | 5/5|Annotation| eggNOGmapper |~ 20h (1 core)|
| 5/5 | 8/5|Read Count| featureCounts |~ 16h per 6 RNA samples (1 cores)|
| 8/5 | 11/5|Differential Expression Analysis | DeSeq2 (R package) |~ few minutes|
| 13/5 | 19/5|Extra analysis - hypothetical proteins | BlastP, InterProScan, AlphaFold, FoldSeek | |
| 16/5 | 22/5|Update and polish wiki|   |   |
|  |26/5 |Project Presentation|   |   |

Based on the timetable above I have identified some time bottlenecks. 
* Long read assembly with Flye (~55h)
* Shot read polish (~30h) 
* Structural Annotation (~30h)
* Functional Annotation (~20h)
* Differential Expression (~ 16h per 6 RNA samples)

# 4. Data management plan
My working directory will be structured as follows: 

```
Genome_Analysis_Project/
├── data/
│   ├── metadata/
│   ├── raw/
│   └── trimmed/
│
├── code/
│   ├── 01_preprocessing/
│   ├── 02_genome_assembly/
│   ├── 03_evaluation/
│   ├── 04_annotation/
│   ├── 05_mapping/
│   └── 06_differential_expression/
│   
├── results/
│   ├── 01_preprocessing/
│   ├── 02_genome_assembly/
│   ├── 03_evaluation/
│   ├── 04_annotation/
│   ├── 05_mapping/
│   └── 06_differential_expression/
│   
├── output
├── error
├── README.md
```
The code and data will be separated and the code will be linked to a github repository for version control.
To minimize storage usage, large files such as sam files will be directly converted to bam using pipelines and fasta files will be gzipped. Large intermediate files will also be removed. 
