\section{Performance Comments:} 
\small 

#### 120+ -
```{r comment = NA, echo=FALSE}
if (!is.na(dftable[1, 3]) && dftable[1, 3] != "") {
  cat((strwrap(str_split(dftable[1, 3], "\n")[[1]], 90)),sep = "\n")
}
