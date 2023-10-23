---
title: "US Soybean Breeding Performance Review"
subtitle: <h1>US Soybeans</h1>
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
 
\small
 
\begin{flushleft} Below is the most recent Bayer Breeding Performance Report for US Soybeans based on PCM4 sets in breeding trials tested in US. \end{flushleft}  
\begin{flushleft} The report is meant to provide a broad early look at how Bayer commercial germplasm (launched products and new deploys) performs relative to Pioneer and Syngenta commercial germplasm in the Breeding PCM4 sets looking at like vs like trait packages (XtendFlex and RR2Xtend). The report is "live" and runs every day with whatever data has been harvested to that point - on some days this can be as little as a single location in an MG - a table is provided to indicate the number of Locations represented in each Product Maturity Group for that day's report.\end{flushleft}  
\begin{flushleft}Specific products included in each Product Maturity Group for the report are listed in the tables at the end for reference. \end{flushleft}
 
  * New Deploy - Product deployed from Breeding to Commercial in the previous year and is currently in Market Development trials for the first time.  
  * Product - A Bayer variety being sold as part of the active commercial portfolio.
  
\begin{flushleft} Calculation Methods:  \end{flushleft}
 
  * Data Generated using a field level Head to Head analysis of the listed products
  * Comparisions limited to within +/- 0.2 relative maturity based on the product RM
  * The RM group advantage was calculated by a simple average of each individual comparision advantage within that RM
group
  * Comparisons were removed as outliers if their yield deviation value was greater than 15 or less than -15 bu/acre
  * Similar traits: For XtendFlex, Bayer XF or MS Tech Enlist E3 products were compared to all competitors’ Enlist E3; For RR2Xtend, Bayer RR2X products were compared to Pioneer and Syngenta RR2X products
  
```{r}
#parameter controlling report axis range and label shift
y_axis_min <- -3
y_axis_max <- 6
y_label_shift <- 0.3
```
 
