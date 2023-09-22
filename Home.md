# List of packages
packages <- c("kableExtra", "gridExtra", "xtable", "bit64", "bit", 
              "data.table", "readxl", "tinytex", "forcats", "stringr", 
              "dplyr", "purrr", "readr", "tidyr", "tibble", "tidyverse", 
              "aws.s3", "ggpubr", "ggplot2", "rmarkdown")

# Function to check if a package is installed and, if so, get its version
check_package_version <- function(pkg) {
  if (pkg %in% installed.packages()[,"Package"]) {
    version <- packageVersion(pkg)
    message(pkg, " is installed with version ", version)
  } else {
    message(pkg, " is not installed")
  }
}

# Apply function to each package in the list
sapply(packages, check_package_version)
