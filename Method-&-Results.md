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

# Genome Assembly

## Long read assembly

The nanopore long reads were assembled using the software flye. The assembly consists of 43 contigs, the total lenght is 16,823,629 bp and N50  is 2,073,827 bp. The size of the assembly seems to correspond well to the original article where the size is approximately 17 Mbp.  

_Table 3: The contains key statistical metrics about the long read assembly._

| Nr contigs | sum of length | min length|avg length|max length|N50|
| :--- | :--- |:--- |:--- |:--- |:--- |
| 43 | 16,823,629 |2,389  |391,247.2 |5,054,216 |2,073,827 |

The mail output files from flye was: 
* assembly_graph.gfa
* assembly_info.txt
* assembly.fasta

The long read assembly graph was visualized using Bandage to assess the structural continuity of Chromosome 3. The graph showed a mostly linear structure with one larger bubble and several small bubbles interspersed. The smaller loops are likely the result of unresolved repetitive regions within the genome. Meanwhile, the larger bubble indicates that the assembler encountered two distinct, valid paths among the contigs but was unable to merge them into a single consensus contig.

<img width="615" height="419" alt="Skärmavbild 2026-04-26 kl  13 49 14" src="https://github.com/user-attachments/assets/aa48b650-d75a-4674-8bfa-53114c70c957" />

Figure 1: The figure shows the final assemby graph generated by flye. The graph was visualised using the software bandage. 


## DNA mapping
The Illumina short reads were aligned against the flye assembled genome using the software BWA. 

Alignment statistics were obtained using SAMtools flagstat, depth and stats. There was a total of 41,217,915 reads in the data set that were analyzed, of which 99.54% successfully was mapped to the assembly. 98.09% of reads were properly paired, meaning that both the both paired ends reads mapped to the assembly with expected orientation and distance, which indicates a high level of consistency between the sequencing data and the assembled genome. Overall, the results indicate that the assembly is well supported by the sequencing data and suitable for downstream polishing. The average depth of coverage is 362 which means that on average each base of the assembly was covered 362 times, which make it a stable foundation for polishing with pilon.

reads: 41217915
mapping rate: 99.54%
properly paired: 98.09%
average depth of coverage: 362.849


## Polishing 
The software Pilon was used to polish the Flye assembly using the mapped Illumina reads. Pilon utilizes the high accuracy Illumina sequencing to improve the overall quality of the long read assembly by detecting errors in repetitive regions and other inconsistencies, such as faulty insertions or deletions. The polished output will be evaluated using both BUSCO and QUAST.

Mean frags coverage: 302

Mean total coverage: 302

# Assembly Evaluation
The polished assembly was evaluated using both BUSCO and QUAST. 
## BUSCO 
BUSCO evaluates the completness of a genome based on the gene content found in the input genome. It compares the assembled genome to known annotated genomes from similar organisms to asses the completness of the the genome by comparing what genes are present. Therefore, it is expected that this assembly will have a low BUSCO score this assmebly consists of one chromosome out of 14. 

For this assembly BUSCO looked for conserved gene orthologs from the embryophyta_odb10 lineage datase which was created 2024-01-08 and consists of 50 genomes and 1614 BUSCO groups, which is a set of genes. Out of the 1614 BUSCO  groups 152 were completed (9.4%), which means that it found 152 genes in the assembled genome that is well conserved in the assembly. 146 of the genes found was single copy and 6 was duplicated, BUSCO also found 7 fragmented BUSCO groups. As exptected a majority of the genes,1455 , were not found in the assembly. 

_Table 4: Summary of the results produced by BUSCO_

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

The final length of the assembly is 16.9 Mbp and is composted of 43 contigs. The largest contig is 5064073 bp and the N50 value is 2078041. L50 is 3, meaning that at least 3 contigs is needed to cover at least 50% of the assembly. The GC content in the assembly is 41.90% which is very close to the GC ratio presentet in the original article. 