```{r}
# breeding win rate plot
generate_breeding_win_rate_by_protection <- function(dataframe) {
  gnad_plot <- ggplot(dataframe , aes(y=win_rate_sls, x=CM_Trait_H, fill=Product_Stage_H,label = round(win_rate_sls, 1)))+ coord_cartesian(ylim = c(0,80)) +
            geom_bar( stat="identity",position = position_dodge(preserve = "single"),width = 0.5, color = "gray") +
      geom_text(aes(x = CM_Trait_H, y = if_else(win_rate_sls>0,win_rate_sls+3,3)),
      position = position_dodge(width = 0.5), size =3, color = "black")+
      scale_fill_manual(name="Product type",
                    labels=c("PR"="Product","ND"="New Deploy"),
                    values=c("PR" = "goldenrod2","ND"= "lightgoldenrod2"))+
      ylab("% Win Rate")+
      geom_hline(yintercept=0,size=0.2) +
      theme_bw()+
    #  scale_y_continuous(minor_breaks = seq(0,3, 0.25), breaks = seq(0, 3, 0.5))+
      theme(strip.text.x = element_text(size = 5, face="bold",color= "blue3"),
            legend.title = element_text(size = 10),
            legend.text = element_text(size = 10),
          #  legend.background = element_rect(linetype = "solid",color="black"),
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
  gnad_plot1 <- ggplot(dataframe , aes(y=yld_delta, x=Prod_RM_Group, fill=Product_Stage_H,label = round(yld_delta, 1)))+ coord_cartesian(ylim = c(ymin,ymax)) +
      geom_bar(stat="identity",position = position_dodge(preserve = "single"),width = 0.5, color = "gray") +
      geom_text(aes(x = Prod_RM_Group, y = if_else(yld_delta>=0,yld_delta+shift, yld_delta-shift)),
        
      position = position_dodge(width = 0.6), size = 3, color = "black")+
      scale_fill_manual(name="Product type",
                    labels=c("PR"="Product","ND"="New Deploy"),
                    values=c("PR" = "navy","ND"= "slategray2"))+
      ylab("YLD Delta")+
      geom_hline(yintercept=0,size=0.2) +
      theme_bw()+
    #  scale_y_continuous(minor_breaks = seq(0,3, 0.25), breaks = seq(0, 3, 0.5))+
      theme(strip.text.x = element_text(size = 5, face="bold",color= "blue3"),
            legend.title = element_text(size = 10),
            legend.text = element_text(size = 10),
          # legend.background = element_rect(linetype = "solid",color="black"),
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
 
 
 
generate_breeding_locations_by_productRM_table <- function(dataframe, title = NULL) {
  genadvPS <- dataframe
  genadvPS<- genadvPS[order(genadvPS$Prod_RM_Group),]
  genadvPS <- genadvPS[,c(-2)]
  genadvPS [,2:4][is.na(genadvPS [,2:4])] <- " "
  setnames(genadvPS,c("RM Group","Locations","Unique Comparisons","Individual Comparisons"))
  if (nrow(genadvPS) == 0) {
    cat("No data available by Product RM")
  } else {
    my_header = c(4)
    names(my_header) = c(title)
    kable(genadvPS,row.names = FALSE)%>% kable_styling(bootstrap_options=c("striped","hover","condensed","center",full_width = F, font_size = 0.5)) %>% 
      add_header_above(my_header, bold = T, background = "myblue3") %>% 
      column_spec(1,width = "5em",border_left = TRUE) %>% 
      column_spec(2,width = "4em") %>%
      column_spec(2:3,width = "8em") %>%
      column_spec(4,width = "8em",border_right = TRUE) %>%  row_spec(0,bold = T) 
  }
}
 
 
generate_breeding_product_lists_by_productRM_table <- function(dataframe) {
  dfS.gad1 <- dataframe
  df21 <- unique(dfS.gad1[, list(Prod_RM_Group, Product_Stage_H, Product_H)])
 
  df21 <- df21 %>%
    group_by(Prod_RM_Group, Product_Stage_H) %>%
    mutate(Product_H_combined = paste(Product_H, collapse = "\n")) %>%
    select(-Product_H ) %>%
    distinct() %>%
    ungroup()
  
  df22 <- unique(dfS.gad1[, list(Prod_RM_Group, Product_Stage_H, Product_C)])
  
  df22 <- df22 %>%
    group_by(Prod_RM_Group, Product_Stage_H) %>%
    mutate(Product_C_combined = paste(Product_C, collapse = "\n")) %>%
    select(-Product_C ) %>%
    distinct() %>%
    ungroup()
  
  df23 <- merge(df21,df22,by=c("Prod_RM_Group","Product_Stage_H"))
  df24 <- df23[order(df23$Prod_RM_Group, df23$Product_Stage_H),]
  rownames(df24) <- NULL
  setnames(df24,c("RM Group","Product Type","Head","Comparison"))
  if (nrow(df24) == 0) {
    cat("No data available by product RM and product type")
  } else {
    kable(df24,longtable = TRUE)%>%
        column_spec(2,width = "4em") %>%   column_spec(1,width = "4em",border_left = TRUE) %>%
        column_spec(3,width = "8em") %>%
        column_spec(4,width = "8em",border_right = TRUE) %>%  row_spec(0,bold = T,color = 'blue') %>%  kable_styling(bootstrap_options=c("striped","hover","condensed","hold_position","repeat_header"),position = "center",stripe_color = "gray")  %>% kable_styling(latex_options = "repeat_header")
  }
}
 
 
pivot_yield_advantage_table <- function(dataframe) {
  new_dataframe <- dataframe %>% 
    select(Product_Stage_H, Prod_RM_Group, yld_delta) %>% 
    pivot_wider(names_from = Product_Stage_H, values_from = yld_delta) %>% 
    pivot_longer(cols = PR:ND, names_to = "Product_Stage_H", values_to = "yld_delta")
}
```
 
\pagebreak
\center
 
\Large __Overall Soybean Win Rates by Trait Package vs All Competitors in Breeding Trials - `r format(Sys.time(), '%m/%d/%y')`__
     
\vspace{1em}
 
