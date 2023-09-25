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
- "\\renewcommand{\\sfdefault}{phv}"  # phv is Helvetica, which is Arial-like
- "\\renewcommand{\\familydefault}{\\sfdefault}"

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
\tableofcontents
 
\pagebreak
 
\small 
 
```{r comment = NA}
# note: 2022 comments will be added in the 2020 file
dftable <- s3read_using( FUN = read.csv,
                         bucket = "bay-breeding-np-nadit-635590664227",
                         object = "projects/nabd/commercial_report/comments_2020/corn_cm_report_comments.csv",
                         stringsAsFactors = FALSE
)
 
dftable<-dftable[!apply(is.na(dftable[,2:14]) | dftable[,2:14] == "", 1, all),]
dftable <- dftable %>% filter(dftable$date == max(dftable$date))
dftable <- dftable %>% filter(dftable$timestamp == max(dftable$timestamp))
# write.csv(dftable,"corn_comments.csv",row.names = FALSE)
```

```{r comments-section1, eval=params$include_comments}
text <- cat((strwrap(str_split(dftable[1, 2], "\n")[[1]], 90)),sep = "\n")
```


```{r performance-comment-header, echo=FALSE, results='asis'}
if (params$include_comments) {
  cat("\\section{Performance Comments:}\n")
  cat("\\small\n\n")
}
```
 

```{r comments-section2, eval=params$include_comments}
text <- cat((strwrap(str_split(dftable[1, 3], "\n")[[1]], 90)),sep = "\n")
```


```{r comments-section3, eval=params$include_comments, results='asis'}

if (params$include_comments) {
  cat("#### 115 -\n")
}


text <- cat("\\texttt{", strwrap(str_split(dftable[1, 4], "\n")[[1]], 90), "}", sep = "\n")

```


```{r comments-section4, eval=params$include_comments, results='asis'}
if (params$include_comments) {
  cat("#### 110-\n")
}
text <- cat("\\texttt{", strwrap(str_split(dftable[1, 5], "\n")[[1]], 90), "}", sep = "\n")
```


```{r comments-section5, eval=params$include_comments, results='asis'}
if (params$include_comments) {
  cat("#### 105 -\n")
}
text <- cat("\\texttt{", strwrap(str_split(dftable[1, 6], "\n")[[1]], 90), "}", sep = "\n")
```



```{r comments-section6, eval=params$include_comments, results='asis'}
if (params$include_comments) {
  cat("#### 100 -\n")
}
text <- cat("\\texttt{", strwrap(str_split(dftable[1, 7], "\n")[[1]], 90), "}", sep = "\n")
```


```{r comments-section7, eval=params$include_comments, results='asis'}
if (params$include_comments) {
  cat("#### 95 -\n")
}
text <- cat("\\texttt{", strwrap(str_split(dftable[1, 8], "\n")[[1]], 90), "}", sep = "\n")
```


```{r comments-section8, eval=params$include_comments, results='asis'}
if (params$include_comments) {
  cat("#### 90 -\n")
}
text <- cat("\\texttt{", strwrap(str_split(dftable[1, 9], "\n")[[1]], 90), "}", sep = "\n")
```


```{r comments-section9, eval=params$include_comments, results='asis'}
if (params$include_comments) {
  cat("#### 85 -\n")
}
text <- cat("\\texttt{", strwrap(str_split(dftable[1, 10], "\n")[[1]], 90), "}", sep = "\n")
```


```{r comments-section10, eval=params$include_comments, results='asis'}
if (params$include_comments) {
  cat("#### 80 -\n")
}
text <- cat("\\texttt{", strwrap(str_split(dftable[1, 11], "\n")[[1]], 90), "}", sep = "\n")
```
 

 
```{r comments-section11, eval=params$include_comments, results='asis'}
if (params$include_comments) {
  cat("#### Genetic Advantage: -\n")
}
text <- cat("\\texttt{", strwrap(str_split(dftable[1, 12], "\n")[[1]], 90), "}", sep = "\n")

```