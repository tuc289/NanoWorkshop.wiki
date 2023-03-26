## high accuracy (hac) basecalling using Guppy

Perform high accuracy basecalling from FAST5 files ([**guppy**](https://community.nanoporetech.com/protocols/Guppy-protocol/v/gpb_2003_v1_revaa_14dec2018/linux-guppy))

Basecalling is the process of generating sequence data with base quality scores (.fastq) from the raw sequencing signal produced by the Nanopore MinION sequencer. In this workflow, we will use Guppy - the basecaller provided by the Oxford Nanopore Technologies (ONT). Guppy can also be used to trim the low quality reads and sequence barcode during basecalling. Rapid basecalling can be completed in real-time during the sequencing run. Alternatively, a high accuracy base-calling algorithm can be applied after completed sequencing run.

Input files format - *.fast5*
output files format - *.fastq*


**Installation**

Unfortunately, ONT basecaller and barcode trimmer **guppy** is not available through conda installation. If you have an account from [Nanopore community](https://community.nanoporetech.com), you can find the download link from [download page](https://community.nanoporetech.com/downloads), or you can download using below commands 

**Please be aware that the provided link might *NOT* be linked to the latest version of the software**

```
cd /gpfs/scratch/$ID/
wget https://mirror.oxfordnanoportal.com/software/analysis/ont-guppy-cpu_5.0.16_linux64.tar.gz
tar -xf ont-guppy_cpu_5.0.16_linux64.tar.gz
cd ont-guppy-cpu
export PATH=$PATH:$(pwd) ## Add guppy to the PATH variable
```

**Usage**

ONT provides different types of library kits and flowcells. It is important to select the same kit/flowcell for basecalling to ensure accurate signal recognition. You may print a list of kits and flowcells as follows:
```
guppy_basecaller --print_workflows
```
This command will return a list of available library kits and flowcells:
```
Available flowcell + kit combinations are:
flowcell       kit               barcoding config_name                    model version
FLO-PRO001     SQK-LSK109                  dna_r9.4.1_450bps_hac_prom     2021-05-05_dna_r9.4.1_promethion_384_dd219f32
FLO-PRO001     SQK-LSK109-XL               dna_r9.4.1_450bps_hac_prom     2021-05-05_dna_r9.4.1_promethion_384_dd219f32
FLO-PRO001     SQK-LSK110                  dna_r9.4.1_450bps_hac_prom     2021-05-05_dna_r9.4.1_promethion_384_dd219f32
FLO-PRO001     SQK-DCS109                  dna_r9.4.1_450bps_hac_prom     2021-05-05_dna_r9.4.1_promethion_384_dd219f32
FLO-PRO001     SQK-PCS109                  dna_r9.4.1_450bps_hac_prom     2021-05-05_dna_r9.4.1_promethion_384_dd219f32
FLO-PRO001     SQK-PCS110                  dna_r9.4.1_450bps_hac_prom     2021-05-05_dna_r9.4.1_promethion_384_dd219f32
FLO-PRO001     SQK-PRC109                  dna_r9.4.1_450bps_hac_prom     2021-05-05_dna_r9.4.1_promethion_384_dd219f32
FLO-PRO001     SQK-MLK110-96-XL  included  dna_r9.4.1_450bps_hac_prom     2021-05-05_dna_r9.4.1_promethion_384_dd219f32
FLO-PRO001     SQK-PCB109        included  dna_r9.4.1_450bps_hac_prom     2021-05-05_dna_r9.4.1_promethion_384_dd219f32
FLO-PRO001     SQK-PCB110        included  dna_r9.4.1_450bps_hac_prom     2021-05-05_dna_r9.4.1_promethion_384_dd219f32
FLO-PRO002     SQK-LSK109                  dna_r9.4.1_450bps_hac_prom     2021-05-05_dna_r9.4.1_promethion_384_dd219f32
FLO-PRO002     SQK-LSK109-XL               dna_r9.4.1_450bps_hac_prom     2021-05-05_dna_r9.4.1_promethion_384_dd219f32
FLO-PRO002     SQK-LSK110                  dna_r9.4.1_450bps_hac_prom     2021-05-05_dna_r9.4.1_promethion_384_dd219f32
```

Identify the right combination of a flowcell and library preparation kit. In this workflow, we are using the library "SQK-RBK004" and the flowcell "FLO-MIN106".

```
flowcell       kit               barcoding config_name                    model version
FLO-MIN106     SQK-PBK004        included  dna_r9.4.1_450bps_hac          2021-05-17_dna_r9.4.1_minion_384_d37a2ab9
```

Next, specify the input file, output directory, and the configuration name (remember to add configuration file extenstion (.cfg) at the end of the name).

**hac** is representing "high accuracy"

```
guppy_basecaller -i [input.fast5] -s [output directory] 
                 -c dna_r9.4.1_450bps_hac.cfg --num_callers 2 --cpu_threads_per_caller 1 --trim_barcodes
```
```
--num_callers: how many parallel basecallers to create
--cpu_threads_per_caller: how many threads will be used per each caller

[num_callers] * [cpu_threads_per_caller] = number of available threads

--trim_barcodes: barcode trimming based on the provided kit information
```

This will generate multiple *.fastq* files from a *.fast5* file in our output directory. You can simply combine all *.fastq* files into a single *.fastq* file as follows:
```
cd [output directory]
cat *.fastq > [output file name].fastq
```

This will generate a single, large *.fastq* file [output file name].fastq


## Hybrid assembly

[Unicycler](https://journals.plos.org/ploscompbiol/article?id=10.1371/journal.pcbi.1005595) is an assembly pipeline for bacterial genomes. It can assemble [Illumina](http://www.illumina.com/)-only read sets where it functions as a [SPAdes](http://cab.spbu.ru/software/spades/)-optimizer. It can also assembly long-read-only sets ([PacBio](http://www.pacb.com/) or [Nanopore](https://nanoporetech.com/)) where it runs a [miniasm](https://github.com/lh3/miniasm)+[Racon](https://github.com/lbcb-sci/racon) pipeline. For the best possible assemblies, give it both Illumina and long reads, and it will conduct a short-read-first hybrid assembly.

Source: https://github.com/rrwick/Unicycler

<img width="613" alt="image" src="https://user-images.githubusercontent.com/62360632/227799651-29225726-b437-4b81-8161-1f2be1ce9257.png">

<img width="612" alt="image" src="https://user-images.githubusercontent.com/62360632/227799757-10bcb96e-1b1c-4679-89ef-57186c1feb55.png">



## FDA CFSAN SNPs pipeline

NOTE: FDA CFSAN SNPs pipeline requires short-read Illumina reads. 

The CFSAN SNP Pipeline uses reference-based alignments to create a matrix of SNPs for a given set of samples. The process generally starts off by finding a reference that is appropriate for the samples of interest, and collecting the sample sequence data into an appropriate directory structure. The SNP pipeline can then be used to perform the alignment of the samples to the reference. Once the sample sequences are aligned, a list of SNP positions is generated. The list of SNP positions is then used in combination with alignments of the samples to the reference sequence to call SNPs. The SNP calls are organized into a matrix containing (only) the SNP calls for all of the sequences.

This software was developed with the objective of creating high quality SNP matrices for sequences from closely-related pathogens, e.g., different samples of Salmonella enteriditis from an outbreak investigation. The focus on closely related sequences means that this code is not suited for the analysis of relatively distantly related organisms, where there is not a single reference sequence appropriate for all the organisms for which an analysis is desired.

The CFSAN SNP Pipeline is written in Python with some embedded bash snippets. The code is designed to be straightforward to install and run from the command line. A configuration file supports customizing the behavior of the pipeline. In situations where additional customization is desired, the code is not highly complex and should be easy to modify as necessary.

reference : 

https://snp-pipeline.readthedocs.io/en/latest/readme.html

https://doi.org/10.7717/peerj-cs.20


**SNP pipeline processes**


![](https://snp-pipeline.readthedocs.io/en/latest/_images/SnpPipelineDataFlow.png)


**Usage in GalaxyTrakr**

1. Click "Shared Data" -> "Workflows"

<img width="612" alt="image" src="https://user-images.githubusercontent.com/62360632/227797043-0dcd62db-b8f8-4b56-9c80-f22a7fad298a.png">

2. Search "CFSAN", and find "CFSAN SNP Pipeline"
3. Click "Import" to import workflow into your account
<img width="613" alt="image" src="https://user-images.githubusercontent.com/62360632/227797087-ecf4816e-0f54-4818-aa16-c46f6ca0c480.png">

4. Click "Workflow" from the top panel
5. Click play button on the right
<img width="612" alt="image" src="https://user-images.githubusercontent.com/62360632/227797119-28f512ec-c404-415e-8316-7c51f655c615.png">

6. Provide two data
  1) Reference .fasta file
  2) Collection of Paired-end reads
<img width="612" alt="image" src="https://user-images.githubusercontent.com/62360632/227797153-a1ab4c9a-ffc5-4c9c-a221-298848dcb16d.png">

7. Click "Run Workflow"
