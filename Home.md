\pagebreak

\LARGE
```{r echo=FALSE, results='asis'}
if (params$country == "usa") {
  cat("Yield Advantage for Bayer All traits(including MS Tech) vs All Competitors' Similar Traits")
} else if (params$country == "canada") {
  cat("Yield Advantage for Bayer All traits(including XtendFlex) vs All Competitors' Similar Traits")
}
