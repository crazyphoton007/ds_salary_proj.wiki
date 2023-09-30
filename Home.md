y.overall = ggtitle(paste(params$current_year - 4, "-", params$current_year, "Average Yield Advantage \n by Product RM Group"))
y.previous = ggtitle(paste(params$current_year - 1, "Yield Advantage \n by Product RM Group"))
y = ggtitle(paste(params$current_year, "Yield Advantage \n by Product RM Group"))

add_header_above(c("2023 Sales Region Data"=7), bold = T, background = "myblue3") %>% 

add_header_above(c(paste(params$current_year, "Sales Region Data")=7), bold = T, background = "myblue3") %>%

setnames(dataframe,c("2023 Sales Region","Yield Advantage","Win Percentage","Num of Comparisons","Comparisons Won","Num of Locs","Check Yield"))


setnames(dataframe, c(paste0(params$current_year, " Sales Region"), "Yield Advantage", "Win Percentage", "Num of Comparisons", "Comparisons Won", "Num of Locs", "Check Yield"))
