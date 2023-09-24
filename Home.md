```{r comments-section1, eval=params$include_comments}
text <- cat((strwrap(str_split(dftable[1, 2], "\n")[[1]], 90)),sep = "\n")
```


if (params$include_comments) {
  cat("\\section{Performance Comments:}")
}


\small 
 

```{r comments-section2, eval=params$include_comments}
text <- cat((strwrap(str_split(dftable[1, 3], "\n")[[1]], 90)),sep = "\n")
```
if (params$include_comments) {
  cat("#### 115 -")
}
```{r comments-section3, eval=params$include_comments}
text <- cat((strwrap(str_split(dftable[1, 4], "\n")[[1]], 90)),sep = "\n")
```
if (params$include_comments) {
  cat("#### 110 -")
}
```{r comments-section4, eval=params$include_comments}
text <- cat((strwrap(str_split(dftable[1, 5], "\n")[[1]], 90)),sep = "\n")
```
if (params$include_comments) {
  cat("#### 105 -")
}
```{r comments-section5, eval=params$include_comments}
text <- cat((strwrap(str_split(dftable[1, 6], "\n")[[1]], 90)),sep = "\n")
```
if (params$include_comments) {
  cat("#### 100 -")
}
```{r comments-section6, eval=params$include_comments}
text <- cat((strwrap(str_split(dftable[1, 7], "\n")[[1]], 90)),sep = "\n")
```
if (params$include_comments) {
  cat("#### 95 -")
}
```{r comments-section7, eval=params$include_comments}
text <- cat((strwrap(str_split(dftable[1, 8], "\n")[[1]], 90)),sep = "\n")
```
if (params$include_comments) {
  cat("#### 90 -")
}
```{r comments-section8, eval=params$include_comments}
text <- cat((strwrap(str_split(dftable[1, 9], "\n")[[1]], 90)),sep = "\n")
```
if (params$include_comments) {
  cat("#### 85 -")
}
```{r comments-section9, eval=params$include_comments}
text <- cat((strwrap(str_split(dftable[1, 10], "\n")[[1]], 90)),sep = "\n")
```
if (params$include_comments) {
  cat("#### 80 -")
}
```{r comments-section10, eval=params$include_comments}
text <- cat((strwrap(str_split(dftable[1, 11], "\n")[[1]], 90)),sep = "\n")
```

if (params$include_comments) {
  cat("#### Genetic Advantage:")
} 

 
```{r comments-section11, eval=params$include_comments}
text <- cat((strwrap(str_split(dftable[1, 12], "\n")[[1]], 90)),sep = "\n")
```

if (params$include_comments) {
  cat("#### Key Corn Competitor Comments:")
}
  

 
```{r comments-section12, eval=params$include_comments}
text <- cat((strwrap(str_split(dftable[1, 13], "\n")[[1]], 90)),sep = "\n")
```

if (params$include_comments) {
  cat("#### Products/Technology:")
}
  
if (params$include_comments) {
  cat("#### Disease Class")
}
 

 
```{r comments-section13, eval=params$include_comments}
text <- cat((strwrap(str_split(dftable[1, 14], "\n")[[1]], 90)),sep = "\n")
```

if (params$include_comments) {
  cat("#### Trecepta")
}
 

 
```{r comments-section14, eval=params$include_comments}
text <- cat((strwrap(str_split(dftable[1, 15], "\n")[[1]], 90)),sep = "\n")
```


if (params$include_comments) { cat(“\section{Performance Comments:}”) }
if (params$include_comments) { cat(“#### 115 -”) }
if (params$include_comments) { cat(“#### 110 -”) }
if (params$include_comments) { cat(“#### 105 -”) }
if (params$include_comments) { cat(“#### 100 -”) }
if (params$include_comments) { cat(“#### 95 -”) }
if (params$include_comments) { cat(“#### 90 -”) }
if (params$include_comments) { cat(“#### 85 -”) }
if (params$include_comments) { cat(“#### 80 -”) }
if (params$include_comments) { cat(“#### Genetic Advantage:”) }
if (params$include_comments) { cat(“#### Key Corn Competitor Comments:”) }
if (params$include_comments) { cat(“#### Products/Technology:”) }
if (params$include_comments) { cat(“#### Disease Class”) }
if (params$include_comments) { cat(“#### Trecepta”) }