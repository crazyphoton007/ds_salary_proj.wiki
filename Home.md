\pagebreak

\LARGE
```{r echo=FALSE, results='asis'}
if (params$country == "usa") {
  cat("\\textbf{Yield Advantage for Bayer All traits(including MS Tech) vs All Competitors' Similar Traits}")
} else if (params$country == "canada") {
  cat("\\textbf{Yield Advantage for Bayer All traits(including XtendFlex) vs All Competitors' Similar Traits}")
}



















Error in generate_breeding_locations_by_productRM_table(df.gadtab, title = "All Traits vs All Competitors' across Traits") : 
  argument "country" is missing, with no default
Calls: <Anonymous> ... eval -> generate_breeding_locations_by_productRM_table