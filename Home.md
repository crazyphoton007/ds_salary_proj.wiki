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
# - \usepackage{float}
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
output: pdf_document
always_allow_html: yes
mainfont: Arial
fontsize: 12pt 
toc: false
indent: true 
geometry: margin=0.7in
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
 
```{r comment = NA}
text <- cat((strwrap(str_split(dftable[1, 2], "\n")[[1]], 90)),sep = "\n")
```
 
\section{Performance Comments:} 
\small 
 
#### 120+ -
```{r comment = NA}
text <- cat((strwrap(str_split(dftable[1, 3], "\n")[[1]], 90)),sep = "\n")
```
#### 115 -
```{r comment = NA}
text <- cat((strwrap(str_split(dftable[1, 4], "\n")[[1]], 90)),sep = "\n")
```
#### 110 -
```{r comment = NA}
text <- cat((strwrap(str_split(dftable[1, 5], "\n")[[1]], 90)),sep = "\n")
```
#### 105 -
```{r comment = NA}
text <- cat((strwrap(str_split(dftable[1, 6], "\n")[[1]], 90)),sep = "\n")
```
#### 100 -
```{r comment = NA}
text <- cat((strwrap(str_split(dftable[1, 7], "\n")[[1]], 90)),sep = "\n")
```
#### 95 -
```{r comment = NA}
text <- cat((strwrap(str_split(dftable[1, 8], "\n")[[1]], 90)),sep = "\n")
```
#### 90 -
```{r comment = NA}
text <- cat((strwrap(str_split(dftable[1, 9], "\n")[[1]], 90)),sep = "\n")
```
#### 85 -
```{r comment = NA}
text <- cat((strwrap(str_split(dftable[1, 10], "\n")[[1]], 90)),sep = "\n")
```
#### 80 -
```{r comment = NA}
text <- cat((strwrap(str_split(dftable[1, 11], "\n")[[1]], 90)),sep = "\n")
```
 
#### Genetic Advantage:
 
```{r comment = NA}
text <- cat((strwrap(str_split(dftable[1, 12], "\n")[[1]], 90)),sep = "\n")
```
  
#### Key Corn Competitor Comments:
 
```{r comment = NA}
text <- cat((strwrap(str_split(dftable[1, 13], "\n")[[1]], 90)),sep = "\n")
```
  
#### Products/Technology:
 
#### Disease Class
 
```{r comment = NA}
text <- cat((strwrap(str_split(dftable[1, 14], "\n")[[1]], 90)),sep = "\n")
```
 
#### Trecepta
 
```{r comment = NA}
text <- cat((strwrap(str_split(dftable[1, 15], "\n")[[1]], 90)),sep = "\n")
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
 
```{r fig.height=5,fig.width=5,fig.align="center"}
bar_color_legend=function(){
  legend.loc=data.frame('Location_Range'=c('11-25','26-50','51-100','101 and up'), `Color`=c("","","",""))
  
  colnames.style = colnames_style( linewidth = 4,size = 14, fill = NA, linecolor = "grey80" )
  tbody.style = tbody_style(size = 18, fill = NA, linewidth = 3, linecolor = 'grey80')
  fillcolor=c("#C5DDEC","#81CFEB","#3E6AE1","#3100F5")
  
  p.legend=ggtexttable(
    legend.loc, 
    rows = NULL, 
    theme=ttheme(
      colnames.style = colnames.style,
      tbody.style = tbody.style,
      padding = unit(c(1,1.4), "line")
    ))
  for( i in 2:5){
    p.legend = table_cell_bg(p.legend, column =2, row = i, fill = fillcolor[i-1], color="grey80")
  }
  top=tableGrob("Bar Color Legend", 
                theme = ttheme_minimal(
                  base_size = 16,
                  padding = unit(c(1,1,1,1), "lines"),
                  plot.margin= unit(c(1, 1, -1, 1), "lines"),
                  core = list(fg_params=list(font=2))
                ))
grid.arrange(top=top,p.legend,nrow=2)
}
bar_color_legend()
```