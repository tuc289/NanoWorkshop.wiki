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

_Command line instruction (using SRA toolkit)_

### Download data from NCBI (using SRA toolkit)

1. Fetch the tar files from the NCBI: 
```
wget --output-document sratoolkit.tar.gz https://ftp-trace.ncbi.nlm.nih.gov/sra/sdk/current/sratoolkit.current-ubuntu64.tar.gz
```

2. Extract the contents from the tar file:
```
tar -vxzf sratoolkit.tar.gz
```
- -v verbose shows the files tar works on while the command is running
- -x extract extract one or more items from an archive
- -z read or write compressed archives through bzip2 format
- -f specifies the file, follow by file names

3. we will append the path to the binaries to your PATH environment variable:
```
export PATH=$PATH:$PWD/sratoolkit.3.0.1-ubuntu64/bin
```

4. Before we configure the toolkit, we will verify the binaries will be found by the shell
```
which fastq-dump
```

5.  Now we can proceed to the configuration step followed by this command:
```
vdb-config i
```
These are the parameters we need to set up:
- Enable the "Remote Access" option on the Main screen.
- Go to cloud provider tab and accept to "report cloud instance identity".

6. Test that the toolkit if functional: **Change SRR accession**
```
fastq-dump --stdout -X 2 SRR390728
```

The command should produce the following output
```
Read 2 spots for SRR390728
Written 2 spots for SRR390728
@SRR390728.1 1 length=72
CATTCTTCACGTAGTTCTCGAGCCTTGGTTTTCAGCGATGGAGAATGACTTTGACAAGCTGAGAGAAGNTNC
+SRR390728.1 1 length=72
;;;;;;;;;;;;;;;;;;;;;;;;;;;9;;665142;;;;;;;;;;;;;;;;;;;;;;;;;;;;;96&&&&(
@SRR390728.2 2 length=72
AAGTAGGTCTCGTCTGTGTTTTCTACGAGCTTGTGTTCCAGCTGACCCACTCCCTGGGTGGGGGGACTGGGT
+SRR390728.2 2 length=72
;;;;;;;;;;;;;;;;;4;;;;3;393.1+4&&5&&;;;;;;;;;;;;;;;;;;;;;<9;<;;;;;464262
```

####  How to download multiple files at the same time

The first thing we need is to create an accessing list, which is a file with all the sampleID you want to download. 
Here's one example that you can use: 

let nano this into a file called "accession_list.txt" 
```
SAMN07790141,SRR6178139,Camacho_Ortiz_2017
SAMN03002640,SRR1556545,PRJNA259188
```
The first column is the sampleID that we will feed into the fastq-dump to download, the second column is the runID that, and the third column is the name of the study just to keep an record. You can definetly add more information or less information for your purposes/own person habit but the sampleID is the required information. 

#### Next we will feed the accession list to the fastq-dump to download multiple files at the same time
lets use nano to write this into a shell script called "fastq.sh"
```
while read line; do

##  extract run number
SampleID=$(echo $line | cut -d',' -f1)
RunID=$(echo $line | cut -d',' -f2)
echo $SampleID $RunID

if [ ! -f "reads/${SampleID}/${RunID}_1.fastq.gz" ]; then
	mkdir -p reads/$SampleID # create a folder for each Biosample
	cd reads/$SampleID
	echo \-\-\-\> Downloading $SampleID
	fastq-dump --split-files --gzip $RunID # use fastq-dump to download its reads
	cd ../../
else
	echo \-\-\-\> $SampleID already downloaded
fi

done <scratch/accession_list.txt # move to next sample (ie line of file)
```

```
bash fastq.sh
```