_Table 5: A summary of key metrics about the final assembly generated by QUAST_ 

| Metric | Value | Description |
| :--- | :--- | :--- |
| **Total length** | 16906993 bp |Total length of the assembly |
| **# Contigs** | 43 | Nr contigs in the assembly|
| **Largest contig** | 5064073 bp |Length of the longest contig |
| **N50** | 2078041 bp | Statistical metric for continuity  |
| **L50** | 3 | Nr contigs to cover 50% of the assembly |
| **GC (%)** | 41.9 % | Proportion of GC-content |
| **# N's per 100 kbp** | 0 | Nr uncertain bases per 100 000 bp |


# RNA-seq Preprocessing
The RNA reads are paired end which allows for a better accuracy during read alignment and better assembly of repetative regions. 
The RNA reads were trimmed using the software Trimmomatic, and the quality of the reads were checked using the software FastQC before and after trimming. In this project, six RNA samples are used, three controls and three samples from different stages of heat-related stress.

The reads were trimmed using the following threasholds: 
* Leading 20: cuts of bases from the begining of the quality score is below 20 
* Trailing 20: cuts of bases from the end of the quality score is below 20 
* Slidingwindow 4:15: scans the read with a sliding window of size 4 and cuts once the quality score within the window is below 15 
* Milen 50: drops the read if the total length is shorter than 50 bp

### Result
Both the forward and reverse reads were of high quality, but the reverse reads had a slightly lower quality. The table below presents the results of the forward read. Based on the pre-trimming results, the reads appear to have been trimmed beforehand, as the adapters typically attached to the beginning of each read are not present. However, in an attempt to further improve the quality, the reads were trimmed again.

_Table 6: Overview of the comparison of forward RNA reads before and after trimming_

| *Pre trimming* | *Post trimming*|
|------|-------|
| <img src="https://github.com/user-attachments/assets/fc843623-75ae-4a3b-8e9f-adbd81128e72" height="250"/> | <img src="https://github.com/user-attachments/assets/da098b94-0092-4077-844f-59745043f953" height="250"/> |
| <img src="https://github.com/user-attachments/assets/b23c7e6f-af3e-4581-adc4-e118b288d54a" height="250"/> | <img src="https://github.com/user-attachments/assets/a45b6aa8-417a-4e32-9bea-ba961a4b75e9" height="250"/> |
| <img src="https://github.com/user-attachments/assets/1c06932b-be5b-49ae-ac9b-c77734dd0cd5" width="300"/> | <img src="https://github.com/user-attachments/assets/86abefa8-a510-42c8-ba34-8ee92366d23d" width="300"/> |
| <img src="https://github.com/user-attachments/assets/81ca3682-1321-42db-bae9-902bb0629957" width="300"/> | <img src="https://github.com/user-attachments/assets/9daf576c-c7bd-4e67-8742-689cd0726a66" width="300"/> |
| <img src="https://github.com/user-attachments/assets/8313ebef-daec-4dd4-915a-1be6719b021a" width="300"/> | <img src="https://github.com/user-attachments/assets/f71661fd-d6d6-4ce9-b861-2cc5043ad348" width="300"/> |
| <img src="https://github.com/user-attachments/assets/c4afe689-dcfc-4422-888f-fd1752203c42" width="300"/> | <img src="https://github.com/user-attachments/assets/61b5132a-609a-4149-82c0-d761376349d9" width="300"/> |
| <img src="https://github.com/user-attachments/assets/3ba2c17c-c1d8-453c-a84a-d20182658149" width="300"/> | <img src="https://github.com/user-attachments/assets/7c479961-bd69-431f-a724-4a763f125380" width="300"/> |
| <img src="https://github.com/user-attachments/assets/81514712-62c5-4fec-b30c-423c25444ef2" width="300"/> | <img src="https://github.com/user-attachments/assets/f5abe039-501d-410b-81a0-2af7b4a44b26" width="300"/> |

