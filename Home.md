Create a docker instruction file for domino data lab. Basically below are the packages which I used to install and
set my environement. For bash file  
"
#!/bin/bash
echo "ubuntu    ALL=NOPASSWD: ALL" | sudo tee -a /etc/sudoers
sudo apt-get update
sudo apt-get install build-essential -y
R --no-save -e "install.packages(c('ggpubr', 'kableExtra', 'tinytex'))"
R --no-save -e "remotes::install_github('cvarrichio/rowr')
"
Step 1: 
ChooseCranMirror
72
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

And then add these package 

packages_to_install <- list(
  kableExtra = "1.3.4",
  gridExtra = "2.3",
  xtable = "1.8-4",
  bit64 = "1.1-14",
  bit = "1.1-14",
  data.table = "1.14.8",
  readxl = "1.3.1",
  tinytex = "0.46",
  forcats = "0.4.0",
  stringr = "1.4.0",
  dplyr = "1.0.2",
  purrr = "0.3.2",
  readr = "1.3.1",
  tidyr = "1.1.2",
  tibble = "3.0.3",
  tidyverse = "1.2.1",
  aws.s3 = "0.3.12",
  ggpubr = "0.4.0",
  ggplot2 = "3.1.1",
  rmarkdown = "2.25",
  xfun = "0.40"
)

Requirement:
I want you to create a docker file instruction, so at the time of creating environment I will set all those things.
And I want  "sudo apt install cmake" in between 
"
sudo apt-get install build-essential -y

sudo apt install cmake

R --no-save -e "install.packages(c('ggpubr', 'kableExtra', 'tinytex'))"
"
