---
title: "2023 Short Corn Breeding P3-P4 Pipeline Performance Summary"
author: "NA Breeding Data and Insights"
date: "`r format(Sys.time(), '%B, %d %Y')`"
header-includes:
- \usepackage{longtable}
- \usepackage{placeins}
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
  pdf_document:

    toc: true
    toc_depth: 5
always_allow_html: yes
mainfont: Arial
fontsize: 10pt 
geometry: margin=0.7in

params:
  data_input: "`r params$data_input`"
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


library(knitr)
library(devtools)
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
 
 
```{r self_defined_function}


rm_winrate_barplot <- function(data, rm_group, label_shift, ylim, facet_ncol) {
  data <- data %>%
    filter(MARKET %in% rm_group) %>%
    mutate(MARKET = factor(MARKET, levels = rm_group)) %>%
    mutate(win_rate = round(win_rate * 100, 1))

  data <- data.table(data)[!is.na(win_rate)]
  data[, STAGE := as.character(STAGE)]
  data <- data %>%
    mutate(STAGE = factor(STAGE, levels = c("PS3", "PS4")))

  data$bar_width <- ifelse(data$MARKET == "RM100", 0.5, 0.99)
  
  bar_dodge_width <- 0.989
  text_dodge_width <- bar_dodge_width

  if (nrow(data) == 0) {
    print(paste("No data available for", paste(rm_group, collapse = ", ")))
  } else {
    ggplot(data = data, aes(STAGE, win_rate, label = win_rate, fill = CROP_TRAIT_TYPE_C)) +
      geom_bar(stat = "identity", position = position_dodge(width = bar_dodge_width), alpha = 0.7, aes(width = bar_width)) + 
      geom_text(aes(y = if_else(win_rate >= 0, win_rate + label_shift, win_rate - label_shift)),
                position = position_dodge(width = text_dodge_width), size = 3, color = "white", vjust = label_shift - (0.4)) + 
      coord_cartesian(ylim = ylim) +
      scale_fill_manual(
        values = c("Short" = "#149A40", "Tall" = "#81CFEB"),  
        labels = c("Short" = "Short Checks", "Tall" = "Tall Checks"),
        name = NULL
      ) +
      facet_wrap(~ MARKET, ncol = facet_ncol) +
      theme_minimal() +
      theme(
        legend.position = "bottom",
        panel.border = element_rect(colour = "black", fill = NA),
        strip.background = element_rect(colour = "black", fill = NA),
        panel.background = element_rect(fill = "#00000080", colour = NA),
        plot.background = element_rect(fill = "#00000080", colour = NA),
        panel.grid.major.y = element_line(color = "darkgray", size = 0.28),
        panel.grid.minor.y = element_line(color = "darkgray", size = 0.10),
        panel.grid.major.x = element_blank(),
        panel.grid.minor.x = element_blank(),
        axis.text.x = element_text(angle = 90, hjust = 1, color = "black"),
        axis.text.y = element_text(color = "black"),
        axis.ticks.x = element_line(color = "black"),
        axis.title = element_blank(),
        plot.margin = unit(c(1, 1, 1, 1), "lines")
      ) +
      labs(y = "", x = "")
  }
}


rm_yield_barplot <- function(data, rm_group, label_shift, ylim, facet_ncol) {
  data <- data %>% 
    filter(MARKET %in% rm_group) %>% 
    mutate(MARKET = factor(MARKET, levels = rm_group))
  
  data <- data.table(data)[!is.na(yield_delta_mean)]
  data[, STAGE := as.character(STAGE)]
  data <- data %>%
    mutate(STAGE = factor(STAGE, levels = c("PS3", "PS4")))

  data$bar_width <- ifelse(data$MARKET == "RM100", 0.5, 0.99)
  
  
  data <- data %>%
    mutate(text_position = case_when(
      yield_delta_mean >= 0 ~ yield_delta_mean + (label_shift * -0.08 * max(ylim)),
      yield_delta_mean < 0  ~ yield_delta_mean - (label_shift * 0.02 * max(ylim))
    ))

  if (nrow(data) == 0) {
    print(paste("No data available for", paste(rm_group, collapse = ", ")))
  } else {
    ggplot(data = data,
           aes(STAGE, yield_delta_mean, label = round(yield_delta_mean, 1), fill = CROP_TRAIT_TYPE_C)) +
      geom_bar(stat = "identity", position = position_dodge(width = 0.989), alpha = 0.7, aes(width = bar_width)) +
      geom_text(aes(y = text_position),
                position = position_dodge(width = 0.989), size = 3, color = "white",
                vjust = ifelse(data$yield_delta_mean >= 0, -1.5, -2)) + 
      coord_cartesian(ylim = ylim) +
      scale_fill_manual(
        values = c("Short" = "#149A40", "Tall" = "#81CFEB"),
        labels = c("Short" = "Short Checks", "Tall" = "Tall Checks"),
        name = NULL
      ) +
      facet_wrap(~ MARKET, ncol = facet_ncol) +
      theme_minimal() +
      theme(
        legend.position = "bottom",
        panel.border = element_rect(colour = "black", fill = NA),
        strip.background = element_rect(colour = "black", fill = NA),
        panel.background = element_rect(fill = "#00000080", colour = NA),
        plot.background = element_rect(fill = "#00000080", colour = NA),
        panel.grid.major.y = element_line(color = "darkgray", size = 0.28),
        panel.grid.minor.y = element_line(color = "darkgray", size = 0.10),
        panel.grid.major.x = element_blank(),
        panel.grid.minor.x = element_blank(),
        axis.text.x = element_text(angle = 90, hjust = 1, color = "black"),
        axis.text.y = element_text(color = "black"),
        axis.ticks.x = element_line(color = "black"),
        axis.title = element_blank(),
        plot.margin = unit(c(1, 1, 1, 1), "lines")
      ) +
      labs(y = "", x = "")
  }
}



rm_winrate_protection_barplot <- function(data, rm_group, label_shift, ylim, facet_ncol) {

  complete_data <- expand.grid(
    STAGE = unique(data$STAGE),
    CROP_TRAIT_TYPE_C = unique(data$CROP_TRAIT_TYPE_C),
    MARKET = rm_group,  # Use rm_group for markets
    PROTECTION = unique(data$PROTECTION),
    stringsAsFactors = FALSE
  )
  
  data <- left_join(complete_data, data, by = c("STAGE", "CROP_TRAIT_TYPE_C", "MARKET", "PROTECTION"))
  

  data$win_rate[is.na(data$win_rate)] <- 0
  data$win_rate <- round(data$win_rate * 100, 1)
  

  data <- data.table(data)
  data[, `:=`(
    STAGE = factor(STAGE, levels = c("PS3", "PS4")),
    MARKET = factor(MARKET, levels = rm_group)
  )]
  

  if (nrow(data) == 0) {
    print(paste("No data available for", paste(rm_group, collapse = ", ")))
    return()
  }
  

  ggplot(data, aes(x = STAGE, y = win_rate, fill = CROP_TRAIT_TYPE_C)) +
  geom_bar(stat = "identity", position = position_dodge(width = 0.989), width = 0.7, alpha = 0.7) +
  geom_text(aes(label = ifelse(win_rate == 0, "", as.character(win_rate)), y = win_rate),
            position = position_dodge(width = 0.989),
            size = 3, vjust = 1.2, color = "white", hjust = 0.5) +
    facet_grid(MARKET ~ PROTECTION, scales = "free_x", space = "free_x") +
    coord_cartesian(ylim = ylim) +
    scale_fill_manual(
      values = c("Short" = "#149A40", "Tall" = "#81CFEB"),  # Adjusted color scheme
      labels = c("Short" = "Short Checks", "Tall" = "Tall Checks"),
      name = NULL
    ) +
    theme_minimal() +
    theme(
      legend.position = "bottom",
      panel.border = element_rect(colour = "black", fill = NA),
      strip.background = element_rect(colour = "black", fill = NA),
      panel.background = element_rect(fill = "#00000080", colour = NA),
      plot.background = element_rect(fill = "#00000080", colour = NA),
      panel.grid.major.y = element_line(color = "darkgray", size = 0.28),
      panel.grid.minor.y = element_line(color = "darkgray", size = 0.10),
      panel.grid.major.x = element_blank(),
      panel.grid.minor.x = element_blank(),
      axis.text.x = element_text(angle = 90, hjust = 1, color = "black"),
      axis.text.y = element_text(color = "black"),
      axis.ticks.x = element_line(color = "black"),
      axis.title = element_blank(),
      plot.margin = unit(c(1, 1, 1, 1), "lines")
    )
}


rm_yield_protection_barplot <- function(data, rm_group, label_shift, ylim, facet_ncol) {
  # Create all combinations of factors to ensure a consistent bar width
  complete_data <- expand.grid(
    STAGE = unique(data$STAGE),
    CROP_TRAIT_TYPE_C = unique(data$CROP_TRAIT_TYPE_C),
    MARKET = rm_group,  # Use rm_group for markets
    PROTECTION = unique(data$PROTECTION),
    stringsAsFactors = FALSE
  )
  

  data <- left_join(complete_data, data, by = c("STAGE", "CROP_TRAIT_TYPE_C", "MARKET", "PROTECTION"))
  
  data$yield_delta_mean[is.na(data$yield_delta_mean)] <- 0
  
 
  data <- data.table(data)
  data[, `:=`(
    STAGE = factor(STAGE, levels = c("PS3", "PS4")),
    MARKET = factor(MARKET, levels = rm_group)
  )]
  
  # Check if the data frame is empty after filtering
  if (nrow(data) == 0) {
    print(paste("No data available for", paste(rm_group, collapse = ", ")))
    return()
  }
  

  ggplot(data, aes(x = STAGE, y = yield_delta_mean, fill = CROP_TRAIT_TYPE_C)) +
  geom_bar(stat = "identity", position = position_dodge(width = 0.989), width = 0.7, alpha = 0.7) +
  geom_text(aes(label = ifelse(yield_delta_mean == 0, "", as.character(round(yield_delta_mean, 1))), y = yield_delta_mean),
            position = position_dodge(width = 0.989), # Match with geom_bar width
            size = 3, vjust = 0.4, color = "white", hjust = 0.5) +
    coord_cartesian(ylim = ylim) +
    scale_fill_manual(
      values = c("Short" = "#149A40", "Tall" = "#81CFEB"),  # Adjusted color scheme
      labels = c("Short" = "Short Checks", "Tall" = "Tall Checks"),
      name = NULL
    ) +
    facet_grid(MARKET ~ PROTECTION, scales = "free_x", space = "free_x") +
    theme_minimal() +
    theme(
      legend.position = "bottom",
      panel.border = element_rect(colour = "black", fill = NA),
      strip.background = element_rect(colour = "black", fill = NA),
      panel.background = element_rect(fill = "#00000080", colour = NA),
      plot.background = element_rect(fill = "#00000080", colour = NA),
      panel.grid.major.y = element_line(color = "darkgray", size = 0.28),
      panel.grid.minor.y = element_line(color = "darkgray", size = 0.10),
      panel.grid.major.x = element_blank(),
      panel.grid.minor.x = element_blank(),
      axis.text.x = element_text(angle = 90, hjust = 1, color = "black"),
      axis.text.y = element_text(color = "black"),
      axis.ticks.x = element_line(color = "black"),
      axis.title = element_blank(),
      plot.margin = unit(c(1, 1, 1, 1), "lines")
    )
}


generate_check_product_list_table <- function(data, MARKET) {
  data <- data %>% 
    filter(
      #IS_COMMON == T,
      MARKET %in% MARKET
    ) 
  data <- as.data.table(data)
  data[, NUM_HEAD := length(unique(PEDIGREE_NAME_NON_RIB_H)), by = "MARKET"]
  data <- data %>% 
    select(c(MARKET, NUM_HEAD,PEDIGREE_NAME_NON_RIB_C, PRODUCT_NAME_C, CROP_TRAIT_TYPE_C)) %>%
    mutate(
      MARKET = factor(MARKET, levels = MARKET)
    ) %>% 
    arrange(MARKET, NUM_HEAD, PEDIGREE_NAME_NON_RIB_C, PRODUCT_NAME_C, CROP_TRAIT_TYPE_C) %>% 
    distinct() %>% 
    filter(
      !is.na(PEDIGREE_NAME_NON_RIB_C)#,
      #!is.na(PRODUCT_NAME_C)
    )
  data
  
}
 
generate_pioneer_product_list_table <- function(data, MARKET) {
  data <- data %>% 
    filter(
      BRAND_C == "PIONEER",
      MARKET %in% MARKET
    ) 
  data <- as.data.table(data)
  data[, NUM_HEAD := length(unique(BASE_PEDIGREE_H)), by = "MARKET"]
  data <- data %>% 
    select(c(MARKET, NUM_HEAD,BASE_PEDIGREE_C, PRODUCT_NAME_C)) %>%
    mutate(
    MARKET = factor(MARKET, levels = MARKET)
  ) %>% 
    arrange(MARKET, NUM_HEAD, BASE_PEDIGREE_C, PRODUCT_NAME_C) %>% 
    distinct() %>% 
    filter(
      !is.na(BASE_PEDIGREE_C),
      !is.na(PRODUCT_NAME_C)
    )
  data
  
}
```
 
