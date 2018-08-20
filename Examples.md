### Examples 1:

The application of BASTOS to map key genes associated with apple acidity.

# 1) BSATOS installation 

 https://github.com/maypoleflyn/BSATOS/wiki/Installation

# 2) data download
 
 1. Paired reads from high fruit apple acidity pool

          SRR7508321

 2. Paired reads from low fruit apple acidity pool

          SRR7508320

 3. Paried reads from pollen parent
 
          SRR7510381

 4. Paried reads from maternal parent

          SRR7510382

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
  
   Download data from NCBI SRA database 
   https://www.ncbi.nlm.nih.gov/sra/SRP153065

 1. Paired reads from resistant pool

   ##  SRR7510379
 2. Paired reads from susceptible pool

 ##    SRR7510380
 3. Paried reads from pollen parent
 
  ##   SRR7510381
 4. Paried reads from maternal parent

   ##  SRR7510382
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
    

---------------------------------------------------------------------------------------------------
---------------------------------------------------------------------------------------------------
---------------------------------------------------------------------------------------------------

Example 3:

Quick test using the aligned reads (BAMs) files of Chromosome 6  
The data come from reads files of examples 2 above.



# 1) BSATOS installation 

 https://github.com/maypoleflyn/BSATOS/wiki/Installation

# 2) data download
 
 1. BAM file from resistant pool (H pool)
    
   H.bam:
   https://drive.google.com/open?id=1rvdlxQ9teyyrdg9Wx8WiCMYLTPXe5-Zc
  
 2. BAM file from susceptible pool (L pool)

   L.bam:
   https://drive.google.com/open?id=1WpVfhYrpxnfr6Fxt-wBhDatUJwvg6jYi

 3. BAM file from pollen parent
    
   P.bam:
   https://drive.google.com/open?id=1vO6to2wONCffxyFJPcky1aMIfQGSS1DJ
 
 4. BAM file from maternal parent
    
   M.bam:
   https://drive.google.com/open?id=1d3g5bH0zrnLJimVzItmuL4tU5ZzrYbFV

 5. Download reference genome file and gtf file

 gene.gtf:

 https://drive.google.com/open?id=1O0qypwarUZJ4JU_jc-77cjXhpx3GkerJ 

 genome.fasta:

 https://drive.google.com/open?id=1fwYnAjlIzxgxZM49Ee9pP-_NmJrIEGXj


# 3) run BASTOS script to get results using only one-step 
                                
    1. generate bash script

    ./bsatos script --oprefix result_folder --genome genome.fasta --gtf gene.gtf --pb P.bam --mb M.bam --hb H.bam --lb L.bam > script.sh

    2. run bash script 
    
     sh ./script.sh
    

---------------------------------------------------------------------------------------------------
---------------------------------------------------------------------------------------------------
---------------------------------------------------------------------------------------------------










    
 