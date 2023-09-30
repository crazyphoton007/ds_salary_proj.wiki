# plot by product rm and product age
yr01_plot = function(dataframe, ymin = y_axis_min, ymax = y_axis_max, shift = y_label_shift){
  if(nrow(dataframe) >= 1) {
    dataframe <- dataframe %>% 
    select(yld_delta, Prod_RM_Group, PROJECTED_AGE_H) %>% 
    pivot_wider(names_from = PROJECTED_AGE_H, values_from = yld_delta)
    if (!"0" %in% colnames(dataframe)) {
      dataframe$`0` <- NA
    } else if (!"1" %in% colnames(dataframe)) {
      dataframe$`1` <- NA
    }
    dataframe <- dataframe %>% 
    pivot_longer(names_to = "PROJECTED_AGE_H", cols = c("0", "1"), values_to = "yld_delta")
    
  }
  
  p <- ggplot(dataframe,aes(y=yld_delta, x=Prod_RM_Group, fill=PROJECTED_AGE_H,label = round(yld_delta, 1)))+
        geom_bar( stat="identity", position = position_dodge(preserve = "single"),width = 0.9, color = "gray") +  coord_cartesian(ylim = c(ymin, ymax)) +  
        geom_text(aes(x = Prod_RM_Group, y = if_else(yld_delta>0,yld_delta+shift, yld_delta-shift)), 
          #if_else(yld_delta>0,yld_delta+((max(yld_delta)-min(yld_delta))/20),
                                                  #((max(yld_delta)-min(yld_delta))/20))), 
        position = position_dodge(width = 1), size = 7, color = "black")+
        scale_fill_manual(name = "",
                      labels=c("0"="Year0","1"="Year1"),
                      values=c("0" = "#149A40","1"= "#33FA76"))+
        ylab("Yield Advantage (bu/acre)")+
        ggtitle("Yield Advantage for Yr 0 & 1 Products")+
        geom_hline(yintercept=0) +
        theme_bw()+
        theme(strip.text.x = element_text(size = 5, face="bold",color= "blue3"),
              legend.title = element_text(size = 20),
              legend.text = element_text(size = 20),
            #  legend.background = element_rect(linetype = "solid",color="black"),
              legend.key.size = unit(1, 'lines'),
              legend.position = ("bottom"),
              axis.title.x=element_blank(), 
              axis.text.x=element_text(angle = 0 , size = 20,face = "bold"),
              plot.title = element_text(size=30, face="bold", color= "#149A40" , hjust = 0.5),
              plot.margin=unit(c(1,1,1,1), "cm"),
              panel.margin=unit(c(.5,.5,.5,.5), "cm"),
              plot.background = element_rect(colour = "black",size =1),
              axis.text.y=element_text(size=20, face = "bold"),
              axis.title.y=element_text(size=25),
              panel.grid.major.x = element_blank(),
              panel.grid = element_line(colour ="gray",linetype = 2,size = 0.1))
  return(p)
}