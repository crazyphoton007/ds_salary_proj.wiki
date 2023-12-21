---
title: "NA Soy Commercial Product Performance Review"
subtitle: <h1>North America Soybeans</h1>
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
- \pretitle{\begin{center}\LARGE\includegraphics[width=4cm]{bayer_logo.png}\\[\bigskipamount]}
- \posttitle{\end{center}}
- \usepackage{fancyhdr}
- \pagestyle{fancy}
- \fancyhf{}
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
library(tinytex)
library(tidyverse)
library(readxl)
library(dplyr)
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


```{r results = 'hide'}
dftable <- s3read_using( FUN = read.csv,
                      bucket = "bay-breeding-np-nadit-635590664227",
                      object = "projects/nabd/commercial_report/comments_2020/soy_cm_report_comments.csv",
                      stringsAsFactors = FALSE)
dftable<-dftable[!apply(is.na(dftable[,2:8]) | dftable[,2:8] == "", 1, all),]
dftable <- dftable %>% filter(dftable$date == max(dftable$date))
dftable <- dftable %>% filter(dftable$timestamp == max(dftable$timestamp))
# write.csv(dftable,"soy_comments.csv",row.names = FALSE)
```

\tableofcontents


\pagebreak

```{r comment = NA, eval=params$include_comments, results='asis'}
text <- cat((strwrap(str_split(dftable[1, 2], "\n")[[1]], 90)),sep = "\n")
```


```{r Brand-Highlights-header, echo=FALSE, results='asis'}
if (params$include_comments) {
  cat("\\section{Brand Highlights}\n")
  cat("\\small\n\n")
}
```




```{r comments-section2, eval=params$include_comments, results='asis'}

if (params$include_comments) {
  cat("#### All Bayer Brands:\n")
}
text_to_print <- gsub("\\{", "\\\\{", str_split(dftable[1, 3], "\n")[[1]])
text_to_print <- gsub("\\}", "\\\\}", text_to_print)
cat("\\begin{verbatim}\n")
cat(strwrap(text_to_print, 90), sep = "\n")
cat("\\end{verbatim}\n")

```


```{r comments-section3, eval=params$include_comments, results='asis'}

if (params$include_comments) {
  cat("#### Asgrow:\n")
}
text_to_print <- gsub("\\{", "\\\\{", str_split(dftable[1, 4], "\n")[[1]])
text_to_print <- gsub("\\}", "\\\\}", text_to_print)
cat("\\begin{verbatim}\n")
cat(strwrap(text_to_print, 90), sep = "\n")
cat("\\end{verbatim}\n")

```


```{r comments-section4, eval=params$include_comments, results='asis'}

if (params$include_comments) {
  cat("#### Channel:\n")
}
text_to_print <- gsub("\\{", "\\\\{", str_split(dftable[1, 5], "\n")[[1]])
text_to_print <- gsub("\\}", "\\\\}", text_to_print)
cat("\\begin{verbatim}\n")
cat(strwrap(text_to_print, 90), sep = "\n")
cat("\\end{verbatim}\n")

```

```{r comments-section5, eval=params$include_comments, results='asis'}

if (params$include_comments) {
  cat("#### Regional Brands:\n")
}
text_to_print <- gsub("\\{", "\\\\{", str_split(dftable[1, 6], "\n")[[1]])
text_to_print <- gsub("\\}", "\\\\}", text_to_print)
cat("\\begin{verbatim}\n")
cat(strwrap(text_to_print, 90), sep = "\n")
cat("\\end{verbatim}\n")

```

```{r comments-section6, eval=params$include_comments, results='asis'}

if (params$include_comments) {
  cat("#### Regional Highlights:\n")
}
text_to_print <- gsub("\\{", "\\\\{", str_split(dftable[1, 7], "\n")[[1]])
text_to_print <- gsub("\\}", "\\\\}", text_to_print)
cat("\\begin{verbatim}\n")
cat(strwrap(text_to_print, 90), sep = "\n")
cat("\\end{verbatim}\n")

```


```{r comments-section7, eval=params$include_comments, results='asis'}

if (params$include_comments) {
  cat("#### Breeding Performance:\n")
}
text_to_print <- gsub("\\{", "\\\\{", str_split(dftable[1, 8], "\n")[[1]])
text_to_print <- gsub("\\}", "\\\\}", text_to_print)
cat("\\begin{verbatim}\n")
cat(strwrap(text_to_print, 90), sep = "\n")
cat("\\end{verbatim}\n")

```



\pagebreak

\center


\subsection{Commercial Brand Performance vs Competitor}

\vspace{0.3em}

\Large __North America Soybeans__

\vspace{0.07em}
\small

\begin{flushleft}
Below is the most recent Bayer Brand Advantage data for North America Soybeans based on commercial trials. \end{flushleft}
\begin{flushleft} The report provides a volume weighted measure of how Bayer branded commercial products perform relative to competitor commercial products in all types of commercial trials looking at like vs like as well as all vs all trait packages (RR2Xtend and XtendFlex). \end{flushleft}
\begin{flushleft} Analysis Methods: \end{flushleft}

  * Data comparisions generated for each test/location
  * All brand vs competitor comparisions at each location included, but limited to within +0.2/-0.2 days maturity based on the brand product RM
  * Yield advantages are weighted based on the occurance frequency of each comparison (comparisons with more locations add more to the overall advantage)
  * Data was utilized from all locations within the designated region or grouping
  * All commercial trial types with harvest data are included
  * Bars on graphs and rows in tables are only included if more than 4 locations of data is available
  * Yield difference greater or smaller than 15 bu/acre is removed
  
  
```{r fig.height=5,fig.width=5,fig.align="center"}
#######################Generating the bar color legend################
legend.loc=data.frame('Location_Range'=c('5-10','11-25','26-50','51-100','101 and up'), 'Color'=c("   ","   ","   ","   ","   "))

colnames.style = colnames_style(linewidth = 2,size = 10, fill = NA, linecolor = "grey80" )
tbody.style = tbody_style(size = 8, fill = NA, linewidth = 2, linecolor = 'grey80')
fillcolor=c("#D9DFE1","#C5DDEC","#81CFEB","#3E6AE1","#3100F5")

p.legend=ggtexttable(
  legend.loc, 
  rows = NULL, 
  theme=ttheme(
               colnames.style = colnames.style,
               tbody.style = tbody.style,
               padding = unit(c(1,1.4), "line")
               )
  )

for( i in 2:6){
  p.legend = table_cell_bg(p.legend, column =2, row = i, fill = fillcolor[i-1], color="grey80")
}

top=tableGrob("Bar Color Legend", 
              theme = ttheme_minimal(
                base_size = 12,
                padding = unit(c(1,1,1,1), "lines"),
                plot.margin= unit(c(1, 1, 1, 1), "lines"),
                core = list(fg_params=list(font=2))
                )
              )

grid.arrange(top=top,p.legend,nrow=2)
```

```{r}
#parameter controlling report axis range and label shift
y_axis_min <- -3
y_axis_max <- 5
y_label_shift <- 0.4
```

