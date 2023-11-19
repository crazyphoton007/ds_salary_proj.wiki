---
title: "2023 Short Corn Breeding P3-P4 Pipeline Performance Summary"
author: "NA Breeding Data and Insights"
date: "`r format(Sys.time(), '%B, %d %Y')`"
header-includes:
- \usepackage{multirow}
- \usepackage{booktabs}
- \usepackage{longtable}
- \usepackage{xcolor}
- \usepackage{titling}
- \usepackage{array}
- \pretitle{\begin{center}\LARGE\includegraphics[width=4cm]{bayer_logo.png}\\[\bigskipamount]}
- \posttitle{\end{center}}
- \usepackage{fancyhdr}
- \pagestyle{fancy}
- \fancyhf{}
- \rhead{\includegraphics[width = .05\textwidth]{bayer_logo.png}}
- \fancyhead[CO,CE]{\textcolor{red}{Bayer Crop Science Confidential}}
output:
  pdf_document:
    toc: true
    toc_depth: 5
always_allow_html: yes
mainfont: Arial
fontsize: 10pt 
geometry: margin=0.7in

params:
  country: "`r params$data_input`"
---
 
 
```{r setup, include=FALSE}
knitr::opts_chunk$set(echo = FALSE)
knitr::opts_chunk$set(message = FALSE)
knitr::opts_chunk$set(warning = FALSE)
knitr::opts_chunk$set(comment = NA)
```
 
```{r load_package}

library(data.table)
library(aws.s3)
library(tidyverse)
library(ggplot2)
library(scales)
library(knitr)
library(kableExtra)
```