

\pagebreak

\LARGE

```{r echo=FALSE, results='asis'}

if (params$country == "usa") {
  cat("\\textbf{Products in MS Tech vs Pioneer ENLIST E3 Graphs}")
} 

```



```{r echo=FALSE, results='asis'}
options(knitr.kable.NA = '')
if (params$country == "usa") {

dfS.gad3 <- dfS.usa[BRAND_C == 'PIONEER' & CM_Trait_C == 'ENLIST E3' & BRAND_H == 'MSTECH' & CM_Trait_C == "ENLIST E3"]
generate_breeding_product_lists_by_productRM_table(dfS.gad3, country = params$country)
}
```

\pagebreak

\LARGE

```{r echo=FALSE, results='asis'}

if (params$country == "can") {
  cat("\\textbf{Yield Advantage for Bayer Xtend vs Pioneer & Syngenta Xtend}")
} 


```


! Misplaced alignment tab character &.
<argument> ...vantage for Bayer Xtend vs Pioneer &
                                                   Syngenta Xtend
l.320 ... Bayer Xtend vs Pioneer & Syngenta Xtend}

Error: LaTeX failed to compile outputfiles_2023/breeding_2023/NA_2023_Soy_Breeding_Performance_Report_CAN_Oct_24_2023.tex. See https://yihui.org/tinytex/r/#debugging for debugging tips. See NA_2023_Soy_Breeding_Performance_Report_CAN_Oct_24_2023.log for more info