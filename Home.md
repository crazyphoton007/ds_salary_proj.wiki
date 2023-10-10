RUN echo "ubuntu    ALL=NOPASSWD: ALL" >> /etc/sudoers && \
    sudo apt-get update && \
    sudo apt-get install -y build-essential cmake libssl-dev libxml2-dev && \
    R --no-save -e "options(repos = structure(c(CRAN = 'https://cloud.r-project.org/')));" && \
    remotes::install_github('cvarrichio/rowr') && \
    install.packages('devtools', dependencies = FALSE) && \
    devtools::install_version('aws.signature', version = '0.6.0', upgrade = 'never', dependencies = FALSE) && \
    devtools::install_version('ggrepel', version = '0.9.1', upgrade = 'never', dependencies = FALSE) && \
    devtools::install_version('ggsci', version = '2.9', upgrade = 'never', dependencies = FALSE) && \
    devtools::install_version('cowplot', version = '1.1.1', upgrade = 'never', dependencies = FALSE) && \
    devtools::install_version('ggsignif', version = '0.6.1', upgrade = 'never', dependencies = FALSE) && \
    devtools::install_version('polynom', version = '1.4-0', upgrade = 'never', dependencies = FALSE) && \
    devtools::install_version('rstatix', version = '0.7.0', upgrade = 'never', dependencies = FALSE) && \
    devtools::install_version('webshot', version = '0.5.2', upgrade = 'never', dependencies = FALSE) && \
    devtools::install_version('gridExtra', version = '2.3', upgrade = 'never', dependencies = FALSE) && \
    devtools::install_version('aws.s3', version = '0.3.21', upgrade = 'never', dependencies = FALSE) && \
    devtools::install_version('dplyr', version = '1.0.2', upgrade = 'never', dependencies = FALSE) && \
    devtools::install_version('tinytex', version = '0.26', upgrade = 'never', dependencies = FALSE) && \
    devtools::install_version('tidyverse', version = '1.2.1', upgrade = 'never', dependencies = FALSE) && \
    devtools::install_version('ggpubr', version = '0.4.0', upgrade = 'never', dependencies = FALSE) && \
    devtools::install_version('kableExtra', version = '1.2.1', upgrade = 'never', dependencies = FALSE) && \
    devtools::install_version('rmarkdown', version = '2.25', upgrade = 'never', dependencies = FALSE) && \
    devtools::install_version('xfun', version = '0.40', upgrade = 'never', dependencies = FALSE)
