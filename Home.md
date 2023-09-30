library(rmarkdown)
library(ggpubr)
library(aws.s3)
library(tidyverse)
library(data.table)

Sys.setenv(TZ = "America/Chicago")

# Load date-to-week mapping
date_to_week_mapping <- s3read_using(
  read.csv,
  bucket = "bay-breeding-np-nadit-635590664227",
  object = "projects/nabd/commercial_report/corn/inputfiles/commercial_2023/corn_date_to_week_mapping.csv",
  stringsAsFactors = F
)

generate_current_week_filename <- function(bucket = "bay-breeding-np-nadit-635590664227", folder, date_to_week_mapping) {
  
  this_week <- "week00" 
  
  # List all files in the specified S3 bucket path
  list_objects <- get_bucket_df(bucket = bucket, prefix = folder)
  
  # Filter out file names containing this_week for the specified year
  matched_files <- grep(this_week, list_objects$Key, value = TRUE)
  
  print(matched_files) # Adding this line to print and verify matched files
  
  if (length(matched_files) == 0) {
    stop(sprintf("No file found with the tag %s in the folder %s.", this_week, folder))
  } 
  
  # If there are multiple files with the tag, fetch the latest based on LastModified
  if (length(matched_files) > 1) {
    last_modified_dates <- list_objects$LastModified[match(matched_files, list_objects$Key)]
    latest_file <- matched_files[which.max(as.POSIXct(last_modified_dates, format="%Y-%m-%d %H:%M:%S"))]
    return(latest_file)
  }
  
  return(matched_files[1])
}


# Get the current year or set it manually
# current_year <- as.numeric(format(Sys.time(), "%Y"))
# Uncomment the line below and set the year manually if needed

# input_year <- readline(prompt = "Please enter the current year: ")
# 
# current_year <- as.numeric(input_year)
# if(is.na(current_year) || current_year < 2022 || current_year > as.numeric(format(Sys.time(), "%Y"))) {
#   cat("Oups you have entered invalid year. Please enter a valid year.")
# }


current_year_input <- readline(prompt = "Please enter the current year: ")

if (current_year_input == "" || 
    is.na(as.numeric(current_year_input)) || 
    as.numeric(current_year_input) < 2022 || 
    as.numeric(current_year_input) > 2028) {
  stop("Please enter a valid year between 2022 and 2028.")
} else {
  current_year <- as.numeric(current_year_input)
}


# Create a named list to store file names
file_names <- list()
# Then your loop:
for (i in 0:4) {
  print(paste("Entering loop for i:", i))
  
  year <- current_year - i
  folder_path <- sprintf("projects/nabd/commercial_report/corn/corn_H2H_%d_weeklydata/", year)
  file_name <- generate_current_week_filename(folder = folder_path, date_to_week_mapping = date_to_week_mapping)
  
  if (i == 0) {
    name <- "file_name"
  } else if (i == 1) {
    name <- "file_name_previous"
  } else {
    name <- paste0("file_name_previous_", i, "years")
  }
  
  print(paste("Vikas take a look on the value", i, "is:", name))
  file_names[[name]] <- file_name
}

# Accessing the file names
current_file <- file_names$file_name
previous_file <- file_names$file_name_previous
previous_2years_file <- file_names$file_name_previous_2years
previous_3years_file <- file_names$file_name_previous_3years
previous_4years_file <- file_names$file_name_previous_4years

# Validate current_file before using
if(is.null(current_file)) {
  stop("The current file is NULL. Ensure it exists in the S3 bucket.")
}

# Load data from S3 bucket
df <- data.table(s3read_using(FUN = read.csv,
                              bucket = "bay-breeding-np-nadit-635590664227",
                              object = current_file,
                              stringsAsFactors = F))

# Prompt user for input
choice <- readline(prompt = "Please enter the type of report (options:
                   commercial-report_1_3_with_comments,
                   commercial-report_1_3_without_comments,
                   commercial-report_2_2_with_comments, commercial-report_2_2_without_comments): ")

this_week <- "week00" 

# Based on user choice, process data and adjust output Rmd filename
if (choice == "commercial-report_1_3_with_comments") {
  df <- df[Yld_Diff_Less100_flag == T & (RM_Diff_1_3_Flag == T | RM_Diff_1_3_Flag == 'TRUE')]
  outfile = "integrated_file.Rmd"
  
} else if (choice == "commercial-report_1_3_without_comments") {
  df <- df[Yld_Diff_Less100_flag == T & (RM_Diff_1_3_Flag == T | RM_Diff_1_3_Flag == 'TRUE')]
  outfile = "integrated_file.Rmd"
  
} else if (choice == "commercial-report_2_2_with_comments") {
  df <- df[Yld_Diff_Less100_flag == T & (RM_Diff_2_Flag == T | RM_Diff_2_Flag == 'TRUE')]
  outfile = "integrated_file.Rmd"
  
} else if (choice == "commercial-report_2_2_without_comments") {
  df <- df[Yld_Diff_Less100_flag == T & (RM_Diff_2_Flag == T | RM_Diff_2_Flag == 'TRUE')]
  outfile = "integrated_file.Rmd"
  
} else {
  stop("Invalid choice. Please enter a valid report name")
}

df.d.p <- df[BRAND_GROUP_H == 'Dekalb' & BRAND_GROUP_C == 'Pioneer']

# Assuming the function generate_summary_tables_moisture() is available in the environment
# df.rm.d.p <- generate_summary_tables_moisture(df.d.p, by = "Prod_RM_Group")

