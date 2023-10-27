age_table = function(dataframe){
  if(nrow(dataframe) == 0) {
    message <- paste0("No data available by product Age in ", current_year, ", number of location < 5")
  } else {
    dataframe <- subset(dataframe,PROJECTED_AGE != "",select = -comp_grp)
    dataframe$PROJECTED_AGE <- as.factor(dataframe$PROJECTED_AGE)
    #dataframe$PROJECTED_AGE<- factor(dataframe$PROJECTED_AGE, levels = c("1","2","3","4","5","6","7+"))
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
