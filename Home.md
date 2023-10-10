```{r fig.height=5,fig.width=5,fig.align="center"}
bar_color_legend=function(){
  legend.loc=data.frame('Location_Range'=c('11-25','26-50','51-100','101 and up'), `Color`=c("","","",""))
  
  colnames.style = colnames_style( linewidth = 4,size = 14, fill = NA, linecolor = "grey80" )
  tbody.style = tbody_style(size = 18, fill = NA, linewidth = 3, linecolor = 'grey80')
  fillcolor=c("#C5DDEC","#81CFEB","#3E6AE1","#3100F5")
  
  p.legend=ggtexttable(
    legend.loc, 
    rows = NULL, 
    theme=ttheme(
      colnames.style = colnames.style,
      tbody.style = tbody.style,
      padding = unit(c(1,1.4), "line")
    ))
  for( i in 2:5){
    p.legend = table_cell_bg(p.legend, column =2, row = i, fill = fillcolor[i-1], color="grey80")
  }
  top=tableGrob("Bar Color Legend", 
                theme = ttheme_minimal(
                  base_size = 16,
                  padding = unit(c(1,1,1,1), "lines"),
                  plot.margin= unit(c(1, 1, -1, 1), "lines"),
                  core = list(fg_params=list(font=2))
                ))
grid.arrange(top=top,p.legend,nrow=2)
}
bar_color_legen