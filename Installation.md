We have run BSATOS on Linux (CentOS, Ubuntu) and Mac (El Capitan v10.11.6) system .

We distribute it as a convenient Dockerfile that automates the whole installation process 

The easiest way to get started is to download a release.

download BSATOS images directly from:

https://github.com/maypoleflyn/BSATOS/releases

 OR

https://drive.google.com/open?id=1TJO3saKe7bQr92YCYpwFNjxv501uJkiT


   sudo docker load < bsatos.images.tar.gz 
    

   sudo docker run -it 'images ID'



Alternatively, you can also build the latest unreleased from github:
    

   git clone https://github.com/maypoleflyn/BSATOS.git
 
build container images:

   sudo docker build -t bsatos .

run comntainer:
 
   sudo docker run -it bsatos:latest 
   
    
   
     





