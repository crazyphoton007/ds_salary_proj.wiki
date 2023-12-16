RUN R --no-save -e "install.packages(c('ggpubr', 'kableExtra', 'tinytex', 'here', 'rsconnect', 'reactable'))"
RUN R --no-save -e "remotes::install_github('cvarrichio/rowr')"

RUN R --no-save -e "tinytex::install_tinytex()"




RUN R --no-save -e "remotes::install_github('cvarrichio/rowr')"

RUN R --no-save -e "install.packages('RCurl', dependencies = TRUE)"
RUN R --no-save -e "install.packages('bigrquery', dependencies = TRUE)"


RUN R --no-save -e "install.packages('kableExtra', dependencies = FALSE)"

RUN R --no-save -e "install.packages('aws.signature', dependencies = FALSE)"
RUN R --no-save -e "install.packages('aws.s3', dependencies = FALSE)"


RUN R --no-save -e "install.packages('tinytex', dependencies = FALSE)"
RUN R --no-save -e "install.packages('ggpubr', dependencies = FALSE)"


RUN R --no-save -e "install.packages(c('here', 'rsconnect', 'reactable'))"