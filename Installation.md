We have run BSATOS on Linux (CentOS, Ubuntu) and Mac (El Capitan v10.11.6) system .

We distribute it as a convenient Dockerfile that automates the whole installation process 

The easiest way to get started is to download a release.

Alternatively, you can also build the latest unreleased from github:
    

   git clone https://github.com/maypoleflyn/BSATOS.git
 
build container images:

   sudo docker build -t bsatos .

run comntainer:
 
   sudo docker run -it bsatos:latest 
   
    
   
     





