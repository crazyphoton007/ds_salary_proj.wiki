```{r fig.align="center"}
table_title <- if (params$country == "usa") {
    "MS Tech vs Pioneer ENLIST E3"
} else {
    "XtendFlex vs Pioneer Xtend"
}

generate_breeding_locations_by_productRM_table(df.gadtab5, title = table_title)
