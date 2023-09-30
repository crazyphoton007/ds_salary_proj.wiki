RM_table_year <- function(dataframe, y, original_df) {
  
  dataframe <- subset(dataframe, select = -comp_grp)
  
  if(nrow(dataframe) == 0) {
    cat(paste0("No data available by product RM in ", y, ", number of location <= 10"))
    return(NULL)
  }
  
  if(y %in% c(2023, 2024)) { # Adjust this list if you have other specific years with special behavior
    column_names <- c("Product RM Group", "Yield Advantage", "Win Percentage", 
                      "Num of Comparisons", "Moisture Delta", "Num of Locs", "Check Yield")
  } else {
    column_names <- c("Product RM Group", "Yield Advantage", "Win Percentage", 
                      "Num of Comparisons", "Comparisons Won", "Num of Locs", "Check Yield")
  }
  
  df <- rbind(dataframe, original_df %>%
               transmute(
                 Prod_RM_Group = "Grand Total",
                 yld_adv_sls = mean(Yield_Diff, na.rm = TRUE) %>% round(1),
                 win_rate_sls = ((sum(Win_Lose) / n()) * 100) %>% round(1),
                 data_points = n(),
                 comparisons_won = ifelse("Comparisons Won" %in% column_names, sum(Win_Lose), NA),
                 moisture_adv_sls = ifelse("Moisture Delta" %in% column_names, mean(MST_Diff, na.rm = TRUE), NA) %>% round(1),
                 num_of_locations = length(unique(BR_FIELD_NAME)),
                 check_yield = mean(YIELD_H, na.rm = TRUE) %>% round(1)
               ) %>% distinct())
  
  h1 <- ifelse(is.numeric(y), y, paste(as.numeric(substr(y, 1, 4)) - 4, y, sep="-"))
  myheader <- c(h1 = 7)
  names(myheader) <- c(h1)
  
  setnames(df, column_names)
  setcolorder(df, c("Product RM Group", "Num of Locs", "Num of Comparisons", "Comparisons Won", "Check Yield", "Yield Advantage", "Win Percentage"))
  last_row <- nrow(df)
  df <- df[order(df$`Product RM Group`),]
  
  table <- kable(df, row.names = FALSE) %>%
    kable_styling(...) %>%
    # ... (rest of your kable styling code)
  
  return(table)
}


current_year <- 2024 # or 2023 or any year
previous_year <- current_year - 1
five_years <- paste(previous_year - 4, previous_year, sep="-")

# Call the function with dynamic years
RM_table_year(get(paste0("df.rm.", ifelse(current_year == current_year, "d.p", paste0(current_year, ".d.p")))), current_year, get(paste0("df.", ifelse(current_year == current_year, "d.p", paste0(current_year, ".d.p")))))
RM_table_year(get(paste0("df.rm.", ifelse(previous_year == current_year, "previous.d.p", paste0(previous_year, ".d.p")))), previous_year, get(paste0("df.", ifelse(previous_year == current_year, "previous.d.p", paste0(previous_year, ".d.p")))))
RM_table_year(get(paste0("df.rm.", ifelse(five_years == "2019-2023", "five.years.d.p", "five.years.d.p"))), five_years, get(paste0("df.", ifelse(five_years == "2019-2023", "five.years.d.p", "five.years.d.p"))))
