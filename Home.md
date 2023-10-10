Create a docker instruction file for domino data lab. Basically below are the packages which I used to install and
set my environement. For bash file


setup.sh file below
  
"
#!/bin/bash
echo "ubuntu    ALL=NOPASSWD: ALL" | sudo tee -a /etc/sudoers
sudo apt-get update
sudo apt-get install build-essential -y
R --no-save -e "remotes::install_github('cvarrichio/rowr')
"


Step 1: 
ChooseCranMirror
70


step 2: Run my bash file by using command > chmod +x setup.sh
                                          > ./setup.sh

!/bin/bash
echo "ubuntu    ALL=NOPASSWD: ALL" | sudo tee -a /etc/sudoers
sudo apt-get update
sudo apt-get install build-essential -y
R --no-save -e "install.packages(c('ggpubr', 'kableExtra', 'tinytex'))"
R --no-save -e "remotes::install_github('cvarrichio/rowr')


step 3:


sudo apt install cmake

Step 4:

install devtools and then load it by library(devtools)

And then add these package 

packages_to_install <- list(
  gridExtra = "2.3",
  aws.s3 = "0.3.21",
  dplyr = "1.0.2",
  tinytex = "0.26",
  tidyverse = "1.2.1",
  ggpubr = "0.4.0",
  kableExtra = "1.2.1",
  rmarkdown = "2.25",
  xfun = "0.40"
)

for above packages one message pops 
 " These packages have more recent versions available. It is recommended to update all of them.
   1. All
   2. CRAN packages only 
   3. None
   4. ps       ( 1.7.2  -> 1.7.5 ) [cran]
   5. tibble   (3.1.8 -> 3.2.1 ) [cran]
   
   so on so forth 

  choose 3 as option 3 as I don't want latest packages to install it will create a problem

Requirement:
I want you to create a docker file instruction for the  above steps, so at the time of creating environment I will set all those things.