```{r}
# breeding win rate plot
generate_breeding_win_rate_by_protection <- function(dataframe) {
  gnad_plot <- ggplot(dataframe , aes(y=win_rate_sls, x=CM_Trait_H, fill=Product_Stage_H,label = round(win_rate_sls, 1)))+ coord_cartesian(ylim = c(0,80)) +
            geom_bar( stat="identity",position = position_dodge(preserve = "single"),width = 0.5, color = "gray") +
      geom_text(aes(x = CM_Trait_H, y = if_else(win_rate_sls>0,win_rate_sls+3,3)),
      position = position_dodge(width = 0.5), size =5, color = "black")+
      scale_fill_manual(name="Product type",
                    labels=c("PR"="Product","ND"="New Deploy"),
                    values=c("PR" = "goldenrod2","ND"= "lightgoldenrod2"))+
      ylab("% Win Rate")+
      geom_hline(yintercept=0,size=0.2) +
      theme_bw()+
      theme(strip.text.x = element_text(size = 5, face="bold",color= "blue3"),
            legend.title = element_text(size = 10),
            legend.text = element_text(size = 10),
            legend.key.size = unit(1, 'lines'),
            legend.position = ("bottom"),
            axis.title.x=element_blank(),
            axis.text.x=element_text(angle = 0 , size = 10,face = "bold",vjust = 0.5),
            plot.title = element_text(size=8, face="bold", color= "black" , hjust = 0.5),
            plot.margin=unit(c(1,1,1,1), "cm"),
            panel.spacing=unit(c(.5,.5,.5,.5), "cm"),
            plot.background = element_rect(colour = "black",size =0.5),
            axis.text.y=element_text(size=10, face = "bold"),
            axis.title.y=element_text(size=10,face = "bold"),
            panel.grid.major = element_blank(),
            panel.grid = element_line(colour ="gray",linetype = 2,size = 0.05))
}


# breeding product rm plot
generate_breeding_yield_advantage_by_productRM <- function(dataframe, ymin = y_axis_min, ymax = y_axis_max, shift = y_label_shift) {
  gnad_plot1 <- ggplot(dataframe , aes(y=yld_delta, x=Prod_RM_Group, fill=Product_Stage_H,label = round(yld_delta, 1)))+coord_cartesian(ylim = c(ymin, ymax)) +
      geom_bar(stat="identity",position = position_dodge(preserve = "single"),width = 0.5, color = "gray") +
      geom_text(aes(x = Prod_RM_Group, y = if_else(yld_delta>=0,yld_delta+shift, yld_delta-shift)),
      position = position_dodge(width = 0.6), size = 2, color = "black")+
      scale_fill_manual(name="Product type",
                    labels=c("PR"="Product","ND"="New Deploy"),
                    values=c("PR" = "navy","ND"= "slategray2"))+
      ylab("YLD Delta")+
      geom_hline(yintercept=0,size=0.2) +
      theme_bw()+
      theme(strip.text.x = element_text(size = 5, face="bold",color= "blue3"),
            legend.title = element_text(size = 10),
            legend.text = element_text(size = 10),
            legend.key.size = unit(1, 'lines'),
            legend.position = ("bottom"),
            axis.title.x=element_blank(),
            axis.text.x=element_text(angle = 0 , size = 10,face = "bold",vjust = 0.5),
            plot.title = element_text(size=10, face="bold", color= "black" , hjust = 0.5),
            plot.margin=unit(c(1,1,1,1), "cm"),
            panel.spacing=unit(c(.5,.5,.5,.5), "cm"),
            plot.background = element_rect(colour = "black",size =1),
            axis.text.y=element_text(size=10, face = "bold"),
            axis.title.y=element_text(size=10),
            panel.grid.major = element_blank(),
            panel.grid = element_line(colour ="gray",linetype = 2,size = 0.05))
} 

# breeding product rm table
generate_breeding_locations_by_productRM_table <- function(dataframe, title = NULL) {
  genadvPS <- dataframe
  genadvPS<- genadvPS[order(genadvPS$Prod_RM_Group),]
  genadvPS <- genadvPS[,c(-2)]
  genadvPS [,2:4][is.na(genadvPS [,2:4])] <- " "
  setnames(genadvPS,c("Product RM Group","Locations","Unique Comparisons","Individual Comparisons"))
  if (nrow(genadvPS) == 0) {
    cat("No data available by Product RM")
  } else {
    my_header = c(4)
    names(my_header) = c(title)
    kable(genadvPS,row.names = FALSE)%>% kable_styling(bootstrap_options=c("striped","hover","condensed","center",full_width = F, font_size = 0.5)) %>% 
      add_header_above(my_header, bold = T, background = "myblue3") %>% 
           column_spec(2:3,width = "8em") %>%   column_spec(1,width = "8em",border_left = TRUE) %>% 
           column_spec(4,width = "8em",border_right = TRUE) %>%  row_spec(0,bold = T) 
  }
}


# commercial sales region plot
df_SR_name <- data.frame("REGION_NAME" = c("South & East Coast","Central Plains","Eastern Corn Belt","Illinois","Midwest","MN/WI","Northern Plains","West","Total"), 
                        "SR_Name" = c("S&E_Coast","C_Plain","E_Belt","IL","Midwest","MN/WI","N_Plain","West","Total"))
df_SR_name$SR_Name <- factor(df_SR_name$SR_Name, levels = c("C_Plain","E_Belt","IL","Midwest","MN/WI","N_Plain","S&E_Coast","West","Total"))
sls_plot = function(dataframe, ymin = y_axis_min, ymax = y_axis_max, shift = y_label_shift){
dataframe <- merge(df_SR_name,dataframe, by = "REGION_NAME")
dataframe <- subset(dataframe,select = -c(REGION_NAME))
dataframe$SR_Name <- factor(dataframe$SR_Name, levels = c("C_Plain","E_Belt","IL","Midwest","MN/WI","N_Plain","S&E_Coast","West","Total"))
p1<-  ggplot(dataframe , aes(y=yld_adv_sls, x=SR_Name, fill=comp_grp,label = round(yld_adv_sls, 1)))+ coord_cartesian(ylim = c(ymin,ymax)) +
      geom_bar( stat="identity", position = "dodge",width = 0.9, color = "black") +   
      geom_text(aes(x = SR_Name, y = if_else(yld_adv_sls>0,yld_adv_sls+shift,yld_adv_sls - shift)),
      position = position_dodge(width = 1), size = 4, color = "black")+
      scale_fill_manual(name="Comparision Group", 
      labels=c("1"="5-10","2"="11-25","3"="26-50","4"="51-100","5"="101 and up"),
      values=c("1" = "#D9DFE1","2"= "#C5DDEC", "3"="#81CFEB",      
                        "4"="#3E6AE1","5"= "#3100F5"))+
      ylab("Yield Advantage(bu/acre)")+
      geom_hline(yintercept=0) +
      theme_bw()+
      theme(strip.text.x = element_text(size = 5, face="bold",color= "blue3"),

            legend.position = ("none"),
            axis.title.x=element_blank(), 
            axis.text.x=element_text(angle = 60 , size = 20,face = "bold",vjust = 0.5),
            plot.title = element_text(size=30, face="bold", color= "royalblue3" , hjust = 0.5),
            plot.margin=unit(c(1,1,1,1), "cm"),
            panel.spacing=unit(c(.5,.5,.5,.5), "cm"),
            plot.background = element_rect(colour = "black",size =1),
            axis.text.y=element_text(size=20, face = "bold"),
            axis.title.y=element_text(size=25),
            panel.grid.major.x = element_blank(),
            panel.grid = element_line(colour ="gray",linetype = 2,size = 0.1))
return(p1)
}


y <- ggtitle(paste0(current_year, " Soy Yield Advantage \n by Sales Region"))
y.previous <- ggtitle(paste0(current_year - 1, " Soy Yield Advantage \n by Sales Region"))
y.three.years <- ggtitle(paste0(current_year - 3, "-", current_year, " Soy Yield Advantage \n by Sales Region"))

# commercial product rm plot
mat_plot = function(dataframe, ymin = y_axis_min, ymax = y_axis_max, shift = y_label_shift){
dataframe$Prod_RM_Group<- factor(dataframe$Prod_RM_Group, levels = c("00","0","1","2","3","4","5","6","7+", "Total"))
p2 <- ggplot(dataframe, aes(y=yld_adv_mat, x=Prod_RM_Group, fill=comp_grp_mat,label = round(yld_adv_mat, 1)))+ coord_cartesian(ylim = c(ymin,ymax)) +
  geom_bar(stat="identity", position = "dodge",width = 0.9, color = "black") +   
  geom_text(aes(x = Prod_RM_Group, y =  if_else(yld_adv_mat>0,yld_adv_mat+shift,yld_adv_mat-shift)),
  position = position_dodge(width = 1), size = 4, color = "black")+
  scale_fill_manual(name="Comparision Group", 
                    labels=c("1"="5-10","2"="11-25","3"="26-50","4"="51-100","5"="101 and up"),
                    values=c("1" = "#D9DFE1","2"= "#C5DDEC", "3"="#81CFEB",      
                        "4"="#3E6AE1","5"= "#3100F5"))+
  ylab("Yield Advantage(bu/acre)")+
  geom_hline(yintercept=0) +
  theme_bw()+
  theme(strip.text.x = element_text(size = 15, face="bold",color= "blue3"),
 
        legend.position = ("none"),
        axis.title.x=element_blank(), 
        axis.text.x=element_text(angle = 0 , size = 20, face = "bold"),
        plot.title = element_text(size=30, face="bold", color= "royalblue3" , hjust = 0.5),
        plot.margin=unit(c(1,1,1,1), "cm"),
        panel.spacing=unit(c(.5,.5,.5,.5), "cm"),
        plot.background = element_rect(colour = "black",size =1),
        axis.text.y=element_text(size=20, face = "bold"),
        axis.title.y=element_text(size=25),
        panel.grid.major.x = element_blank(),
        panel.grid = element_line(colour ="gray",linetype = 2,size = 0.1))

return(p2)
}

ym <- ggtitle(paste0(current_year, " Soy Yield Advantage \n by Maturity Group"))
ym.previous <- ggtitle(paste0(current_year - 1, " Soy Yield Advantage \n by Maturity Group"))
ym.three.years <- ggtitle(paste0(current_year - 3, "-", current_year, " Soy Yield Advantage \n by Maturity Group"))

# commercial product age plot
age_plot = function(dataframe, ymin = y_axis_min, ymax = y_axis_max, shift = y_label_shift){
dataframe$PROJECTED_AGE<- factor(dataframe$PROJECTED_AGE)
p3 <- ggplot(dataframe, aes(y=yld_adv_age, x=PROJECTED_AGE, fill=comp_grp,label = round(yld_adv_age, 1)))+ coord_cartesian(ylim = c(ymin,ymax)) +
  geom_bar(stat="identity", position = "dodge",width = 0.9, color = "black") +   
  geom_text(aes(x = PROJECTED_AGE, y =  if_else(yld_adv_age>0,yld_adv_age+shift, yld_adv_age - shift)),
  position = position_dodge(width = 1), size = 4, color = "black")+
  scale_fill_manual(name="Comparision Group", 
                    labels=c("1"="5-10","2"="11-25","3"="26-50","4"="51-100","5"="101 and up"),
                    values=c("1" = "#D9DFE1","2"= "#C5DDEC", "3"="#81CFEB",      
                        "4"="#3E6AE1","5"= "#3100F5"))+ 
  ylab("Yield Advantage(bu/acre)")+
  geom_hline(yintercept=0) +
  ggtitle(paste0(current_year, " Yield Advantage \n by Product Age"))+
  theme_bw()+
  theme(strip.text.x = element_text(size = 15, face="bold",color= "blue3"),
        legend.position = ("none"),
        axis.title.x=element_blank(), 
        axis.text.x=element_text(angle = 0 , size = 20, face = "bold"),
        plot.title = element_text(size=30, face="bold", color= "royalblue3" , hjust = 0.5),
        plot.margin=unit(c(1,1,1,1), "cm"),
        panel.spacing=unit(c(.5,.5,.5,.5), "cm"),
        plot.background = element_rect(colour = "black",size =1),
        axis.text.y=element_text(size=20, face = "bold"),
        axis.title.y=element_text(size=25),
        panel.grid.major.x = element_blank(),
        panel.grid = element_line(colour ="gray",linetype = 2,size = 0.1))

return(p3)
}

```


