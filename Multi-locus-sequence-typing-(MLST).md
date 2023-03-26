[MLST](https://pubmlst.org/multilocus-sequence-typing) is a procedure to characterize/cluster isolates of bacterial species using sequences of multiple (seven) housekeeping genes. Approximately 450-500 bp internal fragments of each gene are used, as these can be accurately sequenced on both strands. Each housekeeping gene's different sequences present within a bacterial species are assigned as distinct alleles. Each isolate's alleles at each of the seven loci define the allelic profile or sequence type (ST).


![](https://www.applied-maths.com/sites/default/files/img/MLST.png)

Scheme of MLST procedure. Strain A, B, and C have different sequence types (ST). 


In this workshop, we will use [MLST](https://github.com/tseemann/mlst), a bioinformatics tool to scan contig files against PubMLST typing schemes

**Usage**

1. Search and click "MLST" from Tools

<img width="606" alt="image" src="https://user-images.githubusercontent.com/62360632/221441516-fd700415-5f80-414f-b9ce-a662feb70a0d.png">

2. Choose input_files from your history **(medaka consensus pipeline on data XX and data XX: Consensus)**
* If you have multiple assembled genomes, select all of them 

<img width="606" alt="image" src="https://user-images.githubusercontent.com/62360632/221441551-c46b6cbc-9fc0-4a5a-887d-b83f0c8acd8c.png">

3. Click "Execute"


_Command line example_
```
## install mlst package from conda
conda install -c conda-forge -c bioconda -c defaults mlst

## running mlst on single file
mlst [your input contigs file.fasta] > results

## running mlst on multiple files
mlst * > results
```

**Results**

<img width="1000" alt="image" src="https://user-images.githubusercontent.com/62360632/221441936-2607c854-4a0b-422d-ada5-98baa4f55537.png">

* Column 1 input file name
* Column 2 Scheme (different species have different scheme, most tool automatically detects scheme)
* Column 3 Sequence Type (ST)
* Columns 4 - 10 allele names and types specific to that scheme
  
<img width="613" alt="image" src="https://user-images.githubusercontent.com/62360632/221442107-f002d487-ef7a-49b0-b7a2-11fa58ebeb70.png">

default mincov = 10, minid = 95