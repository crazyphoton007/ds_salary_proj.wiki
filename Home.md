Age_table <- function(dataframe) {
    # Data Pre-processing
    dataframe <- dataframe[dataframe$PROJECTED_AGE_H != "", ]
    dataframe <- dataframe[ , !(names(dataframe) %in% "comp_grp")]
  
    if (nrow(dataframe) == 0) {
        cat(paste0("No data available by product age in ", current_year, " number of location <= 10"))
        return(NULL)
    }

    dataframe$PROJECTED_AGE_H <- as.factor(dataframe$PROJECTED_AGE_H)
    dataframe <- dataframe[order(dataframe$PROJECTED_AGE_H),]

    # Setting Column Names and Order
    col_names <- c("Age", "Yield Advantage", "Win Percentage", "Num of Comparisons", "Moisture Delta", "Num of Locs", "Check Yield")
    setnames(dataframe, col_names)
    setcolorder(dataframe, c(1, 6, 4, 5, 7, 2, 3))

    # Table Formatting and Rendering
    formatted_table <- kable(dataframe, row.names = FALSE) %>%
        kable_styling(bootstrap_options = c("striped", "hover", "condensed", "hold_position", full_width = FALSE, stripe_color = "gray")) %>%
        add_header_above(setNames(list(7), paste0(current_year, " Product Age Data")), bold = TRUE, background = "myblue3") %>%
        row_spec(0, bold = TRUE) %>%
        column_spec(2:4, width = "6em") %>%
        column_spec(3, width = "7em") %>%
        column_spec(5:6, width = "5.5em") %>%
        column_spec(1, width = "3em", border_left = TRUE) %>%
        column_spec(7, width = "5em", border_right = TRUE)
  
    return(formatted_table)
}
