Pipeline automation can help you save time by running analyses in a batch. However, small mistakes in workflows can be costly in terms of time and compute costs. Hence, it is important to carefully confirm the accuracy of defined parameters used for running bioinformatics workflows.


![image](https://user-images.githubusercontent.com/62360632/221474787-bd9e79ef-1556-4c82-98f2-b120e4a8dcc7.png)


# GalaxyTrakr

One useful feature of Galaxy are workflows that can help you automate analyses by using automatically feeding outputs of initial analyses as inputs into subsequent analyses steps. Multiple tools can be queued and run based on the order you set, meaning that you will not need to wait for each analysis step to be completed and manually initiate the next step. Workflows are a very intuitive and easy-to-read feature and are therefore easy to understand. 


**Create a new workflow**

1. In the menu panel, click "Workflow"
2. Click "create" to make a new workflow
3. Provide the name and description of the workflow
4. Search for any tools you would like to use from the "Tools" panel on the left side
    - First add "inputs" -> "input dataset"
    - Annotate your input dataset (i.e., raw nanopore reads)
5. Find more tools and connect the to the next step (one input dataset can be used for multiple tools)
6. Confirm that steps in your analysis pipeline are correctly connected 
7. Click the "Save workflow" icon in the right-top corner

**Running and editing a workflow**

1. Click "Workflow" from the menu panel
2. You should be able to see the workflow you just created
3. To edit the workflow, click the workflow name and click "edit" (this will lead you to the edit panel)
4. To run the workflow, click the ">" button on the right side
5. Specify input file(s) and parameters


![Screen Shot 2023-02-26 at 11 38 45 PM](https://user-images.githubusercontent.com/62360632/221475683-4c73c922-e678-4b52-861d-e9324cd480d6.png)

https://galaxytrakr.org/u/tchung/w/nanopore-sequencing-process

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