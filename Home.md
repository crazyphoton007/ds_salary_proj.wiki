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

text_to_print <- gsub("\\{", "\\\\{", str_split(dftable[1, 4], "\n")[[1]])
text_to_print <- gsub("\\}", "\\\\}", text_to_print)
cat("\\begin{verbatim}\n")
cat(strwrap(text_to_print, 90), sep = "\n")
cat("\\end{verbatim}\n")
```


```{r comments-section4, eval=params$include_comments, results='asis'}
if (params$include_comments) {
  cat("#### 110 -\n")
}

text_to_print <- gsub("\\{", "\\\\{", str_split(dftable[1, 5], "\n")[[1]])
text_to_print <- gsub("\\}", "\\\\}", text_to_print)
cat("\\begin{verbatim}\n")
cat(strwrap(text_to_print, 90), sep = "\n")
cat("\\end{verbatim}\n")
```


```{r comments-section5, eval=params$include_comments, results='asis'}
if (params$include_comments) {
  cat("#### 105 -\n")
}

text_to_print <- gsub("\\{", "\\\\{", str_split(dftable[1, 6], "\n")[[1]])
text_to_print <- gsub("\\}", "\\\\}", text_to_print)
cat("\\begin{verbatim}\n")
cat(strwrap(text_to_print, 90), sep = "\n")
cat("\\end{verbatim}\n")
```



```{r comments-section6, eval=params$include_comments, results='asis'}
if (params$include_comments) {
  cat("#### 100 -\n")
}

text_to_print <- gsub("\\{", "\\\\{", str_split(dftable[1, 7], "\n")[[1]])
text_to_print <- gsub("\\}", "\\\\}", text_to_print)
cat("\\begin{verbatim}\n")
cat(strwrap(text_to_print, 90), sep = "\n")
cat("\\end{verbatim}\n")
```


```{r comments-section7, eval=params$include_comments, results='asis'}
if (params$include_comments) {
  cat("#### 95 -\n")
}

text_to_print <- gsub("\\{", "\\\\{", str_split(dftable[1, 8], "\n")[[1]])
text_to_print <- gsub("\\}", "\\\\}", text_to_print)
cat("\\begin{verbatim}\n")
cat(strwrap(text_to_print, 90), sep = "\n")
cat("\\end{verbatim}\n")
```


```{r comments-section8, eval=params$include_comments, results='asis'}
if (params$include_comments) {
  cat("#### 90 -\n")
}

text_to_print <- gsub("\\{", "\\\\{", str_split(dftable[1, 9], "\n")[[1]])
text_to_print <- gsub("\\}", "\\\\}", text_to_print)
cat("\\begin{verbatim}\n")
cat(strwrap(text_to_print, 90), sep = "\n")
cat("\\end{verbatim}\n")
```


```{r comments-section9, eval=params$include_comments, results='asis'}
if (params$include_comments) {
  cat("#### 85 -\n")
}

text_to_print <- gsub("\\{", "\\\\{", str_split(dftable[1, 10], "\n")[[1]])
text_to_print <- gsub("\\}", "\\\\}", text_to_print)
cat("\\begin{verbatim}\n")
cat(strwrap(text_to_print, 90), sep = "\n")
cat("\\end{verbatim}\n")
```



```{r comments-section10, eval=params$include_comments, results='asis'}

if (params$include_comments) {
  cat("#### 80 -\n")
}

text_to_print <- gsub("\\{", "\\\\{", str_split(dftable[1, 11], "\n")[[1]])
text_to_print <- gsub("\\}", "\\\\}", text_to_print)
cat("\\begin{verbatim}\n")
cat(strwrap(text_to_print, 90), sep = "\n")
cat("\\end{verbatim}\n")

```

 
```{r comments-section11, eval=params$include_comments, results='asis'}
if (params$include_comments) {
  cat("#### Genetic Advantage: -\n")
}

text_to_print <- gsub("\\{", "\\\\{", str_split(dftable[1, 12], "\n")[[1]])
text_to_print <- gsub("\\}", "\\\\}", text_to_print)
cat("\\begin{verbatim}\n")
cat(strwrap(text_to_print, 90), sep = "\n")
cat("\\end{verbatim}\n")

```

 
```{r comments-section12, eval=params$include_comments, results='asis'}
if (params$include_comments) {
  cat("#### Genetic Advantage: -\n")
}
# Replace curly braces and print
text_to_print <- gsub("\\{", "\\\\{", str_split(dftable[1, 13], "\n")[[1]])
text_to_print <- gsub("\\}", "\\\\}", text_to_print)
cat("\\begin{verbatim}\n")
cat(strwrap(text_to_print, 90), sep = "\n")
cat("\\end{verbatim}\n")
```
  

```{r comments-section13, eval=params$include_comments, results='asis'}
if (params$include_comments) {
  cat("#### Products/Technology: -\n")
}
```
 
 
```{r comments-section14, eval=params$include_comments, results='asis'}
if (params$include_comments) {
  cat("#### Disease Class -\n")
}
text <- cat("\\texttt{", strwrap(str_split(dftable[1, 14], "\n")[[1]], 90), "}", sep = "\n")
```
 
 
```{r comments-section15, eval=params$include_comments, results='asis'}
if (params$include_comments) {
  cat("#### Trecepta -\n")
}
text <- cat("\\texttt{", strwrap(str_split(dftable[1, 15], "\n")[[1]], 90), "}", sep = "\n")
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
  * All brand vs Pioneer comparisions at each location included, but limited to within `r params$report_setting` days maturity based on the brand product RM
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
 
```{r create summary tables from raw data}
# create summary tables which can be consumed by plot and table function
generate_summary_tables <- function(.df, by) {
  
  
  .df[,c('yld_adv_sls','win_rate_sls','data_points','comparisons_won','num_of_locations','check_yield') := 
         list(mean(Yield_Diff, na.rm = TRUE), 
              sum(Win_Lose)/length(Win_Lose)*100,
              length(Yield_Diff),sum(Win_Lose),length(unique(BR_FIELD_NAME)),mean(YIELD_H)),
          by = by]
  .df <- .df[!is.na(.df[[by]]), ]
  sel_cols <- c(by, c('yld_adv_sls','win_rate_sls','data_points','comparisons_won','num_of_locations','check_yield'))
  .df.rm <- unique(.df[, ..sel_cols])
  .df.rm[[by]] <- as.factor(.df.rm[[by]])
  .df.rm$yld_adv_sls <- round(.df.rm$yld_adv_sls,1) 
  .df.rm$win_rate_sls <- round(.df.rm$win_rate_sls,1)
  .df.rm$check_yield <- round(.df.rm$check_yield,1)
  .df.rm <- .df.rm[num_of_locations > 10] %>% mutate(comp_grp = cut(num_of_locations,breaks=c(11,26,51,100,999999999),include.lowest = T, labels = c(1,2,3,4)))
} 
 
 
 
generate_summary_tables_moisture <- function(.df, by) {
  
 
 
  .df[,c('yld_adv_sls','win_rate_sls','data_points','moisture_adv_sls','num_of_locations','check_yield') :=
         list(mean(Yield_Diff, na.rm = TRUE),
              sum(Win_Lose)/length(Win_Lose)*100,
              length(Yield_Diff),mean(MST_Diff, na.rm = TRUE),length(unique(BR_FIELD_NAME)),mean(YIELD_H)),
          by = by]
 
  .df <- .df[!is.na(.df[[by]]), ]
  sel_cols <- c(by, c('yld_adv_sls','win_rate_sls','data_points','moisture_adv_sls','num_of_locations','check_yield'))
  .df.rm <- unique(.df[, ..sel_cols])
  .df.rm[[by]] <- as.factor(.df.rm[[by]])
  .df.rm$yld_adv_sls <- round(.df.rm$yld_adv_sls,1)
  .df.rm$win_rate_sls <- round(.df.rm$win_rate_sls,1)
  .df.rm$moisture_adv_sls <- round(.df.rm$moisture_adv_sls,1)
  .df.rm$check_yield <- round(.df.rm$check_yield,1)
  .df.rm <- .df.rm[num_of_locations > 10] %>% mutate(comp_grp = cut(num_of_locations,breaks=c(11,26,51,100,999999999),include.lowest = T, labels = c(1,2,3,4)))
}
 
 
 
 
generate_year_summary_tables <- function(dataframe) {
  dataframe_yr01 <- dataframe[PROJECTED_AGE_H %in% c(0, 1)]
  dataframe_yr01[,c('yld_delta','win_rate_sls','data_points','comparisons_won','num_of_locations','check_yield') := 
         list(mean(Yield_Diff, na.rm = TRUE), 
              sum(Win_Lose)/length(Win_Lose)*100,
              length(Yield_Diff),sum(Win_Lose),length(unique(BR_FIELD_NAME)),mean(YIELD_H)),
         by =c('Prod_RM_Group','PROJECTED_AGE_H')]
  dataframe_yr01 <- unique(dataframe_yr01[, list(Prod_RM_Group,PROJECTED_AGE_H,yld_delta,win_rate_sls, data_points,comparisons_won, num_of_locations, check_yield)])
  dataframe_yr01$Prod_RM_Group <- as.factor(dataframe_yr01$Prod_RM_Group)
  dataframe_yr01$yld_delta <- round(dataframe_yr01$yld_delta,1) 
  dataframe_yr01$win_rate_sls <- round(dataframe_yr01$win_rate_sls,1)
  dataframe_yr01$check_yield <- round(dataframe_yr01$check_yield,1)
  dataframe_yr01 <- dataframe_yr01[num_of_locations >10] %>% mutate(comp_grp = cut(num_of_locations,breaks=c(11,26,51,100,999999999),include.lowest = T, labels = c(1,2,3,4)))
}
 
generate_year_summary_tables_moisture <- function(dataframe) {
  dataframe_yr01 <- dataframe[PROJECTED_AGE_H %in% c(0, 1)]
  dataframe_yr01[,c('yld_delta','win_rate_sls','data_points','moisture_adv_sls','num_of_locations','check_yield') := 
         list(mean(Yield_Diff, na.rm = TRUE), 
              sum(Win_Lose)/length(Win_Lose)*100,
              length(Yield_Diff),mean(MST_Diff, na.rm = TRUE),length(unique(BR_FIELD_NAME)),mean(YIELD_H)),
         by =c('Prod_RM_Group','PROJECTED_AGE_H')]
  dataframe_yr01 <- unique(dataframe_yr01[, list(Prod_RM_Group,PROJECTED_AGE_H,yld_delta,win_rate_sls, data_points,moisture_adv_sls, num_of_locations, check_yield)])
  dataframe_yr01$Prod_RM_Group <- as.factor(dataframe_yr01$Prod_RM_Group)
  dataframe_yr01$yld_delta <- round(dataframe_yr01$yld_delta,1) 
  dataframe_yr01$win_rate_sls <- round(dataframe_yr01$win_rate_sls,1)
  dataframe_yr01$moisture_adv_sls <- round(dataframe_yr01$moisture_adv_sls,1)
  dataframe_yr01$check_yield <- round(dataframe_yr01$check_yield,1)
  
  dataframe_yr01 <- dataframe_yr01[num_of_locations >10] %>% mutate(comp_grp = cut(num_of_locations,breaks=c(11,26,51,100,999999999),include.lowest = T, labels = c(1,2,3,4)))
}
 
 
```
 
