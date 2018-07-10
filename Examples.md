### Examples 1:

The application of BASTOS to map key genes associated with apple acidity.

# 1) BSATOS installation 

 https://github.com/maypoleflyn/BSATOS/wiki/Installation

# 2) data download
 
 1. Paired reads from high fruit apple acidity pool
 
 2. Paired reads from low fruit apple acidity pool

 3. Paried reads from pollen parent 

 4. Paried reads from maternal parent

 5. Download reference genome file and gtf file

 gene.gtf:

 https://drive.google.com/open?id=1O0qypwarUZJ4JU_jc-77cjXhpx3GkerJ 

 genome.fasta:

 https://drive.google.com/open?id=1fwYnAjlIzxgxZM49Ee9pP-_NmJrIEGXj


# 3) run BASTOS script to get results using only one-step 
                                
    1. generate bash script.

    ./bsatols script --oprefix result_folder --genome genome.fasta --gtf gene.gtf --pf1 P_1.fastq.gz --pf2 P_2.fastq.gz --mf1 M_1.fastq.gz --mf2 M_2.fastq.gz --hf1 H_1.fastq.gz --hf2 H_2.fastq.gz --lf1 L_1.fastq.gz --lf2 L_2.fastq.gz >script.sh

    2. run bash script 
    
     sh ./script.sh
    
--------------------------------------------------------------------------------------------------------
---------------------------------------------------------------------------------------------------------
---------------------------------------------------------------------------------------------------------   
 
# Example 2:

 The application of BASTOS to map key genes associated with apple fruit ring rot.


# 1) BSATOS installation 

 https://github.com/maypoleflyn/BSATOS/wiki/Installation

# 2) data download
 
 1. Paired reads from resistant pool
 
 2. Paired reads from susceptible pool

 3. Paried reads from pollen parent 

 4. Paried reads from maternal parent

 5. Download reference genome file and gtf file

 gene.gtf:

 https://drive.google.com/open?id=1O0qypwarUZJ4JU_jc-77cjXhpx3GkerJ 

 genome.fasta:

 https://drive.google.com/open?id=1fwYnAjlIzxgxZM49Ee9pP-_NmJrIEGXj


# 3) run BASTOS script to get results using only one-step 
                                
    1. generate bash script.

    ./bsatols script --oprefix result_folder --genome genome.fasta --gtf gene.gtf --pf1 P_1.fastq.gz --pf2 P_2.fastq.gz --mf1 M_1.fastq.gz --mf2 M_2.fastq.gz --hf1 R_1.fastq.gz --hf2 R_2.fastq.gz --lf1 S_1.fastq.gz --lf2 S_2.fastq.gz >script.sh

    2. run bash script 
    
     sh ./script.sh
    




    
 