### Home

**Welcome to the BSATOS wiki!**

Author: Fei Shen PhD, China Agriculatural University
Time:09/04/2018



## Introduction

bulked-segregant analyis tools for outbreeding species(BSATOS) is developed by Dr.Shen Fei,from institute for horticultue plants,China Argicultural University.BSATOS is designed for NGS-based Bulked-segregant analysis for outbreeding species,includings fruits trees,such as apple,cirtus.

To improve the gene mapping efficiency of next generation sequencing-based segregant analysis (BSA) in outbreeding species and realize the rapid candidate gene mining based on multi-omics data, bulked segregant analysis tools for outbreeding species (BSATOS) was developed. Different from the classic two-way pseudo-testcross (PT) strategy, Local phased 3-way BSA mapping strategy was introduced to use three type of segregate makers unbiased. After comparing different statistical methods to evaluate the allele frequency difference, G value method was selected(Paul M. Magwene 2011). Multi-round G value screening and multi-omics data based gene mining were also integrated.


## Download

https://github.com/maypoleflyn/BSATOS/releases

### Installation

https://github.com/maypoleflyn/BSATOS/wiki/Installation


###quick start

Let's assume that BASTOS is installed 


## Running BSATOS

The BSATOS container can be run using:

**docker run -i -t bsatos /bin/bash **

Once the container is started, BSATOS can be run with:

**bsatos**
 
which will give a list of possible commands and a command line guide. All the steps of the pipeline can be manually run one after the other, but we recommend to launch the full pipeline with:
 
**bsatos all**

which will create a bash script with all the commands of the pipeline that can then be invoked to run the whole analysis process.

We recommend to run the BSATOS container with the following command:

**docker run --rm --user=$(id -u):$(id -g) -v local_folder:/BSATOS/data -i -t bsatos /bin/bash**

where local_folder is a folder in the local machine that contains all the data. This folder would be mounted, within the BSATOS container, in /BSATOS/data and the owner of the data would be the local user. 

BSATOS will create several files and folders during its execution. See below for a description of all the files.





\#Demo data

You could try out the public dataset Apple acid as BSATOS.

 1) download reads (fastq) OR download reads alignment (BAM file) from two extreme pools 

Fatsq files from two extremes
 
     H_1.fastq.gz H_2.fastq.gz    
     L_1.fastq.gz L_2.fastq.gz      

OR 

BAM files 
 
    https://drive.google.com/open?id=1WpVfhYrpxnfr6Fxt-wBhDatUJwvg6jYi 

    https://drive.google.com/open?id=1rvdlxQ9teyyrdg9Wx8WiCMYLTPXe5-Zc 


 2) download reads (fastq) OR download reads alignment (BAM file) from two parents.

Fatsq files from two parents

      P_1.fastq.gz P_2.fastq.gz
      M_1.fastq.gz M_2.fastq.gz
OR  

BAM files

   https://drive.google.com/open?id=1d3g5bH0zrnLJimVzItmuL4tU5ZzrYbFV

   https://drive.google.com/open?id=1vO6to2wONCffxyFJPcky1aMIfQGSS1DJ
 

 3) download genome fasta file
 
     https://drive.google.com/open?id=1fwYnAjlIzxgxZM49Ee9pP-_NmJrIEGXj
    
     
 4) download gene.gtf file 

    https://drive.google.com/open?id=1O0qypwarUZJ4JU_jc-77cjXhpx3GkerJ

## BSATOS processes

\# generate the bash script for processing:

run:

## ./bsatos.pl all --o  result_dir --r genome.fasta --gtf gene.gtf --pf1 P_1.fastq.gz --pf2 P_2.fastq.gz --mf1 M_1.fastq.gz --mf2 M_2.fastq.gz --hf1 H_1.fastq.gz --hf2 H_2.fastq.gz --lf1 L_1.fastq.gz --lf2 L_2.fastq.gz 