```{r}
# commercial sales region table
sls_table = function(dataframe,y){
  if(nrow(dataframe) == 0) {
    message <- paste0("No data available by sales region in ", y, ", number of location < 5")
  } else if(nrow(generate_summary_tables(dfS.three.years)$region) == 0 & y == paste0(current_year - 3, "-", current_year)) {
    message <- paste0("No data available by sales region in ", 
                 current_year - 3, "-", current_year, 
                 ", number of location < 5")
  } 
  else {
    dataframe$yld_adv_sls <- round(dataframe$yld_adv_sls,1) 
    dataframe$win_rate_sls <- round(dataframe$win_rate_sls,1)
    dataframe$check_yield <- round(dataframe$check_yield,1)
    dataframe <- merge(df_SR_name,dataframe, by = "REGION_NAME")
    dataframe <- subset(dataframe,select = -c(comp_grp,REGION_NAME))
    dataframe <- dataframe[order(dataframe$SR_Name),]
    h1 <- paste(y,"Sales Region Data",sep=" ")
    myheader <- c(h1 = 7)
    names(myheader) <- c(h1)
    setnames(dataframe,c("Sales Region","Yield Advantage","Win Percentage","Num of Comparisons","Comparisons Won","Num of Locs","Check Yield"))
    setcolorder(dataframe,c(1,6,4,5,7,2,3))
    last_row = nrow(dataframe)
    kable(dataframe,row.names = FALSE)%>% kable_styling(bootstrap_options = c("striped", "hover", "condensed","hold_position",full_width = F,stripe_color = "gray")) %>%
                          add_header_above(header = myheader, bold = T, background = "myblue3") %>% 
                             row_spec(0,bold = T) %>% row_spec(last_row,bold = TRUE,color = 'blue') %>% 
                             column_spec(2:4,width = "6em") %>%
                             column_spec(3,width = "7em") %>%
                             column_spec(5:6,width = "5.5em") %>%
                             column_spec(1,width = "8em",border_left = TRUE) %>%
                             column_spec(7,width = "5em",border_right = TRUE) 

  }
}

# commercial product rm plot
mat_table = function(dataframe,y){
  if(nrow(dataframe) == 0) {
    message <- paste0("No data available by product MG in ", y, ", number of location < 5")
  } else if(nrow(generate_summary_tables(dfS.three.years)$RM) == 0 & y == paste0(as.numeric(substr(y, 1, 4)) - 3, "-", substr(y, 1, 4))) {
    message <- paste0("No data available by product MG in ", 
                 current_year - 3, "-", current_year, 
                 ", number of location < 5")
    
  } else {
    h1 <- paste(y,"Product Maturity Group Data",sep=" ")
    myheader <- c(h1 = 7)
    names(myheader) <- c(h1)
    dataframe <- dataframe[order(dataframe$Prod_RM_Group),]
    dataframe$yld_adv_mat <- round(dataframe$yld_adv_mat,1) 
    dataframe$win_rate_mat <- round(dataframe$win_rate_mat,1)
    dataframe$check_yield_mat <- round(dataframe$check_yield_mat,1)
    dataframe <- subset(dataframe,select = -comp_grp_mat)
    setnames(dataframe,c("Product RM Group","Yield Advantage","Win Percentage","Num of Comparisons","Comparisons Won","Num of Locs","Check Yield"))
    setcolorder(dataframe,c(1,6,4,5,7,2,3))
    last_row = nrow(dataframe)
    kable(dataframe,row.names = FALSE)%>% kable_styling(bootstrap_options=c("striped","hover","condensed","hold_position",full_width = F, font_size = 0.3)) %>% 
    add_header_above(header = myheader, bold = T, background = "myblue3") %>% 
             column_spec(2:6,width = "6em") %>%   column_spec(1,width = "6em",border_left = TRUE) %>% column_spec(3,width = "7em") %>% 
             column_spec(7,width = "5em",border_right = TRUE) %>%  row_spec(0,bold = T) %>% row_spec(last_row,bold = TRUE,color = 'blue')
  } 

}


age_table = function(dataframe){
  if(nrow(dataframe) == 0) {
    message <- paste0("No data available by product Age in ", current_year, ", number of location < 5")
  } else {
    dataframe <- subset(dataframe,PROJECTED_AGE != "",select = -comp_grp)
    dataframe$PROJECTED_AGE <- as.factor(dataframe$PROJECTED_AGE)
    dataframe <- dataframe[order(dataframe$PROJECTED_AGE),]
    setnames(dataframe,c("Age","Yield Advantage","Win Percentage","Num of Comparisons","Comparisons Won","Num of Locs","Check Yield"))
    setcolorder(dataframe,c(1,6,4,5,7,2,3))
    
    header_name <- paste0(current_year, " Product Age Data")
    
    kable(dataframe,row.names = FALSE)%>% 
    kable_styling(bootstrap_options = c("striped", "hover", "condensed","hold_position",full_width = F,stripe_color = "gray")) %>%
    add_header_above(setNames(7, header_name), bold = T, background = "myblue3") %>% 
    row_spec(0,bold = T) %>% 
    column_spec(2:4,width = "6em") %>%
    column_spec(3,width = "7em") %>%
    column_spec(5:6,width = "5.5em") %>%
    column_spec(1,width = "3em",border_left = TRUE) %>%
    column_spec(7,width = "5em",border_right = TRUE)
  }
}

```

```{r}
# from raw data to summarized table
generate_summary_tables <- function(.df, age = FALSE) {
  setDT(.df)[, Prod_RM_Group := gsub("'", "", Prod_RM_Group)]
  .df.yld <- .df[Yld_Diff_Less15_flag == TRUE]
  .df.total <- list("Total",mean(.df.yld$Yield_Diff),(sum(.df.yld$Win_Lose)/length(.df.yld$Win_Lose)*100),
                 length(.df.yld$Yield_Diff),sum(.df.yld$Win_Lose),length(unique(.df.yld$BR_FIELD_NAME)),
                 mean(.df.yld$YIELD_H))
  .df.yld[,c('yld_adv_sls','win_rate_sls','data_points','comparisons_won','num_of_locations','check_yield') := 
         list(mean(Yield_Diff, na.rm = TRUE), 
              sum(Win_Lose)/length(Win_Lose)*100,
              length(Yield_Diff),sum(Win_Lose),length(unique(BR_FIELD_NAME)),mean(YIELD_H)),
          by = 'REGION_NAME']
  .df.sls <- unique(.df.yld[, list(REGION_NAME, yld_adv_sls,win_rate_sls, data_points,comparisons_won, num_of_locations, check_yield)])
  .df.sls <- rbind(.df.sls,.df.total)
  .df.sls$yld_adv_sls <- round(.df.sls$yld_adv_sls,1) 
  .df.sls$win_rate_sls <- round(.df.sls$win_rate_sls,1)
  .df.sls$check_yield <- round(.df.sls$check_yield,1)
  .df.sls <- .df.sls[num_of_locations >= 5]
  .df.sls[, comp_grp := as.character(cut(num_of_locations, breaks=c(5,11,26,51,100,999999999), include.lowest = TRUE, labels = c(1,2,3,4,5)))]
  
  .df.yld.mat <-.df.yld[,c('yld_adv_mat','win_rate_mat','data_points_mat','comparisons_won_mat','num_of_locations_mat',
  'check_yield_mat') := list(mean(Yield_Diff, na.rm = TRUE), 
                sum(Win_Lose)/length(Win_Lose)*100,
                length(Yield_Diff), sum(Win_Lose),length(unique(BR_FIELD_NAME)),mean(YIELD_H)),
            by = 'Prod_RM_Group']
  .df.mat <- unique(.df.yld.mat[,list(Prod_RM_Group, yld_adv_mat,win_rate_mat, data_points_mat,comparisons_won_mat, num_of_locations_mat,check_yield_mat)])
  .df.mat$yld_adv_mat <- round(.df.mat$yld_adv_mat,1) 
  .df.mat$win_rate_mat <- round(.df.mat$win_rate_mat,1)
  .df.mat$check_yield_mat <- round(.df.mat$check_yield_mat,1)
  .df.mat <- rbind(.df.mat,.df.total)
  .df.mat <- .df.mat[num_of_locations_mat >= 5]
  .df.mat[, comp_grp_mat := as.character(cut(num_of_locations_mat, breaks=c(5,11,26,51,100,999999999), include.lowest = TRUE, labels = c(1,2,3,4,5)))]
  
  if (age) {
    .df.age <-.df.yld[,c('yld_adv_age','win_rate_age','data_points_age','comparisons_won_age','num_of_locations_age',
'check_yield_age') := list(mean(Yield_Diff, na.rm = TRUE), 
              sum(Win_Lose)/length(Win_Lose)*100,
              length(Yield_Diff), sum(Win_Lose),length(unique(BR_FIELD_NAME)),mean(YIELD_H)),
          by = 'PROJECTED_AGE']
    .df.age <- .df.age[PROJECTED_AGE %in% c(0,1,2,3,4,5)]
    .df.age <- unique(.df.age[,list(PROJECTED_AGE, yld_adv_age,win_rate_age, data_points_age,comparisons_won_age, num_of_locations_age,check_yield_age)])
    .df.age$yld_adv_age <- round(.df.age$yld_adv_age,1) 
    .df.age$win_rate_age<- round(.df.age$win_rate_age,1)
    .df.age$check_yield_age <- round(.df.age$check_yield_age,1)
    .df.age <- .df.age[num_of_locations_age >= 5]
    .df.age[, comp_grp := as.character(cut(num_of_locations_age, breaks=c(5,11,26,51,100,999999999), include.lowest = TRUE, labels = c(1,2,3,4,5)))]
    return(list("region" = .df.sls, "RM" = .df.mat, "age" = .df.age))
  }
  return(list("region" = .df.sls, "RM" = .df.mat))
}
```

```{r}
# combined region, product rm, product age plot
region_rm_age_plots <- function(df_current_year, df_previous_year = NULL, df_three_years = NULL, current_year_region_title = y, previous_year_region_title = y.previous, three_years_region_title = y.three.years,current_year_rm_title = ym, previous_year_rm_title = ym.previous, three_years_rm_title = ym.three.years, ncols = 2, nrows = 3, years_display = 2) {
  if (years_display == 3) {
    grid.arrange(
    sls_plot(df_current_year$region) + current_year_region_title,
    sls_plot(df_previous_year$region) + previous_year_region_title,
    sls_plot(df_three_years$region) + three_years_region_title + theme(plot.title = element_text(size = 25, face = "bold")),
    mat_plot(df_current_year$RM) + current_year_rm_title,
    mat_plot(df_previous_year$RM) + previous_year_rm_title,
    mat_plot(df_three_years$RM) + three_years_rm_title + theme(plot.title = element_text(size = 25, face = "bold")),
    age_plot(df_current_year$age),
    nrow = nrows,
    ncol = ncols
  )
  } else if (years_display == 2) {
    grid.arrange(
    sls_plot(df_current_year$region) + current_year_region_title,
    sls_plot(df_previous_year$region) + previous_year_region_title,
    mat_plot(df_current_year$RM) + current_year_rm_title,
    mat_plot(df_previous_year$RM) + previous_year_rm_title,
    age_plot(df_current_year$age),
    nrow = nrows,
    ncol = ncols
  )
  } else if (years_display == 1) {
    grid.arrange(
      sls_plot(df_current_year$region) + current_year_region_title,
      mat_plot(df_current_year$RM) + current_year_rm_title,
      age_plot(df_current_year$age),
      nrow = nrows,
      ncol = ncols
    )
  } else {
    stop("years_display must in 1 or 2 or 3")
  }
  
}

# combined sales region, product rm, product age plot
region_rm_age_tables <- function(df_current_year, df_previous_year = NULL, df_three_years = NULL, current_year = NULL, previous_year = NULL, three_years = NULL, years_display = 2) 
  {
  
  
  if (is.null(current_year)) {
    current_year <- as.integer(substr(Sys.Date(), 1, 4))
      # current_year = 2025
  }
  
  if (is.null(previous_year)) {
    previous_year <- current_year - 1
  }

  if (is.null(three_years)) {
    three_years <- paste0(current_year - 3, "-", current_year)
  }
  
  if (years_display == 3) {
    list(region_current = sls_table(df_current_year$region, current_year),
  rm_current = mat_table(df_current_year$RM, current_year),
  region_previous = sls_table(df_previous_year$region, previous_year),
  rm_previous = mat_table(df_previous_year$RM, previous_year),
  region_three_years = sls_table(df_three_years$region, three_years),
  rm_three_years = mat_table(df_three_years$RM, three_years),
  age_current = age_table(df_current_year$age))
  }
  else if (years_display == 2) {
    list(region_current = sls_table(df_current_year$region, current_year),
  rm_current = mat_table(df_current_year$RM, current_year),
  region_previous = sls_table(df_previous_year$region, previous_year),
  rm_previous = mat_table(df_previous_year$RM, previous_year),
  age_current = age_table(df_current_year$age))
  } else if (years_display == 1) {
    list(
      region_current = sls_table(df_current_year$region, current_year),
      rm_current = mat_table(df_current_year$RM, current_year),
      age_current = age_table(df_current_year$age)
    )
  } else {
    stop("years_display must be in 1 or 2 or 3")
  }
  } 


```