```{r}
#parameter controlling report axis range and label shift
y_axis_min <- -5
y_axis_max <- 20
#y_label_shift <- 0.6
y_label_shift <- 1
```
 
 
```{r plots by sales region and product RM and Age and year 01 and product}
breeding_rm_ps_plot <- function(dataframe, ymin = y_axis_min, ymax = y_axis_max, shift = y_label_shift) {
  gnad_ab_plot <- ggplot(dataframe, aes(y=adv, x=Prod_RM_Group, fill=Product_Stage_H))+ 
      geom_bar(stat="identity",position = position_dodge(preserve = "single"),width = 0.5, color = "gray") + coord_cartesian(ylim = c(ymin, ymax))+ 
      geom_text(aes(x = Prod_RM_Group, y =  if_else(adv>0,adv+y_label_shift,adv-y_label_shift),label=round(adv,1)),  
      #if_else(adv>0,adv+((max(adv)-min(adv))/50),((max(adv)-min(adv))/50)),label = round(adv, 1)),
     # position = position_dodge(width = 0.5), size =2, color = "black",hjust=0.3)+
    position = position_dodge(width = 0.5), size =4, color = "black",hjust=0.3)+
      scale_fill_manual(name="", 
                    labels=c("PR"="Product","ND"="New Deploy"),
                    values=c("PR" = "#009900","ND"= "#99FF66"))+
      ylab("YLD Delta")+
      geom_hline(yintercept=0,size=0.2)+
      theme_bw()+
    #  scale_y_continuous(minor_breaks = seq(0,3, 0.25), breaks = seq(0, 3, 0.5))+
      theme(strip.text= element_text(size = 4, face="bold",color= "blue3",hjust =0),
            legend.title = element_text(size = 10),
            legend.text = element_text(size = 10),
          #  legend.background = element_rect(linetype = "solid",color="black"),
            legend.key.size = unit(1, 'lines'),
            legend.position = ("bottom"),
            axis.title.x=element_blank(), 
            axis.text.x=element_text(angle = 0 , size = 10,face = "bold"),
            plot.title = element_text(size=18, face="bold", color= "black" , hjust = 0.5),
            plot.margin=unit(c(1,1,1,1), "cm"),
            panel.margin=unit(c(.5,.5,.5,.5), "cm"),
            plot.background = element_rect(colour = "black",size =0.5),
            axis.text.y=element_text(size=10, face = "bold"),
            axis.title.y=element_text(size=10,face = "bold"),
            panel.grid.major.x = element_blank(),
            axis.text = element_text(size=23, face = "bold"),
            panel.grid = element_line(colour ="gray",linetype = 2,size = 0.05))
}
# three years plot title

y.overall = ggtitle(paste(current_year - 4, "-", current_year, "Average Yield Advantage \n by Product RM Group"))
y.previous = ggtitle(paste(current_year - 1, "Yield Advantage \n by Product RM Group"))
y = ggtitle(paste(current_year, "Yield Advantage \n by Product RM Group"))
 
df_SR_name <- data.frame("REGION_NAME" = c("South & East Coast","Central Plains","Eastern Corn Belt","Illinois","Midwest","MN/WI","Northern Plains","West"), 
                        "SR_Name" = c("S&E_Coast","C_Plain","E_Belt","IL","Midwest","MN/WI","N_Plain","West"))


# plot for sales region
SReg_plot = function(dataframe, ymin = y_axis_min, ymax = y_axis_max, shift = y_label_shift){
dataframe <- merge(df_SR_name,dataframe, by = "REGION_NAME")
dataframe <- subset(dataframe,select = -c(REGION_NAME))
p1<-  ggplot(dataframe, aes(y=yld_adv_sls, x=SR_Name, fill=comp_grp,label = round(yld_adv_sls, 1)))+
      geom_bar( stat="identity", position = "dodge",width = 0.9, color = "black") +   
      coord_cartesian(ylim = c(ymin, ymax)) + 
      geom_text(aes(x = SR_Name, y = if_else(yld_adv_sls>0,yld_adv_sls+shift, yld_adv_sls-shift)),
      #if_else(yld_adv_sls>0,yld_adv_sls+((max(yld_adv_sls)-min(yld_adv_sls))/20),
                                                 #((max(yld_adv_sls)-min(yld_adv_sls))/20))), 
      position = position_dodge(width = 1), size = 7, color = "black")+
      scale_fill_manual(name="Comparision Group", 
      labels=c("1"="11-25","2"="26-50","3"="51-100","4"="101 and up"),
      values=c("1"= "#C5DDEC", "2"="#81CFEB",      
                        "3"="#3E6AE1","4"= "#3100F5"))+
      ylab("Yield Advantage(bu/acre)")+
      geom_hline(yintercept=0) +
      ggtitle("Yield Advantage by Sales Region")+
      theme_bw()+
    # scale_y_continuous(minor_breaks = seq(0,3, 0.25), breaks = seq(0, 3, 0.5))+
      theme(strip.text.x = element_text(size = 5, face="bold",color= "blue3"),
            legend.position = ("none"),
            axis.title.x=element_blank(), 
            axis.text.x=element_text(angle = 60 , size = 20,face = "bold",vjust = 0.5),
            plot.title = element_text(size=30, face="bold", color= "royalblue3" , hjust = 0.5),
            plot.margin=unit(c(1,1,1,1), "cm"),
            panel.margin=unit(c(.5,.5,.5,.5), "cm"),
            plot.background = element_rect(colour = "black",size =1),
            axis.text.y=element_text(size=20, face = "bold"),
            axis.title.y=element_text(size=25),
            panel.grid.major.x = element_blank(),
            panel.grid = element_line(colour ="gray",linetype = 2,size = 0.1))
return(p1)
}
 
# plot by product rm group in one year
RM_plot = function(dataframe, ymin = y_axis_min, ymax = y_axis_max, shift = y_label_shift){
p1<-  ggplot(dataframe , aes(y=yld_adv_sls, x=Prod_RM_Group, fill=comp_grp,label = round(yld_adv_sls, 1)))+
      geom_bar( stat="identity", position = "dodge",width = 0.9, color = "black") +  
      coord_cartesian(ylim = c(ymin,ymax)) + 
      geom_text(aes(x = Prod_RM_Group, y = if_else(yld_adv_sls>0,yld_adv_sls+shift, yld_adv_sls-shift)),
      #if_else(yld_adv_sls>0,yld_adv_sls+((max(yld_adv_sls)-min(yld_adv_sls))/12),
                                                 #((max(yld_adv_sls)-min(yld_adv_sls))/12))), 
      position = position_dodge(width = 1), size = 7, color = "black")+
      scale_fill_manual(name="Comparision Group", 
      labels=c("1"="11-25","2"="26-50","3"="51-100","4"="101 and up"),
      values=c("1"= "#C5DDEC", "2"="#81CFEB",      
                        "3"="#3E6AE1","4"= "#3100F5"))+
      ylab("Yield Advantage(bu/acre)")+
      geom_hline(yintercept=0) +
      ggtitle("Yield Advantage by Product RM Group")+
      theme_bw()+
    # scale_y_continuous(minor_breaks = seq(0,3, 0.25), breaks = seq(0, 3, 0.5))+
      theme(strip.text.x = element_text(size = 4, face="bold",color= "blue3"),
            legend.position = ("none"),
            axis.title.x=element_blank(), 
            axis.text.x=element_text(angle = 0 , size = 20,face = "bold",vjust = 0.5),
            plot.title = element_text(size=30, face="bold", color= "royalblue3" , hjust = 0.5),
            plot.margin=unit(c(1,1,1,1), "cm"),
            panel.margin=unit(c(.5,.5,.5,.5), "cm"),
            plot.background = element_rect(colour = "black",size =1),
            axis.text.y=element_text(size=20, face = "bold"),
            axis.title.y=element_text(size=25),
            panel.grid.major.x = element_blank(),
            panel.grid = element_line(colour ="gray",linetype = 2,size = 0.1))
return(p1)
}
 
 
# plot by product age 
Age_plot = function(dataframe, ymin = y_axis_min, ymax = y_axis_max, shift = y_label_shift){
  # <- dataframe[PROJECTED_AGE_H != "NA",]
  #dataframe<-dataframe[dataframe$PROJECTED_AGE_H %in% c("1","2","3","4","5","6","7+")]
p1<-  ggplot(dataframe , aes(y=yld_adv_sls, x=PROJECTED_AGE_H, fill=comp_grp,label = round(yld_adv_sls, 1)))+ 
      geom_bar( stat="identity", position = "dodge",width = 0.9, color = "black") + coord_cartesian(ylim = c(ymin, ymax)) +
      geom_text(aes(x = PROJECTED_AGE_H, y = if_else(yld_adv_sls>0,yld_adv_sls+shift, yld_adv_sls-shift)), 
      #if_else(yld_adv_sls>0,yld_adv_sls+((max(yld_adv_sls)-min(yld_adv_sls))/20),
                                                 #((max(yld_adv_sls)-min(yld_adv_sls))/20))), 
      position = position_dodge(width = 1), size = 7, color = "black")+
      scale_fill_manual(name="Comparision Group", 
      labels=c("1"="11-25","2"="26-50","3"="51-100","4"="101 and up"),
      values=c("1"= "#C5DDEC", "2"="#81CFEB",      
                        "3"="#3E6AE1","4"= "#3100F5"))+
      ylab("Yield Advantage(bu/acre)")+
      geom_hline(yintercept=0) +
      ggtitle("Yield Advantage by Product Age")+
      theme_bw()+
    # scale_y_continuous(minor_breaks = seq(0,3, 0.25), breaks = seq(0, 3, 0.5))+
      theme(strip.text.x = element_text(size = 5, face="bold",color= "blue3"),
            legend.position = ("none"),
            axis.title.x=element_blank(), 
            axis.text.x=element_text(angle = 0 , size = 20,face = "bold",vjust = 0.5),
            plot.title = element_text(size=30, face="bold", color= "royalblue3" , hjust = 0.5),
            plot.margin=unit(c(1,1,1,1), "cm"),
            panel.margin=unit(c(.5,.5,.5,.5), "cm"),
            plot.background = element_rect(colour = "black",size =1),
            axis.text.y=element_text(size=20, face = "bold"),
            axis.title.y=element_text(size=25),
            panel.grid.major.x = element_blank(),
            panel.grid = element_line(colour ="gray",linetype = 2,size = 0.1))
return(p1)
}
 
# plot by product rm and product age
yr01_plot = function(dataframe, ymin = y_axis_min, ymax = y_axis_max, shift = y_label_shift){
  if(nrow(dataframe) >= 1) {
    dataframe <- dataframe %>% 
    select(yld_delta, Prod_RM_Group, PROJECTED_AGE_H) %>% 
    pivot_wider(names_from = PROJECTED_AGE_H, values_from = yld_delta)
    if (!"0" %in% colnames(dataframe)) {
      dataframe$`0` <- NA
    } else if (!"1" %in% colnames(dataframe)) {
      dataframe$`1` <- NA
    }
    dataframe <- dataframe %>% 
    pivot_longer(names_to = "PROJECTED_AGE_H", cols = c("0", "1"), values_to = "yld_delta")
    
  }
  
  p <- ggplot(dataframe,aes(y=yld_delta, x=Prod_RM_Group, fill=PROJECTED_AGE_H,label = round(yld_delta, 1)))+
        geom_bar( stat="identity", position = position_dodge(preserve = "single"),width = 0.9, color = "gray") +  coord_cartesian(ylim = c(ymin, ymax)) +  
        geom_text(aes(x = Prod_RM_Group, y = if_else(yld_delta>0,yld_delta+shift, yld_delta-shift)), 
          #if_else(yld_delta>0,yld_delta+((max(yld_delta)-min(yld_delta))/20),
                                                  #((max(yld_delta)-min(yld_delta))/20))), 
        position = position_dodge(width = 1), size = 7, color = "black")+
        scale_fill_manual(name = "",
                      labels=c("0"="Year0","1"="Year1"),
                      values=c("0" = "#149A40","1"= "#33FA76"))+
        ylab("Yield Advantage (bu/acre)")+
        ggtitle("Yield Advantage for Yr 0 & 1 Products")+
        geom_hline(yintercept=0) +
        theme_bw()+
        theme(strip.text.x = element_text(size = 5, face="bold",color= "blue3"),
              legend.title = element_text(size = 20),
              legend.text = element_text(size = 20),
            #  legend.background = element_rect(linetype = "solid",color="black"),
              legend.key.size = unit(1, 'lines'),
              legend.position = ("bottom"),
              axis.title.x=element_blank(), 
              axis.text.x=element_text(angle = 0 , size = 20,face = "bold"),
              plot.title = element_text(size=30, face="bold", color= "#149A40" , hjust = 0.5),
              plot.margin=unit(c(1,1,1,1), "cm"),
              panel.margin=unit(c(.5,.5,.5,.5), "cm"),
              plot.background = element_rect(colour = "black",size =1),
              axis.text.y=element_text(size=20, face = "bold"),
              axis.title.y=element_text(size=25),
              panel.grid.major.x = element_blank(),
              panel.grid = element_line(colour ="gray",linetype = 2,size = 0.1))
  return(p)
}
 
# plot by product
Prod_plot = function(dataframe, ymin = y_axis_min, ymax = y_axis_max, shift = y_label_shift){
p1<-  ggplot(dataframe , aes(y=yld_adv_sls, x=PRODUCT_NAME_Alias_H, fill=comp_grp,label = round(yld_adv_sls, 1)))+coord_cartesian(ylim = c(ymin, ymax)) + 
      geom_bar( stat="identity", position = "dodge",width = 0.9, color = "black") +   
      geom_text(aes(x = PRODUCT_NAME_Alias_H, y = if_else(yld_adv_sls>0,yld_adv_sls+ shift, yld_adv_sls-shift)),
      #if_else(yld_adv_sls>0,yld_adv_sls+((max(yld_adv_sls)-min(yld_adv_sls))/20),
                                                #((max(yld_adv_sls)-min(yld_adv_sls))/20))), 
      position = position_dodge(width = 1), size = 7, color = "black")+
      scale_fill_manual(name="Comparision Group", 
      labels=c("1"="11-25","2"="26-50","3"="51-100","4"="101 and up"),
      values=c("1"= "#C5DDEC", "2"="#81CFEB",      
                        "3"="#3E6AE1","4"= "#3100F5"))+
      ylab("Yield Advantage(bu/acre)")+
      geom_hline(yintercept=0) +
      ggtitle("Yield Advantage by Product")+
      theme_bw()+
    # scale_y_continuous(minor_breaks = seq(0,3, 0.25), breaks = seq(0, 3, 0.5))+
      theme(strip.text.x = element_text(size = 5, face="bold",color= "blue3"),
            legend.position = ("none"),
            axis.title.x=element_blank(), 
            axis.text.x=element_text(angle = 60 , size = 20,face = "bold",vjust = 0.5),
            plot.title = element_text(size=30, face="bold", color= "royalblue3" , hjust = 0.5),
            plot.margin=unit(c(1,1,1,1), "cm"),
            panel.margin=unit(c(.5,.5,.5,.5), "cm"),
            plot.background = element_rect(colour = "black",size =1),
            axis.text.y=element_text(size=20, face = "bold"),
            axis.title.y=element_text(size=25),
            panel.grid.major.x = element_blank(),
            panel.grid = element_line(colour ="gray",linetype = 2,size = 0.1))
return(p1)
}
```
 
 
 
