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

**2) Docker**

We distribute BSATOS as a convenient dockerfile, which can be downloaded from: 

https://github.com/maypoleflyn/BSATOS/blob/master/Docker/Dockerfile

Assuming to have docker correctly installed (more info here: https://docs.docker.com/ ). 
To install BSATOS, users just have to download the Docker file and save it in a folder of their liking. From that folder, the docker can be built, in Linux, with:

**docker build -t bsatos .**

similar commands are available for other operating systems.

     
Let's assume that BASTOS is installed


Running BSATOS

The BSATOS container can be run using:

**docker run -i -t bsatos /bin/bash**

Once the container is started, BSATOS can be run with:

bsatos

which will give a list of possible commands and a command line guide. All the steps of the pipeline can be manually run one after the other, but we recommend to launch the full pipeline with:

**bsatos all**

which will create a bash script with all the commands of the pipeline that can then be invoked to run the whole analysis process.

We recommend to run the BSATOS container with the following command:

**docker run --rm --user=$(id -u):$(id -g) -v local_folder:/BSATOS/data -i -t bsatos /bin/bash**

where local_folder is a folder in the local machine that contains all the data. This folder would be mounted, within the BSATOS container, in /BSATOS/data and the owner of the data would be the local user.








