
# Introduction


# Sequencing reads quality check

**Nanoplot** is a plotting and evaluating tool for long-read sequencing data. It will create a plot indicating reads length distribution and its quality scores. 

## Usage
1. Search and click "nanoplot" from the tools
2. Select parameters you want to specify
   - Type of file (fastq)
   - files (select your input file)
   - "Options for filtering or transforming input prior to plotting" (i.e., maximum reads length, minimum reads length, minimum quality scores etc.)
3. Click "Execute" 

_Command line example_
```
NanoPlot --fastq <Your fastq file>.fastq 
         --minlength 150 
         --outdir <output directory in your computer>
         --tsv_stats
```

## Example results

1. Table
<img width="720" alt="Screen Shot 2023-02-19 at 5 00 46 PM" src="https://user-images.githubusercontent.com/62360632/219977828-ea2c9593-3fd6-4369-9c88-17c4b0c45aca.png">


2. Plots
<img width="500" alt="Screen Shot 2023-02-19 at 5 00 54 PM" src="https://user-images.githubusercontent.com/62360632/219977775-179266ce-3d54-4653-a9e9-61f9441dbae1.png">
<img width="500" alt="Screen Shot 2023-02-19 at 5 01 23 PM" src="https://user-images.githubusercontent.com/62360632/219977777-1207d7b0-a37f-4cf1-bcbd-2e6e59b65f16.png">