```{r tables by sales region etc}
# table by sales region
SReg_table = function(dataframe,p, original_df){
dataframe <- merge(df_SR_name,dataframe, by = "REGION_NAME")
dataframe <- subset(dataframe,select = -c(comp_grp,REGION_NAME))
 
if (p==current_year)
  
{
  if (nrow(dataframe)==0){
cat(paste0("No data available by product RM in ", p, ", number of location <= 10")) } else{ 
  dataframe <- rbind(dataframe,original_df %>% 
    transmute(
      SR_Name = "Grand Total",
      yld_adv_sls = mean(Yield_Diff, na.rm = T) %>% round(1),
      win_rate_sls = ((sum(Win_Lose)/n())*100 )%>% round(1),
      data_points= n(),
      moisture_adv_sls = mean(MST_Diff, na.rm = T) %>% round(1),
      # comparisons_won = sum(Win_Lose),
      num_of_locations = length(unique(BR_FIELD_NAME)),
      check_yield = mean( YIELD_H, na.rm = T) %>% round(1)
    ) %>% distinct() )
  dataframe <- dataframe[order(dataframe$SR_Name),]
  
  setnames(dataframe,c("Sales Region","Yield Advantage","Win Percentage","Num of Comparisons","Moisture Delta","Num of Locs","Check Yield"))
  setcolorder(dataframe,c(1,6,4,5,7,2,3))
  last_row = nrow(dataframe)
  kable(dataframe,row.names = FALSE)%>% kable_styling(bootstrap_options = c("striped", "hover", "condensed","hold_position",full_width = F,stripe_color = "gray")) %>%
                        add_header_above(setNames(list(7), paste(current_year, "Sales Region Data")), bold = T, background = "myblue3") %>% 
                        row_spec(0,bold = T) %>% row_spec(last_row, color = 'blue') %>% column_spec(2,width = "4em") %>%
                        column_spec(3:4,width = "6.5em") %>%
                        column_spec(5,width = "3.5em") %>% column_spec(6,width = "5em") %>%
                        column_spec(1,width = "8em",border_left = TRUE) %>%
                        column_spec(7,width = "5em",border_right = TRUE)
  
}}
  else{
 
 
if (nrow(dataframe)==0){
cat(paste0("No data available by product RM in ", current_year, ", number of location <= 10")) } else{ 
  dataframe <- rbind(dataframe,original_df %>% 
    transmute(
      SR_Name = "Grand Total",
      yld_adv_sls = mean(Yield_Diff, na.rm = T) %>% round(1),
      win_rate_sls = ((sum(Win_Lose)/n())*100 )%>% round(1),
      data_points= n(),
      comparisons_won = sum(Win_Lose),
      num_of_locations = length(unique(BR_FIELD_NAME)),
      check_yield = mean( YIELD_H, na.rm = T) %>% round(1)
    ) %>% distinct() )
  dataframe <- dataframe[order(dataframe$SR_Name),]
  
  setnames(dataframe, c(paste0(current_year, " Sales Region"), "Yield Advantage", "Win Percentage", "Num of Comparisons", "Comparisons Won", "Num of Locs", "Check Yield"))
  setcolorder(dataframe,c(1,6,4,5,7,2,3))
  last_row = nrow(dataframe)
  kable(dataframe,row.names = FALSE)%>% kable_styling(bootstrap_options = c("striped", "hover", "condensed","hold_position",full_width = F,stripe_color = "gray")) %>%
                        add_header_above(c("Sales Region Data"=7), bold = T, background = "myblue3") %>% 
                        row_spec(0,bold = T) %>% row_spec(last_row, color = 'blue') %>% column_spec(2,width = "4em") %>%
                        column_spec(3:4,width = "6.5em") %>%
                        column_spec(5,width = "3.5em") %>% column_spec(6,width = "5em") %>%
                        column_spec(1,width = "8em",border_left = TRUE) %>%
                        column_spec(7,width = "5em",border_right = TRUE) 
 
}
 
}
 
}
 
# plot by product rm
RM_table = function(dataframe,z,original_df){
dataframe <- subset(dataframe,select = -comp_grp)
 
 
 
if (z==current_year){
 
if (nrow(dataframe)==0){
  cat(paste0("No data available by product RM in ", current_year, ", number of location <= 10")) } else{ 
  df <- rbind(dataframe,original_df %>% 
    transmute(
      Prod_RM_Group = "Grand Total",
      yld_adv_sls = mean(Yield_Diff, na.rm = T) %>% round(1),
      win_rate_sls = ((sum(Win_Lose)/n())*100 )%>% round(1),
      data_points= n(),
      # comparisons_won = sum(Win_Lose),
      moisture_adv_sls = mean(MST_Diff, na.rm = T) %>% round(1),
      num_of_locations = length(unique(BR_FIELD_NAME)),
      check_yield = mean( YIELD_H, na.rm = T) %>% round(1)
    ) %>% distinct())
    #dataframe <- dataframe[order(dataframe$Product_RM_Group),]
  setnames(df,c("Product RM Group","Yield Advantage","Win Percentage","Num of Comparisons","Moisture Delta","Num of Locs","Check Yield"))
  setcolorder(df,c(1,6,4,5,7,2,3))
  last_row = nrow(df)
  df <- df[order(df$`Product RM Group`), ]
  kable(df,row.names = FALSE)%>% kable_styling(bootstrap_options = c("striped", "hover", "condensed","hold_position",full_width = F,stripe_color = "gray")) %>%
                        add_header_above(setNames(list(7), paste(current_year, "Product RM Group Data")), bold = T, background = "myblue3") %>% 
                        row_spec(0,bold = T) %>% row_spec(last_row, color = 'blue') %>%
                        column_spec(2,width = "4.5em") %>%
                        column_spec(3:4,width = "6.5em") %>%
                        column_spec(5:6,width = "5em") %>%
                        column_spec(1,width = "6em",border_left = TRUE) %>%
                        column_spec(7,width = "5em",border_right = TRUE) 
}}
 
else{
  if (nrow(dataframe)==0){
    cat(paste0("No data available by product RM in ", current_year, ", number of location <= 10")) } else{ 
  df <- rbind(dataframe,original_df %>% 
    transmute(
      Prod_RM_Group = "Grand Total",
      yld_adv_sls = mean(Yield_Diff, na.rm = T) %>% round(1),
      win_rate_sls = ((sum(Win_Lose)/n())*100 )%>% round(1),
      data_points= n(),
      comparisons_won = sum(Win_Lose),
      num_of_locations = length(unique(BR_FIELD_NAME)),
      check_yield = mean( YIELD_H, na.rm = T) %>% round(1)
    ) %>% distinct())
    #dataframe <- dataframe[order(dataframe$Product_RM_Group),]
  setnames(df,c("Product RM Group","Yield Advantage","Win Percentage","Num of Comparisons","Comparisons Won","Num of Locs","Check Yield"))
  setcolorder(df,c(1,6,4,5,7,2,3))
  last_row = nrow(df)
  df <- df[order(df$`Product RM Group`), ]
  kable(df,row.names = FALSE)%>% kable_styling(bootstrap_options = c("striped", "hover", "condensed","hold_position",full_width = F,stripe_color = "gray")) %>%
                        add_header_above(setNames(list(7), paste(current_year, "Product RM Group Data")), bold = T, background = "myblue3") %>% 
                        row_spec(0,bold = T) %>% row_spec(last_row, color = 'blue') %>%
                        column_spec(2,width = "4.5em") %>%
                        column_spec(3:4,width = "6.5em") %>%
                        column_spec(5:6,width = "5em") %>%
                        column_spec(1,width = "6em",border_left = TRUE) %>%
                        column_spec(7,width = "5em",border_right = TRUE) 
  
  
}
}
}
 
# table by product rm across years
RM_table_year = function(dataframe,y,original_df){
dataframe <- subset(dataframe,select = -comp_grp)
if ( y==current_year) {
 
if (nrow(dataframe)==0){
cat(paste0("No data available by product RM in ", current_year, ", number of location <= 10")) } else if(nrow(generate_summary_tables(df.five.years, by = "Prod_RM_Group")) == 0 & y == paste0(current_year - 4, "-", current_year ))
  {
  cat(paste("No data available by product RM in ", paste0(current_year - 4, "-", current_year), ", number of location <= 10"))
} else{ 
  df <- rbind(dataframe,original_df %>% 
    transmute(
      Prod_RM_Group = "Grand Total",
      yld_adv_sls = mean(Yield_Diff, na.rm = T) %>% round(1),
      win_rate_sls = ((sum(Win_Lose)/n())*100 )%>% round(1),
      data_points= n(),
      moisture_adv_sls = mean(MST_Diff, na.rm = T) %>% round(1),
      num_of_locations = length(unique(BR_FIELD_NAME)),
      check_yield = mean( YIELD_H, na.rm = T) %>% round(1)
    ) %>% distinct())
  h1 <- paste(y,"Product RM Group Data",sep=" ")
  myheader <- c(h1 = 7)
  names(myheader) <- c(h1)
  setnames(df,c("Product RM Group","Yield Advantage","Win Percentage","Num of Comparisons","Moisture Delta","Num of Locs","Check Yield"))
  setcolorder(df,c(1,6,4,5,7,2,3))
  last_row = nrow(df)
  df <- df[order(df$`Product RM Group`), ]
  kable(df,row.names = FALSE)%>% kable_styling(bootstrap_options = c("striped", "hover", "condensed","hold_position",full_width = F,stripe_color = "gray")) %>%
                        add_header_above(header = myheader,bold = T, background = "myblue3") %>% 
                        row_spec(0,bold = T) %>% row_spec(last_row, color = 'blue') %>%
                        column_spec(2,width = "4.5em") %>%
                        column_spec(3:4,width = "6.5em") %>%
                        column_spec(5:6,width = "5em") %>%
                        column_spec(1,width = "6em",border_left = TRUE) %>%
                        column_spec(7,width = "5em",border_right = TRUE) 
}}
else{
  
  
  if (nrow(dataframe)==0){
cat(paste0("No data available by product RM in ", y, ", number of location <= 10")) } else if(nrow(generate_summary_tables(df.five.years, by = "Prod_RM_Group")) == 0 & y == paste0(current_year - 4, "-", current_year )) {
  cat(paste("No data available by product RM in ", paste0(current_year - 4, "-", current_year), ", number of location <= 10"))
} else{ 
  df <- rbind(dataframe,original_df %>% 
    transmute(
      Prod_RM_Group = "Grand Total",
      yld_adv_sls = mean(Yield_Diff, na.rm = T) %>% round(1),
      win_rate_sls = ((sum(Win_Lose)/n())*100 )%>% round(1),
      data_points= n(),
      comparisons_won = sum(Win_Lose),
      num_of_locations = length(unique(BR_FIELD_NAME)),
      check_yield = mean( YIELD_H, na.rm = T) %>% round(1)
    ) %>% distinct())
  h1 <- paste(y,"Product RM Group Data",sep=" ")
  myheader <- c(h1 = 7)
  names(myheader) <- c(h1)
  setnames(df,c("Product RM Group","Yield Advantage","Win Percentage","Num of Comparisons","Comparisons Won","Num of Locs","Check Yield"))
  setcolorder(df,c(1,6,4,5,7,2,3))
  last_row = nrow(df)
  df <- df[order(df$`Product RM Group`), ]
  kable(df,row.names = FALSE)%>% kable_styling(bootstrap_options = c("striped", "hover", "condensed","hold_position",full_width = F,stripe_color = "gray")) %>%
                        add_header_above(header = myheader,bold = T, background = "myblue3") %>% 
                        row_spec(0,bold = T) %>% row_spec(last_row, color = 'blue') %>%
                        column_spec(2,width = "4.5em") %>%
                        column_spec(3:4,width = "6.5em") %>%
                        column_spec(5:6,width = "5em") %>%
                        column_spec(1,width = "6em",border_left = TRUE) %>%
                        column_spec(7,width = "5em",border_right = TRUE) 
  
  
  
}
}
}
 
 
# table by age
Age_table = function(dataframe){
dataframe <- subset(dataframe,PROJECTED_AGE_H != "",select = -comp_grp)
 
 
if (nrow(dataframe) == 0) {
  cat(paste("No data available by product age in", current_year, "number of location <= 10"))
} else {
  dataframe$PROJECTED_AGE_H <- as.factor(dataframe$PROJECTED_AGE_H)
  #dataframe$PROJECTED_AGE_H<- factor(dataframe$PROJECTED_AGE_H, levels = c("1","2","3","4","5","6","7+"))
  dataframe <- dataframe[order(dataframe$PROJECTED_AGE_H),]
  setnames(dataframe,c("Age","Yield Advantage","Win Percentage","Num of Comparisons","Moisture Delta","Num of Locs","Check Yield"))
  setcolorder(dataframe,c(1,6,4,5,7,2,3))
  kable(dataframe,row.names = FALSE)%>% kable_styling(bootstrap_options = c("striped", "hover", "condensed","hold_position",full_width = F,stripe_color = "gray")) %>%
                        add_header_above(setNames(list(7), paste(current_year, "Product Age Data")), bold = T, background = "myblue3") %>% 
                        row_spec(0,bold = T) %>% 
                        column_spec(2:4,width = "6em") %>%
                        column_spec(3,width = "7em") %>%
                        column_spec(5:6,width = "5.5em") %>%
                        column_spec(1,width = "3em",border_left = TRUE) %>%
                        column_spec(7,width = "5em",border_right = TRUE) 
}
 
}
 
 
# table by product rm and age
yr01_table = function(dataframe){
dataframe <- subset(dataframe,select = -comp_grp)
if(nrow(dataframe) == 0) {
  cat(paste("No data available by product RM and product age 0, 1 in", current_year, "\n number of location <= 10"))
} else {
  dataframe$PROJECTED_AGE_H <- as.factor(dataframe$PROJECTED_AGE_H)
  #dataframe <- dataframe %>% dplyr :: arrange(Prod_RM_Group,Prod_RM_Group)
  dataframe <- dataframe[order(dataframe$Prod_RM_Group),]
  #dataframe$PROJECTED_AGE_H<- factor(dataframe$PROJECTED_AGE_H, levels = c("1","2","3","4","5","6","7+"))
  dataframe <- dataframe[order(dataframe$PROJECTED_AGE_H),]
  setnames(dataframe,c("Prod RM Group","Age","Yield Advantage","Win Percentage","Num of Comparisons","Moisture Delta","Num of Locs","Check Yield"))
  setcolorder(dataframe,c(1,2,7,5,6,8,3,4))
  kable(dataframe,row.names = FALSE)%>% kable_styling(bootstrap_options = c("striped", "hover", "condensed","hold_position",full_width = F,stripe_color = "gray")) %>%
                add_header_above(c("Year 0 and 1 Product Data"=8), bold = T, background = "myblue3") %>% 
                        row_spec(0,bold = T) %>% column_spec(2,width = "2.1em") %>%
                        column_spec(3,width = "3.6em") %>%
                        column_spec(7,width = "4.9em") %>%  column_spec(6,width = "3.2em") %>%
                        column_spec(4:5,width = "6.5em") %>%
                        column_spec(1,width = "5.1em",border_left = TRUE) %>%
                        column_spec(8,width = "5.6em",border_right = TRUE) 
}
 
}
```
 
 
\pagebreak
 
