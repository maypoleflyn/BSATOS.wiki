### Examples 1:

The application of BASTOS to map key genes associated with apple acidity (Jia et al.2018).

In this study, in a F1 full-sub population of apple cultivar ‘Golden Delicious’ and ‘Jonathan’ extreme progenies with high apple acidity were pooled and sequenced (H_pool); extreme progenies with low apple acidity were pooled and sequenced (L_pool); we try to map the candidate genes and functional mutations associated with apple acidity.      


# 1) BSATOS installation 

 https://github.com/maypoleflyn/BSATOS/wiki/Installation

# 2) data download
 
 1. Paired reads from high fruit apple acidity pool

      H pool: SRR7508321

 2. Paired reads from low fruit apple acidity pool

      L pool: SRR7508320

 3. Paried reads from pollen parent (apple cultivar ‘Golden Delicious’)
  
    Pollen parent: SRR7510381

 4. Paried reads from maternal parent

    Maternal parent: SRR7510382

 5. Download reference genome file and gtf file

 gene.gtf:

 https://drive.google.com/open?id=1O0qypwarUZJ4JU_jc-77cjXhpx3GkerJ 

 genome.fasta:

 https://drive.google.com/open?id=1fwYnAjlIzxgxZM49Ee9pP-_NmJrIEGXj


# 3) run BASTOS script to get results using only one-step 
                                

    bsatols all --o result_folder --genome genome.fasta --gtf gene.gtf --pf1 P_1.fastq.gz --pf2 P_2.fastq.gz --mf1 M_1.fastq.gz --mf2 M_2.fastq.gz --hf1 H_1.fastq.gz --hf2 H_2.fastq.gz --lf1 L_1.fastq.gz --lf2 L_2.fastq.gz


--------------------------------------------------------------------------------------------------------
---------------------------------------------------------------------------------------------------------
---------------------------------------------------------------------------------------------------------   
 
# Example 2:

 The application of BASTOS to map key genes associated with apple fruit ring rot disease.
  
In this study, in a F1 full-sub population of apple cultivar ‘Golden Delicious’ and ‘Jonathan’ extreme progenies with resistant phenotype were pooled and sequenced (R_pool); extreme progenies with susceptible phenotype were pooled and sequenced (S_pool); we try to map the candidate genes and functional mutations associated with apple ring rot disease.


# 1) BSATOS installation 

 https://github.com/maypoleflyn/BSATOS/wiki/Installation

# 2) data download
  
   Download data from NCBI SRA database 
   https://www.ncbi.nlm.nih.gov/sra/SRP153065

 1. Paired reads from resistant pool (H pool)

   H pool: SRR7510379

 2. Paired reads from susceptible pool (L pool)

L pool: SRR7510380

 3. Paried reads from pollen parent: apple cultivar ‘Golden Delicious’ 
 
   Pollen: SRR7510381

 4. Paried reads from maternal parent

   Maternal: SRR7510382

 5. Download reference genome file and gtf file

 gene.gtf:

 https://drive.google.com/open?id=1O0qypwarUZJ4JU_jc-77cjXhpx3GkerJ 

 genome.fasta:

 https://drive.google.com/open?id=1fwYnAjlIzxgxZM49Ee9pP-_NmJrIEGXj


# 3) run BASTOS script to get results using only one-step 
                                

    bsatols all --o result_folder --r genome.fasta --gtf gene.gtf --pf1 P_1.fastq.gz --pf2 P_2.fastq.gz --mf1 M_1.fastq.gz --mf2 M_2.fastq.gz --hf1 R_1.fastq.gz --hf2 R_2.fastq.gz --lf1 S_1.fastq.gz --lf2 S_2.fastq.gz 


---------------------------------------------------------------------------------------------------
---------------------------------------------------------------------------------------------------
---------------------------------------------------------------------------------------------------

# **Example 3:**

Quick test: in order to demonstrate the functionality of BSATOS, we hereby provide the results (and alignments) of the tool on a smaller dataset (apple ring rot, see in Example 2). We used the the aligned reads (BAMs) files of Chromosome 6.  

# 1) BSATOS installation 

 https://github.com/maypoleflyn/BSATOS/wiki/Installation

# 2) data download
 
 1. BAM file from resistant pool (H pool), including only chromosome 6 
    
   H.bam:
   https://drive.google.com/open?id=1rvdlxQ9teyyrdg9Wx8WiCMYLTPXe5-Zc
  
 2. BAM file from susceptible pool (L pool), including only chromosome 6

   L.bam:
https://drive.google.com/open?id=1WpVfhYrpxnfr6Fxt-wBhDatUJwvg6jYi

 3. BAM file from pollen parent including only chromosome 6

   P.bam:
   https://drive.google.com/open?id=1vO6to2wONCffxyFJPcky1aMIfQGSS1DJ
 
 4. BAM file from maternal parent including only chromosome 6

   M.bam:
   https://drive.google.com/open?id=1d3g5bH0zrnLJimVzItmuL4tU5ZzrYbFV

 5. Download reference genome file and gtf file

 gene.gtf:
https://drive.google.com/open?id=1O0qypwarUZJ4JU_jc-77cjXhpx3GkerJ 

 genome.fasta:
https://drive.google.com/open?id=1fwYnAjlIzxgxZM49Ee9pP-_NmJrIEGXj


# 3) run BASTOS script to get results using only one-step 
                                
bsatos all --o result_folder --r genome.fasta --gtf gene.gtf --pb P.bam --mb M.bam --hb H.bam --lb L.bam 


 # 4)  The processing result could be found:

 https://pan.baidu.com/s/10-cws2WwWW78jsL9v5mmwg 

---------------------------------------------------------------------------------------------------
---------------------------------------------------------------------------------------------------
---------------------------------------------------------------------------------------------------

**Example 4:**

Quick test: in order to demonstrate the functionality of BSATOS, we hereby provide the results (and alignments) of the tool on a smaller dataset (apple ring rot, see in Example 2). We used the the aligned reads (BAMs) files of Chromosome 10.  

# 1) BSATOS installation 

 https://github.com/maypoleflyn/BSATOS/wiki/Installation

# 2) data download
 
 1. BAM file from resistant pool (H pool), including only chromosome 10 
    
   H.bam:
   https://pan.baidu.com/s/1dqokwdZpWFHoZTKUKZGoEw

 2. BAM file from susceptible pool (L pool), including only chromosome 10

   L.bam:
   https://pan.baidu.com/s/1YxntgsnlD2473iuDFSoMiw 

 3. BAM file from pollen parent including only chromosome 10

   P.bam:
   https://pan.baidu.com/s/1l7nbIY6qQjJ4STuGZFCTmA 
  
 4. BAM file from maternal parent including only chromosome 10

   M.bam:
   https://pan.baidu.com/s/1Q1Zn1KRx7MzsytN88wif4w 

 5. Download reference genome file and gtf file

 gene.gtf:
https://drive.google.com/open?id=1O0qypwarUZJ4JU_jc-77cjXhpx3GkerJ 

 genome.fasta:
https://drive.google.com/open?id=1fwYnAjlIzxgxZM49Ee9pP-_NmJrIEGXj


 # 3) run BASTOS script to get results using only one-step 
                                
bsatos all --o result_folder --r genome.fasta --gtf gene.gtf --pb P.bam --mb M.bam --hb H.bam --lb L.bam 


 # 4) the processing result of BSATOS could be found:

 https://pan.baidu.com/s/10o06Io4MDKAD3M4yRC-_vw 

---------------------------------------------------------------------------------------------------
---------------------------------------------------------------------------------------------------
---------------------------------------------------------------------------------------------------









    

