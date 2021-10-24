Welcome to the Awns-manuscript-R-code wiki!

```{r}
# Using dplyr/tidyverse to reorganize data into "tidy" format
library(tidyr)


#########################################################################################################
#####   Tidying the data  ###############################################################################
#########################################################################################################

setwd(choose.dir())

# read in full dataset
florets<-read.csv("full_floret_data.csv")

# modified to exclude awnless accessions. It was just easier this way...
totalawns<-read.csv("total_awns.csv") # modified to exclude awnless accessions. It was just easier this way...

# filter on measurements (filter)
# use tidyr to generate 'long-format' tidy data (gather)

install.packages(c("tidyr","tidyverse","dplyr","lme4","lmerTest","ggpubr","rstatix","broom","car")
                 
                 library(tidyr)
                 library(tidyverse)
                 library(dplyr)
                 
                 awnL <- florets %>% filter(measurement == "awnL")
                 longawnL <- awnL %>% gather (floret, awn.length, Floret1:Floret5)
                 
                 awnangle <-florets %>% filter(measurement == "awnangle")
                 longawnangle <- awnangle %>% gather (floret, awn.angle, Floret1:Floret5)
                 
                 floretL <-florets %>% filter(measurement == "L")
                 longfloretL <- floretL %>% gather (floret, floret.length, Floret1:Floret5)
                 
                 floretW <-florets %>% filter(measurement == "W")
                 longfloretW <- floretW %>% gather (floret, floret.width, Floret1:Floret5)
                 
                 ############################################################################################################
                 #####   Running mixed-effect models to account for non-independence    #####################################
                 #####   For example, 5 floret measurements on the same plant are NOT independent!!!   ######################
                 ############################################################################################################
                 
                 
                 # Mixed-effect models in R. Treat florets/accession as random effect = (1|accession)
                 # Non-independence of floret measurements among accessions
                 
                 library(lme4)
                 library(lmerTest)
                 library(tidyverse)
                 library(ggpubr)
                 library(rstatix)
                 library(broom)
                 library(car)
                 library(gridExtra)
                 library(moments)
                 library(texreg)
                 
                 
                 ### Check data normality with density and qq plots
                 
                 dens.floret.L<-ggdensity(longfloretL$floret.length, fill = "lightgray")+
                   stat_overlay_normal_density(color = "red", linetype = "dashed")+
                   xlab("floret length")
                 qq.floret.L<-ggqqplot(longfloretL$floret.length)
                 #grid.arrange(dens.floret.L,qq.floret.L)
                 shapiro.test(longfloretL$floret.length)
                 skewness(longfloretL$floret.length, na.rm = TRUE)
                 kurtosis(longfloretL$floret.length, na.rm = TRUE)
                 
                 dens.floret.W<-ggdensity(longfloretW$floret.width, fill = "lightgray")+
                   stat_overlay_normal_density(color = "red", linetype = "dashed")+
                   xlab("floret width")
                 
                 qq.floret.W<-ggqqplot(longfloretW$floret.width)
                 shapiro.test(longfloretW$floret.width)
                 skewness(longfloretW$floret.width, na.rm = TRUE)
                 kurtosis(longfloretW$floret.width, na.rm = TRUE)
                 
                 ### log transformation
                 
                 log10.floret.length <- log10(longfloretL$floret.length)
                 log10.floret.width <- log10(longfloretW$floret.width)
                 
                 
                 ### Check data normality after log 10 transformation with density and qq plots
                 
                 log10.dens.floret.L<-ggdensity(log10.floret.length, fill = "lightgray")+
                   stat_overlay_normal_density(color = "red", linetype = "dashed")+
                   xlab("log10 floret length")
                 
                 log10.qq.floret.L<-ggqqplot(log10.floret.length)
                 # grid.arrange(log10.dens.floret.L,log10.qq.floret.L)
                 shapiro.test(log10.floret.length)
                 skewness(log10.floret.length, na.rm = TRUE)
                 kurtosis(log10.floret.length, na.rm = TRUE)
                 
                 log10.dens.floret.W<-ggdensity(log10.floret.width, fill = "lightgray")+
                   stat_overlay_normal_density(color = "red", linetype = "dashed")+
                   xlab("log10 floret width")
                 
                 log10.qq.floret.W<-ggqqplot(log10.floret.width)
                 # grid.arrange(dens.floret.W,qq.floret.W)
                 shapiro.test(log10.floret.width)
                 skewness(log10.floret.width, na.rm = TRUE)
                 kurtosis(log10.floret.width, na.rm = TRUE)
                 
                 grid.arrange(dens.floret.L, qq.floret.L, log10.dens.floret.L, log10.qq.floret.L, dens.floret.W,qq.floret.W, log10.dens.floret.W, log10.qq.floret.W, nrow = 4)
                 
                 
                 
                 
                 m1<-lmer(floret.length~lat+(1|accession),data=longfloretL)
                 m2<-lmer(floret.length~factor(awn)+(1|accession),data=longfloretL)
                 m4<-lmer(floret.width~factor(awn)+(1|accession),data=longfloretW)
                 m3<-lmer(floret.width~lat+(1|accession),data=longfloretW)
                 m5<-lmer(awn.length~lat+(1|accession),data=totalawns)
                 m6<-lmer(awn.angle~factor(awn)+(1|accession),data=totalawns)
                 m7<-lmer(awn.angle~lat+(1|accession),data=totalawns)
                 m8<-lmer(awn.angle~factor(awn)+(1|accession),data=totalawns)
                 m9<-lmer(awn.angle~awn.length+(1|accession),data=totalawns)
                 
                 
                 ### Generalized linear mixed models on log-transformed data
                 glm.floret.length <- glmer(log10(floret.length)~factor(awn)+log10(lat)+(1|accession),data=longfloretL,family="gaussian")
                 glm.floret.width <- glmer(log10(floret.width)~factor(awn)+log10(lat)+(1|accession),data=longfloretW,family="gaussian")
                 glm.awn.angle <- glmer(log10(awn.angle+1)~factor(awn)+log10(lat)+(1|accession),data=totalawns,family="gaussian")
                 glm.awn.length <- glmer(log10(awn.length)~factor(awn)+log10(lat)+(1|accession),data=totalawns,family="gaussian")
                 
                 ### summarize models
                 model.names <- c("Floret length","floret width", "Awn angle", "Awn length")
                 screenreg(l = list(glm.floret.length,glm.floret.width,glm.awn.angle,glm.awn.length),custom.model.names=model.names)
                 
                 ### Save output table
                 htmlreg(l = list(glm.floret.length,glm.floret.width,glm.awn.angle,glm.awn.length),custom.model.names=model.names, file = "GLM_models_logTF_2021_03_16.doc")
                 
                 ### Tukey-adjusted pairwise posthoc tests
                 
                 library(multcomp)
                 summary(glht(glm.floret.length, emm(pairwise ~ factor(awn))),adjust="tukey")
                 
                 ### no need to run the following, as width is non-significant and angle/awnlength only have 2 factors
                 summary(glht(glm.floret.width, emm(pairwise ~ factor(awn))),adjust="tukey")
                 summary(glht(glm.awn.angle, emm(pairwise ~ factor(awn))),adjust="tukey")
                 summary(glht(glm.awn.length, emm(pairwise ~ factor(awn))),adjust="tukey")
                 
                 
                 
                 
                 # models <- list(m1, m2, m3, m4, m5, m6, m7, m8, m9)
                 # models.glm<- list(glm.floret.length,glm.floret.width)
                 
                 ## give the long-format summaries of all nine models
                 # lapply(models, summary)
                 # lapply(models.glm,summary)
                 
                 # allows Tukey HSD post-hoc comparisons for mixed models
                 # library(emmeans)
                 # emmeans(m2, pairwise~awn)
                 # emmeans(m4, pairwise~awn)
                 
                 savehistory("D:/001_research/MANUSCRIPTS/2021_JS_awn_MS/2021_03_02_R_history.txt")
```       