<!-- \LARGE __Commercial Dekalb Performance vs Pioneer__ -->
\section{`r current_year - 4`-`r current_year` Dekalb vs Pioneer By Product RM}
 
\vspace{0.5em}
 
<!-- \Large __`r current_year - 1` All Trait Comparisons - `r format(Sys.time(), '%m/%d/%y')`__ -->
\subsection{All Trait Comparisons}
 
\vspace{0.5em}
 
\large __All Comm Trial Types using `r params$report_setting` day RM difference__
 
\vspace{0.5em}
 
<!-- \large __Previous Year Comparison__ -->
 
\vspace{0.5em}
 
 
```{r}
df.rm.d.p <- generate_summary_tables_moisture(df.d.p, by = "Prod_RM_Group")
```
 
 
```{r}
# previous year data:2022
# Function to read the data
read_data <- function(file_name) {
  if(length(file_name) == 0) {
    return(df[0, ])
  } else {
    return(data.table(s3read_using(FUN = read.csv,
                                   bucket = "bay-breeding-np-nadit-635590664227",
                                   object = file_name,
                                   stringsAsFactors = FALSE)))
  }
}

# Read previous year's data
df.previous <- read_data(file_name_previous)
df.previous <- df.previous[Yld_Diff_Less100_flag == TRUE]
df.previous.d.p <- df.previous[BRAND_GROUP_H == 'Dekalb' & BRAND_GROUP_C == 'Pioneer']
df.rm.previous.d.p <- generate_summary_tables(df.previous.d.p, "Prod_RM_Group")

# Read previous previous year's data
df.previous.previous <- read_data(file_name_previous_previous)
df.previous.previous <- df.previous.previous[Yld_Diff_Less100_flag == TRUE]

# Read previous 4 years' data
df.previous.4years <- read_data(file_name_previous_4years)
df.previous.4years <- df.previous.4years[Yld_Diff_Less100_flag == TRUE]

# Read previous 5 years' data
df.previous.5years <- read_data(file_name_previous_5years)
df.previous.5years <- df.previous.5years[Yld_Diff_Less100_flag == TRUE]

# Combine data
selected_cols <- c("BR_FIELD_NAME", "YIELD_H", "Yield_Diff", "Win_Lose", "Prod_RM_Group", "BRAND_GROUP_H", "BRAND_NAME_C", "BRAND_GROUP_C")

df.five.years <- rbindlist(list(
  df[, ..selected_cols],
  df.previous[, ..selected_cols],
  df.previous.previous[, ..selected_cols],
  df.previous.4years[, ..selected_cols],
  df.previous.5years[, ..selected_cols]
))

df.five.years.d.p <- df.five.years[BRAND_GROUP_H == 'Dekalb' & BRAND_GROUP_C == 'Pioneer']
df.rm.five.years.d.p <- generate_summary_tables(df.five.years.d.p, "Prod_RM_Group")

```
 
 
 
```{r fig.height=8, fig.width=20}
grid.arrange(RM_plot(df.rm.d.p)+y,RM_plot(df.rm.previous.d.p)+y.previous, RM_plot(df.rm.five.years.d.p) + y.overall + theme(plot.title = element_text(size = 25, face = "bold")) ,ncol=3)
```
 
```{r}
RM_table_year(df.rm.d.p, current_year, df.d.p)
RM_table_year(df.rm.previous.d.p, current_year-1, df.previous.d.p)
RM_table_year(df.rm.five.years.d.p, paste0(current_year-4, "-", current_year), df.five.years.d.p)

```
 
\pagebreak
 
<!-- \LARGE __Commercial Dekalb Performance vs Pioneer__ -->
\section{`r current_year - 4`-`r current_year` Dekalb vs Brevant By Product RM}
 
\vspace{0.5em}
 
<!-- \Large __`r current_year - 3` All Trait Comparisons - `r format(Sys.time(), '%m/%d/%y')`__ -->

\subsection{All Trait Comparisons}
 
\vspace{0.5em}
 
\large __All Comm Trial Types using `r params$report_setting` day RM difference__
 
\vspace{0.5em}
 
<!-- \large __Previous Year Comparison__ -->
 
\vspace{0.5em}
 
 
```{r}
df.d.b <- df[BRAND_GROUP_H == 'Dekalb' & (BRAND_NAME_C == 'BREVANT' | BRAND_NAME_C == 'MYCOGEN')]
df.rm.d.b <- generate_summary_tables_moisture(df.d.b, by = "Prod_RM_Group")
 
df.previous.d.b <- df.previous[BRAND_GROUP_H == 'Dekalb' & (BRAND_NAME_C == 'BREVANT' | BRAND_NAME_C == 'MYCOGEN')]
df.rm.previous.d.b<- generate_summary_tables(df.previous.d.b, "Prod_RM_Group")
 
df.five.years.d.b <- df.five.years[BRAND_GROUP_H == 'Dekalb' & (BRAND_NAME_C == 'BREVANT' | BRAND_NAME_C == 'MYCOGEN'),]
df.rm.five.years.d.b <- generate_summary_tables(df.five.years.d.b, "Prod_RM_Group")
```
 
 
```{r fig.height=8, fig.width=20}
grid.arrange(RM_plot(df.rm.d.b)+y,RM_plot(df.rm.previous.d.b)+y.previous, RM_plot(df.rm.five.years.d.b) + y.overall + theme(plot.title = element_text(size = 25, face = "bold")) ,ncol=3)
```
 
```{r}
RM_table_year(df.rm.d.b, current_year, df.d.b)
RM_table_year(df.rm.previous.d.b, current_year-1, df.previous.d.b)
RM_table_year(df.rm.five.years.d.b, paste0(current_year-4, "-", current_year), df.five.years.d.b)
```
 
 
\pagebreak
 
<!-- \LARGE __Commercial CHANNEL Performance vs Pioneer__ -->


\section{`r current_year - 4`-`r current_year` Channel vs Pioneer By Product RM}
 
\vspace{0.5em}
 
<!-- \Large __`r current_year - 3` All Trait Comparisons - `r format(Sys.time(), '%m/%d/%y')`__ -->
\subsection{All Trait Comparisons}
 
\vspace{0.5em}
 
\large __All Comm Trial Types using `r params$report_setting` day RM difference__
 
\vspace{0.5em}
 
<!-- \large __Previous Year Comparison__ -->
 
\vspace{0.5em}
 
```{r}
df.c.p <- df[BRAND_GROUP_H == 'Channel' & BRAND_GROUP_C == 'Pioneer']
df.rm.c.p<- generate_summary_tables_moisture(df.c.p, "Prod_RM_Group")
```
 
 
```{r}
df.previous.c.p <- df.previous[BRAND_GROUP_H == 'Channel' & BRAND_GROUP_C == 'Pioneer']
df.rm.previous.c.p <- generate_summary_tables(df.previous.c.p, "Prod_RM_Group")
```
 
```{r}
df.five.years.c.p <- df.five.years[BRAND_GROUP_H == 'Channel' & BRAND_GROUP_C == 'Pioneer']
df.rm.five.years.c.p <- generate_summary_tables(df.five.years.c.p, "Prod_RM_Group")
```
 
 
```{r fig.height=8, fig.width=20}
grid.arrange(RM_plot(df.rm.c.p)+y,RM_plot(df.rm.previous.c.p)+y.previous, RM_plot(df.rm.five.years.c.p) + y.overall + theme(plot.title = element_text(size = 25, face = "bold")), ncol=3)
```
 
```{r}

RM_table_year(df.rm.c.p, current_year, df.c.p)
RM_table_year(df.rm.previous.c.p, current_year-1, df.previous.c.p)
RM_table_year(df.rm.five.years.c.p, paste0(current_year-4, "-", current_year), df.five.years.c.p)


```
\pagebreak
 
<!-- \LARGE __Commercial Regional Performance vs Comp All Alt__ -->

\section{`r current_year - 4`-`r current_year` Regional vs All Alt(Including Pioneer) By Product RM}
 
\vspace{0.5em}
 
<!-- \Large __`r current_year -3` All Trait Comparisons__ -->
\subsection{All Trait Comparisons}
 
\vspace{0.5em}
 
\large __All Comm Trial Types using `r params$report_setting` day RM difference__
 
\vspace{0.5em}
 
<!-- \large __Previous Year Comparison__ -->
 
