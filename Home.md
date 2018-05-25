# Genome analysis - project wiki

## Project plan

### Aims

The aim of the project is to duplicate certain parts of the paper by Zhang et. al. 

### Execution

#### Basic analyses

1. ##### Reads quality control 

   Input: fastq.gz
   Output: fastq.gz

  - [x] FastQC for Illumina reads. (Remove parts of reads with low quality or adapters still present on the reads. ) The following steps were redundant because the data was already clean.
  - [x] (Preprocessing of Illumina HiSeq 2500 reads for removing low quality base-calls and adapters 
      Trimmomatic (50 min/file) for Illumina reads) 
  - [x] (Redo FastQC in order to ascertain that the eventual problems previously present have been solved.)

2. ##### Genome sequencing - DNA assembly

   Input: fastq.gz
   Output: fastq.gz

   (IGV for visualization and sanity checking of the genomes)

  - [x] Long PacBio RSII SMRT reads are assembled (Canu 4,5 h). 

  - [x] Evaluation of PacBio and Illumina&NanoPore assemblies (MUMmerplot 5 min (reference genome comparison))

3. ##### Annotation of the genome

   - [x] Prokka (5 min) combines both structural and functional annotation of prokaryotic genomes by predicting and identifying genetic elements encoded in the genome.
   - [x] eggNOGmapper (functional annotation of already predicted sequences)

4. ##### Synteny comparison with a closely related genome of E. faecalis

5. ##### RNA-seq

- [x] FastQC for reads quality control

   Input: fastq.gz 
   Output: fastq.gz

- [x] Preprocessing of 100 bp paired end Illumina HiSeq 2500 reads for removing low  quality base-calls and adapters 

   Trimmomatic (50 min/file) for Illumina reads (For RNA_raw_data) 

- [x] FastQC for reads quality control in order to ascertain that the preprocessing was successful


6. ##### Alignment of the reads from transcriptome to the genome 

- [x] Mapping the RNA-seq reads with BWA to the reference genome (SAMTools) 

 Output: Linked to SAMTools in order to get compressed BAM file

7. ##### Comparison of transcriptome in rich medium and in human heat-inactivated serum (Differential expression analysis)

- [x] Read counting with HTSeq (Python package) i.e. how many reads map to different genomic features (i.e. genes) or to specific contigs. 
- [x] Comparing the amount of reads between transcriptome in rich medium and in human heat-inactivated serum using DESeq2 (R package included in Bioconductor)  

#### Extra analyses

- [ ] Identify essential genes for growth in human serum based on the Tn-Seq data-analysis.

