---
title: "Awn and floret data analysis"
output:
  html_document:
    df_print: paged
editor_options: 
  chunk_output_type: console
---

This is an [R Markdown](http://rmarkdown.rstudio.com) Notebook. When you execute code within the notebook, the results appear beneath the code. 

Try executing this chunk by clicking the *Run* button within the chunk or by placing your cursor inside it and pressing *Ctrl+Shift+Enter*. 

```{r}
library(tidyr)
library(tidyverse)
library(dplyr)
library(lme4)
library(lmerTest)
library(tidyverse)
library(ggpubr)
library(rstatix)
library(broom)
library(car)
```
```{r}
# read in full dataset
florets<-read.csv("full_floret_data.csv")

# modified to exclude awnless accessions. It was just easier this way...
totalawns<-read.csv("total_awns.csv") # modified to exclude awnless accessions. It was just easier this way...
```
```{r}
# filter on measurements (filter)
# use tidyr to generate 'long-format' tidy data (gather)
awnL <- florets %>% filter(measurement == "awnL")
longawnL <- awnL %>% gather (floret, awn.length, Floret1:Floret5)

awnangle <-florets %>% filter(measurement == "awnangle")
longawnangle <- awnangle %>% gather (floret, awn.angle, Floret1:Floret5)

floretL <-florets %>% filter(measurement == "L")
longfloretL <- floretL %>% gather (floret, floret.length, Floret1:Floret5)

floretW <-florets %>% filter(measurement == "W")
longfloretW <- floretW %>% gather (floret, floret.width, Floret1:Floret5)
```
```{r}
m1<-lmer(floret.length~lat+(1|accession),data=longfloretL)
m2<-lmer(floret.length~factor(awn)+(1|accession),data=longfloretL)
m4<-lmer(floret.width~factor(awn)+(1|accession),data=longfloretW)
m3<-lmer(floret.width~lat+(1|accession),data=longfloretW)
m5<-lmer(awn.length~lat+(1|accession),data=totalawns)
m6<-lmer(awn.angle~factor(awn)+(1|accession),data=totalawns)
m7<-lmer(awn.angle~lat+(1|accession),data=totalawns)
m8<-lmer(awn.angle~factor(awn)+(1|accession),data=totalawns)
m9<-lmer(awn.angle~awn.length+(1|accession),data=totalawns)

models <- list(m1, m2, m3, m4, m5, m6, m7, m8, m9)

## give the long-format summaries of all nine models
lapply(models, summary)

# allows Tukey HSD post-hoc comparisons for mixed models
library(emmeans)
emmeans(m2, pairwise~awn)
emmeans(m4, pairwise~awn)
```
```{r}
glm1<-glmer(log10(floret.length)~lat+(1|accession),data=longfloretL, family = gaussian)
glm2<-glmer(log10(floret.length)~factor(awn)+(1|accession),data=longfloretL)
glm4<-glmer(log10(floret.width)~factor(awn)+(1|accession),data=longfloretW)
glm3<-glmer(log10(floret.width)~lat+(1|accession),data=longfloretW)
glm5<-glmer(log10(awn.length)~lat+(1|accession),data=totalawns)
glm6<-glmer(log10(awn.angle)~factor(awn)+(1|accession),data=totalawns)
glm7<-glmer(log10(awn.angle)~lat+(1|accession),data=totalawns)
glm8<-glmer(log10(awn.angle)~factor(awn)+(1|accession),data=totalawns)
glm9<-glmer(log10(awn.angle)~awn.length+(1|accession),data=totalawns)glm9
```
```{r}
dens.log10<-ggdensity(log10(longfloretL$floret.length), fill="lightgray")+
stat_overlay_normal_density(color = "red", linetype = "dashed")
dens.log10
```

Add a new chunk by clicking the *Insert Chunk* button on the toolbar or by pressing *Ctrl+Alt+I*.

When you save the notebook, an HTML file containing the code and output will be saved alongside it (click the *Preview* button or press *Ctrl+Shift+K* to preview the HTML file).

The preview shows you a rendered HTML copy of the contents of the editor. Consequently, unlike *Knit*, *Preview* does not run any R code chunks. Instead, the output of the chunk when it was last run in the editor is displayed.
