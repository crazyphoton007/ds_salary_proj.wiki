---
title:  "Bayer Breeding Performance - North America Corn"
subtitle: <h1>North America Corn</h1>
author: "NA Breeding Data and Insights"
date: "`r format(Sys.time(), '%B, %d %Y')`"
header-includes:
  - \usepackage{longtable}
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
  - \usepackage{fancyhdr}
  - \pagestyle{fancy}
  - \rhead{\includegraphics[width = .05\textwidth]{bayer_logo.png}}
  - \fancyhead[CO,CE]{\textcolor{red}{Bayer Crop Science Confidential}}
  - \pretitle{\begin{center}\LARGE\includegraphics[width=4cm]{bayer_logo.png}\\[\bigskipamount]}
  - \posttitle{\end{center}}
output: 
  pdf_document:
    keep_tex: false
always_allow_html: yes
mainfont: Arial
fontsize: 12pt 
toc: false
indent: true 
geometry: margin=0.7in
params:
  report_setting: "`r params$report_setting`"
---

\definecolor{table1}{HTML}{D9DFE1}
\definecolor{table2}{HTML}{C5DDEC}
\definecolor{table3}{HTML}{81CFEB}
\definecolor{table4}{HTML}{3E6AE1}
\definecolor{table5}{HTML}{3100F5}
\definecolor{myblue3}{HTML}{DAE5F9}

```{r setup, include=FALSE}
# Global chunk options
knitr::opts_chunk$set(
  echo = FALSE, 
  message = FALSE, 
  warning = FALSE, 
  comment = ''
)

# Global R options
options(
  scipen=999,  # Avoid scientific notation
  warn = -1    # Suppress warnings globally
)

# Library loading (only load the libraries you'll use)
suppressPackageStartupMessages({
  library(tinytex)
  library(tidyverse)
  library(readxl)
  library(data.table) 
  library(bit64)
  library(ggplot2)
  library(xtable)
  library(gridExtra)
  library(kableExtra)
  library(ggpubr)
  library(grid)
  library(aws.s3)
  library(devtools) # Needed for install_github
})

# Install and update tinytex
tinytex::install_tinytex(force = TRUE)
tinytex::tlmgr_update()