As shown in the basic statistics, reads shorter than 50 bp and longer than 150 have been removed. As can be seen in the "per base sequence quality" figure the quality of the reads have slighly improved towards the end of the reads. However, the same orange and red warnings remain and an additional organe warning appeared after trimming. 

### Warnings
* Per Tile Sequence Quality: means that one or more tiles has more than 2 points less than the average Phred score. 
* Per Base Sequence Content: means that there is a slight imbalance in nucleotide composition (A/T and C/G differing by more than 20%)
* Per Sequence GC content: the observed GC content of the reads diviates from the expected normal distribution of GC 
* Sequence Length Distribution: an uneven distribution of sequence lengths
* Duplicate Sequences: a big portion of the reads consists of identical reads that appear multiple times 

The sample failed at _Per Base Sequence Content_ and _Sequence Duplication Levels_, which can be explained by the fact that RNA-seq data was used rather than DNA reads. RNA-seq data is derived from expressed transcripts, which could lead to non-uniform base compositions across the reads. The reads are entirely dependent on the transcriptome at the exact moment the sample was taken, which means that highly expressed transcripts will naturally exist in multiple copies, leading to high duplication levels.

# Annotation 

## Genome masking  
In preperation for the structural annotation the polished assembly is masked using the software RepeatMasker. The genome was softmasked, meaning the bases in the repetative and low complexity regions are converted to lowercase letters while hardmasking would replace the same bases with Ns. 

Before RepeatMasker was used, a database of repetitive families present in the assembly was created. The created database <database_name>-families.fa was later used as the libray in RepeatMasker. The flag -LTRStruct was used to specifically look for LTR elements in the genome and mask them, as they are otherwise easy to miss and moss genomes typically contain a large number of them. This makes the created library more complete and the genome masking more precise. 

For RepeatMasker, the flag -nlow was used to avoid masking certain low complexity regions, as these are typically located between introns and exons and can be used to help identify the boundaries of exons and introns.

RepeatMasker masked approxemately 3.5 Mbp which is 21.29% of the assembled genome. The most common type of repeats was retroelements specfifically LINE elemetns which was 7.63% of the assembly. RepeatMasker also found 1.01% of DNA transposons. No satellites or low complexity regions were identified. There was 5517 regions that could not be classified but were identified as repeat regions and was masked. 

_Table 7: Summary of the masked regions in the assembly._

| Category | Number of Elements | Length (bp) | Percentage of Sequence |
| :--- | :--- | :--- | :--- |
| **Retroelements (Total)** | **986** | **1,289,509 bp** | **7.63%** |
| - LTR elements | 986[cite: 2] | 1,289,509 bp | 7.63% |
| **DNA Transposons** | **177** | **170,926 bp**] | **1.01%** |
| **Unclassified Elements** | **5,517** | **2,139,452 bp** | **12.65%** |
| **Total Interspersed Repeats** | **-** | **3,599,887 bp**| **21.29%** |

These findings suggest a moderately repetitive genome structure, which will inform the subsequent gene prediction and annotation phases.

## RNA mapping

The RNA sequences from controls 1-3 and the three heat-treated samples were aligned against the masked polished assembly using the software HISAT2. The alignment rate across the control samples varied between 9.48% and 9.63% while the heat treated sampled ha a slightly higher alignment rate ranging between 9.86% and 10.42%. While the overall alignment rate i very low this is to be expected as the RNA reads used have been produced from the whole moss genome and was only mapped against chromosome 3. The increase in alignment rate in the heat treated samples indicate that some genes in chromosome 3 that was not expressed in the control samples were turned on in the heat treated samples. This indictes that some genes relevant for handeling the heat related stress is located in chromsome 3. 


_Table 8: Summary of the Hisat2 alignment rates across the samples._

