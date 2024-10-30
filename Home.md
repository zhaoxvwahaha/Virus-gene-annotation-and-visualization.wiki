# Workshop：virus genes annotation

## Overview


## Objectives

- Learn how to xx using **[Cenote-Taker3](https://github.com/mtisza1/Cenote-Taker3)** to 

## Softwares and Databases

## Steps
 
### Install Cenote-Taker3

- Using conda or mamba (**recommended**): 

  Cenote-Taker3 has some scrict prerequisites of dependent softwares or tools, so we create a new environment for it

1. Use mamba to install the bioconda package 

`conda create -n ct3_env -c conda-forge -c bioconda cenote-taker3=3.3.2`

2. Activate the conda enviroment

`conda activate ct3_env`

3. Change to a directory where you'd like to install databases and run database script, specify DB directory with -o.

`get_ct3_dbs -o ct3_DBs --hmm T --hallmark_tax T --refseq_tax  T --mmseqs_cdd T --domain_list T` 

Set the database directory as a conda environmental variable.
`conda env config vars set CENOTE_DBS=/home/zhaohailong/ct3_DBs`

note: The total database file size is 3.0 GB after decompression, making it prone to interruptions during download and requiring several hours to complete. To save time, just use the my enviroment which I’ve already downloaded database.

`conda activate /home/zhaohailong/miniconda3/envs/ct3_env`
`conda env config vars set CENOTE_DBS=/path/to/ct3_DBs`

### Running Cenote-Taker 3
Make sure conda environment is activated
**Help Menu**
You can see all the parameters and their explainations with -h
`cenotetaker3 -h`
**Run with your contigs data**
Use your own data or the demo data of covid genomes
`cenotetaker3 -c **/home/zhaohailong/Cenote-Taker3/covid-seq/all.fa** -r my_meta_ct3`
 -c your Contig file in fasta format
 -r Name of this run. A directory of this name will be created 

If the software executes successfully, you’ll see the information displayed in your terminal：

this script dir: /home/zhaohailong/miniconda3/envs/ct3_env/lib/python3.12/site-packages/cenote
000000000000000000000000000000
000000000000000000000000000000
0000000000 ^^^^^^^^ 0000000000
0000000 ^^^^^^^^^^^^^^ 0000000
00000 ^^^^^ CENOTE ^^^^^ 00000
00000 ^^^^^ TAKER! ^^^^^ 00000
000000 ^^^^^^^^^^^^^^^^ 000000
0000000 ^^^^^^^^^^^^^^ 0000000
0000000000 ^^^^^^^^ 0000000000
000000000000000000000000000000
000000000000000000000000000000
FASTA checked.
my_meta_ct3
time update: configuring run directory  10-25-24---19:24:49
@@@@@@@@@@@@@@@@@@@@@@@@@
Your specified arguments:
Cenote-Taker version:              3.3.2
original contigs:                  Cenote-Taker3/covid-seq/all.fa
title of this run:                 my_meta_ct3
output directory:                  /home/zhaohailong/my_meta_ct3
Prune prophages?                   True
CPUs used for run:                 104
Annotation only?                   False
minimum circular contig length:    1000
minimum linear contig length:      1000
virus hallmark type(s) to count:   virion rdrp
min. viral hallmarks for linear:   1
min. viral hallmarks for circular: 1
Wrap contigs?                      True
HMM db version                     v3.1.1
ORF Caller:                        prodigal-gv
Cenote DBs directory:              /home/zhaohailong/ct3_DBs
Cenote scripts directory:          /home/zhaohailong/miniconda3/envs/ct3_env/lib/python3.12/site-packages/cenote
Template file:                     /home/zhaohailong/miniconda3/envs/ct3_env/lib/python3.12/site-packages/cenote/dummy_template.sbt
read file(s):                      none
HHsuite tool:                      none
Taxonomy DB:                       ct3_hallmark.taxDB
Sequencing Technology:             Illumina
Max seq length to assess DTRs:     1000000
 
time update: running pyrodigal on all contigs  10-25-24---19:24:49
pyrodigal part finished in 0.31 seconds
time update: running pyhmmer on all ORFs  10-25-24---19:24:52
...
...
...
time update: Making virus summary table 10-25-24---19:27:53

>>> 5 contigs over 1000 nt were searched and 5 viruses were detected and annotated.
>>> In all, 90% of virus genes were annotated with functional information.
>>> 5 contig(s) over 10kb went through pruning module and 5 were shortened by pruning.

Cenote-Taker finishing now 10-25-24---19:27:55
output: my_meta_ct3
This Cenote-Taker run finished in 0:03:10.120000

### output of Cenote-Taker 3
<img width="734" alt="image" src="https://github.com/user-attachments/assets/ed486502-bd2c-4b14-aa08-964664f204df">

`{run_title}/
|   {run_title}_virus_summary.tsv                 <- main summary file for each virus
|   {run_title}_virus_sequences.fna               <- all virus genome seqs
|   {run_title}_virus_AA.faa                      <- all virus AA seqs
|   {run_title}_prune_summary.tsv                 <- summary of pruning of each sequence
|   final_genes_to_contigs_annotation_summary.tsv <- annotation info, all genes
|   run_arguments.txt                             <- arguments used in this run
│   {run_title}_cenotetaker.log                   <- main log file
│
└───sequin_and_genome_maps/
│   │   {run_title}*gbf                           <- genome maps
│   │   {run_title}*fsa                           <- genome sequence
│   │   {run_title}*gtf                           <- feature table gtf format
│   │   {run_title}*tbl                           <- feature table sequin format
│   │   {run_title}*sqn                           <- non-human-readable sequin file for GenBank sub
│   │   {run_title}*cmt                           <- sequin comment file
│
└───ct_processing/
    │   --- many intermediate files ---`