\vspace{0.5em}
 
```{r}
df.r.a <- df[BRAND_GROUP_H == 'Regional' & (BRAND_GROUP_C == 'All_Alt' | BRAND_GROUP_C == 'Pioneer')]
 
df.rm.r.a <- generate_summary_tables_moisture(df.r.a, "Prod_RM_Group")
```
 
 
```{r}
df.previous.r.a <- df.previous[BRAND_GROUP_H == 'Regional' & (BRAND_GROUP_C == 'All_Alt' | BRAND_GROUP_C == 'Pioneer')]
 
df.rm.previous.r.a <- generate_summary_tables(df.previous.r.a, "Prod_RM_Group")
```
 
 
```{r}
df.five.years.r.a <- df.five.years[BRAND_GROUP_H == 'Regional' & (BRAND_GROUP_C == 'All_Alt' | BRAND_GROUP_C == 'Pioneer')]
df.rm.five.years.r.a <- generate_summary_tables(df.five.years.r.a, "Prod_RM_Group")
```
 
 
```{r fig.height=8, fig.width=20}
grid.arrange(RM_plot(df.rm.r.a)+y,RM_plot(df.rm.previous.r.a)+y.previous, RM_plot(df.rm.five.years.r.a)+y.overall + 
               theme(plot.title = element_text(size = 25, face = "bold")), ncol=3)
```
 
```{r}

RM_table_year(df.rm.r.a, current_year, df.r.a)
RM_table_year(df.rm.previous.r.a, current_year-1, df.previous.r.a)
RM_table_year(df.rm.five.years.r.a, paste0(current_year-4, "-", current_year), df.five.years.r.a)
```
 
 
\pagebreak
 
<!-- \LARGE __Commercial Dekalb Performance vs Pioneer__ -->


\section{`r current_year - 4`-`r current_year` Dekalb vs Pioneer By Product RM \& Sales Region \& Product Age}
 
\vspace{0.5em}
 
<!-- \Large __`r current_year - 1` All Trait Comparisons__ -->
\subsection{All Trait Comparisons}
 
\vspace{0.5em}
 
\large __All Comm Trial Types using `r params$report_setting` day RM difference__
 
\vspace{1em}
 
```{r}
df.d.p <- df[BRAND_GROUP_H == 'Dekalb' & BRAND_GROUP_C == 'Pioneer']
 
df.reg.d.p <- generate_summary_tables_moisture(df.d.p, "REGION_NAME")
```
 
```{r}
df.rm.d.p <- generate_summary_tables_moisture(df.d.p, "Prod_RM_Group")
```
 
```{r}
# change to age in 2022 for 2021 report
df.yr01.d.p <- generate_year_summary_tables_moisture(df.d.p)
 
```
 
```{r}
df.age.d.p <- generate_summary_tables_moisture(df.d.p, "PROJECTED_AGE_H")
```
 
```{r}
blank_plot = ggplot() + theme_void()
```
 
```{r fig.height=16, fig.width=20}
 
grid.arrange(RM_plot(df.rm.d.p)+y+theme(plot.title = element_text(size = 20, face = "bold")),RM_plot(df.rm.previous.d.p)+y.previous+ theme(plot.title = element_text(size = 20, face = "bold")),blank_plot, SReg_plot(df.reg.d.p)+theme(plot.title = element_text(size = 20, face = "bold")), Age_plot(df.age.d.p)+theme(plot.title = element_text(size = 20, face = "bold")), yr01_plot(df.yr01.d.p) + theme(plot.title = element_text(size = 20, face = "bold")), ncol = 3, nrow=3)
```
\pagebreak
 
```{r}
RM_table(df.rm.d.p,current_year, df.d.p)
SReg_table(df.reg.d.p,current_year, df.d.p)
Age_table(df.age.d.p)
yr01_table(df.yr01.d.p)
```
 
\pagebreak
 
\Large __`r current_year` Dekalb vs Pioneer__
 
<!-- \Large __`r current_year - 1` Above&Below Ground Comparisons__ -->
\subsection{Above\&Below Ground Comparisons}
 
\vspace{0.5em}
 
\large __All Comm Trial Types using `r params$report_setting` day RM difference__
 
\vspace{1em}
```{r}
df.ab.d.p <- df[BRAND_GROUP_H == 'Dekalb' & BRAND_GROUP_C == 'Pioneer' & CM_Trait_Group_H == "Above/Below" & CM_Trait_Group_C == "Above/Below"]
 
df.reg.ab.d.p<- generate_summary_tables_moisture(df.ab.d.p, "REGION_NAME")
```
 
```{r}
df.rm.ab.d.p <- generate_summary_tables_moisture(df.ab.d.p, "Prod_RM_Group")
df.previous.ab.d.p <- df.previous[BRAND_GROUP_H == 'Dekalb' & BRAND_GROUP_C == 'Pioneer' & CM_Trait_Group_H == "Above/Below" & CM_Trait_Group_C == "Above/Below"]
df.rm.previous.ab.d.p <- generate_summary_tables(df.previous.ab.d.p, "Prod_RM_Group")
```
 
```{r}
df.yr01.ab.d.p <- generate_year_summary_tables_moisture(df.ab.d.p)
```
 
```{r}
df.age.ab.d.p <- generate_summary_tables_moisture(df.ab.d.p, "PROJECTED_AGE_H")
```
 
```{r fig.height=16, fig.width=20}
grid.arrange(RM_plot(df.rm.ab.d.p)+y+theme(plot.title = element_text(size = 22, face = "bold")),RM_plot(df.rm.previous.ab.d.p)+y.previous+theme(plot.title = element_text(size = 22, face = "bold")),blank_plot,SReg_plot(df.reg.ab.d.p)+theme(plot.title = element_text(size = 20, face = "bold")),Age_plot(df.age.ab.d.p)+theme(plot.title = element_text(size = 20, face = "bold")),yr01_plot(df.yr01.ab.d.p)+theme(plot.title = element_text(size = 20, face = "bold")),ncol = 3,nrow=2)
```
\pagebreak
 
```{r}
RM_table(df.rm.ab.d.p,current_year,df.ab.d.p)
SReg_table(df.reg.ab.d.p,current_year, df.ab.d.p)
Age_table(df.age.ab.d.p)
yr01_table(df.yr01.ab.d.p)
```
 
 
\pagebreak
 
\Large __`r current_year` Dekalb vs Pioneer__
 
<!-- \Large __`r current_year - 1` Above Ground Comparisons__ -->
\subsection{Above Ground Comparisons}
 
\vspace{0.5em}
 
\large __All Comm Trial Types using `r params$report_setting` day RM difference__
 
\vspace{1em}
```{r}
df.a.d.p <- df[BRAND_GROUP_H == 'Dekalb' & BRAND_GROUP_C == 'Pioneer' & CM_Trait_Group_H == "Above" & CM_Trait_Group_C == "Above"]
 
df.reg.a.d.p <- generate_summary_tables_moisture(df.a.d.p, "REGION_NAME")
```
 
```{r}
 
df.rm.a.d.p <- generate_summary_tables_moisture(df.a.d.p, "Prod_RM_Group")
df.previous.a.d.p <- df.previous[BRAND_GROUP_H == 'Dekalb' & BRAND_GROUP_C == 'Pioneer' & CM_Trait_Group_H == "Above" & CM_Trait_Group_C == "Above"]
df.rm.previous.a.d.p <- generate_summary_tables(df.previous.a.d.p, "Prod_RM_Group")
```
 
```{r}
df.yr01.a.d.p <- generate_year_summary_tables_moisture(df.a.d.p)
 
```
 
```{r}
df.age.a.d.p <- generate_summary_tables_moisture(df.a.d.p, "PROJECTED_AGE_H")
```
 
 
```{r fig.height=16, fig.width=20}
grid.arrange(RM_plot(df.rm.a.d.p)+y+theme(plot.title = element_text(size = 22, face = "bold")),RM_plot(df.rm.previous.a.d.p)+y.previous+theme(plot.title = element_text(size = 22, face = "bold")),blank_plot, SReg_plot(df.reg.a.d.p)+theme(plot.title = element_text(size = 20, face = "bold")),Age_plot(df.age.a.d.p)+theme(plot.title = element_text(size = 20, face = "bold")),yr01_plot(df.yr01.a.d.p)+theme(plot.title = element_text(size = 20, face = "bold")),ncol = 3,nrow=2)
```
\pagebreak
 
```{r}
RM_table(df.rm.a.d.p,current_year, df.a.d.p)
SReg_table(df.reg.a.d.p,current_year, df.a.d.p)
Age_table(df.age.a.d.p)
yr01_table(df.yr01.a.d.p)
```
 
\pagebreak
 
<!-- \LARGE __Commercial Disease Shield vs Pioneer__ -->
\section{`r current_year` Disease Shield vs Pioneer By Product RM \& Sales Region \& Product}
 
\vspace{0.5em}
 
<!-- \Large __`r current_year - 1` Product vs All Trait Comparisons__ -->
\subsection{All Trait Comparisons}
 
\vspace{0.5em}
 
\large __All Comm Trial Types using `r params$report_setting` day RM difference__
 
\vspace{1em}
```{r}
df.d.p.dis <- df[BRAND_GROUP_H == 'Dekalb' & BRAND_GROUP_C == 'Pioneer'  & Disease_Class_Nomenclature == 'Disease Shield']
 
df.reg.d.p.dis <- generate_summary_tables_moisture(df.d.p.dis, "REGION_NAME")
```
 
```{r}
df.rm.d.p.dis <- generate_summary_tables_moisture(df.d.p.dis, "Prod_RM_Group")
 
 
df.previous.d.p.dis <- df.previous[BRAND_GROUP_H == 'Dekalb' & BRAND_GROUP_C == 'Pioneer'  & Disease_Class_Nomenclature == 'Disease Shield']
df.rm.previous.d.p.dis <- generate_summary_tables(df.previous.d.p.dis, "Prod_RM_Group")
 
 
```
 
```{r}
# dk.prdlist = c("DKC55-53",'DKC58-34','DKC58-35','DKC59-50','DKC61-98','DKC64-32','DKC64-34#','DKC64-35','DKC66-74','DKC66-75','DKC70-27')
# dk.prdlist = c("DKC43-75","DKC55-53","DKC55-54","DKC58-32","DKC58-34","DKC58-35","DKC59-50",
#                "DKC61-98","DKC64-32","DKC64-34","DKC64-35","DKC66-74","DKC66-75","DKC70-25",
#                "DKC70-26","DKC70-27")
# df.prod.d.p.dis <- df.d.p.dis[PRODUCT_NAME_Alias_H %in% dk.prdlist]
 
df.prod.d.p.dis <- generate_summary_tables(df.d.p.dis, "PRODUCT_NAME_Alias_H")
```
 
```{r fig.height=16, fig.width=20}
 
 
# grid.arrange(RM_plot(df.rm.d.p.dis),SReg_plot(df.reg.d.p.dis),ncol = 2)
grid.arrange(RM_plot(df.rm.d.p.dis)+y+theme(plot.title = element_text(size = 25, face = "bold")),RM_plot(df.rm.previous.d.p.dis)+y.previous+theme(plot.title = element_text(size = 25, face = "bold")),SReg_plot(df.reg.d.p.dis)+theme(plot.title = element_text(size = 25, face = "bold")),Prod_plot(df.prod.d.p.dis)+theme(plot.title = element_text(size = 25, face = "bold")), ncol = 2, nrow =2)
 
# SReg_plot(df.reg.d.p.dis)+y+theme(plot.title = element_text(size = 22, face = "bold"))
```
 
\pagebreak
 
 
```{r}
RM_table(df.rm.d.p.dis,current_year,df.d.p.dis)
SReg_table(df.reg.d.p.dis,current_year, df.d.p.dis)
``` 
 
\pagebreak
 
<!-- \LARGE __Commercial Dekalb Performance vs Pioneer__ -->
\section{`r current_year` Dekalb vs Brevant By Product RM \& Sales Region \& Product Age}
 
\vspace{0.5em}
 
<!-- \Large __`r current_year - 1` All Trait Comparisons__ -->
\subsection{All Trait Comparisons}
 
\vspace{0.5em}
 
\large __All Comm Trial Types using `r params$report_setting` day RM difference__
 
\vspace{1em}
 
```{r}
df.d.b <- df[BRAND_GROUP_H == 'Dekalb' & BRAND_NAME_C == 'BREVANT']
df.reg.d.b <- generate_summary_tables_moisture(df.d.b, "REGION_NAME")
```
 
```{r}
df.rm.d.b <- generate_summary_tables_moisture(df.d.b, "Prod_RM_Group")
```
 
