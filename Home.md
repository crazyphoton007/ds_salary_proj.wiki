```{r echo=FALSE, results='asis'}
if (params$country == "usa") {
  options(knitr.kable.NA = '')
  dfS.gad1 <- dfS.usa
  dfS.gad1 <- dfS.gad1 %>% 
    filter(CM_Trait_Matched_Flag == T)
  generate_breeding_product_lists_by_productRM_table(dfS.gad1)
}


```{r echo=FALSE, results='asis'}
options(knitr.kable.NA = '')
dfS.gad2 <- dfS[BRAND_C == 'PIONEER' & CM_Trait_H == 'XF' & CM_Trait_C == "ENLIST E3"]
generate_breeding_product_lists_by_productRM_table(dfS.gad2)
 
```


```{r echo=FALSE, results='asis'}
options(knitr.kable.NA = '')
dfS.gad3 <- dfS.usa[BRAND_C == 'PIONEER' & CM_Trait_C == 'ENLIST E3' & BRAND_H == 'MSTECH' & CM_Trait_C == "ENLIST E3"]
generate_breeding_product_lists_by_productRM_table(dfS.gad3)
```