| Sample | Mapped reads (%)| 
| :--- | :--- |
| **Control 1* | 9.52|  
| **Control 2** | 9.48 | 
| **Control 3** | 9.63 |
| **Heat treated 1** | 10.12 |
| **Heat treated 2** | 9.86|
| **Heat treated 3** | 10.42|


## Structural annotation
The structural annotation of the chromosome were done using Braker3. Braker3 found 1982 potential proteins of different lenghts as shown in the figure below. Most of the proteins are around 100-500 aminio acids however, the largest protein found was 3714 amino acids.

<img width="962" height="453" alt="braker3_figure" src="https://github.com/user-attachments/assets/b8ca7d74-d280-46ba-a1c2-dc15432f15c9" />

_Figure 2: The barplot shows the length distribution across the annoated genes._

## Functional annotation 

Following the structural annotation, which identified 1,982 proteins, eggNOG-mapper successfully assigned functional annotations to 1345 of them, that is the proteins had a functional discription. Proteins what was not annotated or are lacking a match in the database used by eggNog and are therfore not inclued in the output are considered hypothetical. Among the attributes assigned by eggNOG-mapper were COG categories, functional descriptions, preferred names, GO terms, and e-values. Below are the 15 most abundant COG categories, illustrating the functional profile of the annotated genome. The single most prevalent category was Category S (unknown) and the second most abundant category was _Post-translational mod_

<img width="962" height="452" alt="COG_annotation" src="https://github.com/user-attachments/assets/c1af0dbd-8380-4850-8a54-9b654c27e8c1" />

_Figure 3: Sows the top 15 represented COG categories of the annotated proteines_

# Differential Expression Analysis

## Read counting
After mapping the RNA reads to the masked genome assembly the mapped reads were counted using the software featureCounts. As can be seen in the table below most of the reads were not aligned to the genome, which is reasonable as our genome only consists of one chromosome (chr03) out of 14. 


_Table 9: Summary of RNA-seq read assignment and mapping status across both control and heat-treated saples generated by featureCounts_

| Category                      | Control 1 | Control 2| Control 3 | Heat treated 1 | Heat treated 2 | Heat treated 3 |
|-------------------------------|---------|---------|---------|---------|---------|---------|
| Assigned                      | 1588619 | 1384681 | 1452053 | 1450892 | 1454905 | 1597133 |
| Unassigned_Unmapped           | 18996145| 19488185| 20280721| 19691479| 19130958| 19552217|
| Unassigned_Read_Type          | 0       | 0       | 0       | 0       | 0       | 0       |
| Unassigned_Singleton          | 0       | 0       | 0       | 0       | 0       | 0       |
| Unassigned_MappingQuality     | 0       | 0       | 0       | 0       | 0       | 0       |
| Unassigned_Chimera            | 0       | 0       | 0       | 0       | 0       | 0       |
| Unassigned_FragmentLength     | 0       | 0       | 0       | 0       | 0       | 0       |
| Unassigned_Duplicate          | 0       | 0       | 0       | 0       | 0       | 0       |
| Unassigned_MultiMapping       | 457604  | 379585  | 406263  | 478244  | 405147  | 384499  |
| Unassigned_Secondary          | 0       | 0       | 0       | 0       | 0       | 0       |
| Unassigned_NonSplit           | 0       | 0       | 0       | 0       | 0       | 0       |
| Unassigned_NoFeatures         | 359114  | 415469  | 391598  | 374340  | 312441  | 403223  |
| Unassigned_Overlapping_Length | 0       | 0       | 0       | 0       | 0       | 0       |
| Unassigned_Ambiguity          | 13360   | 15653   | 16241   | 11178   | 9031    | 12524   |

## Expression analysis
The differential expression analysis were done using the R package DESeq2 it analyses the output from featureCounts. Based on DESeq2 a volcano plot was made which shows the down and up regulated proteins in N. japonicum when under heat related stress. In the figure the top 15 most down or up regulated proteins is marked, these can also be seen in the table below, along with it's functional description from eggNogmapper. 


