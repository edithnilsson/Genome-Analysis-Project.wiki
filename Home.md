#Aim 
The aim of this project is to assemble a part of the Niphotrichum japonicum genome, specifically chromosome 3. This will be done using raw data collected in the study performed by Xuping Zhou et al (2023).With the constructed genome I want to get insights about what genomic characteristics make it resilient to heat related stress.

#Analysis and Softwares
(added som buffert time extra on each analysis) 
| Analysis| Type | Purpose | Software| Running Time| Mandatory/Optional|
| :--- | :---: |:---: | :---: | :---:| :---: |
|Read Quality Control | Illumina | Check the quality of the short reads | FastQC | ~30 min (1 core)| Mandatory |
|Short reads preprocessing| Illumina | Remove adapters and low quality basecalls | Trimmomatic | ~ 2h (1 core)| Mandatory|
|DNA assembly| Nanopore |  | Flye | ~ 55h (1 core) (27 med två cores?)||Mandatory|
|DNA assembly| Illumina| Polish the long read assembly | Pilon | ~ 30h (2 cores)||Mandatory|
|Assembly Scaffolding|Polished contigs| Scaffold the assembly to create one coherent sequence/contig| Yahs | ~ 5h (2h (4 cores) (4 med 2 cores?)||Optional|
|Genome Masking|Polished contigs| Detect and mask repetitive sequences in the genome to accurately annotate genes in the genome | RepeatMasker | ~ 10h (2 cores)||Mandatory|
|Assembly Evaluation|Generated Genome Assembly| Evaluate how good the genome assembly is | Quast | ~ 30 min (1 core)||Mandatory|
|Assembly Evaluation|Generated Genome Assembly| Compare the assembled gene content compared to known evolutionarily conserved genes - estimates completness| BUSCO | ~ ?? min||Mandatory|
|Genome Annotation|Generated Genome Assembly|Structural annotation of genome| BRAKER3 | ~ 30h (1 core) (15 med två cores?)||Mandatory|
|Genome Annotation|Generated Genome Assembly|Functional annotation of genome| EggNOGmapper | ~ 20h (1 core) (10 med två cores?)||Mandatory|