\pagebreak

\Large __Asgrow vs Pioneer__


\subsection{`r current_year - 2`-`r current_year` Asgrow XtendFlex vs Pioneer ENLIST}

\vspace{0.5em}

\large __All Comm Trial Types using +0.2/-0.2 day RM difference__

\vspace{1em}

```{r}
dfS.asgrow.pioneer.rrxtendFlex.enlist <- dfS[BRAND_GROUP_H == 'Asgrow' & BRAND_GROUP_C == 'Pioneer' & CM_Trait_Group_H == 'XF' & CM_Trait_Group_C == 'ENLIST']
summary_tables_asgrow_pioneer_rrxtendFlex_enlist <- generate_summary_tables(dfS.asgrow.pioneer.rrxtendFlex.enlist, age = T)

dfS.asgrow.pioneer.rrxtendFlex.enlist.previous <- dfS.previous[BRAND_GROUP_H == 'Asgrow' & BRAND_GROUP_C == 'Pioneer' & CM_Trait_Group_H == 'XF' & CM_Trait_Group_C == 'ENLIST']
summary_tables_asgrow_pioneer_rrxtendFlex_enlist_previous <- generate_summary_tables(dfS.asgrow.pioneer.rrxtendFlex.enlist.previous)
```


```{r fig.height=21, fig.width=20}
region_rm_age_plots(df_current_year = summary_tables_asgrow_pioneer_rrxtendFlex_enlist, df_previous_year = summary_tables_asgrow_pioneer_rrxtendFlex_enlist_previous, years_display = 2, nrows = 3, ncols = 2)

```


```{r}

tables <- region_rm_age_tables(df_current_year = summary_tables_asgrow_pioneer_rrxtendFlex_enlist, df_previous_year = summary_tables_asgrow_pioneer_rrxtendFlex_enlist_previous, years_display = 2)

tables$region_current
tables$rm_current
tables$region_previous
tables$rm_previous
tables$age_current
```

\pagebreak

\Large __Channel vs Pioneer__


\subsection{`r current_year - 1`-`r current_year` Channel XtendFlex vs Pioneer ENLIST}

\vspace{0.5em}

\large __All Comm Trial Types using +0.2/-0.2 day RM difference__

\vspace{1em}

```{r}
dfS.channel.pioneer.rrxtendFlex.enlist <- dfS[BRAND_GROUP_H == 'Channel' & BRAND_GROUP_C == 'Pioneer' & CM_Trait_Group_H == 'XF' & CM_Trait_Group_C == 'ENLIST']
summary_tables_channel_pioneer_rrxtendFlex_enlist <- generate_summary_tables(dfS.channel.pioneer.rrxtendFlex.enlist, age = T)

dfS.channel.pioneer.rrxtendFlex.enlist.previous <- dfS.previous[BRAND_GROUP_H == 'Channel' & BRAND_GROUP_C == 'Pioneer' & CM_Trait_Group_H == 'XF' & CM_Trait_Group_C == 'ENLIST']
summary_tables_channel_pioneer_rrxtendFlex_enlist_previous <- generate_summary_tables(dfS.channel.pioneer.rrxtendFlex.enlist.previous, age = T)
```

```{r fig.height=21, fig.width=20}
region_rm_age_plots(df_current_year = summary_tables_channel_pioneer_rrxtendFlex_enlist, df_previous_year = summary_tables_channel_pioneer_rrxtendFlex_enlist_previous)
```

```{r}

tables <- region_rm_age_tables(df_current_year = summary_tables_channel_pioneer_rrxtendFlex_enlist, df_previous_year = summary_tables_channel_pioneer_rrxtendFlex_enlist_previous, years_display = 2)
tables$region_current
tables$rm_current
tables$region_previous
tables$rm_previous
tables$age_current
```

<!-- newly added in 2022 -->
\pagebreak



\subsection{`r current_year - 2`-`r current_year` Asgrow XtendFlex vs Syngenta ENLIST}

\vspace{0.5em}

\large __All Comm Trial Types using +0.2/-0.2 day RM difference__

\vspace{1em}

```{r}
dfS.asgrow.syngenta.rrxtendFlex.enlist <- dfS[BRAND_GROUP_H == 'Asgrow' & BRAND_GROUP_C == 'Syngenta' & CM_Trait_Group_H == 'XF' & CM_Trait_Group_C == 'ENLIST']
summary_tables_asgrow_syngenta_rrxtendFlex_enlist <- generate_summary_tables(dfS.asgrow.syngenta.rrxtendFlex.enlist, age = T)
dfS.asgrow.syngenta.rrxtendFlex.enlist.previous <- dfS.previous[BRAND_GROUP_H == 'Asgrow' & BRAND_GROUP_C == 'Syngenta' & CM_Trait_Group_H == 'XF' & CM_Trait_Group_C == 'ENLIST']
summary_tables_asgrow_syngenta_rrxtendFlex_enlist_previous <- generate_summary_tables(dfS.asgrow.syngenta.rrxtendFlex.enlist.previous)

```

```{r fig.height=21, fig.width=20}
region_rm_age_plots(df_current_year = summary_tables_asgrow_syngenta_rrxtendFlex_enlist, df_previous_year = summary_tables_asgrow_syngenta_rrxtendFlex_enlist_previous, years_display = 2, nrows = 3, ncols = 2)

```


```{r}

tables <- region_rm_age_tables(df_current_year = summary_tables_asgrow_syngenta_rrxtendFlex_enlist, df_previous_year = summary_tables_asgrow_syngenta_rrxtendFlex_enlist_previous, years_display = 2)
tables$region_current
tables$rm_current
tables$region_previous
tables$rm_previous
tables$age_current
```

\pagebreak


\subsection{`r current_year - 2`-`r current_year` Asgrow XtendFlex vs Stine ENLIST}


\vspace{0.5em}

\large __All Comm Trial Types using +0.2/-0.2 day RM difference__

\vspace{1em}

```{r}
dfS.asgrow.stine.rrxtendFlex.enlist <- dfS[BRAND_GROUP_H == 'Asgrow' & BRAND_NAME_C == 'STINE' & CM_Trait_Group_H == 'XF' & CM_Trait_Group_C == 'ENLIST']
summary_tables_asgrow_stine_rrxtendFlex_enlist <- generate_summary_tables(dfS.asgrow.stine.rrxtendFlex.enlist, age = T)

dfS.asgrow.stine.rrxtendFlex.enlist.previous <- dfS.previous[BRAND_GROUP_H == 'Asgrow' & BRAND_NAME_C == 'STINE' & CM_Trait_Group_H == 'XF' & CM_Trait_Group_C == 'ENLIST']
summary_tables_asgrow_stine_rrxtendFlex_enlist_previous <- generate_summary_tables(dfS.asgrow.stine.rrxtendFlex.enlist.previous)
```

```{r fig.height=21, fig.width=20}
region_rm_age_plots(df_current_year = summary_tables_asgrow_stine_rrxtendFlex_enlist, df_previous_year = summary_tables_asgrow_stine_rrxtendFlex_enlist_previous)
```

```{r}

tables <- region_rm_age_tables(df_current_year = summary_tables_asgrow_stine_rrxtendFlex_enlist, df_previous_year = summary_tables_asgrow_stine_rrxtendFlex_enlist_previous, years_display = 2)
tables$region_current
tables$rm_current
tables$region_previous
tables$rm_previous
tables$age_current
```


\pagebreak

\subsection{MS Tech Distribution Brands (Alloy and Connect) E3 Performance by Sales Region \& Maturity Group}

\vspace{0.5em}

<!-- \Large __2020 All Trait Comparisons__ -->

\subsection{`r current_year` E3 vs All ENLIST Comparisons}

\vspace{0.5em}

\large __All Comm Trial Types using +0.2/-0.2 day RM difference__

\vspace{1em}

```{r}
dfS.ms_tech.enlist <- dfS[BRAND_GROUP_H == 'MS Tech' & CM_Trait_Group_C == 'ENLIST']
summary_tables_ms_tech_enlist <- generate_summary_tables(dfS.ms_tech.enlist, age = T)
```

```{r fig.height=21, fig.width=20}
region_rm_age_plots(df_current_year = summary_tables_ms_tech_enlist, years_display = 1, ncols = 3)

```

```{r}
tables <- region_rm_age_tables(df_current_year = summary_tables_ms_tech_enlist, years_display = 1)
tables$region_current
tables$rm_current
tables$age_current

```

\pagebreak

\Large __MS Tech vs Pioneer__


\subsection{`r current_year` E3 vs Pioneer ENLIST Comparisons}

\vspace{0.5em}

\large __All Comm Trial Types using +0.2/-0.2 day RM difference__

\vspace{1em}

```{r}
dfS.ms_tech.poineer.enlist <- dfS[BRAND_GROUP_H == 'MS Tech' & BRAND_GROUP_C == "Pioneer" & CM_Trait_Group_C == 'ENLIST']
summary_tables_ms_tech_poineer_enlist <- generate_summary_tables(dfS.ms_tech.poineer.enlist, age = T)
```


