```{r}

## install packages, load libraries
# install.packages(c("rworldmap","gridExtra"))
library(rworldmap)
library(ggplot2)
library(gridExtra)
library(RColorBrewer)
# load China data
setwd(choose.dir())
dF <- read.csv("china_awns.csv")

# set as data frame
dF <- as.data.frame(dF)

# plot pies
chinamap <- mapPies(dF =chjp,
        nameX="lon",
        nameY="lat",
        nameZs =c("awnless", "awned"),
        zColours=c("red","blue"),
        ratio=1,
		oceanCol = "gray80",
        landCol = "white",
        symbolSize=2,
		lwd=2,
		borderCol="black",
		addSizeLegend=T,
        addCatLegend=T,
        #mapRegion="asia",
        xlim=c(70,136),
        ylim=c(15,50))

# Add the regression line
chinaplot <- ggplot(dF, aes(x=lat, y=prop, col=prop, size=tot)) + 
  geom_point()+
  geom_smooth(method=lm)
chinaplot + scale_color_gradient(low = "red", high = "blue") + scale_size(range = c(3,10))

# Doesnt really work here
#library("gridExtra")
#grid.arrange(chinamap, chinaplot,ncol=1, nrow=2)

#####################################

# load US data
dF2 <- read.csv("US_awns_centroids.csv")

# set as data frame
dF2 <- as.data.frame(dF2)

# plot pies
usmap <- mapPies(dF =dF2,
        nameX="lon",
        nameY="lat",
        nameZs =c("awnless", "awned"),
        zColours=c("red","blue"),
        ratio=1,
		oceanCol = "gray80",
        landCol = "white",
        symbolSize=4,
		lwd=2,
		borderCol="black",
		addSizeLegend=T,
        addCatLegend=T,
        #mapRegion="asia",
        xlim=c(-90,-70),
        ylim=c(26,45))

# Add the regression line
usaplot <- ggplot(asia, aes(x=lat, y=prop, col=prop, size=tot)) + 
  geom_point()+
  geom_smooth(method=lm)
usaplot + scale_color_gradient(low = "red", high = "blue") + scale_size(range = c(3,10))


uschinaplot<-read.csv("USchina_latlon_prop.csv")
uschinaplot<-as.data.frame(uschinaplot)

uschinaplot2 <- ggplot(uschinaplot, aes(x=lat, y=prop, col=prop, shape=cont)) + 
  geom_point(aes(size=tot))+
  geom_smooth(method=lm, aes(fill=cont))
uschinaplot2 + scale_size(range = c(10,20)) + scale_color_gradient(low = "red", high = "blue")


uschinaplot2 <- ggplot(uschinaplot, aes(x=lat, y=prop, col=cont, shape=cont)) + 
  geom_point(aes(size=tot))+
  scale_color_manual(values=c('orange','green'))+
  geom_smooth(method=lm, aes(fill=cont))
uschinaplot2 + scale_size(range = c(10,20)) 
#+ scale_color_gradient(low = "red", high = "blue")


uschinaplot2 <- ggplot(chjp, aes(x=lat, y=prop, col=cont, shape=cont)) + 
  geom_point(aes(size=tot))+
  scale_color_manual(values=c('red','blue'))+
  geom_smooth(method=lm, aes(fill=cont))
uschinaplot2 + scale_size(range = c(10,20)) 
scale_color_gradient(low = "red", high = "blue")

# load China data
dF <- read.csv("china_awns.csv")

# set as data frame
dF <- as.data.frame(dF)
# plot pies
chinamap <- mapPies(dF =dF,
        nameX="lon",
        nameY="lat",
        nameZs =c("awnless", "awned"),
        zColours=c("darksalmon","deepskyblue"),
        ratio=1,
		oceanCol = "gray80",
        landCol = "white",
        symbolSize=2,
		lwd=2,
		borderCol="black",
		addSizeLegend=T,
        addCatLegend=T,
        #mapRegion="asia",
        xlim=c(70,141),
        ylim=c(15,50))
		
dF2 <- as.data.frame(jp)


chjp<-read.csv("chjp.csv")
chjp<-as.data.frame(chjp)

## filter data for Asian specimens  only
asia <- chjp %>% filter(cont == "Asia")
## filter for US data
us <- chjp %>% filter(cont == "USA")


# plot Asian pie charts
asiamap <- mapPies(dF =asia,
        nameX="lon",
        nameY="lat",
        nameZs =c("awnless", "awned"),
        zColours=c("red","blue"),
        ratio=1,
		oceanCol = "gray80",
        landCol = "white",
        symbolSize=2,
		lwd=2,
		borderCol="black",
		addSizeLegend=T,
        addCatLegend=T,
        #mapRegion="asia",
        xlim=c(70,141),
        ylim=c(15,50))
		
		
# plot US pies
usmap <- mapPies(dF =us,
        nameX="lon",
        nameY="lat",
        nameZs =c("awnless", "awned"),
        zColours=c("red","blue"),
        ratio=1,
		oceanCol = "gray80",
        landCol = "white",
        symbolSize=4,
		lwd=2,
		borderCol="black",
		addSizeLegend=T,
        addCatLegend=T,
        #mapRegion="asia",
        xlim=c(-90,-70),
        ylim=c(26,45))

```