- [x] Assembly of Illumina reads together with NanoPore (MinION) (SPAdes assembler 2h) 

  (Note: 1 kmer size, don't use --careful option and error correction)

- [ ] Produce a ML phylogenetic tree

- [ ] Evaluate antibiotic resistance potential by finding resistance genes with ResFinder

- [ ] Find SNPs by performing variant calling 

- [x] Assembly evaluation with QUAST 

- [x] Plasmid identification.

- [x] Identifying possible base-calling and assembly errors by aligning short reads to assembled contigs

- [ ] Implement a workflow with Snakemake. [[1]](#footnote1)


### Data organization

![dataorganisation3](/home/john/Desktop/dataorganisation3.png)

<a name="footnote1">[1]</a>: https://snakemake.readthedocs.io/en/stable/ 
(Not sure if this is feasible in the timeframe allocated to this course. )

## Reporting

### 19/4 2018

#### Symbolic links

Made symbolic links to subreads from PacBio. They were named: 

PacBio_subread_1.fastq.gz
PacBio_subread_2.fastq.gz
PacBio_subread_3.fastq.gz
PacBio_subread_4.fastq.gz
PacBio_subread_5.fastq.gz
PacBio_subread_6.fastq.gz

Made also symbolic links to RNA-seq raw data from Serum replicate 1 forward and reverse strands named:

RNA-Seq_Serum_replicate_1_forward.fastq.gz
RNA-Seq_Serum_replicate_1_reverse.fastq.gz

#### Running quality control on RNA-seq raw data

The RNA-seq quality control was performed by logging in to a working node:

```bash
salloc -A g2018003 -p core -n 2 -t 02:30:00 --reservation=g2018003_6
```

and then performing the actual analysis with FastQC:

```shell
module load bioinfo-tools 
module load FastQC
fastqc ./RNA-Seq_Serum_replicate_1_forward.fastq.gz 
fastqc ./RNA-Seq_Serum_replicate_1_reverse.fastq.gz
```

The analysis resulted with [forward](http://htmlpreview.github.com/?https://github.com/ljmesi/Genome_analysis/blob/master/analyses/01_quality_control/RNA_raw_data/RNA-Seq_before_trimming/RNA-Seq_Serum_replicate_1_forward_fastqc.html) and [reverse](http://htmlpreview.github.com/?https://github.com/ljmesi/Genome_analysis/blob/master/analyses/01_quality_control/RNA_raw_data/RNA-Seq_before_trimming/RNA-Seq_Serum_replicate_1_reverse_fastqc.html)  reads summary quality reports.

### 21/4 2018

#### Running genome assembly for PacBio data

The shell script used for this was [pacbio_assembly.sh][1].

[1]: https://github.com/ljmesi/Genome_analysis/commit/c6cd0d61a00897bd398ab8895dc224f45aabd86f#diff-13f1324772679a9ca8d184f588204561	"pacbio_assembly.sh"

### 25/4 2018

#### Running quality control on Illumina DNA data

The procedure was similar to the previous quality control. It was run on a working node in commandline:

```shell
module load bioinfo-tools 
module load FastQC
fastqc WGS_forward.fq.gz 
fastqc WGS_reverse.fq.gz
```

The results on [forward](http://htmlpreview.github.com/?https://github.com/ljmesi/Genome_analysis/blob/master/analyses/01_quality_control/DNA_raw_data/WGS_forward_fastqc.html) and [reverse](http://htmlpreview.github.com/?https://github.com/ljmesi/Genome_analysis/blob/master/analyses/01_quality_control/DNA_raw_data/WGS_reverse_fastqc.html) Illumina HiSeq 2500 data showed that no pre-processing was necessary.

### 27/4 2018

#### Running genome assembly for Illumina and Oxford NanoPore (Minion) reads

The following sbatch script was run in spades to carry out the genome assembly:  [illumina_nanopore_assembly.sh][2].

[2]: 	https://github.com/ljmesi/Genome_analysis/commit/29c81a68f370a211df84ddf484c36979afe22732#diff-cceff6b69f0aab3ee20bcc8a9392a412 "illumina_nanopore.sh"

#### Preprocessing the RNA-Seq raw data

As FastQC tends to yield skewed results with RNA-Seq data Trimmomatic 0.36 was run with default parameter values and ILLUMINACLIP with default values. The sbatch script for running it was [rna-seq-trim_1.sh][3].

[3]: 	https://github.com/ljmesi/Genome_analysis/commit/a7725409e38ec79ad9816f7ab7ff7c91ba6da335#diff-e8a159dd2bcfff3e176fc8b8200f80e0 "rna-seg-trim_1.sh"

### 9/5 2018

#### Running a new quality check on Trimmomatic 0.36 preprocessed RNA-Seq raw data with FastQC 

```
fastqc RNA-Seq_trim_paired_1.fg.gz 
fastqc RNA-Seq_trim_paired_2.fg.gz 
fastqc RNA-Seq_trim_unpaired_1.fg.gz 
fastqc RNA-Seq_trim_unpaired_2.fg.gz 
```

As a result some of the issues detected in the previous quality check were corrected as can be seen in the reads in which remained both [forward](http://htmlpreview.github.com/?https://github.com/ljmesi/Genome_analysis/blob/master/analyses/01_quality_control/RNA_raw_data/RNA-Seq_after_trimming/RNA-Seq_trim_paired_1.fg_fastqc.html) and [reverse](http://htmlpreview.github.com/?https://github.com/ljmesi/Genome_analysis/blob/master/analyses/01_quality_control/RNA_raw_data/RNA-Seq_after_trimming/RNA-Seq_trim_paired_2.fg_fastqc.html) reads survived the processing and the unpaired ones in which only the [forward](http://htmlpreview.github.com/?https://github.com/ljmesi/Genome_analysis/blob/master/analyses/01_quality_control/RNA_raw_data/RNA-Seq_after_trimming/RNA-Seq_trim_unpaired_1.fg_fastqc.html) or the [reverse](http://htmlpreview.github.com/?https://github.com/ljmesi/Genome_analysis/blob/master/analyses/01_quality_control/RNA_raw_data/RNA-Seq_after_trimming/RNA-Seq_trim_unpaired_2.fg_fastqc.html) read survived. 

#### Running assembly evaluation with MUMmer/3.9.4alpha and Mummerplot

The sbatch script [mummerplot_assembly_only_chromosomal.sh](https://github.com/ljmesi/Genome_analysis/blob/master/code/mummerplot_assembly_only_chromosomal.sh) was utilised for evaluating the assembly of PacBio reads.  In the script the query sequence is only the chromosome. This graph was produced by the script.

![mummerplot_assembly_only_chromosomal.png](https://github.com/ljmesi/Genome_analysis/blob/master/analyses/03_genome_assembly/PacBio_assembly_evaluation/Mummer/mummerplot_assembly_only_chromosomal.png?raw=true)

Figure 1. Here we can see that only short sequences in the reverse strand matched with the [reference genome](https://www.ebi.ac.uk/ena/data/view/CP014529).

### 14/5 2018

#### Correcting assembled PacBio contigs with Illumina reads using BWA (version 0.7.17) 

This [script](https://github.com/ljmesi/Genome_analysis/blob/master/code/bwa_assembly_correction.sh) was used when applying the correction.

The resulting aln-pe.sam file was compressed to a .bam with SAMtools:

```sh
samtools view -bt ref.fa.fai aln-pe.sam > aln-pb.bam
samtools sort -T tmp -o aln-pb.sorted.bam aln-pb.bam
samtools index aln-pb.sorted.bam
```

### 16/5 2018

#### Re-Assembly with pilon  

The corrected Canu reads were assembled into a genome with [pilon script](https://github.com/ljmesi/Genome_analysis/blob/master/code/pilon_corrected_pb_il_assembly.sh).

#### Running a quality evaluation on the Illumina corrected PacBio assembly

 For evaluating the corrected PacBio [contigs quast_PacBio_corrected_Illumina.sh](https://github.com/ljmesi/Genome_analysis/blob/master/code/quast_PacBio_corrected_Illumina.sh) was run. The resulting quality report in figure 2 showed that the new assembly (denoted by pilon.fasta) was superior to the canu assembly in most parameters. 

![quast.png](https://github.com/ljmesi/Genome_analysis/blob/master/analyses/03_genome_assembly/PacBio_corrected_Illumina_evaluation/Quast_2/quast.png?raw=true)

Figure 2. Quast analysis summary of with Illumina reads corrected PacBio assembly. We can see that the new corrected assembly is superior to the assembly produced by Canu. 

In addition Mummer and mummerplot [script](https://github.com/ljmesi/Genome_analysis/blob/master/code/mummerplot_corrected_assembly_only_chromosomal.sh) was run on the assembled chromosome. Figure 3 resulted from the run.

![matches_assembly_corrected_only_chromosomal.png](https://github.com/ljmesi/Genome_analysis/blob/master/analyses/03_genome_assembly/PacBio_corrected_Illumina_evaluation/Mummer/matches_assembly_corrected_only_chromosomal.png?raw=true)



#### Synteny of E. Faecium, E. Casseliflavus and E. Faecalis 

Synteny was performed by first aligning one by one E. Faecium chromosomal genome to E. Faecalis and E. Casseliflavus after which the full Genbank genome files of [E. Faecalis](https://www.ncbi.nlm.nih.gov/nuccore/NC_004668.1) and [E. Casseliflavus](https://www.ncbi.nlm.nih.gov/nuccore/NC_020995.1) were uploaded with the alignments produced by CLI BLASTn in the previous stage.   

```bash
formatdb -i efaecium_assemble_genome_chromosome.fasta -p F
blastall -i Enterococcus_casseliflavus_ec20.fasta -d pilon.fasta -o alignment_efaecium_e_casseliflavus_e20 -p blastn -m 8

blastall -i Enterococcus_faecalis_V583_ref_genome.fna -d pilon.fasta -o alignment_efaecium_e_faecalis_v583 -p blastn -m 8
```

The resulting synteny is depicted in Figure 3.

![act.png](https://github.com/ljmesi/Genome_analysis/blob/master/analyses/06_synteny/v1/act.png?raw=true)

Figure 3. The synteny between E Casseliflavus (above), E. Faecium (middle) and E. Faecalis (below).

### 17/5

#### Functional and structural annotation

The functional and structural annotation were performed first with [Prokka/1.12-12547ca](https://github.com/ljmesi/Genome_analysis/blob/master/code/prokka.sh) and then with [eggNOG-mapper](http://eggnogdb.embl.de/#/app/emapper?jobname=MM_4cMu9H). In eggNOG-mapper the bacteria were chosen to be prioritised both in HMM database and in Taxonomic Scope and the default values in prioritising coverage were used. The fasta input file to eggNOG-mapper was one of the output files from Prokka. 

### 23/5

#### RNA-seq reads mapping of each replicate into the genome

The RNA-seq reads were mapped to the assembled genome with BWA/0.7.17 and then sorted with samtools/1.6 using [6 scripts](https://github.com/ljmesi/Genome_analysis/tree/master/code/RNA-seq_reads_mapping) (one for each replicate).

#### RNA-seq replicates reads listing by genes

The RNA-seq replicates from both BHI and Human Serum were listed by genes with [htseq 0.9.1](https://github.com/ljmesi/Genome_analysis/blob/master/code/htseq.sh). This resulted in following [reads counts](https://github.com/ljmesi/Genome_analysis/blob/master/analyses/05_rna_seq/counts.file). 

#### RNA-seq reads differential expression analysis

Differential expression analysis between the two conditions for bacteria: BHI and Human Serum was performed with a [script](https://github.com/ljmesi/Genome_analysis/blob/master/code/deseq2.r) utilising deseq2 R-package. Figure 4 illustrates the 20 most differentially expressed genes (with their gene ID:s).

![diff_exp_15.png](https://github.com/ljmesi/Genome_analysis/blob/master/analyses/05_rna_seq/diff_exp_15.png?raw=true)

Figure 4. 20 most differentially expressed genes in BHI and human blood serum. Column Serum_Replicate_3 was dropped because it contained only zeros. 

### 24/5 

#### Plasmid identification

A simple blast search could be performed in [Nucleotide BLAST](https://blast.ncbi.nlm.nih.gov/Blast.cgi?PROGRAM=blastn&PAGE_TYPE=BlastSearch&LINK_LOC=blasthome). 6 plasmids could be identified. In the following table are presented plasmids which were identified from the Illumina corrected Canu assembly.

| File name                                                    | Plasmid name                                                 | E-value | Q coverage |
| ------------------------------------------------------------ | :----------------------------------------------------------- | ------- | ---------- |
| [2.fasta](https://github.com/ljmesi/Genome_analysis/blob/master/analyses/03_genome_assembly/PacBio_corrected_Illumina/2.fasta) | [Enterococcus faecium strain E745 plasmid pl2](https://www.ncbi.nlm.nih.gov/nucleotide/CP014531) | 0.0     | 100%       |
| [3.fasta](https://github.com/ljmesi/Genome_analysis/blob/master/analyses/03_genome_assembly/PacBio_corrected_Illumina/3.fasta) | [Enterococcus faecium strain E745 plasmid pl5](https://www.ncbi.nlm.nih.gov/nucleotide/CP014534) | 0.0     | 99%        |
| [4.fasta](https://github.com/ljmesi/Genome_analysis/blob/master/analyses/03_genome_assembly/PacBio_corrected_Illumina/4.fasta) | [Enterococcus faecium strain E745 plasmid pl4](https://www.ncbi.nlm.nih.gov/nucleotide/CP014533) | 0.0     | 98%        |
| [5.fasta](https://github.com/ljmesi/Genome_analysis/blob/master/analyses/03_genome_assembly/PacBio_corrected_Illumina/5.fasta) | [Enterococcus faecium strain E745 plasmid pl6](https://www.ncbi.nlm.nih.gov/nucleotide/CP014535) | 0.0     | 99%        |
| [6.fasta](https://github.com/ljmesi/Genome_analysis/blob/master/analyses/03_genome_assembly/PacBio_corrected_Illumina/6.fasta) | [Enterococcus faecium strain E745 plasmid pl3](https://www.ncbi.nlm.nih.gov/nucleotide/CP014532) | 0.0     | 99%        |
| [7_8.fasta](https://github.com/ljmesi/Genome_analysis/blob/master/analyses/03_genome_assembly/PacBio_corrected_Illumina/7_8.fasta) | [Enterococcus faecium strain E745 plasmid pl1](https://www.ncbi.nlm.nih.gov/nucleotide/CP014530) | 0.0     | 99%        |

Table 1. The names of contigs from the corrected assembly, the names of identified plasmids and the alignment e-values and coverages of the alignments.  