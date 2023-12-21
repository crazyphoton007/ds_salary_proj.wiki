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


library(tidyverse)
library(data.table) 
library(ggplot2)
library(xtable)
library(gridExtra)
library(kableExtra)
library(ggpubr)
library(aws.s3)
options(scipen=999) 
```
 
\small

\begin{flushleft} Below is the most recent Bayer Breeding Performance Report for `r params$country_name` Soybeans based on PCM4 sets in breeding trials tested in `r params$country_name`. \end{flushleft}
\begin{flushleft} The report is meant to provide a broad early look at how Bayer commercial germplasm (launched products and new deploys) performs relative to Pioneer and Syngenta commercial germplasm in the Breeding PCM4 sets looking at like vs like trait packages (XtendFlex and RR2Xtend). The report is "live" and runs every day with whatever data has been harvested to that point - on some days this can be as little as a single location in an MG - a table is provided to indicate the number of Locations represented in each Product Maturity Group for that day's report.\end{flushleft}
\begin{flushleft}Specific products included in each Product Maturity Group for the report are listed in the tables at the end for reference. \end{flushleft}

* New Deploy - Product deployed from Breeding to Commercial in the previous year and is currently in Market Development trials for the first time.
* Product - A Bayer variety being sold as part of the active commercial portfolio.

\begin{flushleft} Calculation Methods: \end{flushleft}

* Data Generated using a field level Head to Head analysis of the listed products
* Comparisons limited to within +/- 0.2 relative maturity based on the product RM
* The RM group advantage was calculated by a simple average of each individual comparison advantage within that RM
group
* Comparisons were removed as outliers if their yield deviation value was greater than 15 or less than -15 bu/acre

* Similar traits:`r if(params$country == "usa") {
" For XtendFlex, Bayer XF or MS Tech Enlist E3 products were compared to all competitors’ Enlist E3; For RR2Xtend, Bayer RR2X products were compared to Pioneer and Syngenta RR2X products."
} else {
" For RR2Xtend, Bayer RR2X products were compared to all competitors’ RR2X products. For XtendFlex, Bayer XtendFlex products were compared to all competitors’ RR2X and Enlist products."
}`



  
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


generate_breeding_locations_by_productRM_table <- function(dataframe, title = NULL, country) {
  
  genadvPS <- dataframe
  genadvPS <- genadvPS[order(genadvPS$Prod_RM_Group),]
  genadvPS <- genadvPS[,c(-2)]
  genadvPS[,2:4][is.na(genadvPS[,2:4])] <- " "
  
  country <- tolower(country)
  
  if (country == "usa") {
    setnames(genadvPS, c("RM Group", "Locations", "Unique Comparisons", "Individual Comparisons"))
  } else if (country == "can") {
    setnames(genadvPS, c("Product RM Group", "Locations", "Unique Comparisons", "Individual Comparisons"))
  } else {
    stop("Invalid country specified.")
  }
  
  if (nrow(genadvPS) == 0) {
    cat("No data available by Product RM")
  } else {
    my_header = c(4)
    names(my_header) = c(title)
    if (country == "usa") {
      kable(genadvPS, row.names = FALSE) %>%
      kable_styling(bootstrap_options = c("striped", "hover", "condensed", "center", full_width = F, font_size = 0.5)) %>%
      add_header_above(my_header, bold = T, background = "myblue3") %>%
      column_spec(1, width = "5em", border_left = TRUE) %>% 
      column_spec(2, width = "4em") %>%
      column_spec(2:3, width = "8em") %>%
      column_spec(4, width = "8em", border_right = TRUE) %>% 
      row_spec(0, bold = T)
    } else if (country == "can") {
      kable(genadvPS, row.names = FALSE) %>%
      kable_styling(bootstrap_options = c("striped", "hover", "condensed", "center", full_width = F, font_size = 0.5)) %>%
      add_header_above(my_header, bold = T, background = "myblue3") %>%
      column_spec(1, width = "8em", border_left = TRUE) %>%
      column_spec(2:3, width = "8em") %>%
      column_spec(4, width = "8em", border_right = TRUE) %>% 
      row_spec(0, bold = T)
    }
  }
}


generate_breeding_product_lists_by_productRM_table <- function(dataframe, country) {
  
  setDT(dataframe)
  
  df21 <- unique(dataframe[, .(Prod_RM_Group, Product_Stage_H, Product_H)])
  
  # Combine Product_H
  df21[, Product_H_combined := paste(Product_H, collapse = "\n"), by = .(Prod_RM_Group, Product_Stage_H)]
  df21[, Product_H := NULL]
  df21 <- unique(df21)

  # Unique values for df22
  df22 <- unique(dataframe[, .(Prod_RM_Group, Product_Stage_H, Product_C)])
  
  # Combine Product_C
  df22[, Product_C_combined := paste(Product_C, collapse = "\n"), by = .(Prod_RM_Group, Product_Stage_H)]
  df22[, Product_C := NULL]
  df22 <- unique(df22)
  
  # Merge df21 and df22
  df23 <- merge(df21, df22, by = c("Prod_RM_Group", "Product_Stage_H"))
  
  # Order by Prod_RM_Group and Product_Stage_H and assign to df24
  df24 <- df23[order(Prod_RM_Group, Product_Stage_H)]
  setnames(df24, old = c("Product_H_combined", "Product_C_combined"), new = c("Head", "Comparison"))
  
  country <- tolower(country)
  
  if (country == "usa") {
    setnames(df24, old = c("Prod_RM_Group", "Product_Stage_H"),
             new = c("RM Group", "Product Type"))
    col1_width <- "7em"
    col2_width <- "4em"
    col3_width <- "7.5em"
    col4_width <- "8em"
  } else {
    setnames(df24, old = c("Prod_RM_Group", "Product_Stage_H"),
             new = c("Product RM Group", "Product Type"))
    col1_width <- "7em"
    col2_width <- "4em"
    col3_width <- "8em"
    col4_width <- "8em"
  }
  
  
  if (nrow(df24) == 0) {
    cat("No data available by product RM and product type")
  } else {
    kable(df24, longtable = TRUE) %>%
      column_spec(2, width = col2_width) %>% 
      column_spec(1, width = col1_width, border_left = TRUE) %>%
      column_spec(3, width = col3_width) %>%
      column_spec(4, width = col4_width, border_right = TRUE) %>% 
      row_spec(0, bold = T, color = 'blue') %>% 
      kable_styling(
        bootstrap_options=c("striped", "hover", "condensed", "hold_position", "repeat_header"),
        position = "center",
        stripe_color = "gray"
      ) %>%
      kable_styling(latex_options = "repeat_header")
  }
}


pivot_yield_advantage_table <- function(dataframe) {
  setDT(dataframe) # Convert dataframe to data.table
  

  wider_dataframe <- dcast(dataframe, Prod_RM_Group + Product_Stage_H ~ Product_Stage_H, value.var = "yld_delta")
  new_dataframe <- melt(wider_dataframe, id.vars = c("Prod_RM_Group", "Product_Stage_H"), variable.name = "Product_Stage_H", value.name = "yld_delta")
  
  return(new_dataframe)
}

```


