library(rmarkdown)
library(aws.s3)
st=format(Sys.time(), "%b_%d_%Y")
outfile = paste0("NA_2022_Corn_Breeding_Performance_Report_",st, ".pdf")
rmarkdown::render("integrated-breeding-daily-file.Rmd", output_format = "pdf_document",
                  output_file = paste0('outputfiles_2023/breeding_2023/', outfile),
                  envir = new.env())
put_object(file=paste0('outputfiles_2023/breeding_2023/', outfile),
           bucket = "bay-breeding-np-nadit-635590664227/projects/nabd/commercial_report/corn/outputfiles/breeding_2022",
           object = outfile)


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
- \pretitle{\begin{center}\LARGE\includegraphics[width=4cm]{bayer_logo.png}\\[\bigskipamount]}
- \posttitle{\end{center}}
- \usepackage{fancyhdr}
- \pagestyle{fancy}
- \rhead{\includegraphics[width = .05\textwidth]{bayer_logo.png}}
- \fancyhead[CO,CE]{\textcolor{red}{Bayer Crop Science Confidential}}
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
#install.packages("gridExtra")
#install.packages("dplyr")
library(devtools)
#install.packages("ggpubr")
#install.packages("aws.s3")
#install_github("cvarrichio/rowr")
# install.packages('tinytex')
library(tinytex)
tinytex::install_tinytex(force =TRUE)
tinytex::tlmgr_update()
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
# library(rowr)
 
options(scipen=999) 
```
 
```{r}
#parameter controlling report axis range and label shift
y_axis_min <- -10
y_axis_max <- 20
y_label_shift <- 0.6
```
 
```{r}
breeding_rm_ps_plot <- function(dataframe, ymin = y_axis_min, ymax = y_axis_max, shift = y_label_shift) {
  gnad_ab_plot <- ggplot(dataframe, aes(y=adv, x=Prod_RM_Group, fill=Product_Stage_H))+ 
      geom_bar(stat="identity",position = position_dodge(preserve = "single"),width = 0.8, color = "gray") + coord_cartesian(ylim = c(ymin,ymax)) + 
      geom_text(aes(x = Prod_RM_Group, y =  if_else(adv>0,adv+shift,adv-shift),label=round(adv,1)),  
      #if_else(adv>0,adv+((max(adv)-min(adv))/50),((max(adv)-min(adv))/50)),label = round(adv, 1)),
      #position = position_dodge(width = 0.5), size =2, color = "black",hjust=0.3)+
    position = position_dodge(width = 0.8), size =3, color = "black",hjust=0.3)+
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
            panel.spacing=unit(c(.5,.5,.5,.5), "cm"),
            plot.background = element_rect(colour = "black",size =0.5),
            axis.text.y=element_text(size=10, face = "bold"),
            axis.title.y=element_text(size=10,face = "bold"),
            panel.grid.major.x = element_blank(),
            axis.text = element_text(size=23, face = "bold"),
            panel.grid = element_line(colour ="gray",linetype = 2,size = 0.05))
}
```
 
 
\small 
 
\begin{flushleft} Below is the most recent Bayer Breeding Performance Report for North America Corn based on PCM4 and CM trials. \end{flushleft}  
\begin{flushleft} The report provides a balanced measure of how Bayer commercial germplasm (launched products and new deploys) performs relative to Pioneer commercial germplasm in the Breeding PCM4 and CM trials looking at like vs like trait packages (Above Ground, Above and Below Ground).The report is "live" and runs every day with whatever data has been harvested to that point - on some days this can be as little as a single location in an RM - a table is provided to indicate the number of Locations represented in each product RM group for that day's report. 
Specific products included in each product RM group for the report are listed in the tables
at the end for reference. \end{flushleft}  
\begin{flushleft} Product Group Definitions:  \end{flushleft}
 
  * New Deploy - Product deployed from Breeding to Commercial in the previous year and is currently in Market Development trials for the first time.
  * Product - A Bayer corn hybrid being sold as part of the active commercial portfolio.  
  
\begin{flushleft} Analysis Methods:  \end{flushleft}
 
  * Data comparisions generated at the field level
  * Comparison between Pioneer's vs Bayer Products, limited to within +1/-3 days maturity based on the product RM
  * The RM group advantage was balanced by equally weighting each comparison result within the RM product group
  * Data was utilized from locations within the RM zone and the adjacent zones north and south
  * For RM Groups with > 20 harvested, individual comparisons with very limited (<10) locations harvested were removed from the analysis
  * Yield difference greater or less than 75 is removed
  * Difference between location RM and product RM greater or less than 5 is removed from analysis
 
\pagebreak
 
\center
 
\Large __Overall Corn Win Rates by Protection Package vs Pioneer in Breeding Trials__
 
\vspace{1em}
 
```{r}
df<- data.table(s3read_using(FUN = read.csv,
                             bucket = "bay-breeding-np-nadit-635590664227",
                             object = "projects/nabd/commercial_report/NA_Corn_P4_CM_ByField_H2H_Daily_2023.csv"))

df <- df[(RM_Diff_1_3_Flag == T | RM_Diff_1_3_Flag == 'TRUE')]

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
 
