RUN echo "ubuntu    ALL=NOPASSWD: ALL" >> /etc/sudoers

RUN sudo apt-get update
RUN sudo apt-get install build-essential -y

RUN R --no-save -e "install.packages(c('ggpubr', 'kableExtra', 'tinytex'))"

RUN R --no-save -e "tinytex::install_tinytex(force = TRUE)"


RUN R --no-save -e "remotes::install_github('cvarrichio/rowr')"