st = format(Sys.time(), "%b_%d_%Y")
# outfile_pdf = paste0("NA_2023_Corn_Commercial_Product_Performance_Report_", str_sub(outfile, start = 1, end = -5), "_", st, "_", this_week, ".pdf")
# outfile_pdf = paste0("NA_2023_Corn_Commercial_Product_Performance_Report_", choice, "_", st, "_", this_week, ".pdf")



outfile_pdf = paste0("NA_", current_year, "_Corn_Commercial_Product_Performance_Report_", choice, "_", st, "_", this_week, ".pdf")


# Prepare the environment for rendering the Rmd
env <- new.env()
env$df <- df
env$df.d.p <- df.d.p
env$file_name_previous <- previous_file
env$file_name_previous_previous <- previous_2years_file
env$file_name_previous_4years <- previous_3years_file
env$file_name_previous_5years <- previous_4years_file
env$current_year = current_year


include_comments <- grepl("with_comments", choice)
rmarkdown::render(outfile, output_format = "pdf_document",
                  output_file = paste0("outputfiles_2023/commercial_2023/", outfile_pdf),
                  envir = env, params = list(include_comments = include_comments))


---
title:  __NA Corn Commercial Product Performance Review__
subtitle: <h1>North America Corn</h1>
date: "`r format(Sys.time(), '%B, %d %Y')`"
header-includes: 
- \usepackage{makecell}   

- \usepackage{trimspaces}  
- \usepackage{environ} 
- \usepackage{threeparttablex}
- \usepackage{threeparttable}
- \usepackage{varwidth}
- \usepackage{tabu}
- \usepackage{pdflscape}
- \usepackage{colortbl}
- \usepackage{wrapfig}
- \usepackage{multirow}
- \usepackage{float}
- \usepackage{xcolor}
- \usepackage{titling}
- \usepackage{array}
- \pretitle{\begin{center}\Large\includegraphics[width=4cm]{bayer_logo.png}\\[\bigskipamount]}
- \posttitle{\end{center}}
- \usepackage{fancyhdr}
- \pagestyle{fancy}
- \fancyhf{}
- \rhead{\includegraphics[width = .05\textwidth]{bayer_logo.png}}
- \fancyhead[CO,CE]{\textcolor{red}{Bayer Crop Science Confidential}}
# - "\\renewcommand{\\sfdefault}{phv}"  # phv is Helvetica, which is Arial-like
# - "\\renewcommand{\\familydefault}{\\sfdefault}"

- "\\setlength{\\headheight}{30pt}"
- "\\addtolength{\\topmargin}{-18pt}"
output: pdf_document
always_allow_html: yes
mainfont: Arial
fontsize: 12pt 
toc: false
indent: true 
geometry: margin=0.7in
params:
  include_comments: TRUE
---
\definecolor{table1}{HTML}{D9DFE1}
\definecolor{table2}{HTML}{C5DDEC}
\definecolor{table3}{HTML}{81CFEB}
\definecolor{table4}{HTML}{3E6AE1}
\definecolor{table5}{HTML}{3100F5}
\definecolor{myblue3}{HTML}{DAE5F9}
```{r setup, include=FALSE}
knitr::opts_chunk$set(echo = FALSE)
knitr::opts_chunk$set(message = FALSE)
knitr::opts_chunk$set(warning = FALSE)
knitr::opts_chunk$set(comment = '')
#install.packages("fontspec")
#install.packages("data.table")
#install.packages("bit64")
#install.packages("ggplot2")
#install.packages("xtable")
#install.packages("kableExtra")
#install.packages("readxl")
#install.packages("gridExtra")
#install.packages("dplyr")
#devtools::install_url("https://github.com/wilkelab/cowplot/archive/0.6.3.zip")
#install.packages("ggpubr")
#install.packages("aws.s3")
library(tinytex)
tinytex::install_tinytex(force = TRUE)
tinytex::tlmgr_update()
library(readxl)
library(tidyverse)
library(data.table) 
library(bit64)
library(ggplot2)
library(xtable)
library(gridExtra)
library(kableExtra)
library(ggpubr)
library(grid)
library(aws.s3)
options(scipen=999) 
```

```{r performance-comment-header, echo=FALSE, results='asis'}
if (params$include_comments) {
  cat("\\section{Performance Comments:}\n")
  cat("\\small\n\n")
}
```

\pagebreak
 
\center
 
\section{Commercial Brand Performance vs Pioneer}
 
\vspace{0.5em}
 
\large __North America Corn - `r format(Sys.time(), '%B, %d %Y')`__
 
\small 
 
\begin{flushleft} Below is the most recent Bayer Brand Advantage data for North America Corn based on commercial trials. \end{flushleft}
\begin{flushleft}The report provides a volume weighted measure of how Bayer branded commercial products perform relative to Pioneer
commercial products in all types of commercial trials looking at like vs like, as well as all vs all trait packages (Above Ground, Above
and Below Ground).\end{flushleft}
\begin{flushleft} Analysis Methods:\end{flushleft}
 
  * Data comparisions generated for each test/location
  * All brand vs Pioneer comparisions at each location included, but limited to within +2/-2 days maturity based on the brand product RM
  * Yield advantages are weighted based on the occurance frequency of each comparison (comparisons with more locations add more to the overall advantage)
  * Data was utilized from all locations within the designated region or grouping
  * All commercial trial types with harvest data are included
  * Bars on graphs and rows in tables are only included if more than 10 locations of data is available
  * Yield difference greater or smaller than 100 bu/acre is removed 
 
\vspace{2em}