```{r}
# Please make a copy of the data as your development data
dfS<- s3read_using(FUN = read.csv,
             bucket = "bay-breeding-np-nadit-635590664227",
             object = "projects/nabd/commercial_report/NA_Soybean_P3_P4_ByField_H2H_Daily_2023.csv")

dfS <- as.data.table(dfS)


dfS.usa <- dfS[Product_Country_Flag == 'USA']
dfS.usa[, Prod_RM_Group := gsub("'", "", Prod_RM_Group)]
dfS.usa[, Prod_RM_Group := factor(Prod_RM_Group, levels = c("00","0","1","2","3","4","5","6","7+"))]
dfS.usa[, CM_Trait_H := factor(CM_Trait_H, levels = c("ENLIST E3","XF","RR2X","RR2Y2"))]
```
 
```{r fig.height=4,fig.width=5,fig.align="center"}
# us products tested in US only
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

df.gad.rm <- dfS.gad1[, .(yld_delta = mean(Yield_Diff), num_locations = length(unique(FIELD_ID)), ind_comparisons = length(Yield_H), unique_comparisons = length(unique(paste(Product_H,Product_C)))), by=c('Prod_RM_Group','Product_Stage_H')]

# add overall average
df.gad.all <- dfS.gad1[, .(yld_delta = mean(Yield_Diff), num_locations = length(unique(FIELD_ID)), ind_comparisons = length(Yield_H), unique_comparisons = length(unique(paste(Product_H,Product_C)))), by='Product_Stage_H']
df.gad.all$Prod_RM_Group <- 'Overall'

df.gad <- rbind(df.gad.rm, df.gad.all)

df.gadtab <- dfS.gad1[, .(yld_delta = mean(Yield_Diff), num_locations = length(unique(FIELD_ID)), ind_comparisons = length(Yield_H), unique_comparisons = length(unique(paste(Product_H,Product_C)))), by='Prod_RM_Group']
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
 
df.gad2.rm <- dfS.gad2[, .(yld_delta = mean(Yield_Diff), num_locations = length(unique(FIELD_ID)), ind_comparisons = length(Yield_H), unique_comparisons = length(unique(paste(Product_H,Product_C)))), by=c('Prod_RM_Group','Product_Stage_H')]

# add overall average
df.gad2.all <- dfS.gad2[, .(yld_delta = mean(Yield_Diff), num_locations = length(unique(FIELD_ID)), ind_comparisons = length(Yield_H), unique_comparisons = length(unique(paste(Product_H,Product_C)))), by='Product_Stage_H']
df.gad2.all$Prod_RM_Group <- 'Overall'

df.gad2 <- rbind(df.gad2.rm, df.gad2.all)

df.gadtab1 <- dfS.gad2[, .(yld_delta = mean(Yield_Diff), num_locations = length(unique(FIELD_ID)), ind_comparisons = length(Yield_H), unique_comparisons = length(unique(paste(Product_H,Product_C)))), by='Prod_RM_Group']
```
 
```{r fig.height=5,fig.width=6,fig.align="center" }
gnad_plot2 <- generate_breeding_yield_advantage_by_productRM(df.gad2) + ggtitle("Soybean All Traits Product Performance vs All Competitors' Similar Traits")
print(gnad_plot2)
```
 
```{r fig.align="center"}
generate_breeding_locations_by_productRM_table(df.gadtab1, title = "All Traits vs All Competitors' Similar Traits")
```
 
\pagebreak
 
\LARGE __Yield Advantage for Bayer XtendFlex vs All Competitors' across Traits__
 
\vspace{1em}
 
```{r}
dfS.gad3 <- dfS.usa[CM_Trait_H == 'XF']

df.gad3.rm <- dfS.gad3[, .(yld_delta = mean(Yield_Diff), num_locations = length(unique(FIELD_ID)), ind_comparisons = length(Yield_H), unique_comparisons = length(unique(paste(Product_H,Product_C)))), by=c('Prod_RM_Group','Product_Stage_H')]

# add overall average
df.gad3.all <- dfS.gad3[, .(yld_delta = mean(Yield_Diff), num_locations = length(unique(FIELD_ID)), ind_comparisons = length(Yield_H), unique_comparisons = length(unique(paste(Product_H,Product_C)))), by='Product_Stage_H']
df.gad3.all$Prod_RM_Group <- 'Overall'

df.gad3 <- rbind(df.gad3.rm, df.gad3.all)

df.gadtab3 <- dfS.gad3[, .(yld_delta = mean(Yield_Diff), num_locations = length(unique(FIELD_ID)), ind_comparisons = length(Yield_H), unique_comparisons = length(unique(paste(Product_H,Product_C)))), by='Prod_RM_Group']

```
 