\pagebreak
\center
 
\Large __Overall Soybean Win Rates by Trait Package vs All Competitors in Breeding Trials - `r format(Sys.time(), '%m/%d/%y')`__
     
\vspace{1em}

```{r fig.height=4,fig.width=5,fig.align="center"}

if (params$country == "usa") {
    # us products tested in US only
    dfS.all <- dfS.usa[Brand_Abbrev_C %in% c('PIO','SYN')]
    dfS.all[,c('win_rate_sls') := sum(Win_Lose)/length(Win_Lose)*100, by = c('Product_Stage_H','CM_Trait_H')]
    dfS.all <- unique(dfS.all[, list(win_rate_sls, Product_Stage_H, CM_Trait_H)])
} else if (params$country == "can") {
    dfS.all <- copy(dfS.can)
    dfS.all[,c('win_rate_sls') := sum(Win_Lose)/length(Win_Lose)*100, by = c('Product_Stage_H','CM_Trait_H')]
    dfS.all <- unique(dfS.all[, list(win_rate_sls, Product_Stage_H, CM_Trait_H)])
} else {
    stop("Invalid country specified.")
}

gnad_plot <- generate_breeding_win_rate_by_protection(dfS.all) + ggtitle(paste0("Overall Soybean Win Rates vs All Competitors across All Traits Package for ", toupper(params$country)))
print(gnad_plot)

```

