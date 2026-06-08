### Reads quality control

1. How is the quality of your data?

The mean quality score remained Q34 or above for the entire length of the read pre trimming. As shown in the "Per base sequence quality" graph there were some variance between 120 - 140 bp, where the lowest phred score dropped to Q24. By removing some low quality bases the variance for ~120-130 bp were removed. Additionally, the quality variance between positions 130 and 135 bp decreased, raising the lower 10th percentile to a Phred score of Q27. 

The reversed reads had a slightly lower mean quality towards the end of the read compared to the forward reads, and showed a larger variance where the lower 10th percentile boundary dropped to Q25 starting from the position ~85bp, pre trimming. Post trimming the reads the mean quality score remained the same, ~Q33 or above, while the variance between ~70-85 were removed and the 10th percentile boundary between ~85-94 were raised. 

Based on the QC the adapters normally found in the beginning of the reads had already been removed.

2. What can generate the “fails” in FastQC that you observe in your data? Can these
cause any problems during subsequent analyses?

QC measure the reads quality based on different requirements such as how even they are in length, GC content, how many copies of different reads there are. My reads got warnings for: 

* Per base sequence content - there is a slight imbalance in nucleotide composition (A/T and C/G differing by more than 10%) 
* Sequence Length Distribution - there is an uneven distribution of sequence lengths 
* Sequence Duplication Levels - some sequences are a little overrepresented in the dataset

I dont think these particular warnings will cacuse any significant problems in subsequent analyses as the overall quality of the reads remain very good. When you look at the corresponding graphs to the warning number, you see that a large majority of the reads are the correct length and there are a few base pairs left of the adapters at the beginning of them and that there are some copies of the reads but nothing significant.

### Reads preprocessing 

3. How many reads have been discarded after trimming?

For the both the forward and reverse reads 424998 reads were discarded after trimming.

4. How can this affect your future analyses and results?

Since both reverse and forward lost the same number of reads, this should not affect future analysis or results, especially considering that it only corresponded to about 2% of the total number of reads.

5. How is the quality of your data after trimming?

The reads were slighltly imporved towards the end of them. However none of the warnings disapearded. 


6. What quality threshold did you choose for the leading/trailing/slidingwindow
parameters, and why?

Leading 20: cuts of bases from the begining of the quality score is below 20
Trailing 20: cuts of bases from the end of the quality score is below 20
* a phred score of 20 indicates a base-call accuracy of 99%. I chose this since the quality of the reads were already high and to further ensure an even higher quality of the reads. 

Slidingwindow 4:15: scans the read with a sliding window of size 4 and cuts once the quality score within the window is below 15
* A phred score of 15 means approxiamtely 96.8% accuracy. 4:15 seemed to be standard for Illumina reads. 

Milen 50: drops the read if the total length is shorter than 50 bp
* If reads are too short, they lose their uniqueness and risk being aligned to several different regions in the genome, especially repetative regions. 

### Genome and Metagenome Assembly

7. What information can you get from the plots and reports given by the assembler (if
you get any)?

From the Flye output, several different important statistical metrics can be obtained, such as the assembly length, the number of contigs, N50, and L50. The assembly can also be visualized using the .gfa file with Bandage, which shows how reads were assembled into contigs as well as repetitive regions within the assembly.

8. What intermediate steps generate informative output about the assembly?

The mapping of illumina short reads against the long read assembly can give some insight to where the repetative and low complextity regions in the chromosome are.


9. How many contigs do you expect? How many do you obtain?

The ideal number of contigs would be one, indicating I managed to assemble the entire chromosome with one continuous contig. However, I suspected that it would not be possible without scaffolding the contigs obtained from flye due to complex genomic structures such as repetative regions resulting in a fragmented assembly. I therefore anticipated that I would obtain a fragmented assembly consising of approximately 30 contigs. 
I obtained 43 contigs which was more than expected but it supports my initial reasoning that the assembly would be fragmented. 

10. Do you expect the same result between different assemblers, for the same data? If you tried different assemblers, what differences do you see in the result and why do you think that is?