```{r fig.height=21, fig.width=20}
if(is.null(summary_tables_ms_tech_poineer_enlist)) {} else{
region_rm_age_plots(df_current_year = summary_tables_ms_tech_poineer_enlist, years_display = 1, ncols = 3)
}
```


```{r}
tables <- region_rm_age_tables(df_current_year = summary_tables_ms_tech_poineer_enlist, years_display = 1)
tables$region_current
tables$rm_current

tables$age_current

```

\pagebreak


\subsection{`r current_year - 3`-`r current_year` All Bayer vs All Competitor by Sales Region \& Maturity Group \& Product Age}

\vspace{0.5em}


\subsection{`r current_year - 3`-`r current_year` All Trait Comparisons (Bayer Brand only)}


\vspace{0.5em}

\large __All Comm Trial Types within +0.2/-0.2 day RM difference__ 

\vspace{1em}


```{r fig.height=21, fig.width=20}
dfS.bayerOnly <- dfS[BRAND_GROUP_H %in% c('Asgrow', 'Channel', 'Regional', 'Corn States')]
if(nrow(dfS.previous) == 0) {
  dfS.previous.bayerOnly <- dfS.previous
}else {
dfS.previous.bayerOnly <- dfS.previous[BRAND_GROUP_H %in% c('Asgrow', 'Channel', 'Regional', 'Corn States')]
}
dfS.dfS.three.years.bayerOnly <- dfS.three.years[BRAND_GROUP_H %in% c('Asgrow', 'Channel', 'Regional', 'Corn States')]

summary_tables_all_traits <- generate_summary_tables(dfS.bayerOnly, age = T)
summary_tables_all_traits_previous <- generate_summary_tables(dfS.previous.bayerOnly)
summary_tables_all_traits_three_years <- generate_summary_tables(dfS.dfS.three.years.bayerOnly)
region_rm_age_plots(df_current_year = summary_tables_all_traits, df_previous_year = summary_tables_all_traits_previous,
                    df_three_years = summary_tables_all_traits_three_years, years_display = 3, ncols = 3, nrows = 3)
```

\pagebreak

```{r}
tables <- region_rm_age_tables(df_current_year = summary_tables_all_traits, df_previous_year = summary_tables_all_traits_previous,
                               df_three_years = summary_tables_all_traits_three_years, years_display = 3)
tables$region_current
tables$rm_current
tables$region_previous
tables$rm_previous
tables$region_three_years
tables$rm_three_years
tables$age_current
```

<!-- Newly added in 2022 -->
\pagebreak


\Large __All Bayer vs All Competitor__



\subsection{`r current_year` All Bayer Xtend and XtendFlex Only Vs All Competitor ENLIST}


\vspace{0.5em}

\large __All Comm Trial Types using +0.2/-0.2 day RM difference__

\vspace{1em}


```{r}
dfS.bayerTwoTraits <- dfS[BRAND_GROUP_H %in% c('Asgrow', 'Channel', 'Regional', 'Corn States') & CM_Trait_Group_H %in% c('RR2X', 'XF') & CM_Trait_Group_C == 'ENLIST']
summary_tables_bayerTwoTraits <- generate_summary_tables(dfS.bayerTwoTraits, age = T)

```


```{r fig.height=21, fig.width=20}
region_rm_age_plots(df_current_year = summary_tables_bayerTwoTraits, years_display = 1, nrows = 3, ncols = 2)
```

\pagebreak
```{r echo = FALSE,message=FALSE, warning=FALSE}

tables <- region_rm_age_tables(df_current_year = summary_tables_bayerTwoTraits, years_display = 1)
tables$region_current
tables$rm_current
tables$age_current

```

\pagebreak


\Large __All Bayer vs All Competitor__


\subsection{`r current_year - 2`-`r current_year` All Bayer XtendFlex vs All Competitor ENLIST}


\vspace{0.5em}

\large __All Comm Trial Types using +0.2/-0.2 day RM difference__

\vspace{2em}

```{r}
dfS.rrxtendFles.enlist <- dfS[CM_Trait_Group_H == 'XF' & CM_Trait_Group_C == 'ENLIST']
summary_tables_RRXtendFlex_Enlist <- generate_summary_tables(dfS.rrxtendFles.enlist, age = T)
dfS.rrxtendFlex.enlist.previous <- dfS.previous[CM_Trait_Group_H == 'XF' & CM_Trait_Group_C == 'ENLIST']
summary_tables_RRXtendFlex_Enlist_previous <- generate_summary_tables(dfS.rrxtendFlex.enlist.previous)

```

```{r fig.height=21, fig.width=20}
region_rm_age_plots(df_current_year = summary_tables_RRXtendFlex_Enlist, df_previous_year = summary_tables_RRXtendFlex_Enlist_previous, years_display = 2, nrows = 3, ncols = 2)
```


\pagebreak
```{r}
tables <- region_rm_age_tables(df_current_year = summary_tables_RRXtendFlex_Enlist, df_previous_year = summary_tables_RRXtendFlex_Enlist_previous, years_display = 2)
tables$region_current
tables$rm_current
tables$region_previous
tables$rm_previous
tables$age_current
```


\pagebreak


\subsection{`r current_year - 3`-`r current_year` Asgrow vs All Competitor by Sales Region \& Maturity Group \& Product Age}

\subsection{`r current_year - 3`-`r current_year` All Trait Comparisons}


\vspace{0.5em}

\large __All Comm Trial Types using +0.2/-0.2 day RM difference__

\vspace{1em}

```{r}
dfS.asgrow <- dfS[BRAND_GROUP_H == 'Asgrow']
summary_tables_asgrow_all_traits <- generate_summary_tables(dfS.asgrow, age = T)
dfS.asgrow.previous <- dfS.previous[BRAND_GROUP_H == 'Asgrow']
summary_tables_asgrow_all_traits_previous <- generate_summary_tables(dfS.asgrow.previous)
dfS.asgrow.three.years <- dfS.three.years[BRAND_GROUP_H == 'Asgrow']
summary_tables_asgrow_all_traits_three_years <- generate_summary_tables(dfS.asgrow.three.years)
```

```{r fig.height=21, fig.width=20}
region_rm_age_plots(df_current_year = summary_tables_asgrow_all_traits, df_previous_year = summary_tables_asgrow_all_traits_previous, df_three_years = summary_tables_asgrow_all_traits_three_years, years_display = 3, nrows = 3, ncols = 3)
```

\pagebreak
```{r}
tables <- region_rm_age_tables(df_current_year = summary_tables_asgrow_all_traits, df_previous_year = summary_tables_asgrow_all_traits_previous, df_three_years = summary_tables_asgrow_all_traits_three_years, years_display = 3)
tables$region_current
tables$rm_current
tables$region_previous
tables$rm_previous
tables$region_three_years
tables$rm_three_years
tables$age_current
```



\pagebreak

\Large __Asgrow vs All Competitor__


\subsection{`r current_year - 2`-`r current_year` Asgrow XtendFlex vs All Competitor ENLIST}

\vspace{0.5em}

\large __All Comm Trial Types using +0.2/-0.2 day RM difference__

\vspace{1em}

```{r}
dfS.asgrow.rrxtendFlex.enlist <- dfS[BRAND_GROUP_H == 'Asgrow' & CM_Trait_Group_H == 'XF' & CM_Trait_Group_C == 'ENLIST']
summary_tables_asgrow_rrxtendFlex_enlist <- generate_summary_tables(dfS.asgrow.rrxtendFlex.enlist, age = T)
dfS.asgrow.rrxtendFlex.enlist.previous <- dfS.previous[BRAND_GROUP_H == 'Asgrow' & CM_Trait_Group_H == 'XF' & CM_Trait_Group_C == 'ENLIST']
summary_tables_asgrow_rrxtendFlex_enlist_previous <- generate_summary_tables(dfS.asgrow.rrxtendFlex.enlist.previous)
```

```{r fig.height=21, fig.width=20}

region_rm_age_plots(df_current_year = summary_tables_asgrow_rrxtendFlex_enlist, df_previous_year = summary_tables_asgrow_rrxtendFlex_enlist_previous, years_display = 2, nrows = 3, ncols = 2)
```

```{r}

tables <- region_rm_age_tables(df_current_year = summary_tables_asgrow_rrxtendFlex_enlist, df_previous_year = summary_tables_asgrow_rrxtendFlex_enlist_previous, years_display = 2)
tables$region_current
tables$rm_current
tables$region_previous
tables$rm_previous
tables$age_current
```



<!-- Newly added in 2022 -->
\pagebreak

\Large __Asgrow vs All Competitor__


\subsection{`r current_year` Asgrow top 10 vol products by Region Vs All Competitor ENLIST}

\vspace{0.5em}

\large __All Comm Trial Types using +0.2/-0.2 day RM difference__

\vspace{1em}

```{r}
dfS.asgrow.top10.enlist <- dfS[BRAND_GROUP_H == 'Asgrow' & Top10 == 'YES' & CM_Trait_Group_C == 'ENLIST']
summary_tables_asgrow_top10_enlist <- generate_summary_tables(dfS.asgrow.top10.enlist, age = T)

```

```{r fig.height=11, fig.width=20}
region_rm_age_plots(df_current_year = summary_tables_asgrow_top10_enlist, years_display = 1, nrows = 1, ncols = 3)

```

```{r}
tables <- region_rm_age_tables(df_current_year = summary_tables_asgrow_top10_enlist, years_display = 1)
tables$region_current
tables$rm_current
tables$age_current

```


\pagebreak


\subsection{`r current_year - 3`-`r current_year` Asgrow vs Pioneer by Sales Region \& Maturity Group \& Product Age}

\vspace{0.5em}

\subsection{`r current_year - 3`-`r current_year` All Trait Comparisons}


\vspace{0.5em}

\large __All Comm Trial Types using +0.2/-0.2 day RM difference__

\vspace{1em}


```{r}
dfS.asgrow.pioneer.all.traits <- dfS[BRAND_GROUP_H == 'Asgrow' & BRAND_GROUP_C == 'Pioneer']
summary_tables_asgrow_pioneer_all_traits <- generate_summary_tables(dfS.asgrow.pioneer.all.traits, age = T)
dfS.asgrow.pioneer.all.traits.previous <- dfS.previous[BRAND_GROUP_H == 'Asgrow' & BRAND_GROUP_C == 'Pioneer']
summary_tables_asgrow_pioneer_all_traits_previous <- generate_summary_tables(dfS.asgrow.pioneer.all.traits.previous)
dfS.asgrow.pioneer.all.traits.three.years <- dfS.three.years[BRAND_GROUP_H == 'Asgrow' & BRAND_GROUP_C == 'Pioneer']
summary_tables_asgrow_pioneer_all_traits_three_years <- generate_summary_tables(dfS.asgrow.pioneer.all.traits.three.years)
```