```{r}
# change to age in 2022 for 2020 report
df.yr01.d.b <- generate_year_summary_tables_moisture(df.d.b)
 
```
 
```{r}
df.age.d.b <- generate_summary_tables_moisture(df.d.b, "PROJECTED_AGE_H")
```
 
```{r fig.height=16, fig.width=20}
grid.arrange(RM_plot(df.rm.d.b)+y+theme(plot.title = element_text(size = 22, face = "bold")),RM_plot(df.rm.previous.d.b)+y.previous+theme(plot.title = element_text(size = 22, face = "bold")),blank_plot,SReg_plot(df.reg.d.b)+theme(plot.title = element_text(size = 22, face = "bold")), Age_plot(df.age.d.b)+theme(plot.title = element_text(size = 22, face = "bold")), yr01_plot(df.yr01.d.b)+theme(plot.title = element_text(size = 22, face = "bold")), ncol = 3, nrow=2)
```
\pagebreak
 
```{r}
RM_table(df.rm.d.b,current_year, df.d.b)
SReg_table(df.reg.d.b,current_year, df.d.b)
Age_table(df.age.d.b)
yr01_table(df.yr01.d.b)
```
 
\pagebreak
 
\Large __`r current_year` Dekalb vs Brevant__
 
<!-- \Large __`r current_year - 1` Above&Below Ground Comparisons__ -->
\subsection{Above\&Below Ground Comparisons}
 
\vspace{0.5em}
 
\large __All Comm Trial Types using `r params$report_setting` day RM difference__
 
\vspace{1em}
```{r}
df.ab.d.b <- df[BRAND_GROUP_H == 'Dekalb' & BRAND_NAME_C == 'BREVANT' & CM_Trait_Group_H == "Above/Below" & CM_Trait_Group_C == "Above/Below"]
 
df.reg.ab.d.b<- generate_summary_tables_moisture(df.ab.d.b, "REGION_NAME")
```
 
```{r}
df.rm.ab.d.b <- generate_summary_tables_moisture(df.ab.d.b, "Prod_RM_Group")
 
df.previous.ab.d.b <- df.previous[BRAND_GROUP_H == 'Dekalb' & BRAND_NAME_C == 'BREVANT' & CM_Trait_Group_H == "Above/Below" & CM_Trait_Group_C == "Above/Below"]
df.rm.previous.ab.d.b <- generate_summary_tables(df.previous.ab.d.b, "Prod_RM_Group")
 
 
```
 
```{r}
df.yr01.ab.d.b <- generate_year_summary_tables_moisture(df.ab.d.b)
```
 
```{r}
df.age.ab.d.b <- generate_summary_tables_moisture(df.ab.d.b, "PROJECTED_AGE_H")
```
 
```{r fig.height=16, fig.width=20}
grid.arrange(RM_plot(df.rm.ab.d.b)+y+theme(plot.title = element_text(size = 22, face = "bold")),RM_plot(df.rm.previous.ab.d.b)+y.previous+theme(plot.title = element_text(size = 22, face = "bold")),blank_plot,SReg_plot(df.reg.ab.d.b)+theme(plot.title = element_text(size = 22, face = "bold")),Age_plot(df.age.ab.d.b)+theme(plot.title = element_text(size = 22, face = "bold")),yr01_plot(df.yr01.ab.d.b)+theme(plot.title = element_text(size = 22, face = "bold")),ncol = 3,nrow=2)
```
\pagebreak
 
```{r}
RM_table(df.rm.ab.d.b,current_year,df.ab.d.b)
SReg_table(df.reg.ab.d.b,current_year, df.ab.d.b)
Age_table(df.age.ab.d.b)
yr01_table(df.yr01.ab.d.b)
```
 
\pagebreak
 
\Large __`r current_year` Dekalb vs Brevant__
 
<!-- \Large __`r current_year - 1` Above Ground Comparisons__ -->
\subsection{Above Ground Comparisons}
 
\vspace{0.5em}
 
\large __All Comm Trial Types using `r params$report_setting` day RM difference__
 
\vspace{1em}
```{r}
df.a.d.b <- df[BRAND_GROUP_H == 'Dekalb' & BRAND_NAME_C == 'BREVANT' & CM_Trait_Group_H == "Above" & CM_Trait_Group_C == "Above"]
 
df.reg.a.d.b <- generate_summary_tables_moisture(df.a.d.b, "REGION_NAME")
```
 
```{r}
df.rm.a.d.b <- generate_summary_tables_moisture(df.a.d.b, "Prod_RM_Group")
 
 
df.previous.a.d.b <- df.previous[BRAND_GROUP_H == 'Dekalb' & BRAND_NAME_C == 'BREVANT' & CM_Trait_Group_H == "Above" & CM_Trait_Group_C == "Above"]
df.rm.previous.a.d.b <- generate_summary_tables(df.previous.a.d.b, "Prod_RM_Group")
 
 
 
```
 
```{r}
df.yr01.a.d.b <- generate_year_summary_tables_moisture(df.a.d.b)
 
```
 
```{r}
df.age.a.d.b <- generate_summary_tables_moisture(df.a.d.b, "PROJECTED_AGE_H")
```
 
 
```{r fig.height=16, fig.width=20}
grid.arrange(RM_plot(df.rm.a.d.b)+y+theme(plot.title = element_text(size = 22, face = "bold")),RM_plot(df.rm.previous.a.d.b)+y.previous+theme(plot.title = element_text(size = 22, face = "bold")),blank_plot,SReg_plot(df.reg.a.d.b)+theme(plot.title = element_text(size = 22, face = "bold")),Age_plot(df.age.a.d.b)+theme(plot.title = element_text(size = 22, face = "bold")),yr01_plot(df.yr01.a.d.b)+theme(plot.title = element_text(size = 22, face = "bold")),ncol = 3,nrow=2)
```
\pagebreak
 
```{r}
RM_table(df.rm.a.d.b,current_year, df.a.d.b)
SReg_table(df.reg.a.d.b,current_year, df.a.d.b)
Age_table(df.age.a.d.b)
yr01_table(df.yr01.a.d.b)
```
 
\pagebreak
 
<!-- \LARGE __Commercial Channel Performance vs Pioneer__ -->
\section{2023 Channel vs Pioneer By Product RM \& Sales Region \& Product Age}
 
\vspace{0.5em}
 
<!-- \Large __`r current_year -1` All Trait Comparisons__ -->
\subsection{All Trait Comparisons}
 
\vspace{0.5em}
 
\large __All Comm Trial Types using `r params$report_setting` day RM difference__
 
\vspace{1em}
```{r}
df.c.p <- df[BRAND_GROUP_H == 'Channel' & BRAND_GROUP_C == 'Pioneer']
df.reg.c.p <- generate_summary_tables_moisture(df.c.p, "REGION_NAME")
```
 
```{r}
df.rm.c.p <- generate_summary_tables_moisture(df.c.p, "Prod_RM_Group")
 
 
df.previous.c.p <- df.previous[BRAND_GROUP_H == 'Channel' & BRAND_GROUP_C == 'Pioneer']
df.rm.previous.c.p <- generate_summary_tables(df.previous.c.p, "Prod_RM_Group")
 
 
 
 
```
 
```{r}
df.yr01.c.p <- generate_year_summary_tables_moisture(df.c.p)
```
 
```{r}
df.age.c.p <- generate_summary_tables_moisture(df.c.p, "PROJECTED_AGE_H")
```
 
```{r fig.height=16, fig.width=20}
grid.arrange(RM_plot(df.rm.c.p)+y+theme(plot.title = element_text(size = 22, face = "bold")),RM_plot(df.rm.previous.c.p)+y.previous+theme(plot.title = element_text(size = 22, face = "bold")),blank_plot,SReg_plot(df.reg.c.p)+theme(plot.title = element_text(size = 22, face = "bold")),Age_plot(df.age.c.p)+theme(plot.title = element_text(size = 22, face = "bold")),yr01_plot(df.yr01.c.p)+theme(plot.title = element_text(size = 22, face = "bold")),ncol = 3,nrow=2)
```
\pagebreak
 
```{r}
RM_table(df.rm.c.p,current_year,df.c.p)
SReg_table(df.reg.c.p,current_year, df.c.p)
Age_table(df.age.c.p)
yr01_table(df.yr01.c.p)
```
 
 
\pagebreak
 
\Large __`r current_year` Channel vs Pioneer__
 
 
<!-- \Large __`r current_year - 1` Above&Below Ground Comparisons__ -->
\subsection{Above\&Below Ground Comparisons}
 
\vspace{0.5em}
 
\large __All Comm Trial Types using `r params$report_setting` day RM difference__
 
\vspace{1em}
```{r}
df.ab.c.p <- df[BRAND_GROUP_H == 'Channel' & BRAND_GROUP_C == 'Pioneer' & CM_Trait_Group_H == "Above/Below" & CM_Trait_Group_C == "Above/Below"]
 
df.reg.ab.c.p <- generate_summary_tables_moisture(df.ab.c.p, "REGION_NAME")
```
 
```{r}
df.rm.ab.c.p <- generate_summary_tables_moisture(df.ab.c.p, "Prod_RM_Group")
 
df.previous.ab.c.p = df.previous[BRAND_GROUP_H == 'Channel' & BRAND_GROUP_C == 'Pioneer' & CM_Trait_Group_H == "Above/Below" & CM_Trait_Group_C == "Above/Below"]
 
df.rm.previous.ab.c.p = generate_summary_tables(df.previous.ab.c.p, "Prod_RM_Group")
 
```
 
```{r}
df.yr01.ab.c.p <- generate_year_summary_tables_moisture(df.ab.c.p)
 
```
 
```{r}
df.age.ab.c.p <- generate_summary_tables_moisture(df.ab.c.p, "PROJECTED_AGE_H")
```
 
```{r fig.height=16, fig.width=20}
grid.arrange(RM_plot(df.rm.ab.c.p)+y+theme(plot.title = element_text(size = 22, face = "bold")),RM_plot(df.rm.previous.ab.c.p)+y.previous+theme(plot.title = element_text(size = 22, face = "bold")),blank_plot,SReg_plot(df.reg.ab.c.p)+theme(plot.title = element_text(size = 22, face = "bold")),Age_plot(df.age.ab.c.p)+theme(plot.title = element_text(size = 22, face = "bold")),yr01_plot(df.yr01.ab.c.p)+theme(plot.title = element_text(size = 22, face = "bold")),ncol = 3,nrow=2)
```
\pagebreak
 
```{r}
RM_table(df.rm.ab.c.p,current_year, df.ab.c.p)
SReg_table(df.reg.ab.c.p,current_year, df.ab.c.p)
Age_table(df.age.ab.c.p)
yr01_table(df.yr01.ab.c.p)
```
 
\pagebreak
 
\Large __`r current_year` Channel vs Pioneer__
 
<!-- \Large __`r current_year -1` Above Ground Comparisons __ -->
\subsection{Above Ground Comparisons }
 
\vspace{0.5em}
 
\large __All Comm Trial Types using `r params$report_setting` day RM difference__
 
\vspace{1em}
```{r}
df.a.c.p <- df[BRAND_GROUP_H == 'Channel' & BRAND_GROUP_C == 'Pioneer' & CM_Trait_Group_H == "Above" & CM_Trait_Group_C == "Above"]
 
df.reg.a.c.p <- generate_summary_tables_moisture(df.a.c.p, "REGION_NAME")
```
 
```{r}
df.rm.a.c.p <- generate_summary_tables_moisture(df.a.c.p, "Prod_RM_Group")
 
df.previous.a.c.p = df.previous[BRAND_GROUP_H == 'Channel' & BRAND_GROUP_C == 'Pioneer' & CM_Trait_Group_H == "Above" & CM_Trait_Group_C == "Above"]
df.rm.previous.a.c.p = generate_summary_tables(df.previous.a.c.p, "Prod_RM_Group")
 
```
 
```{r}
df.yr01.a.c.p <- generate_year_summary_tables_moisture(df.a.c.p)
```
 
```{r}
df.age.a.c.p <- generate_summary_tables_moisture(df.a.c.p, "PROJECTED_AGE_H")
```
 
```{r fig.height=16, fig.width=20}
grid.arrange(RM_plot(df.rm.a.c.p)+y+theme(plot.title = element_text(size = 22, face = "bold")),RM_plot(df.rm.previous.a.c.p)+y.previous+theme(plot.title = element_text(size = 22, face = "bold")),blank_plot,SReg_plot(df.reg.a.c.p)+theme(plot.title = element_text(size = 22, face = "bold")),Age_plot(df.age.a.c.p)+theme(plot.title = element_text(size = 22, face = "bold")),yr01_plot(df.yr01.a.c.p)+theme(plot.title = element_text(size = 22, face = "bold")),ncol = 3,nrow=2)
```
\pagebreak
 
