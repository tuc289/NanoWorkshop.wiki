Serotypes are groups of strains within a bacterial species that share similar surface and/or flagellar antigens. For _Salmonella_, serotyping is carried out based on the surface O antigen and the flagellar H antigen.

_in silico_ _Salmonella_ serotyping predicts a serotypes of _Salmonella_ based on the whole genome sequencing (WGS) data. We will use assembled genome to predict _Salmonella_ serotypes with SeqSero2.

**Usage**

1. Search and click "SeqSero2 v1.1.1"
2. Select "Genome assembly" for the data type
3. Select your input assembled dataset **(medaka consensus pipeline on data XX and data XX: Consensus)**
4. Choose "k-mer mode" for analysis mode (genome assemblies only predicted by the k-mer workflow) 
4. Click "Execute"

## Command line example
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



