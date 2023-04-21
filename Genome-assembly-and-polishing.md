# Quality check

**Nanoplot** is a plotting and evaluating tool for long-read sequencing data. It will create a plot showing the distribution of reads lengths and quality scores. 

**Usage**
1. Search and click "nanoplot" from the tools
<img width="606" alt="image" src="https://user-images.githubusercontent.com/62360632/221433588-b1899fad-beef-429f-95cc-1316dbb29675.png">

2. Select parameters
   - Type of file (fastq)
   - Files (select your input file)
   - "Options for filtering or transforming input prior to plotting" (i.e., maximum reads length, minimum reads length, minimum quality scores etc.)

<img width="606" alt="image" src="https://user-images.githubusercontent.com/62360632/221433620-1c15cd2a-d48f-4cba-98fc-e169be3e84d5.png">


3. Click "Execute" 

<img width="606" alt="image" src="https://user-images.githubusercontent.com/62360632/221433703-cd1dd8b0-2804-47a1-a5bc-668f681f9688.png">


_Command line example_
```
NanoPlot --fastq <Your fastq file>.fastq 
         --minlength 150 
         --outdir <output directory in your computer>
         --tsv_stats
```

**Example results**

1. Table

Summary statistics table contains multiple basic statistics related to the read length and quality. If reads are too short (lower read length N50) or have very low quality, consider (i) re-sequencing DNA or (ii) high accuracy basecalling using post-basecalling programs. 

<img width="720" alt="Screen Shot 2023-02-19 at 5 00 46 PM" src="https://user-images.githubusercontent.com/62360632/219977828-ea2c9593-3fd6-4369-9c88-17c4b0c45aca.png">


2. Plots

Multiple plots can be used to represent the length and quality of sequence reads. The two most commonly used plots are (i) histogram of read lengths and (ii) read lengths vs. average read quality plots

<img width="500" alt="Screen Shot 2023-02-19 at 5 00 54 PM" src="https://user-images.githubusercontent.com/62360632/219977775-179266ce-3d54-4653-a9e9-61f9441dbae1.png">

This plot shows the relationship between the read length (x-axis) and read count (y-axis). You can find distribution of length from each read

<img width="500" alt="Screen Shot 2023-02-19 at 5 01 23 PM" src="https://user-images.githubusercontent.com/62360632/219977777-1207d7b0-a37f-4cf1-bcbd-2e6e59b65f16.png">

This plot compare read lengths and their average read quality. Top-right direction will indicate long and good quality, bottom-left direction will indicate short and poor quality. 


