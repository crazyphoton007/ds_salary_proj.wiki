```{r}
df.rm.d.p <- generate_summary_tables_moisture(df.d.p, by = "Prod_RM_Group")
```

 
```{r}

# Function to read the data
read_data <- function(file_name) {
  if(length(file_name) == 0) {
    return(df[0, ])
  } else {
    return(data.table(s3read_using(FUN = read.csv,
                                   bucket = "bay-breeding-np-nadit-635590664227",
                                   object = file_name,
                                   stringsAsFactors = FALSE)))
  }
}

# Read previous year's data
df.previous <- read_data(file_name_previous)
df.previous <- df.previous[Yld_Diff_Less100_flag == TRUE]
df.previous.d.p <- df.previous[BRAND_GROUP_H == 'Dekalb' & BRAND_GROUP_C == 'Pioneer']
df.rm.previous.d.p <- generate_summary_tables(df.previous.d.p, "Prod_RM_Group")

# Read previous previous year's data
df.previous.previous <- read_data(file_name_previous_previous)
df.previous.previous <- df.previous.previous[Yld_Diff_Less100_flag == TRUE]

# Read previous 4 years' data
df.previous.4years <- read_data(file_name_previous_4years)
df.previous.4years <- df.previous.4years[Yld_Diff_Less100_flag == TRUE]

# Read previous 5 years' data
df.previous.5years <- read_data(file_name_previous_5years)
df.previous.5years <- df.previous.5years[Yld_Diff_Less100_flag == TRUE]

# Combine data
selected_cols <- c("BR_FIELD_NAME", "YIELD_H", "Yield_Diff", "Win_Lose", "Prod_RM_Group", "BRAND_GROUP_H", "BRAND_NAME_C", "BRAND_GROUP_C")

df.five.years <- rbindlist(list(
  df[, ..selected_cols],
  df.previous[, ..selected_cols],
  df.previous.previous[, ..selected_cols],
  df.previous.4years[, ..selected_cols],
  df.previous.5years[, ..selected_cols]
))

df.five.years.d.p <- df.five.years[BRAND_GROUP_H == 'Dekalb' & BRAND_GROUP_C == 'Pioneer']
df.rm.five.years.d.p <- generate_summary_tables(df.five.years.d.p, "Prod_RM_Group")

``` 
 
```{r fig.height=8, fig.width=20}
grid.arrange(RM_plot(df.rm.d.p)+y,RM_plot(df.rm.previous.d.p)+y.previous, RM_plot(df.rm.five.years.d.p) + y.overall + theme(plot.title = element_text(size = 25, face = "bold")) ,ncol=3)
```

```{r}
RM_table_year(df.rm.d.p,2023,df.d.p)
RM_table_year(df.rm.previous.d.p,2022,df.previous.d.p)
RM_table_year(df.rm.five.years.d.p, "2019-2023", df.five.years.d.p)
```

