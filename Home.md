Error in `$<-.data.frame`(`*tmp*`, "header", value = character(0)) :
replacement has 0 rows, data has 1

 stop(sprintf(ngettext(N, "replacement has %d row, data has %d", "replacement has %d rows, data has %d"), N, nrows), domain = NA)
`$<-.data.frame`(`*tmp*`, "header", value = character(0))
`$<-`(`*tmp*`, "header", value = character(0))
htmlTable_add_header_above(kable_input, header, bold, italic,
monospace, underline, strikeout, align, color, background,
font_size, angle, escape, line, line_sep, extra_css, include_empty)
add_header_above(., header = header_title, bold = T, background = "myblue3")
column_spec(., 1, width = "5em", border_left = TRUE)
column_spec(., 2, width = "4em")
column_spec(., 2:3, width = "8em")
column_spec(., 4, width = "8em", border_right = TRUE)
row_spec(., 0, bold = T)
kable(genadvPS, row.names = FALSE) %>% kable_styling(bootstrap_options = c("striped",
"hover", "condensed", "center", full_width = F, font_size = 0.5)) %>%
add_header_above(header = header_title, bold = T, background = "myblue3") %>%
column_spec(1, width = "5em", border_left = TRUE) %>% column_spec(2, ...

generate_breeding_locations_by_productRM_table(df.gad, title = "All Traits vs All Competitors' across Traits")

