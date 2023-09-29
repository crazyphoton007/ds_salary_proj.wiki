# Start with the base R image
FROM r-base:latest

# Set the environment to non-interactive (this will make sure install commands don't prompt for input)
ENV DEBIAN_FRONTEND=noninteractive

# Run updates and install system packages
RUN apt-get update && \
    apt-get install -y --no-install-recommends sudo build-essential cmake

# Modify the sudoers file
RUN echo "ubuntu    ALL=NOPASSWD: ALL" | tee -a /etc/sudoers

# Install R packages
RUN R -e "install.packages(c('ggpubr', 'kableExtra', 'tinytex', 'remotes'), repos='https://cloud.r-project.org/')"

# Install package from GitHub
RUN R -e "remotes::install_github('cvarrichio/rowr')"

# Install the rest of the R packages
RUN R -e "install.packages(c( \
    'kableExtra', \
    'gridExtra', \
    'xtable', \
    'bit64', \
    'bit', \
    'data.table', \
    'readxl', \
    'tinytex', \
    'forcats', \
    'stringr', \
    'dplyr', \
    'purrr', \
    'readr', \
    'tidyr', \
    'tibble', \
    'tidyverse', \
    'aws.s3', \
    'ggpubr', \
    'ggplot2', \
    'rmarkdown', \
    'xfun' \
  ), version = c( \
    '1.3.4', \
    '2.3', \
    '1.8-4', \
    '1.1-14', \
    '1.1-14', \
    '1.14.8', \
    '1.3.1', \
    '0.46', \
    '0.4.0', \
    '1.4.0', \
    '1.0.2', \
    '0.3.2', \
    '1.3.1', \
    '1.1.2', \
    '3.0.3', \
    '1.2.1', \
    '0.3.12', \
    '0.4.0', \
    '3.1.1', \
    '2.25', \
    '0.40' \
  ), repos='https://cloud.r-project.org/')"

# The default command when running the container
CMD ["R"]


docker build -t my_r_env:latest .

docker run -it --rm my_r_env

