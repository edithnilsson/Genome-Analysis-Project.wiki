# DNA-seq Preprocessing

## Illumina short reads 
The Illumina reads are paired end which allows for a better accuracy during read alignment and better assembly of repetative regions. 
The Illumina short reads were trimmed using the software Trimmomatic, and the quality of the reads were checked using the software FastQC before and after trimming. 

* Leading 20: cuts of bases from the begining of the quality score is below 20 
* Trailing 20: cuts of bases from the end of the quality score is below 20 
* Slidingwindow 4:15: scans the read with a sliding window of size 4 and cuts once the quality score within the window is below 15 
* Milen 50: drops the read if the total length is shorter than 50 bp

### Before trimming: 

| Före | Efter |
|------|-------|
| <img src="https://github.com/user-attachments/assets/703961d9-7170-4c13-8e21-8a218b6026ba" height="250"/> | <img src="https://github.com/user-attachments/assets/095054ab-1a68-4f25-abcb-963f42ea431f" height="250"/> |
| <img src="https://github.com/user-attachments/assets/91ebc25a-a56d-4369-a081-ff79d2896c49" width="300"/> | <img src="https://github.com/user-attachments/assets/38c39bd7-95fc-449c-885e-3770b13d954f" width="300"/> |
| <img src="https://github.com/user-attachments/assets/723269de-f6ea-4a96-a0fb-1b32e535343d" width="300"/> | <img src="https://github.com/user-attachments/assets/bdf235f0-7424-4449-b3cd-828be023baf6" width="300"/> |
| <img src="https://github.com/user-attachments/assets/be51543d-8130-4b16-9ef7-3774f913bbb7" width="300"/> | <img src="https://github.com/user-attachments/assets/765282f1-05c7-4928-9435-000d69f0b34c" width="300"/> |
| <img src="https://github.com/user-attachments/assets/5be600c6-ee19-49c9-a490-9fb1d9e63a55" width="300"/> | <img src="https://github.com/user-attachments/assets/765b76a8-8744-4974-9567-ac82c71ef944" width="300"/> |
| <img src="https://github.com/user-attachments/assets/5eb9c1a0-e546-46c3-9c23-bb02e0d43917" width="300"/> | <img src="https://github.com/user-attachments/assets/90c3c6a8-f85e-4abe-be79-3623fdc9b94f" width="300"/> |
| *Pre trimming* | *Post trimming* |











## Nanopore long reads

# Genome Assembly

## Long read assembly

## DNA mapping

## Polishing 

# Assembly Evaluation

## BUSCO 

## Quast

# Annotation 

## RNA mapping

## Genome masking 

## Structural annotation

## Functional annotation 

# Differential Expression Analysis

## Read counting

## Expression analysis