```{r fig.height=5,fig.width=6,fig.align="center" }
gnad_plot3 <- generate_breeding_yield_advantage_by_productRM(df.gad3) + ggtitle("Soybean XtendFlex Product Performance vs All Competitors' across Traits")
print(gnad_plot3)
```
```{r fig.align="center"}
generate_breeding_locations_by_productRM_table(df.gadtab3, title = "XtendFlex vs All Competitors' across Traits")
```

\pagebreak
 
\LARGE __Yield Advantage for Bayer XtendFlex vs Pioneer ENLIST E3__
 
\vspace{1em}

```{r}
dfS.gad4 <- dfS.usa[BRAND_C == 'PIONEER' & CM_Trait_H == 'XF' & CM_Trait_C == "ENLIST E3"]

df.gad4.rm <- dfS.gad4[, .(yld_delta = mean(Yield_Diff), num_locations = length(unique(FIELD_ID)), ind_comparisons = length(Yield_H), unique_comparisons = length(unique(paste(Product_H,Product_C)))), by=c('Prod_RM_Group','Product_Stage_H')]

# add overall average
df.gad4.all <- dfS.gad4[, .(yld_delta = mean(Yield_Diff), num_locations = length(unique(FIELD_ID)), ind_comparisons = length(Yield_H), unique_comparisons = length(unique(paste(Product_H,Product_C)))), by='Product_Stage_H']
df.gad4.all$Prod_RM_Group <- 'Overall'

df.gad4 <- rbind(df.gad4.rm, df.gad4.all)

df.gadtab4 <- dfS.gad4[, .(yld_delta = mean(Yield_Diff), num_locations = length(unique(FIELD_ID)), ind_comparisons = length(Yield_H), unique_comparisons = length(unique(paste(Product_H,Product_C)))), by='Prod_RM_Group']

```
 
```{r fig.height=5,fig.width=6,fig.align="center" }
gnad_plot4 <- generate_breeding_yield_advantage_by_productRM(df.gad4) + ggtitle("Soybean XtendFlex Product Performance vs Pioneer ENLIST E3")
print(gnad_plot4)
```
 
```{r fig.align="center"}
generate_breeding_locations_by_productRM_table(df.gadtab4, title = "XtendFlex vs Pioneer ENLIST E3")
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


\pagebreak
 
\LARGE __Products in All Traits vs All Competitors' Similar Traits Graphs__
 
```{r echo=FALSE, results='asis'}
options(knitr.kable.NA = '')
dfS.gad1 <- dfS.usa
dfS.gad1 <- dfS.gad1 %>% 
  filter(CM_Trait_Matched_Flag == T)
generate_breeding_product_lists_by_productRM_table(dfS.gad1)
```


\pagebreak
 
\LARGE __Products in XtendFlex vs Pioneer ENLIST E3 Graphs__
 
```{r echo=FALSE, results='asis'}
options(knitr.kable.NA = '')
dfS.gad2 <- dfS[BRAND_C == 'PIONEER' & CM_Trait_H == 'XF' & CM_Trait_C == "ENLIST E3"]
generate_breeding_product_lists_by_productRM_table(dfS.gad2)
 
```
\pagebreak

\LARGE __Products in MS Tech vs Pioneer ENLIST E3 Graphs__

```{r echo=FALSE, results='asis'}
options(knitr.kable.NA = '')
dfS.gad3 <- dfS.usa[BRAND_C == 'PIONEER' & CM_Trait_C == 'ENLIST E3' & BRAND_H == 'MSTECH' & CM_Trait_C == "ENLIST E3"]
generate_breeding_product_lists_by_productRM_table(dfS.gad3)
```

