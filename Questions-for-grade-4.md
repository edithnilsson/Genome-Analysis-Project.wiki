### Reads quality control

1. How is the quality of your data?

The quality of the reads were very good before trimming and became slightly better after trimming. The reverse reads were a little bit worse towards the end of the reads butstill had a good quality. Based on the QC the adapters normally found in the beginning of the reads had already been removed.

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



8. What intermediate steps generate informative output about the assembly?
The mapping of illumina short reads against the long read assembly can give some insight to where the repetative and low complextity regions in the chromosome are.


9. How many contigs do you expect? How many do you obtain?
I expected to get around 30 and i got 43 contigs. 

10. Do you expect the same result between different assemblers, for the same data? If you tried different assemblers, what differences do you see in the result and why do you think that is?
No I dont expect the same result between differnt assemblers since they all use different methods to assemble the chromosome, I dont even expect to get the same assemble if i were to run it again with the same assembler. I would expect to see similar length of the assembly but different number of contigsm different N50 values, essentially two entierly different assemblies. It is a very complex process to find the correct path throught millions of reads without seeing able to see the whole picture. 

11. What are the k-mers? What are the problems and benefits of choosing a small or a large k-mer?


12. Some assemblers can include a read-correction step before doing the assembly. What is this step doing?


### Assembly evaluation. 

13. How does your assembly compare with the reference assembly? What could have
caused the differences?
The reference asselbly only have one contig for the entier chromosome, this is beacuse they used HiC data to scaffold the smaller contigs into  one large contig. 
The reference assembly is XXX bp, and my assembly is XXX bp. 

14. Do you think your assembly is better/worse than the public one?
I would say my assembly is worse than the public one since the public assembly have gone through more processing and most likely they have been able to rerun certain programs or processes several times to achieve the best possible result. They also have more knowledge and experience in the subject and have been able to make more conscious choices when it comes to parameters to include in the different slurms.

### Annotation

15. What types of features are detected by the software? Would you trust the prediction of some features over others and why?


16. How can you evaluate the quality of the obtained functional annotation?


17. How many features of each kind are detected in your contigs? Do you detect the same number of features as the authors? How do they differ?


18. How many genes are annotated as ‘hypothetical protein’? Why is that so? How
would you tackle that problem?

### Mapping

19. What percentage of your reads map back to your contigs? Why do you think that is?


20. What do you interpret from your read coverage differences across the genome?


21. Do you see big differences between replicates?


### Read counting

22. What is the distribution of the counts per gene (plot a histogram of read counts per
gene)? Are most genes expressed? How many counts would indicate that a gene is
expressed?

### Expression analyses

23. If your expression results differ from those in the published article, why could it be?


24. How do the different samples and replicates cluster together?


25. How did you sort your differential expression results? Why?


26. Do you need a normalization step? What would you normalize against? Does DESeq do it?


27. What would you do to increase the statistical power of your expression analysis?