After the sequencing run is over, you will get multiple i) fast5 files and ii) fastq files

The FAST5 format is the standard sequencing output for Oxford Nanopore sequencers such as the MinION. In contrast to fastq files, a FAST5 file is binary and can not be opened with a standard text editor. 

FASTQ files were created during the sequencing run by fast basecalling. In this workshop, we will use fastq files generated from the sequencer.

<img src="https://user-images.githubusercontent.com/62360632/219971807-530bf417-7e12-4a0d-8c8e-117cf48ef475.png" width="750" height="400">

## Upload your files into GalaxyTrakr

1. Click "Upload data" from Tools panel
<img width="606" alt="image" src="https://user-images.githubusercontent.com/62360632/221432307-ff0d5d32-56c5-415d-910b-6447ad64169a.png">


2. Click "Choose local files"
<img width="606" alt="image" src="https://user-images.githubusercontent.com/62360632/221432339-16d3ab6f-3935-40bd-859b-bae489797fae.png">


3. Browse and select your Nanopore fastq reads 
<img width="606" alt="image" src="https://user-images.githubusercontent.com/62360632/221432350-ec8ffff0-72d9-49d2-8266-06f4d9b27217.png">


4. Click "Start"
<img width="606" alt="image" src="https://user-images.githubusercontent.com/62360632/221432391-40ad227a-3476-4bb7-93f8-7521412a685f.png">

**Concatenate fastq files**

After uploading multiple fastq files, we first need to concatenate them into one file (dataset), so that we can use a single file (dataset) as input for further processing

**GalaxyTrakr**
1. Search "concatenate" from the tools menu
<img width="606" alt="image" src="https://user-images.githubusercontent.com/62360632/221432960-9bf5b2ad-5d27-4043-ac53-acb7e0a5428d.png">

2. Click "Concatenate datasets"
<img width="606" alt="image" src="https://user-images.githubusercontent.com/62360632/221433002-737a38ba-ed4f-418d-af32-a7178a551b29.png">

3. Select all "fastq" files you uploaded, them "execute"
<img width="606" alt="image" src="https://user-images.githubusercontent.com/62360632/221433084-ecd7c733-e5cc-4fcd-ab94-b9e9fb709ee0.png">

4. Check if new dataset is created
<img width="867" alt="image" src="https://user-images.githubusercontent.com/62360632/221433155-6528e555-4803-4c2e-9427-1f98ca3e19ec.png">


_Command line example_
```
cd <directory to all "passed" fastq files>
cat *.fastq > [your sample name].fastq
```

## Download sequence files from NCBI SRA

1. search "fasterq" from the tool menu

2. Click "Faster Download and Extract Reads in FASTQ format from NCBI SRA"

**3-1. If you want to download data from one SRR accession (paired-end or single-end), select the input type as "SRR accession"**

3-2. Input SRR accession (i.e., SRR1342234)

3-3. Click "Execute"

**4-1. If you want to download multiple data from multiple SRR accessions, select the input type as "List of SRA accession, one per line"**

4-2. upload .txt file (one SRA accession per line) using "Upload Data"

4-3. Select the uploaded .txt file

4-4. Click "Execute"