```{r}
RM_table(df.rm.a.c.p,current_year,df.a.c.p)
SReg_table(df.reg.a.c.p,current_year, df.a.c.p)
Age_table(df.age.a.c.p)
yr01_table(df.yr01.a.c.p)
```
 
 
\pagebreak
 
<!-- \LARGE __Commercial Protexus vs Pioneer__ -->
\section{`r current_year` Protexus vs Pioneer By Product RM \& Sales Region \& Product}
 
\vspace{0.5em}
 
<!-- \Large __`r current_year - 1` Product vs All Trait Comparisons __ -->
\subsection{All Trait Comparisons }
 
\vspace{0.5em}
 
\large __All Comm Trial Types using `r params$report_setting` day RM difference__
 
\vspace{1em}
```{r}
df.c.p.dis <- df[BRAND_GROUP_H == 'Channel' & BRAND_GROUP_C == 'Pioneer'  & Disease_Class_Nomenclature == 'Channel Protexus']
 
df.reg.c.p.dis <- generate_summary_tables_moisture(df.c.p.dis, "REGION_NAME")
```
 
```{r}
df.rm.c.p.dis <- generate_summary_tables_moisture(df.c.p.dis, "Prod_RM_Group")
 
df.previous.c.p.dis = df.previous[BRAND_GROUP_H == 'Channel' & BRAND_GROUP_C == 'Pioneer'  & Disease_Class_Nomenclature == 'Channel Protexus']
df.rm.previous.c.p.dis = generate_summary_tables(df.previous.c.p.dis, "Prod_RM_Group")
 
```
 
```{r}
#ch.prdlist = c('197-90STX','197-90VT2P','199-11VT2P','206-11STX','206-11VT2P','207-90STX','#210-79DGVT2P','212-20STX','212-20VT2P','212-90STX','215-60TRE')
# ch.prdlist = c("197-90","197-90STX","197-90VT2P","199-11STX","199-11VT2P","200-67VT2P","201-67STX","206-11STX","206-11VT2P","207-90STX","207-90VT2P","210-79DGVT2P","210-98STX","212-20STX","212-20VT2P","212-90STX","212-90VT2P","215-60TRE")
# df.prod.c.p.dis <- df.c.p.dis[PRODUCT_NAME_Alias_H %in% ch.prdlist]
 
df.prod.c.p.dis <- generate_summary_tables(df.c.p.dis, "PRODUCT_NAME_Alias_H")
```
 
```{r fig.height=8, fig.width=20}
grid.arrange(RM_plot(df.rm.c.p.dis)+y+theme(plot.title = element_text(size = 22, face = "bold")),RM_plot(df.rm.previous.c.p.dis)+y.previous+theme(plot.title = element_text(size = 22, face = "bold")),blank_plot,SReg_plot(df.reg.c.p.dis)+theme(plot.title = element_text(size = 22, face = "bold")),ncol = 3)
```
 
```{r fig.height=8, fig.width=10}
Prod_plot(df.prod.c.p.dis)
```
 
```{r}
RM_table(df.rm.c.p.dis,current_year, df.c.p.dis)
SReg_table(df.reg.c.p.dis,current_year, df.c.p.dis)
```
 
 
\pagebreak
 
<!-- \LARGE __Commercial Regional Performance vs All-Alt__ -->
\section{`r current_year` Regional vs All Alt(Including Pioneer) By Product RM \& Sales Region \& Product Age}
 
\vspace{0.5em}
 
<!-- \Large __`r current_year` All Trait Comparisons __ -->
\subsection{All Trait Comparisons }
 
\vspace{0.5em}
 
\large __All Comm Trial Types using `r params$report_setting` day RM difference__
 
\vspace{1em}
```{r}
df.r.a <- df[BRAND_GROUP_H == 'Regional' & (BRAND_GROUP_C == 'All_Alt' | BRAND_GROUP_C == 'Pioneer')]
 
df.reg.r.a <- generate_summary_tables_moisture(df.r.a, "REGION_NAME")
```
 
```{r}
df.rm.r.a <- generate_summary_tables_moisture(df.r.a, "Prod_RM_Group")
 
 
df.previous.r.a = df.previous[BRAND_GROUP_H == 'Regional' & (BRAND_GROUP_C == 'All_Alt' | BRAND_GROUP_C == 'Pioneer')]
df.rm.previous.r.a = generate_summary_tables(df.previous.r.a, "Prod_RM_Group")
 
 
```
 
```{r}
df.yr01.r.a <- generate_year_summary_tables_moisture(df.r.a)
 
```
 
```{r}
df.age.r.a <- generate_summary_tables_moisture(df.r.a, "PROJECTED_AGE_H")
```
 
```{r fig.height=16, fig.width=20}
grid.arrange(RM_plot(df.rm.r.a)+y+theme(plot.title = element_text(size = 22, face = "bold")),RM_plot(df.rm.previous.r.a)+y.previous+theme(plot.title = element_text(size = 22, face = "bold")),blank_plot,SReg_plot(df.reg.r.a)+theme(plot.title = element_text(size = 22, face = "bold")),Age_plot(df.age.r.a)+theme(plot.title = element_text(size = 22, face = "bold")),yr01_plot(df.yr01.r.a)+theme(plot.title = element_text(size = 22, face = "bold")),ncol = 3,nrow=2)
```
\pagebreak
 
```{r}
RM_table(df.rm.r.a,current_year,df.r.a)
SReg_table(df.reg.r.a,current_year, df.r.a)
Age_table(df.age.r.a)
yr01_table(df.yr01.r.a)
```
 
 
\pagebreak
 
\Large __`r current_year` Regional vs All Alt(Including Pioneer)__
 
 
<!-- \Large __`r current_year -1` Above&Below Ground Comparisons __ -->
\subsection{Above\&Below Ground Comparisons}
 
\vspace{0.5em}
 
\large __All Comm Trial Types using `r params$report_setting` day RM difference__
 
\vspace{1em}
```{r}
df.ab.r.a <- df[BRAND_GROUP_H == 'Regional' & (BRAND_GROUP_C == 'All_Alt' | BRAND_GROUP_C == 'Pioneer') & CM_Trait_Group_H == "Above/Below" & CM_Trait_Group_C == "Above/Below"]
 
df.reg.ab.r.a <- generate_summary_tables_moisture(df.ab.r.a, "REGION_NAME")
```
 
```{r}
df.rm.ab.r.a <- generate_summary_tables_moisture(df.ab.r.a, "Prod_RM_Group")
 
 
df.rm.previous.ab.r.a = df.previous[BRAND_GROUP_H == 'Regional' & (BRAND_GROUP_C == 'All_Alt' | BRAND_GROUP_C == 'Pioneer') & CM_Trait_Group_H == "Above/Below" & CM_Trait_Group_C == "Above/Below"]
df.rm.previous.ab.r.a = generate_summary_tables(df.rm.previous.ab.r.a, "Prod_RM_Group")
```
 
```{r}
df.yr01.ab.r.a <- generate_year_summary_tables_moisture(df.ab.r.a)
 
 
```
 
```{r}
df.age.ab.r.a <- generate_summary_tables_moisture(df.ab.r.a, "PROJECTED_AGE_H")
```
 
```{r fig.height=16, fig.width=20}
grid.arrange(RM_plot(df.rm.ab.r.a)+y+theme(plot.title = element_text(size = 22, face = "bold")),RM_plot(df.rm.previous.ab.r.a)+y.previous+theme(plot.title = element_text(size = 22, face = "bold")),blank_plot,SReg_plot(df.reg.ab.r.a)+theme(plot.title = element_text(size = 22, face = "bold")),Age_plot(df.age.ab.r.a)+theme(plot.title = element_text(size = 22, face = "bold")),yr01_plot(df.yr01.ab.r.a)+theme(plot.title = element_text(size = 22, face = "bold")),ncol = 3,nrow=2)
```
\pagebreak
 
```{r}
RM_table(df.rm.ab.r.a,current_year, df.ab.r.a)
SReg_table(df.reg.ab.r.a,current_year, df.ab.r.a)
Age_table(df.age.ab.r.a)
yr01_table(df.yr01.ab.r.a)
```
 
\pagebreak
 
\Large __`r current_year` Regional vs All Alt(Including Pioneer)__
 
 
<!-- \Large __`r current_year -1` Above Ground Comparisons __ -->
\subsection{Above Ground Comparisons }
 
\vspace{0.5em}
 
\large __All Comm Trial Types using `r params$report_setting` day RM difference__
 
\vspace{1em}
```{r}
df.a.r.a <- df[BRAND_GROUP_H == 'Regional' & (BRAND_GROUP_C == 'All_Alt' | BRAND_GROUP_C == 'Pioneer') & CM_Trait_Group_H == "Above" & CM_Trait_Group_C == "Above"]
 
df.reg.a.r.a <- generate_summary_tables_moisture(df.a.r.a, "REGION_NAME")
```
 
```{r}
df.rm.a.r.a <- generate_summary_tables_moisture(df.a.r.a, "Prod_RM_Group")
 
 
df.previous.a.r.a = df[BRAND_GROUP_H == 'Regional' & (BRAND_GROUP_C == 'All_Alt' | BRAND_GROUP_C == 'Pioneer') & CM_Trait_Group_H == "Above" & CM_Trait_Group_C == "Above"]
df.rm.previous.a.r.a = generate_summary_tables(df.previous.a.r.a, "Prod_RM_Group")
 
 
 
```
 
```{r}
df.yr01.a.r.a <- generate_year_summary_tables_moisture(df.a.r.a)
```
 
```{r}
df.age.a.r.a <- generate_summary_tables_moisture(df.a.r.a, "PROJECTED_AGE_H")
```
 
```{r fig.height=16, fig.width=20}
grid.arrange(RM_plot(df.rm.a.r.a)+y+theme(plot.title = element_text(size = 22, face = "bold")),RM_plot(df.rm.previous.a.r.a)+y.previous+theme(plot.title = element_text(size = 22, face = "bold")),blank_plot,SReg_plot(df.reg.a.r.a)+theme(plot.title = element_text(size = 22, face = "bold")),Age_plot(df.age.a.r.a)+theme(plot.title = element_text(size = 22, face = "bold")),yr01_plot(df.yr01.a.r.a)+theme(plot.title = element_text(size = 22, face = "bold")),ncol = 3,nrow=2)
```
\pagebreak
 
```{r}
RM_table(df.rm.a.r.a,current_year,df.a.r.a)
SReg_table(df.reg.a.r.a,current_year, df.a.r.a)
Age_table(df.age.a.r.a)
yr01_table(df.yr01.a.r.a)
```
 
 
\pagebreak
 
<!-- \LARGE __Commercial FortiField vs All-Alt__ -->
\section{`r current_year` FortiField vs All Alt(Including Pioneer) By Product RM \& Sales Region}
 
\vspace{0.5em}
 
<!-- \Large __`r current_year - 1` Product vs All Trait Comparisons __ -->
\subsection{All Trait Comparisons }
 
\vspace{0.5em}
 
\large __All Comm Trial Types using `r params$report_setting` day RM difference__
 
\vspace{1em}
```{r}
df.r.a.dis <- df[BRAND_GROUP_H == 'Regional' & (BRAND_GROUP_C == 'All_Alt' | BRAND_GROUP_C == 'Pioneer')  & Disease_Class_Nomenclature == 'Regional Brands FortiField']
df.reg.r.a.dis <- generate_summary_tables_moisture(df.r.a.dis, "REGION_NAME")
```
 
```{r}
df.rm.r.a.dis <- generate_summary_tables_moisture(df.r.a.dis, "Prod_RM_Group")
 
 
df.previous.r.a.dis = df.previous[BRAND_GROUP_H == 'Regional' & (BRAND_GROUP_C == 'All_Alt' | BRAND_GROUP_C == 'Pioneer')  & Disease_Class_Nomenclature == 'Regional Brands FortiField']
df.rm.previous.r.a.dis = generate_summary_tables(df.r.a.dis, "Prod_RM_Group")
 
 
```
 
<!-- ```{r} -->
<!-- rg.prdlist = c("NQ6498MLWZ","NQ6498NWPZ",'NR6209NWPZ',"NS3902BJWZ","NS5031MLWZ","NS5512MLWZ","NS6009PYTZ","NS6009YYWZ") -->
<!-- df4c <- df4c[PRODUCT_NAME_Alias_H %in% rg.prdlist] -->
 
<!-- df.rgprd <- generate_summary_tables(df4c, "PRODUCT_NAME_Alias_H") -->
<!-- ``` -->
 
