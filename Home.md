# Start with a base image containing R
FROM rocker/r-ver:latest

# Ensure 'ubuntu' user can use sudo without a password
RUN echo "ubuntu    ALL=NOPASSWD: ALL" >> /etc/sudoers

# Update and install necessary system packages
RUN apt-get update && apt-get install -y build-essential cmake

# Install base R packages, including devtools for specific version installations
RUN R --no-save -e "install.packages(c('ggpubr', 'kableExtra', 'tinytex', 'devtools', 'remotes'))" \
    && R --no-save -e "remotes::install_github('cvarrichio/rowr')"

# Argument for additional R package installations
ARG ADDITIONAL_INSTRUCTIONS
RUN if [ -n "$ADDITIONAL_INSTRUCTIONS" ]; then R --no-save -e "$ADDITIONAL_INSTRUCTIONS"; fi

# Set the default command for your image
CMD ["R"]