# Genome assembly
![image](https://user-images.githubusercontent.com/62360632/219973554-7b6c6496-6d89-42e3-8996-71c826fee83a.png)

**Genome assembly** (sequence assembly) is to aligning and merging fragments (reads) into longer sequence (contigs) in order to reconstruct the original sequence. We are expecting complete or nearly-complete chromosome and/or plasmids sequences using long-read sequencing.

We will use a de-novo (meaning "reference free") genome assembler "Flye". Flye is a de-novo assembler for long read sequencers such as Nanopore or PacBio. 

**Flye outline**

![image](https://user-images.githubusercontent.com/62360632/219973826-2051fef2-5d83-4a06-adc4-ccf941552004.png)

**a**, A ‘genome’ with two 99% identical copies of a repeat R1 and two 99% identical copies of a repeat R2. Segments A, B, C, and D represent non-repetitive regions. **b**, A set of reads sampled from the genome. **c**, Two (misassembled) disjointigs AR1DR2A and R2CR1BR2C derived from the reads. **d**, Concatenate of the disjointigs. **e**, Repeat plot of the concatenate. **f**, Repeat graph constructed by ‘gluing’ vertices in the concatenate according to the repeat plot. For each two-dimensional point (x, y) in the repeat plot, we glue vertices x and y in the concatenate. **g**, Aligning reads against the repeat graph. **h**, Resolving the bridged repeat R1 and reconstructing its two copies R′1 and R′′1. The differences between each copy of this repeat and the consensus of this repeat are shown as small diamonds. **i**, Resolving the unbridged repeat R2 with two slightly diverged copies. Supplementary Note [4](https://www.nature.com/articles/s41587-019-0072-8#MOESM1) describes the Flye assembly of a simulated genome modeled after the genome shown in a.

## Usage
1. Search and click "flye" from the tools
2. Select parameters you want to specify
   - Input reads (fastq)
   - Mode (We are using Nanopore raw reads, but if you have other type of reads, you can specify)
   - Minimum overlap between reads (By default, it is chosen automatically based on the read length distribution)
   - Number of polishing iterations (Default:1, additional iterations might be helpful to correct small assembly error, but requires more time to complete
3. Click "Execute" 

_Command line example_
```
flye --nano-raw <your input file>.fastq 
     -o out_dir <output directory name>
     -t <number of threads> 
     -i 1 ##Number of polishing iteration 
```

## Results

On the History panel, you will see four different datasets were created
1. Flye: consensus - fasta file that we need for further processing
2. Flye: assembly graph 
3. Flye: graphical frament assembly
4. Assembly info - provide basic information of each contigs (i.e., length, coverage, circularity etc.)


# Genome polishing

Microbial genome assembly using long-read sequences has a problem of their relatively lower accuracy of the reads (low quality reads) than the short-read sequencing platforms. Therefore, genome polishing process after genome assembly can minimize the remaining errors in the genome assembly and ensure achieving high-quality genome for downstream analysis. 

Ideally, hybrid assembly (using both short-read and long-read) can capture advantages from both platform (i.e., higher accuracy from short-read and longer length from long-read). However, the use of additional short-read requires more time and financial costs to generate data. While it is still possible to polish genome using only the long-read produced by Nanopore. 

**Medaka** is a genome polishing tool to create consensus sequences and variant calls from nanopore sequencing data by neural networks applied a pileup of individual reads against a assembled draft genome. 

**Diagram of genome polishing**

<img width="451" alt="Screen Shot 2023-02-19 at 5 14 11 PM" src="https://user-images.githubusercontent.com/62360632/219978293-f81f9521-5767-41ce-ad52-5d129ffc6d1b.png">


## Usage
1. Search and click "medaka consensus pipeline" from the tools
2. Select parameters you want to specify
   - Select basecalls (fastq reads file)
   - Select assembly (Output consensus from Flye) - **select Flye on data X:consensus**
   - Select model ([Nanopore flowcell chemistry]_[Nanopore device (min - minion)]_[basecalling strategy]_gXXX, e.g., r841_min_fast_g303)
     - Nanopore device can be either min (minion) or prom (PromethION)
     - Basecalling strategy can be either fast (fast basecalling from the device) or hac (high accuracy basecalling)
3. Click "Execute" 

_Command line example_
```
medaka-consensus -i <input fastq file> 
                 -d <output fasta file from Flye> 
                 -m r941_min_fast_g303 
                 -t 20 
                 -o <output directory name>
```

## Results

On the History panel, you will see three different datasets were created
1. medaka consensus pipeline: Consensus - This is a .fasta file of your final assembled draft genome
2. medaka consensus pipeline: Consensus probabilities
3. medaka consensus pipeline: Calls to draft


# Draft genome assessment

After genome assembly and polishing, we can now ready to use this draft genome for downstream analyses (i.e., variant calling, gene annotation, SNPs identification, phylogenetic analysis, etc.). Before we move to downstream analyses, it is important to check the quality of assembled genome (draft genome).

QUAST (Quality Assessment Tool for Genome Assemblies) is a widely used bioinformatics tool for evaluating genome assemblies. A number of important output will be used to evaluate overall assemblies quality (e.g., N50, Number of contigs, Total length of the assembly, GC%).

![image](https://user-images.githubusercontent.com/62360632/143988245-29693950-a04d-4510-9501-ec9120871451.png)

**N50** is the shortest contig length that needs to be included for covering 50% of the genome. Meaning, Half of the genome sequence is covered by contigs larger than or equal the N50 contig size. Meaning, The sum of the lengths of all contigs of size N50 or longer contain at least 50 percent of the total genome sequence.

**GC-content** (or guanine-cytosine content) is the percentage of nitrogenous bases in a DNA or RNA molecule that are either guanine (G) or cytosine (C). This measure indicates the proportion of G and C bases out of an implied four total bases, also including adenine and thymine in DNA and adenine and uracil in RNA.

## Usage
1. Search and click "Quast" from the tools
2. Select parameters you want to specify
   - Contigs/scaffolds file (Input draft genome out from Medaka) - Use **"medaka consensus pipeline on data xx and data x:Consensus"**, you can also choose multiple output from medaka to make a combined report
   - Reads options (You can specify raw reads to compare to assembled genome, _optional_)
   - Type of assembly (Genome)
   - Use a reference genome (No, we don't use reference genome unless we are comparing our draft genome to reference strain)
   - Lower threshold for a contig length (in bp) (Quast will discard short contigs when calculating)
   - Output files (Select desired file format, HTML, PDF, and Tabular reports can be useful for further interpretation and visualization)
3. Click "Execute" 

_Command line example_
```
quast -i <your assembled genome in fasta format>
      --nanopore <your nanopore raw reads>
      --min-contigs 500 
      --outdir <output directory>
```

## Results

1. QUAST: HTML report

