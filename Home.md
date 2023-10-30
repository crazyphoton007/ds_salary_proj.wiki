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
  
  dfS.gad1 <- dataframe
  df21 <- unique(dfS.gad1[, list(Prod_RM_Group, Product_Stage_H, Product_H)])
  
  df21 <- df21 %>%
    group_by(Prod_RM_Group, Product_Stage_H) %>%
    mutate(Product_H_combined = paste(Product_H, collapse = "\n")) %>%
    select(-Product_H) %>%
    distinct() %>%
    ungroup()
  
  df22 <- unique(dfS.gad1[, list(Prod_RM_Group, Product_Stage_H, Product_C)])
  
  df22 <- df22 %>%
    group_by(Prod_RM_Group, Product_Stage_H) %>%
    mutate(Product_C_combined = paste(Product_C, collapse = "\n")) %>%
    select(-Product_C) %>%
    distinct() %>%
    ungroup()
  
  df23 <- merge(df21, df22, by=c("Prod_RM_Group", "Product_Stage_H"))
  df24 <- df23[order(df23$Prod_RM_Group, df23$Product_Stage_H),]
  rownames(df24) <- NULL
  
  country <- tolower(country)
  
  if (country == "USA") {
    setnames(df24, c("RM Group", "Product Type", "Head", "Comparison"))
    col1_width <- "7em"
    col2_width <- "4em"
    col3_width <- "7.5em"
    col4_width <- "2em"
  } else {
    setnames(df24, c("Product RM Group", "Product Type", "Head", "Comparison"))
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