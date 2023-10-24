For Canada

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

For USA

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

and you have given me this code earlier which will dynamically

generate_breeding_locations_by_productRM_table <- function(dataframe, title = NULL, country) {
  
  genadvPS <- dataframe
  genadvPS <- genadvPS[order(genadvPS$Prod_RM_Group),]
  genadvPS <- genadvPS[,c(-2)]
  genadvPS[,2:4][is.na(genadvPS[,2:4])] <- " "
  
  # Adjust column names based on country
  if (country == "USA") {
    setnames(genadvPS,c("RM Group","Locations","Unique Comparisons","Individual Comparisons"))
  } else if (country == "Canada") {
    setnames(genadvPS,c("Product RM Group","Locations","Unique Comparisons","Individual Comparisons"))
  }
  
  if (nrow(genadvPS) == 0) {
    cat("No data available by Product RM")
  } else {
    my_header = c(4)
    names(my_header) = c(title)
    
    table_output <- kable(genadvPS,row.names = FALSE) %>% 
      kable_styling(bootstrap_options=c("striped","hover","condensed","center",full_width = F, font_size = 0.5)) %>% 
      add_header_above(my_header, bold = T, background = "myblue3")
    
    # Adjust table column specifications based on country
    if (country == "USA") {
      table_output <- table_output %>% 
        column_spec(1,width = "5em",border_left = TRUE) %>% 
        column_spec(2,width = "4em") %>%
        column_spec(2:3,width = "8em") %>%
        column_spec(4,width = "8em",border_right = TRUE) 
    } else if (country == "Canada") {
      table_output <- table_output %>% 
        column_spec(1,width = "8em",border_left = TRUE) %>%
        column_spec(2:3,width = "8em") %>%
        column_spec(4,width = "8em",border_right = TRUE) 
    }
    
    table_output <- table_output %>% row_spec(0, bold = T)
    return(table_output)
  }
}