<img width="994" height="530" alt="vulcanoplot" src="https://github.com/user-attachments/assets/361565a3-4a4b-4bdc-98eb-46914c30bae5" />

_Figure 4: Volcano plot with the 15 most differentially expressed genes labeled. Up regulated genes had a log2FoldChange > 1 and an adjusted p-value below 0.05. Down regulated genes had a log2FoldChange < -1 and an adjusted p-value below 0.05._

Proteins were deemed to be upregulated if log2FoldChange > 1 or downregulated if log2FoldChange < -1 and the adjusted p-value was below 0.05, meaning that the expression was at least either doubled or halved in comparison to the control samples. In total, 430 proteins were differentially expressed, of which 226 were downregulated and 204 were upregulated.


_Table 10: Functional annotation and expression profiles of the top 15 differentially expressed genes, with functional descriptions and COG categories assigned by eggNOG_

| Gene ID | Name in volcano plot | Up or Down regulated | eggNOG description | e-value | COG category |
| :--- | :--- | :--- | :--- | :--- | :--- |
| g1392 | HRGP | Upregulated | Hydroxyproline-rich glycoprotein family protein | 1.92e-19 | S |
| g1319 | YGGT | Upregulated | YGGT family | 6.98e-32 | S |
| g1318 | YGGT | Upregulated | YGGT family | 3.67e-38 | S |
| g167 | CDC48 | Upregulated | Galactose oxidase-like | 1.37e-55 | S |
| g756 | HSP70 | Upregulated | Belongs to the heat shock protein 70 family | 0.0 | O |
| g69 | DHRS | Upregulated | Dehydrogenase reductase SDR family member | 5.08e-110 | Q |
| g1077 | pyruvate_kinase | Upregulated | Belongs to the pyruvate kinase family | 0.0 | G |
| g681 | AADJH | Upregulated | Belongs to the Glu Leu Phe Val dehydrogenases family | 0.0 | E |
| g410 | HSP60 | Upregulated | Belongs to the chaperonin (HSP60) family | 0.0 | O |
| g250 | g250 | Upregulated | Not in eggNog | NA | NA |
| g51 | CaMBPs | Downregulated | Ran-binding protein 1 homolog | 5.32e-96 | U |
| g1165 | Peptidase_A1 | Downregulated | Belongs to the peptidase A1 family | 8.97e-42 | O |
| g1096 | g1096 | Downregulated | Not in eggNog | NA | NA |
| g1097 | NAM | Downregulated | No apical meristem (NAM) protein | 3.14e-77 | K |
| g655 | NCS2 | Downregulated | nucleobase-ascorbate transporter | 0.0 | F |

Two of the proteins had no matches in the database eggNOG checked against, which was further investigated in the supplementary analysis. Based on the assigned COG categories, a majority of the top 15 most differentially expressed proteins are connected to post-translational modification, transport, and metabolism. These are reasonable processes for the moss to adapt during heat related stress, as the cells most likely need to adjust their metabolism to conserve energy, modify their proteins, and redistribute them within the cell to adapt to the surrounding environment. Amoung these 15 proteins there were two heat chock proteins that were identified but both these have an e-value of 0.0 making this annoations obsolete. However, if you only take into account the function of the protein and the moss's surrpunding environment, it is a very reasonable annotation as they both were upregulated.


<img width="712" height="593" alt="PCA_plot" src="https://github.com/user-attachments/assets/3c9c1378-b9c3-4109-979d-cad9888d3188" />

_Figure 5: PCA plot showing where each dot represent a biological sample. Show how different each sample are compared to each other_

The PCA plot shows that there are distinct differences between the control samples and the heat treated saples as they ar very clearly separated along the PC1 axis which explains 68‰ of the variance in the data sets. This means that the heat treatment had a significant effect on the moss and that it affected the platns transcriptome. It also shows that there were some clear differences between control 1 and the remaining two control samples this may be explained by wither biological differences or technological artefacts. 