\pagebreak

\Large __Overall Soybean Win Rates by Trait Package vs Pioneer in Breeding Trials __
     
\vspace{1em}


```{r}
if (params$country == "usa") {
    dfS.gad <- dfS.usa[CM_Trait_Matched_Flag == T & Brand_Abbrev_C == 'PIO']
} else if (params$country == "can") {
    dfS.gad <- dfS.can[CM_Trait_Matched_Flag == T & Brand_Abbrev_C == 'PIO']
} else {
    stop("Invalid country specified.")
}

dfS.gad[,c('win_rate_sls') := sum(Win_Lose)/length(Win_Lose)*100, by = c('Product_Stage_H','CM_Trait_H')]
dfS.gad <- unique(dfS.gad[, list(win_rate_sls, Product_Stage_H, CM_Trait_H)])

```


```{r fig.height=4,fig.width=5,fig.align="center"}

gnad_plot <- generate_breeding_win_rate_by_protection(dfS.gad) + ggtitle("Overall Soybean Win Rates vs Pioneer within Similar Traits Package")
print(gnad_plot)

```


\pagebreak
 
\LARGE 

```{r echo=FALSE, results='asis'}

if (params$country == "usa") {
  cat("\\textbf{Yield Advantage for Bayer All traits(including MS Tech) vs All Competitors' across Traits}")
} else if (params$country == "can") {
  cat("\\textbf{Yield Advantage for Bayer All traits(including XtendFlex) vs All Competitors' across Traits}")
}

```

\vspace{1em}


```{r}

if (params$country == "usa") {
    dfS.gad1 <- copy(dfS.usa)
} else if (params$country == "can") {
    dfS.gad1 <- copy(dfS.can)
} else {
    stop("Invalid country specified.")
}

# Function to calculate measures
calculate_measures <- function(data, by_cols) {
    data[, .(yld_delta = mean(Yield_Diff),
             num_locations = length(unique(FIELD_ID)),
             ind_comparisons = length(Yield_H),
             unique_comparisons = length(unique(paste(Product_H, Product_C)))
            ), by = by_cols]
}

# Apply function for different subsets of the data
df.gad.rm <- calculate_measures(dfS.gad1, by_cols = c('Prod_RM_Group', 'Product_Stage_H'))
df.gad.all <- calculate_measures(dfS.gad1, by_cols = 'Product_Stage_H')
df.gad.all$Prod_RM_Group <- 'Overall'
df.gadtab <- calculate_measures(dfS.gad1, by_cols = 'Prod_RM_Group')

# Combine data frames
df.gad <- rbind(df.gad.rm, df.gad.all)
```



```{r fig.height=5,fig.width=6,fig.align="center" }
gnad_plot1 <- generate_breeding_yield_advantage_by_productRM(df.gad) + ggtitle("Soybean All Traits Product Performance vs All Competitors' across Traits")
print(gnad_plot1)
```

```{r fig.align="center"}
generate_breeding_locations_by_productRM_table(df.gadtab, title = "All Traits vs All Competitors' across Traits", country = params$country)
```

\pagebreak

\LARGE
```{r echo=FALSE, results='asis'}

if (params$country == "usa") {
  cat("\\textbf{Yield Advantage for Bayer All traits(including MS Tech) vs All Competitors' Similar Traits}")
} else if (params$country == "can") {
  cat("\\textbf{Yield Advantage for Bayer All traits(including XtendFlex) vs All Competitors' Similar Traits}")
}

```
\vspace{1em}