No I dont expect the same result between differnt assemblers since they all use different methods to assemble the chromosome, I dont even expect to get the same assemble if i were to run it again with the same assembler. I would expect to see similar length of the assembly but different number of contigsm different N50 values, essentially two entierly different assemblies. It is a very complex process to find the correct path throught millions of reads without seeing able to see the whole picture. 

11. What are the k-mers? What are the problems and benefits of choosing a small or a large k-mer?

K-mers are DNA sequences of a length of k bp that sequencing reads are broken down during assembly. These k-mers are used to identify overlaps between reads to assemble them into contigs. If the k-mer size is small, the assembly will be sensitive to overlaps, creating a large number of contigs, which can be useful in low-complexity regions; however, if they are too short, they become highly sensitive to repetitive regions, which may result in many loopy structures in the assembly. Conversely, large k-mers will be more stringent in the assembly process and create larger contigs. However, they can be too sensitive to imperfect alignments, resulting in many unassembled, "lonely" reads.

12. Some assemblers can include a read-correction step before doing the assembly. What is this step doing?

The read correction step corrects potential sequecning errors in the reads before the assembly beginsb by comparing the different reads and detecting potential sequecning errors.

### Assembly evaluation. 

13. How does your assembly compare with the reference assembly? What could have
caused the differences?

The reference asselbly only have one contig for the entier chromosome, this is beacuse they used HiC data to scaffold the smaller contigs into  one large contig. 
The reference assembly is 16562260 bp, and my polished assembly is 16906993 bp. This can be explained by the fact that we used different assemblers that handle repetative regions differently. We also may also have used different settings when preprocessing the reads resulting in different assemblies.

14. Do you think your assembly is better/worse than the public one?

By comparing my assembly with the reference assembly, they are very similar in length. My assembly is slightly longer than the reference, and assuming that the reference represents a "perfect" assembly, this could suggest that my assembly, for example, contains some elongated repetitive regions. However, since both the total length and GC content of my polished assembly are very similar to those of the reference genome, I would say that my assembly is of good quality. The most obvious difference is the number of contigs that the assemblies consist of. My assembly is made up of 43 contigs, while the reference consists of only one. This indicates that my assembly is of worse qulaity in terms of continuity. 
A likely reason for this is that the reference assembly has undergone further processing such as scaffolding   that I did not perform on my assembly. 

| Metric| Polished|Reference | 
| :--- | :--- |:--- |
| Total lenght | 16906993 |16562260| 
| Nr contigs| 43 |1| 
| N50 | 2078041 |16562260 | 
| Largest contig| 5064073 |16562260| 
| GC contig| 41.90%|41.76%| 


### Annotation

15. What types of features are detected by the software? Would you trust the prediction of some features over others and why?

Braker3 predicts strucutral annotations such as transcripts, exons and introns. Predictions that have high RNA-seq support are generally more reliable than those only supported by prohint but lacks the support of RNA seq, and predictions purely made based on ab initio modeling. 

16. How can you evaluate the quality of the obtained functional annotation?

The quality of the functionally annotated genes can be evaluated by assigned COG categories, KEEG pathways and GO terms and the functional discriptors. Another metric that can be used is the assigned e-value which indicates the statistical significance of the sequence alignment and shows how reliable the software's match is to the database.

17. How many features of each kind are detected in your contigs? Do you detect the same number of features as the authors? How do they differ?

| Feature | Count |
| :--- | :--- |
| Genes | 1802 |
| Transcripts | 1982 |
| Exons | 9601 |
| CDS | 9601 |
| Introns | 7619|

I do not detect the same number of features as they do in the original study as I only look at one out of 14 chromosomes. For example the orignial study identifies 26898 protein coding genes while I only could find 1802 genes in chromosome 3. 


18. How many genes are annotated as ‘hypothetical protein’? Why is that so? How
would you tackle that problem?

Braker identified 1,982 potential proteins. The hypothetical proteins are those that were either not included in eggNOGmapper or could not be annotated by the software. These add up to 637 hypothetical proteins. Niphotrichum japonicum is not a model organism, which means its genome has not been extensively researched. Therefore the probability of finding hypothetical proteins is much higher. Furthermore, some of the proteins identified by braker3 are very short, which means that the probability of finding a match in the databases used by eggNOG is slim, as these sequences may not be actual proteins, or they may only be fragments of proteins.

