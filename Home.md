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
  - "\\setlength{\\headheight}{30pt}"
  - "\\addtolength{\\topmargin}{-18pt}"
tinytex:
  silent: yes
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
  include_comments: TRUE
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
  warn = -1,       # Suppress warnings globally
  scipen=999       # Avoid scientific notation
)

# Suppress package startup messages
suppressPackageStartupMessages({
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
})
