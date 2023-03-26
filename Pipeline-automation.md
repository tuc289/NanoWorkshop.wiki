Automating the pipeline helps you save time waiting to stare at your monitor and occasionally check if a single step is completed. However, one small mistake when making workflow can change the following steps at once, so it must be carefully confirmed whether all parameters are set correctly.


![image](https://user-images.githubusercontent.com/62360632/221474787-bd9e79ef-1556-4c82-98f2-b120e4a8dcc7.png)


# GalaxyTrakr

One cool feature of Galaxy is to create workflows to automate your process. It is a very intuitive and easy-to-read feature to check how these workflows work. Multiple tools will be queued and run based on the order you set, meaning you don't have to wait for each step to be completed. 


**Create a new workflow**

1. On the menu panel, click "Workflow"
2. Click "create" to make a new workflow
3. Put the name and description of the workflow
4. Search any tools you want to use from the "tools" panel on the left
    - you probably first want to add "inputs" -> "input dataset"
    - you can annotate your input dataset (i.e., raw nanopore reads)
5. Find more tools and connect to the next step. One input dataset can be used for multiple tools
6. Check all your pipeline is connected 
7. Click the "Save workflow" icon on the right-top corner

**Running and editing a workflow**

1. click "Workflow" from the menu panel
2. Now you can see the workflow you just created
3. To edit, click the workflow name and click "edit". This will lead you to the edit panel
4. To run, click the ">" button on the right
5. You can specify input file(s) and parameters


![Screen Shot 2023-02-26 at 11 38 45 PM](https://user-images.githubusercontent.com/62360632/221475683-4c73c922-e678-4b52-861d-e9324cd480d6.png)


# Command line (bash script)

Bash is a Unix command line interface responsible for interacting with a computer's operating system. Similarly to how movie scripts inform actors of what actions to take, a bash script tells the bash shell what to do. Thus, a bash script is a helpful way to group commands to create a program. 

Any command you could execute directly from the command line can be put into a bash script, and you could expect it to do the same actions as it would from the command line. 

One of the main differences is that a bash script is a plain text file stored with a .sh extension by convention (they can still run without the .sh extension). 

You can find an [example .sh file](https://github.com/tuc289/NanoWorkshop/blob/main/Nanoworkshop.sh) for sequence processing in this GitHub repository.

```
#!/bin/bash
## Usage : Nanoworkshop.sh <directory to all individual fastq files>


## change directory to all individual fastq files and concatenate all individual fastq files
cd $1
cat *.fastq > reads.fastq

## Running Nanoplot for reads quality check
NanoPlot --fastq reads.fastq --minlength 150 --outdir Nanoplot_results --tsv_stats

## Genome assembly and polishing
flye --nano-raw reads.fastq -o Flye_output -t 8 -i 1
medaka-consensus -i reads.fastq -d Flye_output/assembly.fasta -m r941_min_fast_g303 -t 8 -o medaka_results

## Quast for assembly assessment
quast -i medaka_results/consensus.fasta --nanopore reads.fastq --min-contig 500 --outdir quast_results

## AMR gene identification
abricate --db ncbi medaka_results/consensus.fasta > abricate_amr.tab

## Virulence gene identification
abricate --db vfdb medaka_results/consensus.fasta > abricate_vf.tab

## Running MLST 
mlst medaka_results/consensus.fasta > mlst_result

## in silico serotyping using SeqSero2
SeqSero2_package.py -p 4 -t 4 -m k -i medaka_results/consensus.fasta 
```