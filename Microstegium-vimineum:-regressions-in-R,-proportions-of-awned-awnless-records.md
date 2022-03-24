```{r}

### in this analysis, I regressed the proportion of awned individuals from herbarium sheets of Japanese stiltgrass vs. log(latitude)
### Latitudes are the centroids of US states, Chinese, Provinces, etc.

library(dplyr)

chjp <- read.csv("chjp.csv")
chjp<-as.data.frame(chjp)

# specify sepearate regressions for Asia & USA
models<-dlply(chjp, "cont", function(df)

# regress proportion awned vs log(latitude)
lm(prop~log(lat),data=df))

# get coefficients (y=lat*x+intercept)
ldply(models,coef)

# summarize models
l_ply(models,summary,.print=TRUE)



##############################

## filter data for Asian specimens  only
asia <- chjp %>% filter(cont == "Asia")
## filter for US data
us <- chjp %>% filter(cont == "USA")

## fit regressions for proportion awned vs latitude separately
fitsus   <- lm(prop ~ lat, data=us)
fitsasia <- lm(prop ~ lat, data=asia)

## look at the models individually
summary(fitsasia)
summary(fitsus)

## make a nice, html formatted table
install.packages("stargazer")
library(stargazer)
stargazer(fitsasia,fitsus,type="html")   ## then open in browser, copy/paste into ms word document

```