# Genome assembly
![image](https://user-images.githubusercontent.com/62360632/219973554-7b6c6496-6d89-42e3-8996-71c826fee83a.png)

**Genome assembly** (sequence assembly) is to aligning and merging fragments (reads) into longer sequence (contigs) in order to reconstruct the original sequence. We are expecting complete or nearly-complete chromosome and/or plasmids sequences using long-read sequencing.

We will use a de-novo (meaning "reference free") genome assembler "Flye". Flye is a de-novo assembler for long read sequencers such as Nanopore or PacBio. 

**Flye outline**

![image](https://user-images.githubusercontent.com/62360632/219973826-2051fef2-5d83-4a06-adc4-ccf941552004.png)

**a**, A ‘genome’ with two 99% identical copies of a repeat R1 and two 99% identical copies of a repeat R2. Segments A, B, C, and D represent non-repetitive regions. **b**, A set of reads sampled from the genome. **c**, Two (misassembled) disjointigs AR1DR2A and R2CR1BR2C derived from the reads. **d**, Concatenate of the disjointigs. **e**, Repeat plot of the concatenate. **f**, Repeat graph constructed by ‘gluing’ vertices in the concatenate according to the repeat plot. For each two-dimensional point (x, y) in the repeat plot, we glue vertices x and y in the concatenate. **g**, Aligning reads against the repeat graph. **h**, Resolving the bridged repeat R1 and reconstructing its two copies R′1 and R′′1. The differences between each copy of this repeat and the consensus of this repeat are shown as small diamonds. **i**, Resolving the unbridged repeat R2 with two slightly diverged copies. Supplementary Note [4](https://www.nature.com/articles/s41587-019-0072-8#MOESM1) describes the Flye assembly of a simulated genome modeled after the genome shown in a.

**Usage**
1. Search and click "flye" from the tools

<img width="606" alt="image" src="https://user-images.githubusercontent.com/62360632/221434560-8f86295d-9ee5-4f67-9b57-c7bbd49d5d59.png">

2. Select parameters you want to specify
   - Input reads (fastq) - DO NOT select individual fastq file, select concatenated dataset
   - Mode (We are using Nanopore raw reads, but if you have other types of reads, you can specify)
   - Minimum overlap between reads (By default, it is chosen automatically based on the read length distribution)
   - Number of polishing iterations (Default:1, additional iterations might be helpful to correct small assembly error, but requires more time to complete

<img width="606" alt="image" src="https://user-images.githubusercontent.com/62360632/221434603-01fea7fd-06be-44fa-a0c3-e58b286d7761.png">


3. Click "Execute" 

Check new datasets are created on your history

<img width="606" alt="image" src="https://user-images.githubusercontent.com/62360632/221434648-5a4d2fc3-46a9-47d1-be1c-2a887657bbf0.png">


_Command line example_
```
flye --nano-raw <your input file>.fastq 
     -o out_dir <output directory name>
     -t <number of threads> 
     -i 1 ##Number of polishing iteration 
```

**Results**

On the History panel, you will see four different datasets were created
1. Flye: consensus - fasta file that we need for further processing
2. Flye: assembly graph 
3. Flye: graphical fragment assembly
4. Assembly info - provide basic information about each contig (i.e., length, coverage, circularity, etc.)


# Genome polishing

Microbial genome assembly using long-read sequences has a problem of their relatively lower accuracy of the reads (low quality reads) than the short-read sequencing platforms. Therefore, the genome polishing process after genome assembly can minimize the remaining errors in the genome assembly and ensure achieving a high-quality genome for downstream analysis. 

Ideally, hybrid assembly (using both short-read and long-read) can capture advantages from both platforms (i.e., higher accuracy from short-read and longer length from long-read). However, using additional short-read requires more time and financial costs to generate data. In contrast, it is still possible to polish the genome using only the long-read produced by Nanopore. 

**Medaka** is a genome polishing tool to create consensus sequences and variant calls from nanopore sequencing data by neural networks applied a pileup of individual reads against an assembled draft genome. 

**Diagram of genome polishing**

<img width="451" alt="Screen Shot 2023-02-19 at 5 14 11 PM" src="https://user-images.githubusercontent.com/62360632/219978293-f81f9521-5767-41ce-ad52-5d129ffc6d1b.png">


**Usage**

1. Search and click "medaka consensus pipeline" from the tools
<img width="606" alt="image" src="https://user-images.githubusercontent.com/62360632/221434933-b6550d19-ec93-4917-acc8-1b0c52ef1983.png">


2. Select parameters you want to specify
   - Select basecalls (fastq reads file) - Concatenated fastq reads 
   - Select assembly (Output consensus from Flye) - **select Flye on data X:consensus**
   - Select model ([Nanopore flowcell chemistry]_[Nanopore device (min - minion)]_[basecalling strategy]_gXXX, e.g., r841_min_fast_g303)
     - Nanopore device can be either min (MinION) or prom (PromethION)
     - Basecalling strategy can be either fast (fast base-calling from the device) or hac (high accuracy basecalling)

<img width="606" alt="image" src="https://user-images.githubusercontent.com/62360632/221434958-270bae71-4562-49be-8a31-a5be5bcd4999.png">


3. Click "Execute" 

<img width="606" alt="image" src="https://user-images.githubusercontent.com/62360632/221434970-550c9ff7-6f0a-4ea1-a43c-b8539482fe77.png">


_Command line example_
```
medaka-consensus -i <input fastq file> 
                 -d <output fasta file from Flye> 
                 -m r941_min_fast_g303 
                 -t 20 
                 -o <output directory name>
```

**Results**

On the History panel, you will see three different datasets were created
1. medaka consensus pipeline: Consensus - This is a .fasta file of your final assembled draft genome
2. medaka consensus pipeline: Consensus probabilities
3. medaka consensus pipeline: Calls to draft


# Draft genome assessment

After genome assembly and polishing, we can use this draft genome for downstream analyses (i.e., variant calling, gene annotation, SNPs identification, phylogenetic analysis, etc.). Before we move to downstream analyses, it is important to check the quality of assembled genome (draft genome).

QUAST (Quality Assessment Tool for Genome Assemblies) is a widely used bioinformatics tool for evaluating genome assemblies. Several important outputs will be used to evaluate overall assembly quality (e.g., N50, Number of contigs, Total length of the assembly, GC%).

![image](https://user-images.githubusercontent.com/62360632/143988245-29693950-a04d-4510-9501-ec9120871451.png)

**N50** is the shortest contig length that needs to be included for covering 50% of the genome. Meaning, Half of the genome sequence is covered by contigs larger than or equal the N50 contig size. Meaning, The sum of the lengths of all contigs of size N50 or longer contain at least 50 percent of the total genome sequence.

**GC-content** (or guanine-cytosine content) is the percentage of nitrogenous bases in a DNA or RNA molecule that are either guanine (G) or cytosine (C). This measure indicates the proportion of G and C bases out of an implied four total bases, also including adenine and thymine in DNA and adenine and uracil in RNA.

**Usage**

1. Search and click "Quast" from the tools

<img width="864" alt="image" src="https://user-images.githubusercontent.com/62360632/221435198-d9e88036-8a07-430f-914d-eadcc0c24067.png">

2. Select parameters you want to specify
   - Contigs/scaffolds file(s) (Input draft genome out from Medaka) - Use **"medaka consensus pipeline on data xx and data x:Consensus"**, you can also choose multiple output from medaka to make a combined report
   - Reads options (You can specify raw reads to compare to assembled genome, _optional_)
   - Type of assembly (Genome)
   - Use a reference genome (No, we don't use reference genome unless we are comparing our draft genome to reference strain)
   - The lower threshold for a contig length (in bp) (Quast will discard short contigs when calculating)
   - Output files (Select the desired file format, HTML, PDF, and Tabular reports can be helpful for further interpretation and visualization)

<img width="864" alt="image" src="https://user-images.githubusercontent.com/62360632/221435204-416d773e-9fe1-43c4-8f74-2ab15d00dc78.png">

3. Click "Execute" 



_Command line example_
```
quast -i <your assembled genome in fasta format>
      --nanopore <your nanopore raw reads>
      --min-contigs 500 
      --outdir <output directory>
```

**Results**

1. QUAST result (single file)

<img width="606" alt="image" src="https://user-images.githubusercontent.com/62360632/221435455-62b3815f-dc5c-4da2-87af-8d9c9c0848d3.png">


2. QUAST result (multiple files)

<img width="800" alt="image" src="https://user-images.githubusercontent.com/62360632/221435580-f9a1933a-9d7c-4865-9d3e-af1ae0625067.png">

QUAST summary report

* '#' contigs (≥ x bp) is total number of contigs of length ≥ x bp. Not affected by the --min-contig parameter 
* Total length (≥ x bp) is the total number of bases in contigs of length ≥ x bp. Not affected by the --min-contig parameter 
* '#' contigs is the total number of contigs in the assembly.
* Largest contig is the length of the longest contig in the assembly.
* Total length is the total number of bases in the assembly.
* GC (%) is the total number of G and C nucleotides in the assembly, divided by the total length of the assembly.
* N50 is the length for which the collection of all contigs of that length or longer covers at least half an assembly.
* L50 (Lx, LG50, LGx) is the number of contigs equal to or longer than N50 (Nx, NG50, NGx).In other words, L50, for example, is the minimal number of contigs that cover half the assembly.
* '#' N's per 100 kbp is the average number of uncalled bases (N's) per 100,000 assembly bases.