```{r fig.height=21, fig.width=20}
region_rm_age_plots(df_current_year = summary_tables_asgrow_pioneer_all_traits, df_previous_year = summary_tables_asgrow_pioneer_all_traits_previous, df_three_years = summary_tables_asgrow_pioneer_all_traits_three_years, years_display = 3, ncols = 3, nrows = 3)
```


\pagebreak
```{r}
tables <- region_rm_age_tables(df_current_year = summary_tables_asgrow_pioneer_all_traits, df_previous_year = summary_tables_asgrow_pioneer_all_traits_previous, df_three_years = summary_tables_asgrow_pioneer_all_traits_three_years, years_display = 3)
tables$region_current
tables$rm_current
tables$region_previous
tables$rm_previous
tables$region_three_years
tables$rm_three_years
tables$age_current
```




<!-- Newly added in 2022 -->
\pagebreak

\Large __Asgrow vs Pioneer__


\subsection{`r current_year` Asgrow top 10 vol products by Region Vs Pioneer ENLIST}



\vspace{0.5em}

\large __All Comm Trial Types using +0.2/-0.2 day RM difference__

\vspace{1em}

```{r}
dfS.asgrow.top10.pioneer.enlist <- dfS[BRAND_GROUP_H == 'Asgrow' & Top10 == 'YES' & BRAND_GROUP_C == 'Pioneer' & CM_Trait_Group_C == 'ENLIST']
summary_tables_asgrow_top10_pioneer_enlist <- generate_summary_tables(dfS.asgrow.top10.pioneer.enlist, age = T)

```

```{r fig.height=11, fig.width=20}
region_rm_age_plots(df_current_year = summary_tables_asgrow_top10_pioneer_enlist, years_display = 1, nrows = 1, ncols = 3)

```

```{r}
tables <- region_rm_age_tables(df_current_year = summary_tables_asgrow_top10_pioneer_enlist, years_display = 1)
tables$region_current
tables$rm_current
tables$age_current

```


\pagebreak


\subsection{`r current_year - 2`-`r current_year` Asgrow vs Syngenta by Sales Region \& Maturity Group \& Product Age}



\vspace{0.5em}



\pagebreak

\subsection{`r current_year - 2`-`r current_year` Asgrow vs Brevant by Sales Region \& Maturity Group \& Product Age}

\vspace{0.5em}

\subsection{`r current_year - 2`-`r current_year` Asgrow XtendFlex vs Brevant ENLIST}

\vspace{0.5em}

\large __All Comm Trial Types using +0.2/-0.2 day RM difference__

\vspace{1em}

```{r}
dfS.asgrow.brevant.rrxtendFlex.enlist <- dfS[BRAND_GROUP_H == 'Asgrow' & (BRAND_NAME_C == 'MYCOGEN' | BRAND_NAME_C == "BREVANT") & CM_Trait_Group_H == 'XF' & CM_Trait_Group_C == 'ENLIST']
summary_tables_asgrow_brevant_rrxtendFlex_enlist <- generate_summary_tables(dfS.asgrow.brevant.rrxtendFlex.enlist, age = T)

dfS.asgrow.brevant.rrxtendFlex.enlist.previous <- dfS.previous[BRAND_GROUP_H == 'Asgrow' & (BRAND_NAME_C == 'MYCOGEN' | BRAND_NAME_C == "BREVANT") & CM_Trait_Group_H == 'XF' & CM_Trait_Group_C == 'ENLIST']
summary_tables_asgrow_brevant_rrxtendFlex_enlist_previous <- generate_summary_tables(dfS.asgrow.brevant.rrxtendFlex.enlist.previous)
```

```{r fig.height=21, fig.width=20}
region_rm_age_plots(df_current_year = summary_tables_asgrow_brevant_rrxtendFlex_enlist, df_previous_year = summary_tables_asgrow_brevant_rrxtendFlex_enlist_previous)
```


```{r}

tables <- region_rm_age_tables(df_current_year = summary_tables_asgrow_brevant_rrxtendFlex_enlist, df_previous_year = summary_tables_asgrow_brevant_rrxtendFlex_enlist_previous, years_display = 2)
tables$region_current
tables$rm_current
tables$region_previous
tables$rm_previous
tables$age_current
```


\pagebreak

\subsection{`r current_year - 2`-`r current_year` Asgrow vs Stine by Sales Region \& Maturity Group \& Product Age}

\pagebreak


\vspace{0.5em}

\subsection{`r current_year - 3`-`r current_year` Channel vs All Competitor by Sales Region \& Maturity Group \& Product Age}


\vspace{0.5em}


\subsection{`r current_year - 3`-`r current_year` All Trait Comparisons}

\vspace{0.5em}

\large __All Comm Trial Types using +0.2/-0.2 day RM difference__

\vspace{1em}

```{r}
dfS.channel.all.traits <- dfS[BRAND_GROUP_H == 'Channel']
summary_tables_channel_all_traits <- generate_summary_tables(dfS.channel.all.traits, age = T)
dfS.channel.all.traits.previous <- dfS.previous[BRAND_GROUP_H == 'Channel']
summary_tables_channel_all_traits_previous <- generate_summary_tables(dfS.channel.all.traits.previous)
dfS.channel.all.traits.three.years <- dfS.three.years[BRAND_GROUP_H == 'Channel']
summary_tables_channel_all_traits_three_years <- generate_summary_tables(dfS.channel.all.traits.three.years)
```

```{r fig.height=21,fig.width=20}
region_rm_age_plots(df_current_year = summary_tables_channel_all_traits, df_previous_year = summary_tables_channel_all_traits_previous, df_three_years = summary_tables_channel_all_traits_three_years, years_display = 3, ncols = 3, nrows = 3)
```

\pagebreak
```{r}
tables <- region_rm_age_tables(df_current_year = summary_tables_channel_all_traits, df_previous_year = summary_tables_channel_all_traits_previous, df_three_years = summary_tables_channel_all_traits_three_years, years_display = 3)
tables$region_current
tables$rm_current
tables$region_previous
tables$rm_previous
tables$region_three_years
tables$rm_three_years
tables$age_current
```


\pagebreak

\Large __Channel vs All Competitor__

\subsection{`r current_year - 1`-`r current_year` Channel XtendFlex vs All Competitor ENLIST}


\vspace{0.5em}

\large __All Comm Trial Types using +0.2/-0.2 day RM difference__

\vspace{1em}

```{r}
dfS.channel.rrxtendFlex.enlist <- dfS[BRAND_GROUP_H == 'Channel' & CM_Trait_Group_H == 'XF' & CM_Trait_Group_C == 'ENLIST']
summary_tables_channel_rrxtendFlex_enlist <- generate_summary_tables(dfS.channel.rrxtendFlex.enlist, age = T)
dfS.channel.rrxtendFlex.enlist.previous <- dfS.previous[BRAND_GROUP_H == 'Channel' & CM_Trait_Group_H == 'RR2X' & CM_Trait_Group_C == 'ENLIST']
summary_tables_channel_rrxtendFlex_enlist_previous <- generate_summary_tables(dfS.channel.rrxtendFlex.enlist.previous)
```


```{r fig.height=21, fig.width=20}
region_rm_age_plots(df_current_year = summary_tables_channel_rrxtendFlex_enlist, df_previous_year = summary_tables_channel_rrxtendFlex_enlist_previous)
```


\pagebreak
```{r}
tables <- region_rm_age_tables(df_current_year = summary_tables_channel_rrxtendFlex_enlist, df_previous_year = summary_tables_channel_rrxtendFlex_enlist_previous, years_display = 2)
tables$region_current
tables$rm_current
tables$region_previous
tables$rm_previous
tables$age_current
```

\pagebreak

\Large __Channel vs All Competitor__


\subsection{`r current_year` Channel Top 10 Volume Products by Region Vs All Competitor ENLIST}



\vspace{0.5em}

\large __All Comm Trial Types using +0.2/-0.2 day RM difference__

\vspace{1em}

```{r}
dfS.top10.channel.rrxtendFlex.enlist <- dfS[BRAND_GROUP_H == 'Channel' & Top10 == 'YES' & CM_Trait_Group_C == 'ENLIST']
summary_tables_top10_channel_rrxtendFlex_enlist <- generate_summary_tables(dfS.top10.channel.rrxtendFlex.enlist, age = T)

```


```{r fig.height=11, fig.width=20}
region_rm_age_plots(df_current_year = summary_tables_top10_channel_rrxtendFlex_enlist, years_display = 1, nrows = 1, ncols = 3)
```


\pagebreak
```{r}
if(!is.null(nrow(summary_tables_top10_channel_rrxtendFlex_enlist))){
tables <- region_rm_age_tables(df_current_year = summary_tables_top10_channel_rrxtendFlex_enlist, years_display = 1)
tables$region_current
tables$rm_current

tables$age_current
}

```


\pagebreak


\subsection{`r current_year - 3`-`r current_year` Channel vs Pioneer by Sales Region \& Maturity Group \& Product Age}



\vspace{0.5em}

\subsection{`r current_year - 3`-`r current_year` All Trait Comparisons}

\vspace{0.5em}

\large __All Comm Trial Types using +0.2/-0.2 day RM difference__

\vspace{1em}

```{r}
dfS.channel.pioneer.all.traits <- dfS[BRAND_GROUP_H == 'Channel' & BRAND_GROUP_C == 'Pioneer']
summary_tables_channel_pioneer_all_traits <- generate_summary_tables(dfS.channel.pioneer.all.traits, age = T)
dfS.channel.pioneer.all.traits.previous <- dfS.previous[BRAND_GROUP_H == 'Channel' & BRAND_GROUP_C == 'Pioneer']
summary_tables_channel_pioneer_all_traits_previous <- generate_summary_tables(dfS.channel.pioneer.all.traits.previous)
dfS.channel.pioneer.all.traits.three.years <- dfS.three.years[BRAND_GROUP_H == 'Channel' & BRAND_GROUP_C == 'Pioneer']
summary_tables_channel_pioneer_all_traits_three_years <- generate_summary_tables(dfS.channel.pioneer.all.traits.three.years)
```


