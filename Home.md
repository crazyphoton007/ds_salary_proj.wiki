barColorLegend <- function() {
  legendData <- data.frame(
    Location_Range = c('11-25', '26-50', '51-100', '101 and up'),
    Color = c("", "", "", "")
  )
  
  fillColors <- c("#C5DDEC", "#81CFEB", "#3E6AE1", "#3100F5")
  
  pLegend <- ggtexttable(
    legendData, 
    rows = NULL, 
    theme = ttheme(
      colnames.style = colnames_style(linewidth = 4, size = 14, fill = NA, linecolor = "grey80"),
      tbody.style = tbody_style(size = 18, fill = NA, linewidth = 3, linecolor = 'grey80'),
      padding = unit(c(1, 1.4), "line")
    )
  )
  
  for (i in seq_along(fillColors)) {
    pLegend = table_cell_bg(pLegend, column = 2, row = i + 1, fill = fillColors[i], color = "grey80")
  }
  
  topTitle <- tableGrob(
    "Bar Color Legend", 
    theme = ttheme_minimal(
      base_size = 16,
      padding = unit(c(1, 1, 1, 1), "lines"),
      plot.margin = unit(c(1, 1, -1, 1), "lines"),
      core = list(fg_params = list(font = 2))
    )
  )
  
  grid.arrange(top = topTitle, pLegend, nrow = 2)
}

barColorLegend()
