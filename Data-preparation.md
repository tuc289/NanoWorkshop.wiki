## Data Preparation 

After the sequencing run is over, you will get multiple i) fast5 files and ii) fastq files

The FAST5 format is the standard sequencing output for Oxford Nanopore sequencers such as the MinION. In contrast to fastq files, a FAST5 file is binary and can not be opened with a standard text editor. 

FASTQ files were created during the sequencing run by fast basecalling. In this workshop, we will use fastq files generated from the sequencer.

<img src="https://user-images.githubusercontent.com/62360632/219971807-530bf417-7e12-4a0d-8c8e-117cf48ef475.png" width="750" height="400">


You first need to combine all those fastq files into one fastq file to upload into GalaxyTrakr (or using Unix command lines).

```
cat *.fastq > [your sample name].fastq
```