```{r global_yaxis_range}
yield_y_range <- c(-40, 20)
win_y_range <- c(0, 85)
yield_y_label_shift <- 2.5
win_y_label_shift <- 5
```
 
\pagebreak
Blue 
NA Short Corn P3 - P4 pipeline performance report was created based on 2023 standard breeding yield trial data. The report provides an overview of performance on newly tested and selected germplasm against all approved performance checks (Short and Tall) by Market (RM) and product stage. 
 
**Calculation Methods:**
 
* Data Generated by using a field level (Same Field) Head to Head analysis of the Head and Check products specified. Note: All the Tall and Short checks are provided by the Breeding Lead. 
* The yield advantage was calculated by a simple average of each individual comparison deviation with that RM and Product Stage and Check Type (Tall & Short)
    + Average yield advantage comparing with Check products
* The win and lose were determined by individual comparison deviation between head and Check
    + Win: If Head - Check > 0
    + Lose: If Head - Check <= 0
* The win rate was determined by win and total count ratio with that RM and Product Stage and Check Type group
    + Average win rate comparing with Check products
* %Yield data availability was calculated based on plots planted and plots harvested having yield data
* Average test mean in Yield and Moisture was calculated by a simple average of TEST_MEAN
* Only standard pipeline category is included
* Data limited to all products within same set RMs across stages and furture restrict Tall check products +/-2 product RMs 
* Data limited to similar protection comparison
 
 
**Table Column Definitions:**
 
* PRODUCT_STAGE = Experiment Stage defined for the DEFAULT pipelines in digital pipeline
 
* ADVANCED_STAGE = Product stage advanced to
 
* MARKET = Set Relative Maturity
 
* NUM_HEAD = Number of unique head base pedigree name tested
 
* PRODUCT_NAME_H = Name of Head product name tested
 
* PRODUCT_NAME_C = Name of Check product name tested
 
\pagebreak