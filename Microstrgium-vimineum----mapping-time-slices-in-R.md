```{r}
# install packages if needed
# install.packages(c("rgbif", "ggplot2", "tidyverse", "gganimate", "ggthemes", "sf", "tools", "maps", "rnaturalearth", "rnaturalearthdata"))
## load libraries
library(shiny)
library(ggplot2)
library(tidyverse)
library(gganimate)
library(ggthemes)
library(sf)
library("tools")
library(maps)
library("rnaturalearth")
library("rnaturalearthdata")
```

```{r}
## Read in data, convert to data.frame, set "awn" as a factor
setwd(choose.dir())
awn <- read.csv("awndatanew.csv")
awn <- data.frame(awn)
```

```{r}
# Remove duplicate records based on latitude
awn <- awn %>% distinct(decimalLatitude, .keep_all = TRUE)
awns <- as.factor(awn$awn)
awn <- data.frame(awn)
```


```{r}
# Generate the map and coordinate boundaries
usa <- ggplot(data = world) +
    #mutate(year = as.numeric(awn$year)) + 
    geom_sf(data = states, fill = NA) + 
    coord_sf(xlim = c(-96, -70), ylim = c(28, 45), expand = FALSE)
```


```{r}
# subset time slices by 15 years, except for 1995-2020 (25 years) for a total of 6 slices
# awn data for each slice as a factor
slice.1935 <- subset(awn, year <= 1935)
awns.1935 <- as.factor(slice.1935$awn)

slice.1950 <- subset(awn, year <= 1950)
awns.1950 <- as.factor(slice.1950$awn)

slice.1965 <- subset(awn, year <= 1965)
awns.1965 <- as.factor(slice.1965$awn)

slice.1980 <- subset(awn, year <= 1980)
awns.1980 <- as.factor(slice.1980$awn)

slice.1995 <- subset(awn, year <= 1995)
awns.1995 <- as.factor(slice.1995$awn)

slice.2020 <- subset(awn, year <= 2020)
awns.2020 <- as.factor(slice.2020$awn)
```

```{r}
# map the occurrence data for 1935
JSmap.1935 <- usa +
    geom_point(data = slice.1935, shape = 21, colour="black", aes(x=decimalLongitude, y=decimalLatitude, fill=awns.1935), size=3, stroke=1) +
    #transition_states(year, transition_length = 1, state_length = 1) + 
    scale_fill_manual(values=c("red", "blue")) +
	 labs(title = '1935')
	
# map the occurrence data for 1950
JSmap.1950 <- usa +
    geom_point(data = slice.1950, shape = 21, colour="black", aes(x=decimalLongitude, y=decimalLatitude, fill=awns.1950), size=3, stroke=1) +
    #transition_states(year, transition_length = 1, state_length = 1) + 
    scale_fill_manual(values=c("red", "blue"))+
	labs(title = '1950')
	
# map the occurrence data for 1965
JSmap.1965 <- usa +
    geom_point(data = slice.1965, shape = 21, colour="black", aes(x=decimalLongitude, y=decimalLatitude, fill=awns.1965), size=3, stroke=1) +
    #transition_states(year, transition_length = 1, state_length = 1) + 
    scale_fill_manual(values=c("red", "blue"))+
	labs(title = '1965')
	
# map the occurrence data for 1980
JSmap.1980 <- usa +
    geom_point(data = slice.1980, shape = 21, colour="black", aes(x=decimalLongitude, y=decimalLatitude, fill=awns.1980), size=3, stroke=1) +
    #transition_states(year, transition_length = 1, state_length = 1) + 
    scale_fill_manual(values=c("red", "blue"))+
	labs(title = '1980')
	
# map the occurrence data for 1995
JSmap.1995 <- usa +
    geom_point(data = slice.1995, shape = 21, colour="black", aes(x=decimalLongitude, y=decimalLatitude, fill=awns.1995), size=3, stroke=1) +
    #transition_states(year, transition_length = 1, state_length = 1) + 
    scale_fill_manual(values=c("red", "blue"))+
	labs(title = '1995')
	
# map the occurrence data for 2020
JSmap.2020 <- usa +
    geom_point(data = slice.2020, shape = 21, colour="black", aes(x=decimalLongitude, y=decimalLatitude, fill=awns.2020), size=3, stroke=1) +
    #transition_states(year, transition_length = 1, state_length = 1) + 
    scale_fill_manual(values=c("red", "blue"))+
	labs(title = '2020')
```


```{r}
library(ggpubr)
slices <- ggarrange(JSmap.1935, JSmap.1950, JSmap.1965, JSmap.1980, JSmap.1995, JSmap.2020, 
          labels = c("A", "B", "C", "D", "E", "F"),
          ncol = 2, nrow = 3)

# plot the maps in a 2 x 3 arrangement
slices
```

```{r}
# Save as .eps
ggsave("2021_05_17_awns_timeslices.eps", device="eps")
```
