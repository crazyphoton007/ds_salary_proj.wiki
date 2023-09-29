#!/bin/bash

# Grant the ubuntu user passwordless sudo
echo "ubuntu    ALL=NOPASSWD: ALL" | sudo tee -a /etc/sudoers

# Backup the original sources list and comment out Yarn's entries to prevent potential issues
sudo cp /etc/apt/sources.list /etc/apt/sources.list.bak
sudo sed -i '/dl.yarnpkg.com/d' /etc/apt/sources.list

# Update and install necessary system packages
sudo apt-get update
sudo apt-get install -y build-essential

# Restore the original sources list
sudo mv /etc/apt/sources.list.bak /etc/apt/sources.list

# Install specific versions of R packages
R --no-save -e "install.packages(c('ggpubr_0.4.0', 'kableExtra_1.3.4', 'tinytex_0.46'), repos='https://cloud.r-project.org/')"
R --no-save -e "remotes::install_github('cvarrichio/rowr')"

