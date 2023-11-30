RUN echo "ubuntu    ALL=NOPASSWD: ALL" >> /etc/sudoers


RUN sudo apt-get update && \
    sudo apt-get install -y build-essential cmake


Can you also made "base64", "RCurl", and "bigrquery" pre-installed in your environment?



RUN R --no-save -e "options(repos = structure(c(CRAN = 'https://cloud.r-project.org/')));"


RUN R --no-save -e "remotes::install_github('cvarrichio/rowr')"


RUN R --no-save -e "install.packages('devtools', dependencies = FALSE)"
RUN R --no-save -e "devtools::install_version('webshot', version = '0.5.5', upgrade = 'never', dependencies = FALSE)"
RUN R --no-save -e "devtools::install_version('kableExtra', version = '1.2.1', upgrade = 'never', dependencies = FALSE)"
RUN R --no-save -e "devtools::install_version('gridExtra', version = '2.3', upgrade = 'never', dependencies = FALSE)"
RUN R --no-save -e "devtools::install_version('aws.signature', dependencies = FALSE)"
RUN R --no-save -e "devtools::install_version('aws.s3', version = '0.3.21', upgrade = 'never', dependencies = FALSE)"
RUN R --no-save -e "devtools::install_version('dplyr', version = '1.0.2', upgrade = 'never', dependencies = FALSE)"
RUN R --no-save -e "devtools::install_version('tinytex', version = '0.26', upgrade = 'never', dependencies = FALSE)"
RUN R --no-save -e "devtools::install_version('tidyverse', version = '1.2.1', upgrade = 'never', dependencies = FALSE)"
RUN R --no-save -e "devtools::install_version('ggpubr', version = '0.4.0', upgrade = 'never', dependencies = TRUE)"
RUN R --no-save -e "devtools::install_version('rmarkdown', version = '2.25', upgrade = 'never', dependencies = FALSE)"
RUN R --no-save -e "devtools::install_version('xfun', version = '0.40', upgrade = 'never', dependencies = FALSE)"