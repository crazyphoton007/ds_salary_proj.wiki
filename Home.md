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
  report_setting: "`r params$report_setting`"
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
\tableofcontents
 
\pagebreak
 
\small 
 



```{r}
df<- data.table(s3read_using(FUN = read.csv,
              bucket = "bay-breeding-np-nadit-635590664227",
              object = "projects/nabd/commercial_report/NA_Corn_P4_CM_ByField_H2H_Daily_2023.csv"))
 
df <- df[(RM_Diff_2_Flag == T | RM_Diff_2_Flag == 'TRUE')]
 
df[, HEAD_Trait := ifelse(CM_Trait_H %in% c('VT', "VT2", "TRE"), 'Above',
                                       ifelse(CM_Trait_H %in% c('SS', "Qrome"), 'Above&Below',''))]
df[, Win_Lose := ifelse(Yield_Diff > 0, 1, 0)]
# df <- df[Product_Stage_H != 'PS4']
#df$Product_Stage_H[df$Product_Stage_H == "ND"] <- "NewDeploy"
#df$Product_Stage_H[df$Product_Stage_H == "PR"] <- "Product"
setnames(df, c("Loc_Field","HEAD_Trait"), c("loc","Trait_Package"))
df1 <- df[, HEAD_Trait := factor(Trait_Package, ordered = T, levels = c("Above", "Above&Below"))]
df1[, c('adv','win_rate', 'data_points') := 
         list(mean(Yield_Diff, na.rm = TRUE), 
              sum(Win_Lose)/length(Win_Lose)*100,
              length(Yield_Diff)),
       by = c('HEAD_Trait','Product_Stage_H')]
df1 <- unique(df1[, list(Trait_Package, Product_Stage_H, adv,win_rate, data_points)])
```