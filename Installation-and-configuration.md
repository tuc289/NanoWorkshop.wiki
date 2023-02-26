## Data Preparation 

After the sequencing run is over, you will get multiple i) fast5 files and ii) fastq files

The FAST5 format is the standard sequencing output for Oxford Nanopore sequencers such as the MinION. In contrast to fastq files, a FAST5 file is binary and can not be opened with a standard text editor. 

FASTQ files were created during the sequencing run by fast basecalling. In this workshop, we will use fastq files generated from the sequencer.

<img src="https://user-images.githubusercontent.com/62360632/219971807-530bf417-7e12-4a0d-8c8e-117cf48ef475.png" width="750" height="400">


You first need to combine all those fastq files into one fastq file to upload into GalaxyTrakr (or using Unix command lines).

```
cat *.fastq > [your sample name].fastq
```


## Galaxy Trakr

Go to: https://galaxytrakr.org and sign in

<img width="720" alt="Screen Shot 2023-02-19 at 2 39 52 PM" src="https://user-images.githubusercontent.com/62360632/219977294-faec4cb9-c5e6-416d-93e4-1059bce1305f.png">

1. Tools - You can search pre-installed bioinformatics tool 

2. Menu 

3. Analysis History - Process and results will be shown here

You don't need any further configuration and/or installation if you use GalaxyTrakr. 

**Upload your file into Galaxy**
1. Click "Upload data" from Tools panel
2. Click "Choose local files"
3. Browse and select your Nanopore fastq reads 
4. Click "Start"

## Unix command line 

We need many bioinformatics programs to be installed to process nanopore sequencing data. Conda is a package and environment manager to make installing, executing, and managing multiple packages easier. 

We are following instructions from [Conda website](https://conda.io/projects/conda/en/latest/user-guide/getting-started.html)

**Conda installation**

We don't need a full function of conda so we will download and install Miniconda (a minimum version of conda) 

**System requirements**
* 32- or 64-bit computer
* **For Miniconda: 400 MB disk space**
* For Anaconda: Minimum 3 GB disk space to download and install
* Windows, macOS, or Linux
* For Windows: Windows 8.1 or newer for Python 3.9, or Windows Vista or newer for Python 3.8

For Windows - https://conda.io/projects/conda/en/latest/user-guide/install/windows.html

For MacOS - https://conda.io/projects/conda/en/latest/user-guide/install/macos.html

For Linux - https://conda.io/projects/conda/en/latest/user-guide/install/linux.html


**Install miniconda3**

**For Windows**

1. Download the installer
2. Double-click the .exe file
3. Follow the instruction on the screen
4. After installation is completed, open the "**Anaconda Prompt**" from the **Start** menu


**For MacOS and Linux**
Click the link above based on your OS, and right-click to the name of the installer, and click **"copy link"** 

<img width="1440" alt="Screen Shot 2023-02-19 at 1 46 09 PM" src="https://user-images.githubusercontent.com/62360632/219968620-620564fe-1b12-4114-a900-ff6ba429059d.png">

Open your **terminal** and type the below 

```
wget https://repo.anaconda.com/miniconda/Miniconda3-latest-Linux-x86_64.sh >> 
bash Miniconda3-latest-Linux-x86_64.sh -b ## URL should be changed based on your OS 
## This URL should be replaced as what you copied from the previous step
source ~/.bashrc
```

Once your installation is completed, you can see **(base)** in the beginning of your terminal (or Anaconda prompt)

**Update conda to the latest version**

```
conda
conda update conda #update conda to the latest version
```

Add [bioconda](https://bioconda.github.io) and [conda-forge](https://conda-forge.org) channel to the conda package manager

```
conda config --add channels bioconda
conda config --add channels conda-forge
```

**Set up conda environment with required packages - and additional programs installation with initial configuration**

A conda environment is where you can install a collection of conda packages. The main advantage of using an environment is to avoid the different versions of the dependencies from different bioinformatics tools because you only can use the installed packages in the specific environment. 

Create an environment

```
conda create -y --name Nanopore python=3.8
conda activate Nanopore
```

Now you can install packages for the specific environment

**Install required packages**

Conda is a helpful tool for managing many bioinformatics tools. We are now installing the packages we need for this workshop.

```
conda install -c bioconda medaka
conda install -c bioconda flye
conda install -c bioconda quast
conda install -c bioconda nanoplot
```

**Check your installation**

```
flye --version
quast --version
nanoplot--version
medaka --version
```
