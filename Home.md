RUN R --no-save -e "install.packages('base64', dependencies = TRUE)"
RUN R --no-save -e "install.packages('RCurl', dependencies = TRUE)"
RUN R --no-save -e "install.packages('bigrquery', dependencies = TRUE)"