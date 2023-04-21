**ABRicate** is a mass sequence screening tool for antimicrobial resistance or virulence genes. The tool allows users to select from a variety of gene databases can be used, including **NCBI AMR database**, CARD, Redfinder, MEGARES, and **VFDB**.

Screening for virulence and Antimicrobial resistance genes can be done using a fasta file, hence we will use a polished genome as an input for this analysis.



**Usage**

1. Search and click "ABRicate" in the Tools search bar (there are two duplicates of ABRicate in the list - choose either of them)

<img width="606" alt="image" src="https://user-images.githubusercontent.com/62360632/221441188-bbaa9412-d3b6-4fea-8a8b-41fb2ed1201f.png">

2. Choose the input file **(medaka consensus pipeline on data XX and data XX: Consensus)**
3. Click "Advanced options"
4. Choose "Database to use" and select "NCBI bacterial Antimicrobial Resistance Reference Gene Database" for antimicrobial resistance gene (ARG) detection and "VFDB" for virulence gene (VG) detection - Please note that you need to run ABRicate separately using each database (once for ARG and once for VG)

<img width="606" alt="image" src="https://user-images.githubusercontent.com/62360632/221441271-99db67a3-f651-42a6-a1eb-df0ea5663694.png">

5. Click "Execute"

6. Upon completion, you will see a GREEN colored dataset on the right panel

<img width="606" alt="image" src="https://user-images.githubusercontent.com/62360632/221441421-9fd18f5a-8db4-4bb0-8a83-d3ae0e886bf5.png">


7. (Optional) If you have multiple results for either ARG or VG, you can combine results into matrix that is easier to review: 
* Choose "ABRicate Summary" from Tools
* Choose multiple ABRicate results from "ABRicate output reports to summarize"
* Click "Execute"

<img width="606" alt="image" src="https://user-images.githubusercontent.com/62360632/221441350-289e8720-32a9-4b80-b120-06424ef3d6af.png">


## Command line example
```
## Install ABRicate using conda
conda install -c conda-forge -c bioconda -c defaults fabricate 
abricate --check ## Check your installation

## Updating databases
abricate-get_db --db ncbi
abricate-get_db --db vfdb 

## Running ABRicate (single file)
abricate --db ncbi [your fasta file] > [output file name]
abricate --db vfdb [your fasta file] > [output file name]

## Running ABRicate (multiple files at once), and combine results
abricate --db ncbi *.fasta > results_amr.tab
abricate --summary results_amr.tab > summary_amr.tab

abricate --db vfdb *.fasta > results_vf.tab
abricate --summary results_vf.tab > summary_vf.tab
```

**Result**

<img width="832" alt="image" src="https://user-images.githubusercontent.com/62360632/221441827-0e002cf3-8035-416f-bc6a-399090885b6d.png">


(Table from ABRicate github [README.md](https://github.com/tseemann/abricate/blob/master/README.md))

Abricate produces a tap-separated output file with the following columns:

Column | Example | Description
-------|---------|------------
FILE | `Ecoli.fna` | The filename this hit came from
SEQUENCE | `contig000324` | The sequence in the filename
START | `23423` | Start coordinate in the sequence
END | `24117` | End coordinate
STRAND | `+` | Strand + or -
GENE | `tet(M)` | AMR gene name
COVERAGE | `1-1920/1920` | What proportion of the gene is in our sequence
COVERAGE_MAP | `===============` | A visual represenation of the hit. `=`=aligned, `.`=unaligned, `/`=has_gaps
GAPS | `1/4` | Openings / gaps in subject and query - possible psuedogene?
%COVERAGE | `100.00%` | Proportion of gene covered
%IDENTITY | `99.95%` | Proportion of exact nucleotide matches
DATABASE | `ncbi` | The database this sequence comes from
ACCESSION | `NC_009632:49744-50476` | The genomic source of the sequence
PRODUCT | `aminoglycoside O-phosphotransferase APH(3')-IIIa` | Gene product (if available)
RESISTANCE | `TETRACYCLINE;FUSIDIC_ACID` | putative antibiotic resistance phenotype, `;`-separated


