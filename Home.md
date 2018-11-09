### Home

**Welcome to the BSATOS wiki!**

Author: Fei Shen PhD, China Agriculatural University
Time:09/04/2018



## Introduction

bulked-segregant analyis tools for outbreeding species(BSATOS) is developed by Dr.Shen Fei,from institute for horticultue plants,China Argicultural University.BSATOS is designed for NGS-based Bulked-segregant analysis for outbreeding species,includings fruits trees,such as apple,cirtus.

To improve the gene mapping efficiency of next generation sequencing-based segregant analysis (BSA) in outbreeding species and realize the rapid candidate gene mining based on multi-omics data, bulked segregant analysis tools for outbreeding species (BSATOS) was developed. Different from the classic two-way pseudo-testcross (PT) strategy, Local phased 3-way BSA mapping strategy was introduced to use three type of segregate makers unbiased. After comparing different statistical methods to evaluate the allele frequency difference, G value method was selected(Paul M. Magwene 2011). Multi-round G value screening and multi-omics data based gene mining were also integrated.


### Installation

https://github.com/maypoleflyn/BSATOS/wiki/Installation


### ## # quick start

Let's assume that BASTOS is installed 

Running BSATOS

The BSATOS container can be run using:

**docker run -i -t bsatos /bin/bash** 

Once the container is started, BSATOS can be run with:

**bsatos**
 
which will give a list of possible commands and a command line guide. All the steps of the pipeline can be manually run one after the other, but we recommend to launch the full pipeline with:
 
**bsatos all**

which will create a bash script with all the commands of the pipeline that can then be invoked to run the whole analysis process.

We recommend to run the BSATOS container with the following command:

**docker run --rm --user=$(id -u):$(id -g) -v local_folder:/BSATOS/data -i -t bsatos /bin/bash**

where local_folder is a folder in the local machine that contains all the data. This folder would be mounted, within the BSATOS container, in /BSATOS/data and the owner of the data would be the local user. 

BSATOS will create several files and folders during its execution. See documentation (https://drive.google.com/open?id=1lUIlS3-tC181wzCqwDIqTKoz53nL9Rhm) for a description of all the files.





# Demo data1


 1) reads alignment (BAM file) from two extreme pools (High pool and Low pool) 

    H.bam:
    https://drive.google.com/open?id=1WpVfhYrpxnfr6Fxt-wBhDatUJwvg6jYi 
 
    L.bam:
    https://drive.google.com/open?id=1rvdlxQ9teyyrdg9Wx8WiCMYLTPXe5-Zc 


 2) download reads alignment (BAM file) from two parents (pollen parent and maternal parent)

   M.bam
   https://drive.google.com/open?id=1d3g5bH0zrnLJimVzItmuL4tU5ZzrYbFV

   P.bam
   https://drive.google.com/open?id=1vO6to2wONCffxyFJPcky1aMIfQGSS1DJ
 

 3) download genome fasta file
 
     https://drive.google.com/open?id=1fwYnAjlIzxgxZM49Ee9pP-_NmJrIEGXj
    
     
 4) download gene.gtf file 

    https://drive.google.com/open?id=1O0qypwarUZJ4JU_jc-77cjXhpx3GkerJ

## BSATOS processes

run:

**bastos all --o result --r genome.fasta --gtf gene.gtf --pb P.bam --mb M.bam --hb H.bam --lb L.bam** 














# Demo data2

1) download data 
    
  https://drive.google.com/open?id=18QaBB7c74JBoUk0q1iSiAv4-LyHOTzXn

and you will find H.bam (pre-aligned BAM file from High pool), L.bam (pre-aligned BAM file from Low pool), M.bam (pre-aligned BAM file from maternal parent) and P.bam (pre-aligned BAM file from pollen parent). 

2) run 

**bastos all --o result --r genome.fasta --gtf gene.gtf --pb P.bam --mb M.bam --hb H.bam --lb L.bam**
  


 

