# Step 1 and Step 2: System setup
RUN echo "ubuntu ALL=NOPASSWD: ALL" >> /etc/sudoers && \
    apt-get update && \
    apt-get install -y build-essential

# Step 3: Install cmake
RUN apt-get install -y cmake

# Step 4: Install R packages with the exact versions
RUN R --no-save -e "options(repos = list(CRAN = 'https://cloud.r-project.org/')); \
install.packages(c('ggpubr', 'kableExtra', 'tinytex'), \
version = c(ggpubr = '0.4.0', kableExtra = '1.3.4', tinytex = '0.46'))" 

RUN R --no-save -e "remotes::install_github('cvarrichio/rowr')" 

RUN R --no-save -e "options(repos = list(CRAN = 'https://cloud.r-project.org/')); \
install.packages(c(\
'kableExtra', 'gridExtra', 'xtable', 'bit64', 'bit', 'data.table', \
'readxl', 'tinytex', 'forcats', 'stringr', 'dplyr', 'purrr', \
'readr', 'tidyr', 'tibble', 'tidyverse', 'aws.s3', 'ggpubr', 'ggplot2', \
'rmarkdown', 'xfun'\
), version = c(\
kableExtra = '1.3.4', gridExtra = '2.3', xtable = '1.8-4', bit64 = '1.1-14', \
bit = '1.1-14', data.table = '1.14.8', readxl = '1.3.1', tinytex = '0.46', \
forcats = '0.4.0', stringr = '1.4.0', dplyr = '1.0.2', purrr = '0.3.2', \
readr = '1.3.1', tidyr = '1.1.2', tibble = '3.0.3', tidyverse = '1.2.1', \
aws.s3 = '0.3.12', ggpubr = '0.4.0', ggplot2 = '3.1.1', rmarkdown = '2.25', \
xfun = '0.40'\
))"
