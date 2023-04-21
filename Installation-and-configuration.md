## GalaxyTrakr

Go to: https://galaxytrakr.org and sign in

<img width="606" alt="Screen Shot 2023-02-19 at 2 39 52 PM" src="https://user-images.githubusercontent.com/62360632/219977294-faec4cb9-c5e6-416d-93e4-1059bce1305f.png">

1. Tools - List of pre-installed bioinformatics tools 

2. Menu 

3. Analysis History - Processes and results will be shown here

You do not need to install or configure any tools if you are using GalaxyTrakr. 


## Unix command line 

Multiple bioinformatics programs need to be installed to analyze Nanopore sequencing data. It is recommended to use Conda for program installation. Conda is a package and environment manager that makes installation, execution, and management of bioinformatics tools easier. 

This tutorial follows the instructions from [Conda website](https://conda.io/projects/conda/en/latest/user-guide/getting-started.html).

**Conda installation**

Install Miniconda - a minimum version of Conda.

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
3. Follow the instructions on the screen
4. After completed installation, open the "**Anaconda Prompt**" from the **Start** menu


**For MacOS and Linux**
, click the link above that corresponds to your OS, right-click the installer, and click **"copy link"**. 

<img width="606" alt="Screen Shot 2023-02-19 at 1 46 09 PM" src="https://user-images.githubusercontent.com/62360632/219968620-620564fe-1b12-4114-a900-ff6ba429059d.png">

Open the **terminal** and type the following command:

```
wget https://repo.anaconda.com/miniconda/Miniconda3-latest-Linux-x86_64.sh >> 
bash Miniconda3-latest-Linux-x86_64.sh -b ## URL should be changed based on your OS 
## This URL should be replaced with the text you copied in the previous step
source ~/.bashrc
```

Once the installation is completed, you will see **(base)** in your terminal (or Anaconda prompt).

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

**Set up conda environment with required packages and additional program installations with initial configuration**

A conda environment is where you can install a collection of conda packages. The main advantage of using an environment is to avoid installing different versions of dependencies required by bioinformatics tools because you will only use the packages installed in the specific environment. 

Create an environment

```
conda create -y --name Nanopore python=3.8
conda activate Nanopore
```

Install packages for the specific environment

**Install required packages**

Install packages needed for this workshop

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