```{r}
# Check the country parameter
if (params$country == "usa") {

  dfS.gad2 <- copy(dfS.usa)

} else if (params$country == "can") {

  dfS.gad2 <- copy(dfS.can)

}

# Common code for both USA and Canada
dfS.gad2 <- dfS.gad2 %>% 
  filter(CM_Trait_Matched_Flag == T)


df.gad2.rm <- calculate_measures(dfS.gad2, by_cols = c('Prod_RM_Group', 'Product_Stage_H'))
df.gad2.all <- calculate_measures(dfS.gad2, by_cols = 'Product_Stage_H')
df.gad2.all$Prod_RM_Group <- 'Overall'

# Combine data frames
df.gad2 <- rbind(df.gad2.rm, df.gad2.all)
df.gadtab1 <- calculate_measures(dfS.gad2, by_cols = 'Prod_RM_Group')

```


```{r fig.height=5,fig.width=6,fig.align="center" }

if (params$country == "usa") {
  plot_title <- "Soybean All Traits Product Performance vs All Competitors' Similar Traits"
} else if (params$country == "can") {
  plot_title <- "Soybean All Traits Product Performance vs All Competitors' Similar Traits"
}

gnad_plot2 <- generate_breeding_yield_advantage_by_productRM(df.gad2) + ggtitle(plot_title)
print(gnad_plot2)

```

```{r fig.align="center"}
generate_breeding_locations_by_productRM_table(df.gadtab1, title = "All Traits vs All Competitors' Similar Traits", country = params$country)
```

\pagebreak
 
\LARGE __Yield Advantage for Bayer XtendFlex vs All Competitors' across Traits__
 
\vspace{1em}



```{r}

if (params$country == "usa") {
    dfS.gad3 <- dfS.usa[CM_Trait_H == 'XF']
} else if (params$country == "can") {
    dfS.gad3 <- dfS.can[CM_Trait_H == 'XF']
} else {
    stop("Invalid country specified.")
}


df.gad3.rm <- calculate_measures(dfS.gad3, by_cols = c('Prod_RM_Group', 'Product_Stage_H'))

df.gad3.all <- calculate_measures(dfS.gad3, by_cols = 'Product_Stage_H')
df.gad3.all$Prod_RM_Group <- 'Overall'

# Combine data frames
df.gad3 <- rbind(df.gad3.rm, df.gad3.all)
df.gadtab3 <- calculate_measures(dfS.gad3, by_cols = 'Prod_RM_Group')

```

```{r fig.height=5,fig.width=6,fig.align="center" }
gnad_plot3 <- generate_breeding_yield_advantage_by_productRM(df.gad3) + ggtitle("Soybean XtendFlex Product Performance vs All Competitors' across Traits")
print(gnad_plot3)
```
```{r fig.align="center"}
generate_breeding_locations_by_productRM_table(df.gadtab3, title = "XtendFlex vs All Competitors' across Traits", country = params$country)
```

\pagebreak
 
\LARGE __Yield Advantage for Bayer XtendFlex vs Pioneer ENLIST E3__
 
\vspace{1em}



```{r}

if (params$country == "usa") {
    dfS.gad4 <- dfS.usa[BRAND_C == 'PIONEER' & CM_Trait_H == 'XF' & CM_Trait_C == "ENLIST E3"]
} else if (params$country == "can") {
    dfS.gad4 <- dfS.can[BRAND_C == 'PIONEER' & CM_Trait_H == 'XF' & CM_Trait_C == "ENLIST E3"]
} else {
    stop("Invalid country specified.")
}



# Apply function for different subsets of the data
df.gad4.rm <- calculate_measures(dfS.gad4, by_cols = c('Prod_RM_Group', 'Product_Stage_H'))

df.gad4.all <- calculate_measures(dfS.gad4, by_cols = 'Product_Stage_H')
df.gad4.all$Prod_RM_Group <- 'Overall'

# Combine data frames
df.gad4 <- rbind(df.gad4.rm, df.gad4.all)
df.gadtab4 <- calculate_measures(dfS.gad4, by_cols = 'Prod_RM_Group')

```