```{r fig.height=21, fig.width=20}
region_rm_age_plots(df_current_year = summary_tables_channel_pioneer_all_traits, df_previous_year = summary_tables_channel_pioneer_all_traits_previous, df_three_years = summary_tables_channel_pioneer_all_traits_three_years, years_display = 3, ncols = 3, nrows = 3)
```

\pagebreak
```{r}
tables <- region_rm_age_tables(df_current_year = summary_tables_channel_pioneer_all_traits, df_previous_year = summary_tables_channel_pioneer_all_traits_previous, df_three_years = summary_tables_channel_pioneer_all_traits_three_years, years_display = 3)
tables$region_current
tables$rm_current
tables$region_previous
tables$rm_previous
tables$region_three_years
tables$rm_three_years
tables$age_current
```


\pagebreak

\Large __Channel vs Pioneer__


\subsection{`r current_year` Channel Top 10 Volume Products by Region Vs Pioneer ENLIST}


\vspace{0.5em}

\large __All Comm Trial Types using +0.2/-0.2 day RM difference__

\vspace{1em}

```{r}
dfS.top10.channel.pioneer.rrxtendFlex.enlist <- dfS[BRAND_GROUP_H == 'Channel' & Top10 == 'YES' & BRAND_GROUP_C == 'Pioneer' & CM_Trait_Group_C == 'ENLIST']
summary_tables_top10_channel_pioneer_rrxtendFlex_enlist <- generate_summary_tables(dfS.top10.channel.pioneer.rrxtendFlex.enlist, age = T)

```


```{r fig.height=11, fig.width=20}
region_rm_age_plots(df_current_year = summary_tables_top10_channel_pioneer_rrxtendFlex_enlist, years_display = 1, nrows = 1, ncols = 3)
```


\pagebreak
```{r}
tables <- region_rm_age_tables(df_current_year = summary_tables_top10_channel_pioneer_rrxtendFlex_enlist, years_display = 1)
tables$region_current
tables$rm_current

tables$age_current

```


\pagebreak

\subsection{`r current_year - 3`-`r current_year` Regional vs All Alt(Including Pioneer) by Sales Region \& Maturity Group \& Product Age}


\vspace{0.5em}


\subsection{`r current_year - 3`-`r current_year` All Trait Comparisons}


\vspace{0.5em}

\large __All Comm Trial Types using +0.2/-0.2 day RM difference__

\vspace{1em}

```{r}
dfS.regional.targeted.all.traits <- dfS[BRAND_GROUP_H == 'Regional' & (BRAND_GROUP_C == 'All_Alt' | BRAND_GROUP_C %in% c("Pioneer", "Syngenta"))]
summary_tables_regional_targeted_all_traits <- generate_summary_tables(dfS.regional.targeted.all.traits, age = T)
dfS.regional.targeted.all.traits.previous <- dfS.previous[BRAND_GROUP_H == 'Regional' & (BRAND_GROUP_C == 'All_Alt' | BRAND_GROUP_C %in% c("Pioneer", "Syngenta")) ]
summary_tables_regional_targeted_all_traits_previous <- generate_summary_tables(dfS.regional.targeted.all.traits.previous)
dfS.regional.targeted.all.traits.three.years <- dfS.three.years[BRAND_GROUP_H == 'Regional' & (BRAND_GROUP_C == 'All_Alt' | BRAND_GROUP_C %in% c("Pioneer", "Syngenta")) ]
summary_tables_regional_targeted_all_traits_three_years <- generate_summary_tables(dfS.regional.targeted.all.traits.three.years)
```


```{r fig.height=21, fig.width=20}
region_rm_age_plots(df_current_year = summary_tables_regional_targeted_all_traits, df_previous_year = summary_tables_regional_targeted_all_traits_previous, df_three_years = summary_tables_regional_targeted_all_traits_three_years, years_display = 3, ncols = 3, nrows = 3)
```

\pagebreak
```{r}
tables <- region_rm_age_tables(df_current_year = summary_tables_regional_targeted_all_traits, df_previous_year = summary_tables_regional_targeted_all_traits_previous, df_three_years = summary_tables_regional_targeted_all_traits_three_years, years_display = 3)
tables$region_current
tables$rm_current
tables$region_previous
tables$rm_previous
tables$region_three_years
tables$rm_three_years
tables$age_current
```


\pagebreak

\Large __Regional vs All Alt(Including Pioneer)__


\subsection{`r current_year - 1`-`r current_year` Regional XtendFlex vs All Alt(Including Pioneer) ENLIST}


\vspace{0.5em}

\large __All Comm Trial Types using +0.2/-0.2 day RM difference__

\vspace{1em}

```{r}
dfS.regional.targeted.rrxtendFlex.enlist <- dfS[BRAND_GROUP_H == 'Regional' & (BRAND_GROUP_C == 'All_Alt' | BRAND_GROUP_C %in% c("Pioneer", "Syngenta")) & CM_Trait_Group_H == 'XF' & CM_Trait_Group_C == 'ENLIST']
summary_tables_regional_targeted_rrxtendFlex_enlist <- generate_summary_tables(dfS.regional.targeted.rrxtendFlex.enlist, age = T)

dfS.regional.targeted.rrxtendFlex.enlist.previous <- dfS.previous[BRAND_GROUP_H == 'Regional' & (BRAND_GROUP_C == 'All_Alt' | BRAND_GROUP_C %in% c("Pioneer", "Syngenta")) & CM_Trait_Group_H == 'XF' & CM_Trait_Group_C == 'ENLIST']
summary_tables_regional_targeted_rrxtendFlex_enlist_previous <- generate_summary_tables(dfS.regional.targeted.rrxtendFlex.enlist.previous)
```


```{r fig.height=21, fig.width=20}
region_rm_age_plots(df_current_year = summary_tables_regional_targeted_rrxtendFlex_enlist, df_previous_year = summary_tables_regional_targeted_rrxtendFlex_enlist_previous)
```


```{r}

tables <- region_rm_age_tables(df_current_year = summary_tables_regional_targeted_rrxtendFlex_enlist, df_previous_year = summary_tables_regional_targeted_rrxtendFlex_enlist_previous, years_display = 2)
tables$region_current
tables$rm_current
tables$region_previous
tables$rm_previous
tables$age_current
```

\pagebreak

\Large __Top Regional vs All Alt(Including Pioneer)__


\subsection{`r current_year` Regional Top 10 volume Products by Region Vs All Alt Competitor ENLIST}

\vspace{0.5em}

\large __All Comm Trial Types using +0.2/-0.2 day RM difference__

\vspace{1em}

```{r}
dfS.regional.top10.enlist <- dfS[BRAND_GROUP_H == 'Regional' & Top10 == 'YES' & (BRAND_GROUP_C == 'All_Alt' | BRAND_GROUP_C %in% c("Pioneer", "Syngenta")) & CM_Trait_Group_C == 'ENLIST']
summary_tables_regional_top10_enlist <- generate_summary_tables(dfS.regional.top10.enlist, age = T)


```


```{r fig.height=11, fig.width=20}
region_rm_age_plots(df_current_year = summary_tables_regional_top10_enlist, years_display = 1, nrows = 1, ncols = 3)

```


```{r}
tables <- region_rm_age_tables(df_current_year = summary_tables_regional_top10_enlist, years_display = 1)
tables$region_current
tables$rm_current
tables$age_current

```

\pagebreak

\Large __Top Regional vs Pioneer__


\subsection{`r current_year` Regional Top 10 volume Products by Region Vs Pioneer ENLIST}



\vspace{0.5em}

\large __All Comm Trial Types using +0.2/-0.2 day RM difference__

\vspace{1em}

```{r}
dfS.regional.top10.poineer.enlist <- dfS[BRAND_GROUP_H == 'Regional' & Top10 == 'YES' & BRAND_GROUP_C == "Pioneer" & CM_Trait_Group_C == 'ENLIST']
summary_tables_regional_top10_pioneer_enlist <- generate_summary_tables(dfS.regional.top10.poineer.enlist, age = T)


```


```{r fig.height=11, fig.width=20}
region_rm_age_plots(df_current_year = summary_tables_regional_top10_pioneer_enlist, years_display = 1, nrows = 1, ncols = 3)

```


```{r}
tables <- region_rm_age_tables(df_current_year = summary_tables_regional_top10_pioneer_enlist, years_display = 1)
tables$region_current
tables$rm_current
tables$age_current

```

\pagebreak

\center

\subsection{`r current_year` Bayer Breeding Performance}

\vspace{0.5em}

\Large __US Soybeans__

\small

\begin{flushleft} Below is the most recent Bayer Breeding Performance Report for US Soybeans based on PCM4 sets in breeding trials. \end{flushleft}
\begin{flushleft} The report provides a balanced measure of how Bayer commercial germplasm (launched products and new deploys) performs relative to Pioneer and Syngenta commercial germplasm in the Breeding PCM4 trials looking at like vs like trait packages (RR2Xtend and XtendFlex). \end{flushleft}
\begin{flushleft} Product Group Definitions:  \end{flushleft}

  * New Deploy - Product deployed from Breeding to Commercial in the previous year and is currently in Market Development trials for the first time.
  * Product - A Bayer variety being sold as part of the active commercial portfolio.

\begin{flushleft} Calculation Methods:  \end{flushleft}

  * Data Generated using a field level Head to Head analysis of the listed products
  * Comparisions limited to within +/- 0.2 relative maturity based on the product RM
  * The RM group advantage was calculated by a simple average of each individual comparision advantage within that RM product group
  * Comparisons were removed as outliers if their yield deviation value was greater than 15 or less than -15 bu/acre
  * Similar traits: For RR2Xtend, Bayer RR2Xtend products were compared to Pioneer and Syngenta RR2Xtend products. For XtendFlex, Bayer XtendFlex products were compared to all competitors’ RR2Xtend, Enlist and LL products


\pagebreak

\center

\LARGE __Breeding Performance vs Pioneer and Syngenta__

\vspace{0.5em}

\subsection{Overall Soybean Win Rates by Trait Package vs All Competitors in Breeding Trials}

\vspace{0.5em}

\large __Breeding PCM4 Trial Types using +0.2/-0.2 day RM difference__

\vspace{1em}

