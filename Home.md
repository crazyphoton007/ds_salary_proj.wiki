```{r comments-section1, eval=params$include_comments}
text <- cat((strwrap(str_split(dftable[1, 2], "\n")[[1]], 90)),sep = "\n")
```


\section{Performance Comments:} 


\small 
 

```{r comments-section2, eval=params$include_comments}
text <- cat((strwrap(str_split(dftable[1, 3], "\n")[[1]], 90)),sep = "\n")
```
#### 115 -
```{r comments-section3, eval=params$include_comments}
text <- cat((strwrap(str_split(dftable[1, 4], "\n")[[1]], 90)),sep = "\n")
```