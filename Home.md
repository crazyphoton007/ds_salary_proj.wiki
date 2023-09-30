# In SReg_table
...
kable(dataframe, row.names = FALSE) %>%
    kable_styling(bootstrap_options = c("striped", "hover", "condensed", "hold_position", full_width = FALSE, stripe_color = "gray")) %>%
    add_header_above(c(header_label = 7), bold = TRUE, background = "myblue3") %>%
...


# In RM_table
...
kable(df, row.names = FALSE) %>%
        kable_styling(bootstrap_options = c("striped", "hover", "condensed", "hold_position", full_width = F, stripe_color = "gray")) %>%
        add_header_above(c(header_label = 7), bold = T, background = "myblue3") %>%
...


add_header_above(c(header_label = 7), bold = T, background = "myblue3")

add_header_above(c(paste(z, "Product RM Group Data") = 7), bold = T, background = "myblue3")