```{r fig.height=4,fig.width=5,fig.align="center"}
gnad_plot <- ggplot(df1, aes(y=win_rate, x=Trait_Package, fill=Product_Stage_H,label = round(win_rate, 1)))+ coord_cartesian(ylim = c(0,80)) + geom_bar( stat="identity", position = "dodge",width = 0.8, color = "gray") +   
      geom_text(aes(x = Trait_Package, y = if_else(win_rate>0,win_rate+5,5)), 
    #  if_else(win_rate>0,win_rate+((max(win_rate)-min(win_rate))/2),
     #                                            ((max(win_rate)-min(win_rate))/2))),
                    #  if_else(win_rate_sls>0,win_rate_sls+5,5)), 
      position = position_dodge(width = 0.8), size =4, color = "black")+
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
            panel.spacing=unit(c(.5,.5,.5,.5), "cm"),
            plot.background = element_rect(colour = "black",size =0.5),
            axis.text.y=element_text(size=10, face = "bold"),
            axis.title.y=element_text(size=10,face = "bold"),
            panel.grid.major.x = element_blank(),
            panel.grid = element_line(colour ="gray",linetype = 2,size = 0.05))
print(gnad_plot)
```
\pagebreak
 
\Large __Corn Above&Below Ground Product Performance vs Pioneer by Product RM Group__
 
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
 
\Large __Corn Above Ground Product Performance vs Pioneer by Product RM Group__
 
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
 
\pagebreak
 
\Large __Products in Above&Below Ground__
 
```{r}
df2 <- subset(df,(df$Trait_Package == "Above&Below"))
 
df2[, Prod_RM_Group:= factor(Prod_RM_Group, ordered = T, levels = c("70", "75", "80", "85", "90","95", "100", "105", "110", "115", "120"))]
df2<- df2[order(df2$Prod_RM_Group),]
```
 
 
```{r echo=FALSE, results='asis'}
    options(knitr.kable.NA = '')
df21 <- unique(df2[, list(Prod_RM_Group, Product_Stage_H, Product_H)])
 
df21 <- df21 %>%
  group_by(Prod_RM_Group, Product_Stage_H) %>%
  mutate(Product_H_combined = paste(Product_H, collapse = "\n")) %>%
  select(-Product_H ) %>%
  distinct() %>%
  ungroup()
 
df22 <- unique(df2[, list(Prod_RM_Group, Product_Stage_H, Product_C)])
df22 <- df22 %>%
  group_by(Prod_RM_Group, Product_Stage_H) %>%
  mutate(Product_C_combined = paste(Product_C, collapse = "\n")) %>%
  select(-Product_C ) %>%
  distinct() %>%
  ungroup()
 
df23 <- merge(df21,df22,by=c("Prod_RM_Group","Product_Stage_H"))
df24 <- df23[order(df23$Prod_RM_Group, df23$Product_Stage_H),]
rownames(df24) <- NULL
setnames(df24,c("Product RM Group","Product Type","Head","Comparison"))
if (nrow(df24) == 0) {
  cat("No data available by Product RM")
} else {
  kable(df24,longtable = TRUE)%>% 
      column_spec(2,width = "4em") %>%   column_spec(1,width = "7em",border_left = TRUE) %>% 
      column_spec(3,width = "7.5em") %>%
      column_spec(4,width = "7em",border_right = TRUE) %>%  row_spec(0,bold = T,color = 'blue') %>%  kable_styling(bootstrap_options=c("striped","hover","condensed","hold_position","repeat_header"),position = "center",stripe_color = "gray")  %>% kable_styling(latex_options = "repeat_header")
}
 
```
 
 
\pagebreak
 
\Large __Products in Above Ground Graphs__
 
```{r echo=FALSE, results='asis'}
    options(knitr.kable.NA = '')
df31 <- unique(df3[, list(Prod_RM_Group, Product_Stage_H, Product_H)])
df31 <- df31 %>%
  group_by(Prod_RM_Group, Product_Stage_H) %>%
  mutate(Product_H_combined = paste(Product_H, collapse = "\n")) %>%
  select(-Product_H ) %>%
  distinct() %>%
  ungroup()
 
df32 <- unique(df3[, list(Prod_RM_Group, Product_Stage_H, Product_C)])
df32 <- df32 %>%
  group_by(Prod_RM_Group, Product_Stage_H) %>%
  mutate(Product_C_combined = paste(Product_C, collapse = "\n")) %>%
  select(-Product_C ) %>%
  distinct() %>%
  ungroup()
 
df33 <- merge(df31,df32,by=c("Prod_RM_Group","Product_Stage_H"))
df34 <- df33[order(df33$Prod_RM_Group, df33$Product_Stage_H),]
rownames(df34) <- NULL
setnames(df34,c("Product RM Group","Product Type","Head","Comparison"))
if (nrow(df34) == 0) {
  cat("No data available by Product RM")
} else {
  kable(df34,longtable = TRUE)%>% 
         column_spec(2,width = "4em") %>%   column_spec(1,width = "7em",border_left = TRUE) %>% 
        column_spec(3,width = "7.5em") %>%
         column_spec(4,width = "7em",border_right = TRUE) %>%  row_spec(0,bold = T,color = 'blue') %>%  kable_styling(bootstrap_options=c("striped","hover","condensed","hold_position"),position = "center",stripe_color = "gray") %>% kable_styling(latex_options = "repeat_header")
}
 
```