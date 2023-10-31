---
title: "`r ifelse(params$country == 'usa', 'US Soybean Breeding Performance Review', 'Canada Soybean Breeding Performance Review')`"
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
- \pretitle{\begin{center}\LARGE\includegraphics[width=4cm]{bayer_logo.png}\\[\bigskipamount]}
- \posttitle{\end{center}}
- \usepackage{fancyhdr}
- \pagestyle{fancy}
- \rhead{\includegraphics[width = .05\textwidth]{bayer_logo.png}}
- \fancyhead[CO,CE]{\textcolor{red}{Bayer Crop Science Confidential}}
output:
  pdf_document
always_allow_html: yes
mainfont: Arial
fontsize: 10pt 
toc: false
indent: true 
geometry: margin=0.7in
params:
  include_comments: TRUE
  country: "`r params$country`"
  country_name: "`r params$country_name`"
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
knitr::opts_chunk$set(comment = "")

library(devtools)
# install.packages('tinytex')
library(tinytex)
tinytex::install_tinytex()
tinytex::tlmgr_update()
library(readxl)
library(tidyverse)
library(data.table) 
library(bit64)
library(ggplot2)
library(xtable)
library(gridExtra)
library(kableExtra)
library(magrittr)
library(ggpubr)
#library(rowr)
library(grid)
library(aws.s3)
options(scipen=999) 
```