```{r fig.height=8, fig.width=20}
grid.arrange(RM_plot(df.rm.r.a.dis)+y+theme(plot.title = element_text(size = 22, face = "bold")),RM_plot(df.rm.previous.r.a.dis)+y.previous+theme(plot.title = element_text(size = 22, face = "bold")),blank_plot,SReg_plot(df.reg.r.a.dis)+theme(plot.title = element_text(size = 22, face = "bold")),ncol = 3)
```
 
```{r fig.height=8, fig.width=10}
#Prod_plot(df.rgprd)
```
\pagebreak
 
```{r}
RM_table(df.rm.r.a.dis,current_year,df.r.a.dis)
SReg_table(df.reg.r.a.dis,current_year, df.r.a.dis)
```
 
 
\pagebreak
 
\center
 
<!-- \LARGE __Bayer Breeding Performance__ -->
\section{`r current_year -1` Bayer Breeding Performance}
 
\vspace{0.5em}
 
\Large __North America Corn__
 
\vspace{0.5em}
 
\small
 
\begin{flushleft} Below is the most recent Bayer Genetic Advantage Report for North America Corn based on PCM4 and CM trials. \end{flushleft}
\begin{flushleft} The report provides a balanced measure of how Bayer commercial germplasm (launched products and new deploys) performs relative
to Pioneer commercial germplasm in the Breeding PCM4 and CM trials looking at like vs like trait packages (Above Ground, Above and
Below Ground). \end{flushleft}
\begin{flushleft} Product Group Definitions:  \end{flushleft}
 
  * New Deploy - Product deployed from Breeding to Commercial in the previous year and is currently in Market Development trials for the first time.
  * Product - A Bayer corn hybrid being sold as part of the active commercial portfolio.
 
\begin{flushleft} Analysis Methods:  \end{flushleft}
 
  * Data comparisions generated at the field level
  * Comparison between Pioneer's vs Bayer Products, limited to within `r params$report_setting` days maturity based on the product RM
  * The RM group advantage was balanced by equally weighting each comparison result within the RM product group
  * Data was utilized from locations within the RM zone and the adjacent zones north and south
  * For RM Groups with significant number of locations harvested, individual comparisons with very limited (<10) locations harvested were removed from the analysis
  * Yield difference greater or less than 75 bu/acre is removed from analysis
  * Difference between location RM and product RM greater or less than 5 is removed from analysis
 
\pagebreak
 
\center
 
\Large __Breeding Performance vs Pioneer__
 
\vspace{0.5em}
 
\subsection{Win Rate for Bayer All traits  vs Pioneer All traits by Product Stage and Protection}
 
\vspace{0.5em}
 
\large __Breeding PCM4 Trial Types using `r params$report_setting` day RM difference__
 
\vspace{1em}
 
```{r}
df <- data.table(s3read_using(FUN = read.csv,
                              bucket = "bay-breeding-np-nadit-635590664227",
                              object = "projects/nabd/commercial_report/NA_Corn_P4_CM_ByField_H2H_Daily_2023.csv"))

# Dynamic Filtering Based on Report Setting
if(params$report_setting == "+2/-2") {
    df <- df[(RM_Diff_2_Flag == T | RM_Diff_2_Flag == 'TRUE')]
} else if(params$report_setting == "+1/-3") {
    df <- df[(RM_Diff_1_3_Flag == T | RM_Diff_1_3_Flag == 'TRUE')]
}

df[, HEAD_Trait := ifelse(CM_Trait_H %in% c('VT', "VT2", "TRE"), 'Above',
                                       ifelse(CM_Trait_H %in% c('SS', "Qrome"), 'Above&Below',''))]
df[, Win_Lose := ifelse(Yield_Diff > 0, 1, 0)]
setnames(df, c("Loc_Field","HEAD_Trait"), c("loc","Trait_Package"))
df1 <- df[, HEAD_Trait := factor(Trait_Package, ordered = T, levels = c("Above", "Above&Below"))]
df1[, c('adv','win_rate', 'data_points') := 
         list(mean(Yield_Diff, na.rm = TRUE), 
              sum(Win_Lose)/length(Win_Lose)*100,
              length(Yield_Diff)),
       by = c('HEAD_Trait','Product_Stage_H')]
df1 <- unique(df1[, list(Trait_Package, Product_Stage_H, adv,win_rate, data_points)])

```
 
```{r fig.height=4,fig.width=5,fig.align="center"}
gnad_plot <- ggplot(df1, aes(y=win_rate, x=Trait_Package, fill=Product_Stage_H,label = round(win_rate, 1)))+ coord_cartesian(ylim = c(0,80)) + geom_bar( stat="identity", position = "dodge",width = 0.5, color = "gray") +   
      geom_text(aes(x = Trait_Package, y = if_else(win_rate>0,win_rate+3,3)), 
    #  if_else(win_rate>0,win_rate+((max(win_rate)-min(win_rate))/2),
     #                                            ((max(win_rate)-min(win_rate))/2))),
                    #  if_else(win_rate_sls>0,win_rate_sls+5,5)), 
      position = position_dodge(width = 0.5), size =4, color = "black")+
      scale_fill_manual(name="", 
                    labels=c("PR"="Product","ND"="New Deploy"),
                    values=c("PR" = "goldenrod2","ND"= "lightgoldenrod2"))+
      ylab("% Win Rate")+
      geom_hline(yintercept=0,size=0.2) +
      ggtitle("Overall Win Rates vs Pioneer within Similar Trait Package")+
      theme_bw()+
      theme(strip.text.x = element_text(size = 5, face="bold",color= "blue3"),
            legend.title = element_text(size = 10),
            legend.text = element_text(size = 10),
            legend.key.size = unit(1, 'lines'),
            legend.position = ("bottom"),
            axis.title.x=element_blank(), 
            axis.text.x=element_text(angle = 0 , size = 10,face = "bold"),
            plot.title = element_text(size=10, face="bold", color= "black" , hjust = 0.5),
            plot.margin=unit(c(1,1,1,1), "cm"),
            panel.margin=unit(c(.5,.5,.5,.5), "cm"),
            plot.background = element_rect(colour = "black",size =0.5),
            axis.text.y=element_text(size=10, face = "bold"),
            axis.title.y=element_text(size=10,face = "bold"),
            panel.grid.major.x = element_blank(),
            panel.grid = element_line(colour ="gray",linetype = 2,size = 0.05))
print(gnad_plot)
```
\pagebreak
 
\Large __Breeding Performance vs Pioneer__
 
\vspace{0.5em}
 
<!-- \Large __`r current_year - 1` Above&Below Ground Comparisons __ -->
\subsection{Yield Advantage for All Bayer Above\&Below vs Pioneer Above\&Below by Product Stage \& Product RM}
 
\vspace{0.5em}
 
\large __Breeding PCM4 Trial Types using `r params$report_setting` day RM difference__
 
\vspace{1em}
```{r}
df2 <- subset(df,(df$Trait_Package == "Above&Below") )
 
df2[, Prod_RM_Group:= factor(Prod_RM_Group, ordered = T, levels = c("70", "75", "80", "85", "90","95", "100", "105", "110", "115", "120"))]
df2<- df2[order(df2$Prod_RM_Group),]
df2p<- df2[, c('adv','num_locations','unique_comparisons','ind_comparisons') := 
         list(mean(Yield_Diff, na.rm = TRUE), 
              length(unique(FIELD_NAME)),length(unique(paste(Product_H,Product_C))),
              length(Yield_Diff)),
       by = c('Prod_RM_Group','Product_Stage_H')]
df2p <- unique(df2p[, list(Prod_RM_Group, Product_Stage_H, adv,num_locations,unique_comparisons,ind_comparisons)])
# df2p <- filter(df2p, (num_locations <=20 |  (num_locations > 20 & ind_comparisons >10)) )
 
df2t <- df2[, c('adv','num_locations','unique_comparisons','ind_comparisons') := 
         list(mean(Yield_Diff, na.rm = TRUE), 
              length(unique(FIELD_NAME)),length(unique(paste(Product_H,Product_C))),
              length(Yield_Diff)),
       by = c('Prod_RM_Group')]
df2t <- unique(df2t[, list(Prod_RM_Group,adv,num_locations,unique_comparisons,ind_comparisons)])
# df2t <- filter(df2t, (num_locations <=20 |  (num_locations > 20 & ind_comparisons >10)) )
 
 
```
 
```{r fig.height=5,fig.width=5,fig.align="center"}
gnad_ab_plot <- breeding_rm_ps_plot(df2p) + ggtitle("Above&Below Ground YLD Advantage \n by Product RM Group")
print(gnad_ab_plot)
```
 
 
```{r}
df2t<- subset(df2t,select = -adv)
setnames(df2t,c("Product RM Group","Locations","Unique Comparisons","Individual Comparisons"))
if (nrow(df2t) == 0) {
  cat("No data available by Product RM and Protection")
} else {
  kable(df2t)%>% kable_styling(bootstrap_options=c("striped","hover","condensed","hold_position"),position = "center",stripe_color = "gray") %>%
  add_header_above(c("Above&Below" = 4), bold = T, background = "myblue3") %>%
         column_spec(2:3,width = "7em") %>%   column_spec(1,width = "7em",border_left = TRUE) %>%
         column_spec(4,width = "7em",border_right = TRUE) %>%  row_spec(0,bold = T)
}
 
```
 
\pagebreak
 
\Large __Breeding Performance vs Pioneer__
 
\vspace{0.5em}
 
<!-- \Large __`r current_year - 1` Above Ground Comparisons __ -->
\subsection{Yield Advantage for All Bayer Above vs Pioneer Above by Product Stage \& Product RM}
 
\vspace{0.5em}
 
\large __Breeding PCM4 Trial Types using `r params$report_setting` day RM difference__
 
\vspace{1em}
```{r}
df3 <- subset(df,(df$Trait_Package == "Above") )
df3[, Prod_RM_Group:= factor(Prod_RM_Group, ordered = T, levels = c("70", "75", "80", "85", "90","95", "100", "105", "110", "115", "120"))]
df3<- df3[order(df3$Prod_RM_Group),]
df3p<- df3[, c('adv','num_locations','unique_comparisons','ind_comparisons') := 
         list(mean(Yield_Diff, na.rm = TRUE), 
              length(unique(FIELD_NAME)),length(unique(paste(Product_H,Product_C))),
              length(Yield_Diff)),
       by = c('Prod_RM_Group','Product_Stage_H')]
df3p <- unique(df3p[, list(Prod_RM_Group, Product_Stage_H, adv,num_locations,unique_comparisons,ind_comparisons)])
# df3p <- filter(df3p, (num_locations <=20 |  (num_locations > 20 & ind_comparisons >10)) )
 
df3t <- df3[, c('adv','num_locations','unique_comparisons','ind_comparisons') :=
         list(mean(Yield_Diff, na.rm = TRUE),
              length(unique(FIELD_NAME)),length(unique(paste(Product_H,Product_C))),
              length(Yield_Diff)),
       by = c('Prod_RM_Group')]
df3t <- unique(df3t[, list(Prod_RM_Group,adv,num_locations,unique_comparisons,ind_comparisons)])
# df3t <- filter(df3t, (num_locations <=20 |  (num_locations > 20 & ind_comparisons >10)) )
 
```
 
```{r fig.height=5,fig.width=5,fig.align="center"}
gnad_a_plot <- breeding_rm_ps_plot(df3p) + ggtitle("Above Ground YLD Advantage \n by Product RM Group")
print(gnad_a_plot)
```
 
 
```{r}
df3t<- subset(df3t,select = -adv)
#df.gadtab$Prod_RM_Group <- as.factor(df.gadtab$Prod_RM_Group)
#df.gadtab <- df.gadtab[order(df.gadtab$Prod_RM_Group),]
setnames(df3t,c("Product RM Group","Locations","Unique Comparisons","Individual Comparisons"))
if (nrow(df3t) == 0) {
  cat("No data available by Product RM and Protection")
} else {
  kable(df3t)%>% kable_styling(bootstrap_options=c("striped","hover","condensed","hold_position"),position = "center",stripe_color = "gray") %>% 
  add_header_above(c("Above" = 4), bold = T, background = "myblue3") %>% 
         column_spec(2:3,width = "7em") %>%   column_spec(1,width = "7em",border_left = TRUE) %>% 
         column_spec(4,width = "7em",border_right = TRUE) %>%  row_spec(0,bold = T) 
}
 
```