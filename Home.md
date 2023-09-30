
This is the below error I'm getting 

Quitting from lines 661-891 (integrated_file.Rmd) 
Error in parse(text = x, srcfile = src) : <text>:84:62: unexpected '='
83:         kable_styling(bootstrap_options = c("striped", "hover", "condensed", "hold_position", full_width = F, stripe_color = "gray")) %>%
84:         add_header_above(c(paste(z, "Product RM Group Data") =
                                                                 ^
In addition: Warning message:
In do_once((if (is_R_CMD_check()) stop else warning)("The function xfun::isFALSE() will be deprecated in the future. Please ",  :
  The function xfun::isFALSE() will be deprecated in the future. Please consider using base::isFALSE(x) or identical(x, FALSE) instead.


Below is the code 661-891 of integrated_file.Rmd

SReg_table <- function(dataframe, p, original_df) {
  dataframe <- merge(df_SR_name, dataframe, by = "REGION_NAME")
  dataframe <- subset(dataframe, select = -c(comp_grp, REGION_NAME))

  no_data_msg <- paste("No data available by sales region in", p, ", number of location <= 10")

  if (nrow(dataframe) == 0) {
      cat(no_data_msg)
      return()  # Exit the function if there's no data
  }

  if (p == current_year) {
    dataframe <- rbind(dataframe, original_df %>%
                        transmute(
                          SR_Name = "Grand Total",
                          yld_adv_sls = mean(Yield_Diff, na.rm = TRUE) %>% round(1),
                          win_rate_sls = ((sum(Win_Lose) / n()) * 100) %>% round(1),
                          data_points = n(),
                          moisture_adv_sls = mean(MST_Diff, na.rm = TRUE) %>% round(1),
                          num_of_locations = length(unique(BR_FIELD_NAME)),
                          check_yield = mean(YIELD_H, na.rm = TRUE) %>% round(1)
                        ) %>% distinct())
      
    header_label <- paste(p, "Sales Region Data", sep = " ")
  } else {
    dataframe <- rbind(dataframe, original_df %>%
                        transmute(
                          SR_Name = "Grand Total",
                          yld_adv_sls = mean(Yield_Diff, na.rm = TRUE) %>% round(1),
                          win_rate_sls = ((sum(Win_Lose) / n()) * 100) %>% round(1),
                          data_points = n(),
                          comparisons_won = sum(Win_Lose),
                          num_of_locations = length(unique(BR_FIELD_NAME)),
                          check_yield = mean(YIELD_H, na.rm = TRUE) %>% round(1)
                        ) %>% distinct())

    header_label <- "Sales Region Data"
  }

  # Rendering and output section
  setnames(dataframe, c("Sales Region", "Yield Advantage", "Win Percentage", "Num of Comparisons", "Moisture Delta", "Num of Locs", "Check Yield"))
  setcolorder(dataframe, c(1, 6, 4, 5, 7, 2, 3))
  last_row = nrow(dataframe)
  kable(dataframe, row.names = FALSE) %>%
    kable_styling(bootstrap_options = c("striped", "hover", "condensed", "hold_position", full_width = FALSE, stripe_color = "gray")) %>%
    add_header_above(c(header_label = 7), bold = TRUE, background = "myblue3") %>%
    row_spec(0, bold = TRUE) %>%
    row_spec(last_row, color = 'blue') %>%
    column_spec(2, width = "4em") %>%
    column_spec(3:4, width = "6.5em") %>%
    column_spec(5, width = "3.5em") %>%
    column_spec(6, width = "5em") %>%
    column_spec(1, width = "8em", border_left = TRUE) %>%
    column_spec(7, width = "5em", border_right = TRUE)
}
 
# plot by product rm
# plot by product rm
RM_table <- function(dataframe, z, original_df) {
  dataframe <- subset(dataframe, select = -comp_grp)
 
  if (z == current_year) {
    if (nrow(dataframe) == 0) {
      cat(paste("No data available by product RM in", z, ", number of location <= 10"))
    } else { 
      df <- rbind(dataframe, original_df %>%
                  transmute(
                    Prod_RM_Group = "Grand Total",
                    yld_adv_sls = mean(Yield_Diff, na.rm = T) %>% round(1),
                    win_rate_sls = ((sum(Win_Lose) / n()) * 100) %>% round(1),
                    data_points = n(),
                    moisture_adv_sls = mean(MST_Diff, na.rm = T) %>% round(1),
                    num_of_locations = length(unique(BR_FIELD_NAME)),
                    check_yield = mean(YIELD_H, na.rm = T) %>% round(1)
                  ) %>%
                  distinct())
      setnames(df, c("Product RM Group", "Yield Advantage", "Win Percentage", "Num of Comparisons", "Moisture Delta", "Num of Locs", "Check Yield"))
      setcolorder(df, c(1, 6, 4, 5, 7, 2, 3))
      last_row = nrow(df)
      df <- df[order(df$`Product RM Group`)]
      kable(df, row.names = FALSE) %>%
        kable_styling(bootstrap_options = c("striped", "hover", "condensed", "hold_position", full_width = F, stripe_color = "gray")) %>%
        add_header_above(c(paste(z, "Product RM Group Data") = 7), bold = T, background = "myblue3") %>%
        row_spec(0, bold = T) %>%
        row_spec(last_row, color = 'blue') %>%
        column_spec(2, width = "4.5em") %>%
        column_spec(3:4, width = "6.5em") %>%
        column_spec(5:6, width = "5em") %>%
        column_spec(1, width = "6em", border_left = TRUE) %>%
        column_spec(7, width = "5em", border_right = TRUE)
    }
  } else {
    if (nrow(dataframe) == 0) {
      cat(paste("No data available by product RM in", z, ", number of location <= 10"))
    } else { 
      df <- rbind(dataframe, original_df %>%
                  transmute(
                    Prod_RM_Group = "Grand Total",
                    yld_adv_sls = mean(Yield_Diff, na.rm = T) %>% round(1),
                    win_rate_sls = ((sum(Win_Lose) / n()) * 100) %>% round(1),
                    data_points = n(),
                    comparisons_won = sum(Win_Lose),
                    num_of_locations = length(unique(BR_FIELD_NAME)),
                    check_yield = mean(YIELD_H, na.rm = T) %>% round(1)
                  ) %>%
                  distinct())
      setnames(df, c("Product RM Group", "Yield Advantage", "Win Percentage", "Num of Comparisons", "Comparisons Won", "Num of Locs", "Check Yield"))
      setcolorder(df, c(1, 6, 4, 5, 7, 2, 3))
      last_row = nrow(df)
      df <- df[order(df$`Product RM Group`)]
      kable(df, row.names = FALSE) %>%
        kable_styling(bootstrap_options = c("striped", "hover", "condensed", "hold_position", full_width = F, stripe_color = "gray")) %>%
        add_header_above(c(paste(z, "Product RM Group Data") = 7), bold = T, background = "myblue3") %>%
        row_spec(0, bold = T) %>%
        row_spec(last_row, color = 'blue') %>%
        column_spec(2, width = "4.5em") %>%
        column_spec(3:4, width = "6.5em") %>%
        column_spec(5:6, width = "5em") %>%
        column_spec(1, width = "6em", border_left = TRUE) %>%
        column_spec(7, width = "5em", border_right = TRUE)
    }
  }}

 
# table by product rm across years
RM_table_year <- function(dataframe, y, original_df) {
  dataframe <- subset(dataframe, select = -comp_grp)
  
  five_years_range <- paste0(y-4, "-", y)  # Create a dynamic 5 year range string
  
  # No data message
  no_data_msg <- paste0("No data available by product RM in ", y, ", number of location <= 10")
  no_data_five_years_msg <- paste("No data available by product RM in", five_years_range, ", number of location <= 10")
  
  if (nrow(dataframe) == 0) {
    cat(no_data_msg)
  } else if (nrow(generate_summary_tables(df.five.years, by = "Prod_RM_Group")) == 0 & y == five_years_range) {
    cat(no_data_five_years_msg)
  } else { 
    df <- rbind(dataframe, original_df %>%
      transmute(
        Prod_RM_Group = "Grand Total",
        yld_adv_sls = mean(Yield_Diff, na.rm = TRUE) %>% round(1),
        win_rate_sls = ((sum(Win_Lose)/n())*100) %>% round(1),
        data_points = n(),
        moisture_adv_sls = ifelse(y == current_year, mean(MST_Diff, na.rm = TRUE) %>% round(1), NA),
        comparisons_won = ifelse(y != current_year, sum(Win_Lose), NA),
        num_of_locations = length(unique(BR_FIELD_NAME)),
        check_yield = mean(YIELD_H, na.rm = TRUE) %>% round(1)
      ) %>%
      distinct())
    
    h1 <- paste(y, "Product RM Group Data", sep = " ")
    myheader <- c(h1 = 7)
    names(myheader) <- c(h1)
    col_names <- ifelse(y == current_year,
                        c("Product RM Group", "Yield Advantage", "Win Percentage", "Num of Comparisons", "Moisture Delta", "Num of Locs", "Check Yield"),
                        c("Product RM Group", "Yield Advantage", "Win Percentage", "Num of Comparisons", "Comparisons Won", "Num of Locs", "Check Yield"))
    
    setnames(df, col_names)
    setcolorder(df, c(1,6,4,5,7,2,3))
    last_row = nrow(df)
    df <- df[order(df$`Product RM Group`), ]
    
    kable(df, row.names = FALSE) %>%
      kable_styling(bootstrap_options = c("striped", "hover", "condensed", "hold_position", full_width = FALSE, stripe_color = "gray")) %>%
      add_header_above(header = myheader, bold = TRUE, background = "myblue3") %>%
      row_spec(0, bold = TRUE) %>%
      row_spec(last_row, color = 'blue') %>%
      column_spec(2, width = "4.5em") %>%
      column_spec(3:4, width = "6.5em") %>%
      column_spec(5:6, width = "5em") %>%
      column_spec(1, width = "6em", border_left = TRUE) %>%
      column_spec(7, width = "5em", border_right = TRUE) 
  }
}

 
 
# table by age
Age_table = function(dataframe){
dataframe <- subset(dataframe,PROJECTED_AGE_H != "",select = -comp_grp)
 
 
if (nrow(dataframe) == 0) {
  cat(paste("No data available by product age in", "2023,", "number of location <= 10"))
} else {
  dataframe$PROJECTED_AGE_H <- as.factor(dataframe$PROJECTED_AGE_H)
  #dataframe$PROJECTED_AGE_H<- factor(dataframe$PROJECTED_AGE_H, levels = c("1","2","3","4","5","6","7+"))
  dataframe <- dataframe[order(dataframe$PROJECTED_AGE_H),]
  setnames(dataframe,c("Age","Yield Advantage","Win Percentage","Num of Comparisons","Moisture Delta","Num of Locs","Check Yield"))
  setcolorder(dataframe,c(1,6,4,5,7,2,3))
  kable(dataframe,row.names = FALSE)%>% kable_styling(bootstrap_options = c("striped", "hover", "condensed","hold_position",full_width = F,stripe_color = "gray")) %>%
                        add_header_above(c("2023 Product Age Data"=7), bold = T, background = "myblue3") %>% 
                        row_spec(0,bold = T) %>% 
                        column_spec(2:4,width = "6em") %>%
                        column_spec(3,width = "7em") %>%
                        column_spec(5:6,width = "5.5em") %>%
                        column_spec(1,width = "3em",border_left = TRUE) %>%
                        column_spec(7,width = "5em",border_right = TRUE) 
}
 
}
 
 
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