```{r fig.height=5,fig.width=6,fig.align="center" }
gnad_plot4 <- generate_breeding_yield_advantage_by_productRM(df.gad4) + ggtitle("Soybean XtendFlex Product Performance vs Pioneer ENLIST E3")
print(gnad_plot4)
```


```{r fig.align="center"}
generate_breeding_locations_by_productRM_table(df.gadtab4, title = "XtendFlex vs Pioneer ENLIST E3", country = params$country)
```




\pagebreak

\LARGE
```{r echo=FALSE, results='asis'}

if (params$country == "usa") {
  cat("\\textbf{Yield Advantage for MS Tech ENLIST E3 vs Pioneer ENLIST E3}")
} else if (params$country == "can") {
  cat("\\textbf{Yield Advantage for Bayer XtendFlex vs Pioneer Xtend}")
}

```

\vspace{1em}


```{r}

dfS.gad5 <- if (params$country == "usa") {
    dfS.usa[BRAND_C == 'PIONEER' & CM_Trait_C == 'ENLIST E3' & BRAND_H == 'MSTECH' & CM_Trait_C == "ENLIST E3"]
} else {
    dfS.can[BRAND_C == 'PIONEER' & CM_Trait_H == 'XF' & CM_Trait_C == "RR2X"]
}


# Apply function for different subsets of the data
df.gad5.rm <- calculate_measures(dfS.gad5, by_cols = c('Prod_RM_Group', 'Product_Stage_H'))

df.gad5.all <- calculate_measures(dfS.gad5, by_cols = 'Product_Stage_H')
df.gad5.all$Prod_RM_Group <- 'Overall'

# Combine data frames
df.gad5 <- rbind(df.gad5.rm, df.gad5.all)
df.gadtab5 <- calculate_measures(dfS.gad5, by_cols = 'Prod_RM_Group')

```

```{r fig.height=5,fig.width=6,fig.align="center" }
plot_title <- if (params$country == "usa") {
    "Soybean MS Tech Product Performance vs Pioneer ENLIST E3"
} else {
    "Soybean XtendFlex Product Performance vs Pioneer Xtend"
}

gnad_plot5 <- generate_breeding_yield_advantage_by_productRM(df.gad5) + ggtitle(plot_title)
print(gnad_plot5)

```



```{r fig.align="center"}
table_title <- if (params$country == "usa") {
    "MS Tech vs Pioneer ENLIST E3"
} else {
    "XtendFlex vs Pioneer Xtend"
}

generate_breeding_locations_by_productRM_table(df.gadtab5, title = table_title, country = params$country)

```



\pagebreak

\LARGE
```{r echo=FALSE, results='asis'}

if (params$country == "usa") {
  cat("\\textbf{Products in All Traits vs All Competitors' Similar Traits Graphs}")
} 

```

```{r echo=FALSE, results='asis'}
options(knitr.kable.NA = '')
if (params$country == "usa") {
dfS.gad1 <- dfS.usa
dfS.gad1 <- dfS.gad1 %>% 
  filter(CM_Trait_Matched_Flag == T)
generate_breeding_product_lists_by_productRM_table(dfS.gad1, country = params$country)

}
```


\pagebreak

\LARGE
```{r echo=FALSE, results='asis'}

if (params$country == "usa") {
  cat("\\textbf{Products in XtendFlex vs Pioneer ENLIST E3 Graphs}")
} 

```



```{r echo=FALSE, results='asis'}
options(knitr.kable.NA = '')
if (params$country == "usa") {
dfS.gad2 <- dfS[BRAND_C == 'PIONEER' & CM_Trait_H == 'XF' & CM_Trait_C == "ENLIST E3"]
generate_breeding_product_lists_by_productRM_table(dfS.gad2, country = params$country)
}
 
```


\pagebreak

\LARGE

```{r echo=FALSE, results='asis'}

if (params$country == "usa") {
  cat("\\textbf{Products in MS Tech vs Pioneer ENLIST E3 Graphs}")
} 

```



