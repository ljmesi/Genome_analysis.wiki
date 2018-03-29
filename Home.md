# Genome analysis - project wiki

## Project plan

### Aims

Here will be some details.

### Execution

What type of analyses will you perform in order to answer these questions? And in which order? Which softwares will you use? Are there any time bottlenecks? If so, can you identify any analyses that will require longer times?

What is the time frame for your project? Can you define some time checkpoints for when you should have finished certain analyses? When do you need to have finished running all the softwares so you can start to analyze the data?

What types of data will you be handling? How much space do you need in order to store those data? (You might not know that in advance, but pay attention to this as you work and manage your available space!)

(IGV for visualization and sanity checking of the genomes)

1. Reads quality control 

   FastQC for Illumina reads

   Canu for PacBio/MinION reads 

   ​

2. Reads preprocessing for removing low quality base-calls and adapters

   Trimmomatic (50 min/file) for Illumina reads (For only one reads set)

3. Genome sequencing - DNA assembly

   Long PacBio RSII reads (Canu 4,5 h) are assembled. 

4. Assembly evaluation (Quast 15 min(/MUMmerplot 5 min/BCFtools 90 min))

   The assembled contigs are corrected by aligning short Illumina reads (BWA).

5. Aligning the remaining (only chromosomal?) non-overlapping contigs (BLAST) to NCBI Genbank database to determine eventual order of the contigs based on similar organism's genome.

6. Assembly of Illumina reads together with NanoPore (MinION) (SPAdes  assembler 2h)

   ​	(Note: 1 kmer size, don't use --careful option and error correction)

   ​

   ​

7. Alignment of the reads from transcriptome to the genome

8. Comparison of transcriptome in rich medium and in human serum

9. Tn-seq

10. Gene Annotation

### Data organization

