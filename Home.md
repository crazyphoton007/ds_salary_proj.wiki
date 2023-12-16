---
title: "Bayer Crop Branded Product Performance"
date: "`r format(Sys.time(), '%B %d, %Y')`"
header-includes:
# - \pagenumbering{gobble} 
- \usepackage{titling}
- \pretitle{\begin{center}\LARGE\includegraphics[width=8cm]{bayer_logo.png}\\[\bigskipamount]}
- \posttitle{\end{center}}
- \usepackage{fancyhdr}
- \pagestyle{fancy}
- \rhead{\includegraphics[width = .05\textwidth]{bayer_logo.png}}
- \fancyfoot[CO,CE]{Bayer Company Crop Science Confidential \\  Notice to Cooperator\\  The data represented here is how the line performed in your field and is not a complete characterization relative to the others in the trial.  We recommend looking at all representative data with your local Agronomist or seed retailer to best understand performance.  This is not a field recommendation by Bayer Crop Science and we would caution against using one field as a driver for germplasm selection.}
####- \fancyfoot[CO,CE]{Bayer Company Crop Science Confidential}
- \fancyfoot[LE,RO]{\thepage}
# - \pagenumbering{arabic}
# - \thispagestyle{empty}
# - \fancypagestyle{plain}{\pagestyle{fancy}} ## need this if want to show footer on 1st page
output: 
  pdf_document:
    # toc: true
# fontsize: 11pt
geometry: "left=1in,right=1in,top=1in,bottom=1.8in"
params:
  n: NA
  x: "selected_data_20210805165117_5109"   
---



```{r setup, include=FALSE}
knitr::opts_chunk$set(echo = TRUE)

```


## Notice to Cooperator

> Thank you for working with Bayer Crop Science.  You play an important role for us and our mission to finding the highest yielding genetics with world class trait packages.  We value your contribution to this process and we hope to maintain a strong relationship with you.  In this package you will see how our germplasm performed in your field.  While the information is interesting we want to emphasize that it’s not the best representation of overall line performance.  It takes several years of testing across many locations to truly understand the performance of a hybrid or variety.  *__The data represented here is how the line performed in your field and is not a complete characterization relative to the others in the trial.  We recommend looking at all representative data with your local Agronomist or seed retailer to best understand performance.  This is not a field recommendation by Bayer Crop Science and we would caution against using one field as a driver for germplasm selection__*.


<!-- - \thispagestyle{empty}   -->

```{r load_libs, echo=FALSE, message=FALSE}
# setwd("C:\\Users\\NNTAO\\Desktop\\NABD\\xxli4")
# list.files()


library(data.table)
library(dplyr)
library(tidyr)

library(ggplot2)

library(readxl)

library(rmarkdown)

library(tinytex)

library(knitr)


```
\pagebreak

```{r,  echo=FALSE, meaage=FALSE, warning=FALSE, eval=FALSE}

## Terms used  
*  RM : Relative maturity, is used to define major pipeline groups

## Introduction


#### Any feedback please reach out to Vikas Shukla (<vikasdeep.shukla.ext@bayer>).

```



 



```{r input_data, echo=FALSE, meaage=FALSE, warning=FALSE}

df0 <- fread(params$x)

names(df0) <- toupper(names(df0))

grower <- df0[1,.(HOMESITE_NAME)]$HOMESITE_NAME
brand_name <- df0[1,.(BRAND_NAME)]$BRAND_NAME

df <- df0 %>% 
    dplyr::select(-c(HOMESITE_NAME,BRAND_NAME))


```






## Data table of products

**Grower:** `r grower`    
**Brand:** `r brand_name`  

```{r data,echo=FALSE, message=FALSE, warning=FALSE}


#if (params$n ==1 ){
if (('MST_BE' %in% names(df)) && ('TWT_BE' %in% names(df))) {
  dfo <- df %>% dplyr::rename(MST=MST_BE,TWT=TWT_BE,YLD=GYLD_BE)
  kable(dfo,caption='Product Performance')
}

if (('MST' %in% names(df)) && ('TWT' %in% names(df)) && ('YLD' %in% names(df))) {
  dfo <- df
  kable(dfo,caption='Product Performance')
}


if (('LP' %in% names(df)) && ('YLD' %in% names(df))) {
  dfo <- df # %>% dplyr::rename(LP=LP,SDCYLD_BE=SDCYLD_BE,YLD=YLD_BE) 
  kable(dfo,caption='Product Performance')
}

#}
```

Note [^1]


[^1]: This report provides product performance data in select locations and was generated at  `r Sys.time()`. 

\pagebreak