```{r echo=FALSE, results='asis'}
options(knitr.kable.NA = '')
if (params$country == "usa") {

dfS.gad3 <- dfS.usa[BRAND_C == 'PIONEER' & CM_Trait_C == 'ENLIST E3' & BRAND_H == 'MSTECH' & CM_Trait_C == "ENLIST E3"]
generate_breeding_product_lists_by_productRM_table(dfS.gad3, country = params$country)
}
```

\pagebreak

\LARGE

```{r echo=FALSE, results='asis'}

if (params$country == "can") {
  cat("\\textbf{Yield Advantage for Bayer Xtend vs Pioneer \\& Syngenta Xtend}")
} 


```

\vspace{1em}

```{r}
dfS.gad6 <- dfS.can[BRAND_C == 'PIONEER' & CM_Trait_H == 'RR2X' & CM_Trait_C == "RR2X"]


# Apply function for different subsets of the data
df.gad6.rm <- calculate_measures(dfS.gad6, by_cols = c('Prod_RM_Group', 'Product_Stage_H'))
df.gad6.all <- calculate_measures(dfS.gad6, by_cols = 'Product_Stage_H')
df.gad6.all$Prod_RM_Group <- 'Overall'

# Combine data frames
df.gad6 <- rbind(df.gad6.rm, df.gad6.all)

df.gadtab6 <- calculate_measures(dfS.gad6, by_cols = 'Prod_RM_Group')
```




```{r fig.height=5,fig.width=6,fig.align="center" }

if (params$country == "can") {
gnad_plot6 <- generate_breeding_yield_advantage_by_productRM(df.gad6) + ggtitle("Soybean Xtend Product Performance vs Pioneer Xtend")
}
```



```{r}
dfS.gad7 <- dfS.can[Brand_Abbrev_C == 'SYN' & CM_Trait_H == 'RR2X' & CM_Trait_C == "RR2X"]
 


# Apply function for different subsets of the data
df.gad7.rm <- calculate_measures(dfS.gad7, by_cols = c('Prod_RM_Group', 'Product_Stage_H'))

df.gad7.all <- calculate_measures(dfS.gad7, by_cols = 'Product_Stage_H')
df.gad7.all$Prod_RM_Group <- 'Overall'

# Combine data frames
df.gad7 <- rbind(df.gad7.rm, df.gad7.all)

df.gadtab7 <- calculate_measures(dfS.gad7, by_cols = 'Prod_RM_Group')

```

```{r fig.height=5,fig.width=5,fig.align="center" }
if (params$country == "can") {
gnad_plot7  <- generate_breeding_yield_advantage_by_productRM(df.gad7) +  ggtitle("Soybean Xtend Product Performance vs Syngenta Xtend")
}
```


```{r fig.height=5,fig.width=10}
if (params$country == "can") {
grid.arrange(gnad_plot6,gnad_plot7,ncol = 2)
}
```



```{r fig.align="center"}
if (params$country == "can") {
genadvPS <- full_join(df.gadtab6,df.gadtab7, by='Prod_RM_Group')
genadvPS<- genadvPS[order(genadvPS$Prod_RM_Group),]
genadvPS <- genadvPS[,c(-2,-6)]
genadvPS [,2:7][is.na(genadvPS [,2:7])] <- " "
setnames(genadvPS,c("Product RM Group","Locations","Unique Comparisons","Individual Comparisons","Locations","Unique Comparisons","Individual Comparisons"))
if (nrow(genadvPS) == 0) {
  cat("No data available by Product RM")
} else {
  kable(genadvPS,row.names = FALSE)%>% kable_styling(bootstrap_options=c("striped","hover","condensed","center",full_width = F, font_size = 0.5)) %>% add_header_above(c("   "=1,"Pioneer" =3,"Syngenta" = 3), bold = T, background = "myblue3") %>% add_header_above(c("RR2Xtend vs RR2Xtend"=7), bold = T, background = "myblue3") %>% 
         column_spec(2:6,width = "6em") %>%   column_spec(1,width = "6em",border_left = TRUE) %>% 
         column_spec(7,width = "6em",border_right = TRUE) %>%  row_spec(0,bold = T) 
}
 
}
```