```{r}


dfS1<- s3read_using(FUN = read.csv,
              bucket = "bay-breeding-np-nadit-635590664227",
              object = "projects/nabd/commercial_report/NA_Soybean_P3_P4_ByField_H2H_Daily_2023.csv")
dfS1 <- as.data.table(dfS1)

dfS.usa <- dfS1[Product_Country_Flag == 'USA']
dfS.usa[, Prod_RM_Group := gsub("'", "", Prod_RM_Group)]
dfS.usa[, Prod_RM_Group := factor(Prod_RM_Group, levels = c("00","0","1","2","3","4","5","6","7+"))]
dfS.usa[, CM_Trait_H := factor(CM_Trait_H, levels = c("ENLIST E3","XF","RR2X","RR2Y2"))]
```

```{r fig.height=4,fig.width=5,fig.align="center"}
dfS.all <- dfS.usa[Brand_Abbrev_C %in% c('PIO','SYN')]
dfS.all[,c('win_rate_sls') :=sum(Win_Lose)/length(Win_Lose)*100,by = c('Product_Stage_H','CM_Trait_H') ]
dfS.all <- unique(dfS.all[,list(win_rate_sls,Product_Stage_H,CM_Trait_H)])
gnad_plot <- generate_breeding_win_rate_by_protection(dfS.all) + ggtitle("Overall Soybean Win Rates vs All Competitors across All Traits Package")
print(gnad_plot)
```

\pagebreak

\Large __Overall Soybean Win Rates by Trait Package vs Pioneer in Breeding Trials __
     
\vspace{1em}
 
```{r}
dfS.gad <- dfS.usa[CM_Trait_Matched_Flag == T & Brand_Abbrev_C == 'PIO']
dfS.gad[,c('win_rate_sls') :=sum(Win_Lose)/length(Win_Lose)*100,by = c('Product_Stage_H','CM_Trait_H') ]
dfS.gad <- unique(dfS.gad[,list(win_rate_sls,Product_Stage_H,CM_Trait_H)])
```
 
```{r fig.height=4,fig.width=5,fig.align="center"}
gnad_plot <- generate_breeding_win_rate_by_protection(dfS.gad) + ggtitle("Overall Soybean Win Rates vs Pioneer within Similar Traits Package")
print(gnad_plot)
```

\pagebreak
 
\LARGE __Yield Advantage for Bayer All traits(including MS Tech) vs All Competitors' across Traits__
 
\vspace{1em}
 
```{r}
dfS.gad1 <- copy(dfS.usa)
dfS.gad1[,c('yld_delta','num_locations','ind_comparisons','unique_comparisons')
         := list(mean(Yield_Diff),length(unique(FIELD_ID)),length(Yield_H),length(unique(paste(Product_H,Product_C)))),by =c('Prod_RM_Group','Product_Stage_H')]
df.gad <- unique(dfS.gad1[, list(Prod_RM_Group,Product_Stage_H,yld_delta,num_locations,ind_comparisons,unique_comparisons)])
dfS.gad1[,c('yld_delta','num_locations','unique_comparisons','ind_comparisons')
         := list(mean(Yield_Diff),length(unique(FIELD_ID)),length(unique(paste(Product_H,Product_C))),length(Yield_H)),by =c('Prod_RM_Group')]
df.gadtab <- unique(dfS.gad1[,list(Prod_RM_Group,yld_delta,num_locations,unique_comparisons,ind_comparisons)])
```
 
```{r fig.height=5,fig.width=6,fig.align="center" }
gnad_plot1 <- generate_breeding_yield_advantage_by_productRM(df.gad) + ggtitle("Soybean All Traits Product Performance vs All Competitors' across Traits")
print(gnad_plot1)
```
```{r fig.align="center"}
generate_breeding_locations_by_productRM_table(df.gadtab, title = "All Traits vs All Competitors' across Traits")
```

\pagebreak
 
\LARGE __Yield Advantage for Bayer All traits(including MS Tech) vs All Competitors' Similar Traits__
 
\vspace{1em}
 
```{r}
dfS.gad2 <- copy(dfS.usa)
dfS.gad2 <- dfS.gad2 %>% 
  filter(CM_Trait_Matched_Flag == T)
dfS.gad2[,c('yld_delta','num_locations','ind_comparisons','unique_comparisons')
         := list(mean(Yield_Diff),length(unique(FIELD_ID)),length(Yield_H),length(unique(paste(Product_H,Product_C)))),by =c('Prod_RM_Group','Product_Stage_H')]
df.gad1 <- unique(dfS.gad2[, list(Prod_RM_Group,Product_Stage_H,yld_delta,num_locations,ind_comparisons,unique_comparisons)])
dfS.gad2[,c('yld_delta','num_locations','unique_comparisons','ind_comparisons')
         := list(mean(Yield_Diff),length(unique(FIELD_ID)),length(unique(paste(Product_H,Product_C))),length(Yield_H)),by =c('Prod_RM_Group')]
df.gadtab1 <- unique(dfS.gad2[,list(Prod_RM_Group,yld_delta,num_locations,unique_comparisons,ind_comparisons)])
```
 
```{r fig.height=5,fig.width=6,fig.align="center" }
gnad_plot2 <- generate_breeding_yield_advantage_by_productRM(df.gad1) + ggtitle("Soybean All Traits Product Performance vs All Competitors' Similar Traits")
print(gnad_plot2)
```
 
```{r fig.align="center"}
generate_breeding_locations_by_productRM_table(df.gadtab1, title = "All Traits vs All Competitors' Similar Traits")
```

\pagebreak

\subsection{Yield Advantage for Bayer XtendFlex vs Pioneer ENLIST E3}

\vspace{0.5em}

\large __Breeding PCM4 Trial Types using +0.2/-0.2 day RM difference__

\vspace{1em}
```{r}
dfS.gad1 <- dfS.usa[CM_Trait_H == 'XF' & CM_Trait_C == "ENLIST E3" & BRAND_C == 'PIONEER']
dfS.gad1[,c('yld_delta','num_locations','ind_comparisons','unique_comparisons')
         := list(mean(Yield_Diff),length(unique(FIELD_ID)),length(Yield_H),length(unique(paste(Product_H,Product_C)))),by =c('Prod_RM_Group','Product_Stage_H')]
df.gad <- unique(dfS.gad1[, list(Prod_RM_Group,Product_Stage_H,yld_delta,num_locations,ind_comparisons,unique_comparisons)])
dfS.gad1[,c('yld_delta','num_locations','unique_comparisons','ind_comparisons')
         := list(mean(Yield_Diff),length(unique(FIELD_ID)),length(unique(paste(Product_H,Product_C))),length(Yield_H)),by =c('Prod_RM_Group')]
df.gadtab <- unique(dfS.gad1[,list(Prod_RM_Group,yld_delta,num_locations,unique_comparisons,ind_comparisons)])
```

```{r fig.height=5,fig.width=6,fig.align="center" }
gnad_plot1 <- generate_breeding_yield_advantage_by_productRM(df.gad) + ggtitle("Soybean XtendFlex Product Performance vs Pioneer ENLIST E3")
print(gnad_plot1)
```


```{r fig.align="center"}
generate_breeding_locations_by_productRM_table(df.gadtab, title = "XtendFlex vs Pioneer ENLIST E3")
```

\pagebreak

\subsection{Yield Advantage for Bayer XtendFlex vs All ENLIST E3}

\vspace{0.5em}

\large __Breeding PCM4 Trial Types using +0.2/-0.2 day RM difference__

\vspace{1em}
```{r}
dfS.gad1 <- dfS1[CM_Trait_H == 'XF' & CM_Trait_C == "ENLIST E3"]
dfS.gad1[,c('yld_delta','num_locations','ind_comparisons','unique_comparisons')
         := list(mean(Yield_Diff),length(unique(FIELD_ID)),length(Yield_H),length(unique(paste(Product_H,Product_C)))),by =c('Prod_RM_Group','Product_Stage_H')]
df.gad <- unique(dfS.gad1[, list(Prod_RM_Group,Product_Stage_H,yld_delta,num_locations,ind_comparisons,unique_comparisons)])
dfS.gad1[,c('yld_delta','num_locations','unique_comparisons','ind_comparisons')
         := list(mean(Yield_Diff),length(unique(FIELD_ID)),length(unique(paste(Product_H,Product_C))),length(Yield_H)),by =c('Prod_RM_Group')]
df.gadtab <- unique(dfS.gad1[,list(Prod_RM_Group,yld_delta,num_locations,unique_comparisons,ind_comparisons)])
```

```{r fig.height=5,fig.width=6,fig.align="center" }
gnad_plot1 <- generate_breeding_yield_advantage_by_productRM(df.gad) + ggtitle("Soybean XtendFlex Product Performance vs All ENLIST E3")
print(gnad_plot1)
```


```{r fig.align="center"}
generate_breeding_locations_by_productRM_table(df.gadtab, title = "XtendFlex vs All ENLIST E3")
```

\pagebreak
 
\LARGE __Yield Advantage for MS Tech ENLIST E3 vs Pioneer ENLIST E3__
 
\vspace{1em}

```{r}
dfS.gad5 <- dfS.usa[BRAND_C == 'PIONEER' & CM_Trait_C == 'ENLIST E3' & BRAND_H == 'MSTECH' & CM_Trait_C == "ENLIST E3"]

df.gad5.rm <- dfS.gad5[, .(yld_delta = mean(Yield_Diff), num_locations = length(unique(FIELD_ID)), ind_comparisons = length(Yield_H), unique_comparisons = length(unique(paste(Product_H,Product_C)))), by=c('Prod_RM_Group','Product_Stage_H')]

# add overall average
df.gad5.all <- dfS.gad5[, .(yld_delta = mean(Yield_Diff), num_locations = length(unique(FIELD_ID)), ind_comparisons = length(Yield_H), unique_comparisons = length(unique(paste(Product_H,Product_C)))), by='Product_Stage_H']
df.gad5.all$Prod_RM_Group <- 'Overall'

df.gad5 <- rbind(df.gad5.rm, df.gad5.all)

df.gadtab5 <- dfS.gad5[, .(yld_delta = mean(Yield_Diff), num_locations = length(unique(FIELD_ID)), ind_comparisons = length(Yield_H), unique_comparisons = length(unique(paste(Product_H,Product_C)))), by='Prod_RM_Group']

```
 
```{r fig.height=5,fig.width=6,fig.align="center" }
gnad_plot5 <- generate_breeding_yield_advantage_by_productRM(df.gad5) + ggtitle("Soybean MS Tech Product Performance vs Pioneer ENLIST E3")
print(gnad_plot5)
```
 
```{r fig.align="center"}
generate_breeding_locations_by_productRM_table(df.gadtab5, title = "MS Tech vs Pioneer ENLIST E3")
```

