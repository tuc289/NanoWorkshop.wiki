__Serotypes are groups within a single bacterial species which share distinctive surface structures. For _Salmonella_, the outermost portion of the cell's surface covering, called the O antigen, and a slender threadlike structure, called the H antigen, is part of the flagella. 

_in silico_ _Salmonella_ serotype predict different serotypes of _Salmonella_ using whole genome sequencing (WGS) data. Here, we use assembled genome to predict serotype of _Salmonella_ isolate.

**Usage**

1. Search and click "SeqSero2 v1.1.1"
2. Select "Genome assembly" for the data type
3. Select your input assembled dataset **(medaka consensus pipeline on data XX and data XX: Consensus)**
4. Choose "k-mer mode" for analysis mode (genome assemblies only predicted by the k-mer workflow) 
4. Click "Execute"

_Command line example_
```
## Install Seqsero2 package via conda
conda install -c bioconda seqsero2=1.1.1

## Run Seqsero2 package
SeqSero2_package.py -p 4 -t 4 -m k -i <your assembled genome fasta file>
## -p (number of threads)
## -t (input data type, '1' for interleaved paired-end reads, '2' for separated paired-end reads, '3' for single reads, '4' for genome assembly)
## -m k (k-mer mode)
## -i (input file name)
```

**Results**

Here is a example result from SeqSero2

Output directory: | /data/job_working_directory_s3/002/110/2110341/working/output
-- | --
Input files: | medaka_consensus_pipeline_on_data_26_and_data_25:_Consensus.fasta
O antigen prediction: | 7
H1 antigen prediction(fliC): | r
H2 antigen prediction(fljB): | 1,5
Predicted subspecies: | I
Predicted antigenic profile: | 7:r:1,5
Predicted serotype: | Infantis
Note: |  