## Top Performing products (up to 10)
```{r top_10_plot,echo=FALSE, message=FALSE, warning=FALSE}

if ( ('SDCYLD_BE' %in% names(df))) {
df_p <- df0 %>% 
  dplyr::group_by(HOMESITE_NAME,PRODUCT) %>% 
  dplyr::arrange(desc(SDCYLD_BE)) %>% 
  dplyr::mutate(RN=row_number()) %>% 
  as.data.frame() %>% 
  dplyr::filter(RN==1) %>% 
  dplyr::arrange(desc(SDCYLD_BE)) %>% 
  dplyr::mutate(RK = row_number()) %>% 
  dplyr::filter(RK < 11) %>% 
  dplyr::select(-c(RK))

df_p[,'LABEL']=sapply(1:nrow(df_p),function(i){
       df_p[i,'SDCYLD_BE']
})

grower_count <- df_p %>% dplyr::select(HOMESITE_NAME) %>% dplyr::distinct() %>% nrow()
# note here it is possible all top performers are from single GROWER
# may need to come back to revisit and understand business use case

if ( grower_count == 1 ) {
  
  p1 <- ggplot(data=df_p,aes(x=reorder(PRODUCT,-SDCYLD_BE),y=SDCYLD_BE)) + 
    geom_bar(stat="identity",fill="green4")  +
    # scale_x_discrete(limits=c( "P1","P2","P2.5","P3","P4","CM")) +
    # scale_x_discrete(limits = levels(df_p$BRAND)) +
    # scale_x_discrete(limits = rev(levels(oa1$P))) +
    scale_y_continuous() + #limits = c(0,100))  +
    # facet_grid(oa1$P ~ .)
    theme_bw() +
    theme(text = element_text(size=20)) +
    theme(axis.text.x = element_text(angle = 45, hjust = 1)) + 
    geom_text(aes(label=LABEL), vjust=-0.2, color="black", size=3.5)+
    labs(x = "PRODUCT", y="SDCYLD_BE") 
} else {
  p1 <- ggplot(data=df_p,aes(x=reorder(PRODUCT,-SDCYLD_BE),y=SDCYLD_BE)) + 
    geom_bar(stat="identity",fill="green4")  +
    # scale_x_discrete(limits=c( "P1","P2","P2.5","P3","P4","CM")) +
    # scale_x_discrete(limits = levels(df_p$BRAND)) +
    # scale_x_discrete(limits = rev(levels(oa1$P))) +
    scale_y_continuous() + #limits = c(0,100))  +
    facet_grid(df_p$HOMESITE_NAME ~ .) +
    theme_bw() +
    theme(text = element_text(size=20)) +
    theme(axis.text.x = element_text(angle = 45, hjust = 1)) + 
    geom_text(aes(label=LABEL), vjust=-0.2, color="black", size=3.5)+
    labs(x = "PRODUCT", y="SDCYLD_BE") 
}
print(p1)



}

if ( ('YLD' %in% names(df))) {
df_p <- df0 %>% 
  dplyr::group_by(HOMESITE_NAME,PRODUCT) %>% 
  dplyr::arrange(desc(YLD)) %>% 
  dplyr::mutate(RN=row_number()) %>% 
  as.data.frame() %>% 
  dplyr::filter(RN==1) %>% 
  dplyr::arrange(desc(YLD)) %>% 
  dplyr::mutate(RK = row_number()) %>% 
  dplyr::filter(RK < 11) %>% 
  dplyr::select(-c(RK))

df_p[,'LABEL']=sapply(1:nrow(df_p),function(i){
       df_p[i,'YLD']
})


# df_p[,'LABEL']=sapply(1:nrow(df_p),function(i){
#         paste0('YLD_BE',':',df_p[i,'YLD_BE'],"\n",
#                'TWT_BE',':',df_p[i,'TWT_BE'],"\n",
#                'MST_BE',':',df_p[i,'MST_BE'])
# })

grower_count <- df_p %>% dplyr::select(HOMESITE_NAME) %>% dplyr::distinct() %>% nrow()


if ( grower_count == 1 ) {
  
  p1 <- ggplot(data=df_p,aes(x=reorder(PRODUCT,-YLD),y=YLD)) + 
    geom_bar(stat="identity",fill="green4")  +
    # scale_x_discrete(limits=c( "P1","P2","P2.5","P3","P4","CM")) +
    # scale_x_discrete(limits = levels(df_p$BRAND)) +
    # scale_x_discrete(limits = rev(levels(oa1$P))) +
    scale_y_continuous() + #limits = c(0,100))  +
    # facet_grid(oa1$P ~ .)
    theme_bw() +
    theme(text = element_text(size=20)) +
    theme(axis.text.x = element_text(angle = 45, hjust = 1)) + 
    geom_text(aes(label=LABEL), vjust=-0.2, color="black", size=3.5)+
    labs(x = "PRODUCT", y="YLD") 
} else {
  p1 <- ggplot(data=df_p,aes(x=reorder(PRODUCT,-YLD),y=YLD)) + 
    geom_bar(stat="identity",fill="green4")  +
    # scale_x_discrete(limits=c( "P1","P2","P2.5","P3","P4","CM")) +
    # scale_x_discrete(limits = levels(df_p$BRAND)) +
    # scale_x_discrete(limits = rev(levels(oa1$P))) +
    scale_y_continuous() + #limits = c(0,100))  +
    facet_grid(df_p$HOMESITE_NAME ~ .) +
    theme_bw() +
    theme(text = element_text(size=20)) +
    theme(axis.text.x = element_text(angle = 45, hjust = 1)) + 
    geom_text(aes(label=LABEL), vjust=-0.2, color="black", size=3.5)+
    labs(x = "PRODUCT", y="YLD") 
}
print(p1)
}




```