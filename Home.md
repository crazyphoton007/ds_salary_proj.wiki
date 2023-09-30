# table by product rm and age
yr01_table = function(dataframe){
dataframe <- subset(dataframe,select = -comp_grp)
if(nrow(dataframe) == 0) {
  cat(paste("No data available by product RM and product age 0, 1 in", "2023,", "\n number of location <= 10"))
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