## Extra Analysis
There are some genes that braker3 annotated in the masked genome that was not included in eggnogmapper and proteins that eggnog couldn’t annotate, these proteins are called hypothetical proteins. The purpose of this extra analysis is to try to annotate some of the hypothetical proteins that were not included in eggnogmapper. The tools used were: Blasp, InterProScan, Alphafold2 and FoldSeek. For this analysis the focus is to annotate the hypothetical proteins that were shown to be differentially expressed from the DESeq analysis. 

82 hypothetical differentially expressed proteins were identified and further analysed with the mentioned softwares. 

* blastp: 9/82
* InterProScan: 3/82 
* FoldSeek: 1/82  

Based on these results, blasp achieved the highest success rate, although the overall success rate remained low. 

There was one protein that both blastp and InterProScan annotated and agreed on the annotation which was g1794.t1. InterProScan was significantly more sure on its annotation as the e-value is 1.4E-68 while the e-value generated by blastp was 0,0265482. 

Blastp also had an overlap in annotation with the FoldSeek, g1542.t1. The annotations the softwares found were different and in this case blastp generated a better e-value of 2,2848E-08 compared to FoldSeeks e-value of 7.93e-2. Therefore, the annotation that blastp made is most likely to be true. 

The remaining annotations made by blastp and InterProScan are different so in total 12 genes out of 82 hypothetical proteins could be annotated. All software tools generated a majority of hits for uncharacterized or hypothetical proteins and while these results support the structural annotation, they do not contribute to the functional annotation. 

47 of the hypothetical proteins were shorter than 150 amino acids which makes it less likely to be an actual protein which could be an explaination as to why only 11 protein could be annotated.  

_Table 11: Summary of the annotated hypthetical proteins_

| Gene ID               | Software|Function| e-value|
|-----------------------|---------|---------|---------|
|g928.t1                | BlastP |embryonic protein DC-8| 1,48858E-09|
|g1384.t1                       | BlastP| asparaginase| 1,88571E-09|
|g1542.t1                    | BlastP       | ATP-binding cassette domain-containing protein |2,2848E-08 |
|g1542.t1                        | FoldSeek (AFDB50) | SUI1 domain-containing protein  | 7.93e-2|
|g1369.t1                    | BlastP       | asparaginase  | 4,78138E-12|
|g1583.t1                    | BlastP       | protein SUPPRESSOR OF GENE SILENCING 3 homolog isoform X3  |3,44109E-08 |
|g1583.t2                       | BlastP      | protein SUPPRESSOR OF GENE SILENCING 3 homolog isoform X3 |2,23479E-07 |
|g1590.t1                       | BlastP       | F-box only protein 6  | 0,0117285|
|g1794.t1                       | BlastP   | GPI-anchored adhesin-like protein  | 0,0265482|
|g1794.t1                   | InterProScan       | GPI-anchored adhesin-like protein | 1.4E-68|
|g1573.t1                        | InterProScan  | Microtubule-binding protein tangled-related |2.9E-22 |
|g294.t1                      | InterProScan       |  Immunoglobulins      | 3.2E-6|
|g294.t1                     | FoldSeek (AFDB50) | Filamin repeat domain containing protein  | 2.79e-14|
|g1542.t1                       | FoldSeek (AFDB50) | SUI1 domain-containing protein  | 7.93e-2|


<img width="760" height="429" alt="Skärmavbild 2026-05-22 kl  16 33 30" src="https://github.com/user-attachments/assets/404b18c0-43a1-47e3-aa6e-53f6b7b31d7a" />



Figure 6: Functional annotation overview of total and differentially expressed (DE) proteins and the distribution of hypothetical proteins across the different stages, as well as the result of the additional atempts of functional annotation. 

