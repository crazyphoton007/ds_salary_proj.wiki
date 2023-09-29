#!/bin/bash

# Grant the ubuntu user password-less sudo privileges
echo "ubuntu    ALL=NOPASSWD: ALL" | sudo tee -a /etc/sudoers

# Remove yarnpkg source to avoid potential conflicts during update
sudo cp /etc/apt/sources.list /etc/apt/sources.list.bak
sudo sed -i '/dl.yarnpkg.com/d' /etc/apt/sources.list

# Update and install build essentials
sudo apt-get update
sudo apt-get install -y build-essential

# Restore original sources.list
sudo mv /etc/apt/sources.list.bak /etc/apt/sources.list

# Install the specified R packages from CRAN's cloud repository
R --no-save -e "
repos_url <- 'https://cloud.r-project.org/'

packages <- c(
    'kableExtra' = '1.3.4',
    'gridExtra' = '2.3',
    'xtable' = '1.8-4',
    'bit64' = '0.9-7',
    'bit' = '1.1-14',
    'readxl' = '1.3.1',
    'tinytex' = '0.46',
    'data.table' = '1.14.8',
    'forcats' = '0.4.0',
    'stringr' = '1.4.0',
    'dplyr' = '1.0.2',
    'purrr' = '0.3.2',
    'readr' = '1.3.1',
    'tidyr' = '1.1.2',
    'tibble' = '3.0.3',
    'tidyverse' = '1.2.1',
    'aws.s3' = '0.3.12',
    'ggpubr' = '0.4.0',
    'ggplot2' = '3.1.1',
    'rmarkdown' = '2.25'
)

for (pkg in names(packages)) {
    version <- packages[pkg]
    install_url <- sprintf('%ssrc/contrib/Archive/%s/%s_%s.tar.gz', repos_url, pkg, pkg, version)
    remotes::install_url(install_url, dependencies = FALSE)
}

# Install the 'rowr' package from GitHub
remotes::install_github('cvarrichio/rowr', force = TRUE)
"
