We have run BSATOS on Linux (CentOS, Ubuntu) and Mac (El Capitan v10.11.6) system .



Installation: 

**Run in Conda environment**

   1. Download the latest BSATOS:

      git clone https://github.com/maypoleflyn/BSATOS.git

   2. Find the yml file in the folder and run: 

      conda env create -f bsatos.yml

      conda activate bsatos
 
   3. add BSATOS in the path

      chmod 777  /path/to/BSATOS/scripts/*

      chmod 777  /path/to/BSATOS/bsatos
      
      export PATH=$PATH:/path/to/BSATOS/

      export PATH=$PATH:/path/to/BSATOS/scripts/
      
      R CMD INSTALL /path/to/BSATOS/scripts/dependancy/modeest_2.1.tar.gz