Just because eggNOG-mapper could not annotate a protein does not mean that it is not a protein. To further explore whether these hypothetical proteins have been previously annotated, other databases and annotation softwares can be utilized, such as BLASTp, InterProScan, AlphaFold, and FoldSeek.

### Mapping

19. What percentage of your reads map back to your contigs? Why do you think that is?

The percentage of reads that mapped against the contigs varies between 9.48% to 9.63% within the control samples and between 9.86% 10.42% within the heat treated samples. It is a relatively low percentage but this is to be expected as the reads are generated from the whole genome but the assembly is only of chromosome 3. The percentage of mapped reads slightly increased between the control samples and the heat treated samples which means that some genes on chromosome three were turned on during the heat stress. 

20. What do you interpret from your read coverage differences across the genome?

To get an overview of the coverage across the genome I used Samtools coverage on all bam files generated by hisat2 which showed that there were a lot of contigs that never aligned with any reads and some contigs that had very high coverge. Contig_2, contig_50 and contig_45 showed the highest coverage across all samples which means that they contain highly active genes. Regions that have no coverage can also be introns or other non coding regions that the RNA seq do not contain as they only contain transcriped sequences from expressed regions.  

21. Do you see big differences between replicates?

No I do not see big difference between the diffrent replicates. There were some variation within the control and heat treated samples, but that is to be expected as they come from different biological entities and will have slighlty different responses to the environmental contidions and might be in different developmental stages when the samples were taken. 



### Read counting

22. What is the distribution of the counts per gene (plot a histogram of read counts per
gene)? Are most genes expressed? How many counts would indicate that a gene is
expressed?

As can be seen in the graph, there are 200 genes with zero counts, indicating that they were never expressed in the collected transcriptome. A normal threshold for the number of read counts a gene must have to be considered expressed is 10. This shows that the majority of the genes seem to have been expressed. Looking along the x-axis, we can see that there are many genes that appear to be lowly or moderately expressed, followed by another peak in frequency (number of genes) around 1,000 read counts, meaning that there are several highly expressed genes on chromosome 3.

<img width="796" height="604" alt="read_counts" src="https://github.com/user-attachments/assets/028aa92c-0196-42c8-998f-dad2838b8bea" />


### Expression analyses

23. If your expression results differ from those in the published article, why could it be?

The differences between the results can be explained by several different factors. One of the main explanations would be that my expression results are based on chromosome 3 alone, while the published articles had access to the whole genome. The probability that other genes were more differentially expressed on other chromosomes is high, which would therefore result in different results from mine. Moving on, the criteria for identifying differentially expressed genes may vary, and in a similar manner, the way the data was processed and handled leading up to the differential expression analysis affects which differentially expressed genes could be, and have been, detected.

24. How do the different samples and replicates cluster together?

The control and heat-treated samples are very distinctly separated along the Principal Component 1 (PC1) axis, which explains 68% of the variance in the dataset. This strongly indicates that the heat treatment had a significant impact on the samples. Along the PC2 axis, which explains 19% of the variance, the heat-treated samples form a cluster while the control samples do not. The control 1 sample differs significantly from the other control samples, indicating either biological variance or a technical error.

<img width="712" height="493" alt="PCA_plot" src="https://github.com/user-attachments/assets/d6d101cb-8507-41fb-baa2-0f1084b0818e" />


25. How did you sort your differential expression results? Why?

To separate genes that are differentially expressed from those that are not, I set a threshold for the log2Fold Change to be over 2, meaning that the gene expression had to either double or be halved in the heat-treated samples. Furthermore, this change had to have a p-value under 0.05, which filters out statistically insignificant hits.

26. Do you need a normalization step? What would you normalize against? Does DESeq do it?

Yes, when working with the differential expression of RNA-seq data, a normalization step is very important to ensure the results are not skewed. DESeq performs the normalization automatically. It normalizes based on sequencing depth to account for an uneven distribution of the total number of reads across samples and RNA composition to account for an uneven distribution of specific RNA species between samples.

27. What would you do to increase the statistical power of your expression analysis?

To increase te statistical power of the expression analysis the first thing I would do is increase the number of biological samples, for examples instead of three samples of each use 5 samples. You could also increase the overall sequencing depth. 