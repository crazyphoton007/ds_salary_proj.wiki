#!/bin/bash

echo "ubuntu    ALL=NOPASSWD: ALL" | sudo tee -a /etc/sudoers


sudo cp /etc/apt/sources.list /etc/apt/sources.list.bak
sudo sed -i '/dl.yarnpkg.com/d' /etc/apt/sources.list


sudo apt-get update
sudo apt-get install -y build-essential

sudo mv /etc/apt/sources.list.bak /etc/apt/sources.list


R --no-save -e "install.packages(c('kableExtra_1.3.4','gridExtra_2.3','xtable_1.8-4','bit64_0.9-7','bit_1.1-14','readxl_1.3.1','tinytex_0.46','data.table_1.14.8','forcats_0.4.0','stringr_1.4.0','dplyr_1.0.2','purrr_0.3.2','readr_1.3.1','tidyr_1.1.2','tibble_3.0.3','tidyverse_1.2.1','aws.s3_0.3.12','ggpubr_0.4.0','ggplot2_3.1.1','rmarkdown_2.25'), repos='https://cloud.r-project.org/')"


