add_header_above(c("2023 Product Age Data"=7), bold = T, background = "myblue3") %>% 
                          row_spec(0,bold = T) %>% 
                          column_spec(2:4,width = "6em") %>%
                          column_spec(3,width = "7em") %>%
                          column_spec(5:6,width = "5.5em") %>%
                          column_spec(1,width = "3em",border_left = TRUE) %>%
                          column_spec(7,width = "5em",border_right = TRUE)