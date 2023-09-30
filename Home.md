# plot by product age 
Age_plot = function(dataframe, ymin = y_axis_min, ymax = y_axis_max, shift = y_label_shift){
  # <- dataframe[PROJECTED_AGE_H != "NA",]
  #dataframe<-dataframe[dataframe$PROJECTED_AGE_H %in% c("1","2","3","4","5","6","7+")]
p1<-  ggplot(dataframe , aes(y=yld_adv_sls, x=PROJECTED_AGE_H, fill=comp_grp,label = round(yld_adv_sls, 1)))+ 
      geom_bar( stat="identity", position = "dodge",width = 0.9, color = "black") + coord_cartesian(ylim = c(ymin, ymax)) +
      geom_text(aes(x = PROJECTED_AGE_H, y = if_else(yld_adv_sls>0,yld_adv_sls+shift, yld_adv_sls-shift)), 
      #if_else(yld_adv_sls>0,yld_adv_sls+((max(yld_adv_sls)-min(yld_adv_sls))/20),
                                                 #((max(yld_adv_sls)-min(yld_adv_sls))/20))), 
      position = position_dodge(width = 1), size = 7, color = "black")+
      scale_fill_manual(name="Comparision Group", 
      labels=c("1"="11-25","2"="26-50","3"="51-100","4"="101 and up"),
      values=c("1"= "#C5DDEC", "2"="#81CFEB",      
                        "3"="#3E6AE1","4"= "#3100F5"))+
      ylab("Yield Advantage(bu/acre)")+
      geom_hline(yintercept=0) +
      ggtitle("Yield Advantage by Product Age")+
      theme_bw()+
    # scale_y_continuous(minor_breaks = seq(0,3, 0.25), breaks = seq(0, 3, 0.5))+
      theme(strip.text.x = element_text(size = 5, face="bold",color= "blue3"),
            legend.position = ("none"),
            axis.title.x=element_blank(), 
            axis.text.x=element_text(angle = 0 , size = 20,face = "bold",vjust = 0.5),
            plot.title = element_text(size=30, face="bold", color= "royalblue3" , hjust = 0.5),
            plot.margin=unit(c(1,1,1,1), "cm"),
            panel.margin=unit(c(.5,.5,.5,.5), "cm"),
            plot.background = element_rect(colour = "black",size =1),
            axis.text.y=element_text(size=20, face = "bold"),
            axis.title.y=element_text(size=25),
            panel.grid.major.x = element_blank(),
            panel.grid = element_line(colour ="gray",linetype = 2,size = 0.1))
return(p1)
}