\pagebreak

\LARGE



```{r echo=FALSE, results='asis'}

if (params$country == "can") {
  cat("\\textbf{Yield Advantage for Bayer Xtend vs Pioneer ENLIST E3}")
} 

```

\vspace{1em}


```{r}
if (params$country == "can") {

dfS.gad8 <- dfS.can[BRAND_C == 'PIONEER' & CM_Trait_H == 'RR2X' & CM_Trait_C == "ENLIST E3"]


# Apply function for different subsets of the data
df.gad8.rm <- calculate_measures(dfS.gad8, by_cols = c('Prod_RM_Group', 'Product_Stage_H'))

df.gad8.all <- calculate_measures(dfS.gad8, by_cols = 'Product_Stage_H')
df.gad8.all$Prod_RM_Group <- 'Overall'

# Combine data frames
df.gad8 <- rbind(df.gad8.rm, df.gad8.all)
df.gadtab8 <- calculate_measures(dfS.gad8, by_cols = 'Prod_RM_Group')

}
```


```{r fig.height=5,fig.width=6,fig.align="center" }
if (params$country == "can") {
gnad_plot8 <- generate_breeding_yield_advantage_by_productRM(df.gad8) + ggtitle("Soybean Xtend Product Performance vs Pioneer ENLIST E3")
print(gnad_plot8)
}
```


```{r fig.align="center"}
if (params$country == "can") {
generate_breeding_locations_by_productRM_table(df.gadtab8, title = "Xtend vs Pioneer ENLIST E3", country = params$country)
}
```



\pagebreak

\LARGE

```{r echo=FALSE, results='asis'}

if (params$country == "can") {
  cat("\\textbf{Products in All Traits vs All Competitors' Similar Traits Graphs}")
} 

```

\vspace{1em}

```{r echo=FALSE, results='asis'}
options(knitr.kable.NA = '')
if (params$country == "can") {

dfS.gad1 <- dfS.can
dfS.gad1 <- dfS.gad1 %>% 
  filter(CM_Trait_Matched_Flag == T)
generate_breeding_product_lists_by_productRM_table(dfS.gad1, country = params$country)
}
```



\pagebreak

\LARGE


```{r echo=FALSE, results='asis'}

if (params$country == "can") {
  cat("\\textbf{Products in XtendFlex vs Pioneer ENLIST E3 Graphs}")
} 

```

\vspace{1em}

```{r echo=FALSE, results='asis'}
options(knitr.kable.NA = '')

if (params$country == "can") {
dfS.gad2 <- dfS.can[CM_Trait_H == 'XF' & CM_Trait_C == "ENLIST E3"]
generate_breeding_product_lists_by_productRM_table(dfS.gad2, country = params$country)
}
 
```

\pagebreak

\LARGE

```{r echo=FALSE, results='asis'}

if (params$country == "can") {
  cat("\\textbf{Products in Xtend vs Pioneer Xtend Graphs}")
} 

```

\vspace{1em}

```{r echo=FALSE, results='asis'}
options(knitr.kable.NA = '')
if (params$country == "can") {

dfS.gad3 <- dfS.can[BRAND_C == 'PIONEER' & CM_Trait_H == 'RR2X' & CM_Trait_C == "RR2X"]
generate_breeding_product_lists_by_productRM_table(dfS.gad3, country = params$country)

}
```


\pagebreak

\LARGE

```{r echo=FALSE, results='asis'}

if (params$country == "can") {
  cat("\\textbf{Products in Xtend vs Pioneer ENLIST E3 Graphs}")
} 

```

\vspace{1em}

```{r echo=FALSE, results='asis'}
options(knitr.kable.NA = '')

if (params$country == "can") {
dfS.gad4 <- dfS.can[BRAND_C == 'PIONEER' & CM_Trait_H == 'RR2X' & CM_Trait_C == "ENLIST E3"]
generate_breeding_product_lists_by_productRM_table(dfS.gad4, country = params$country)

}
```




