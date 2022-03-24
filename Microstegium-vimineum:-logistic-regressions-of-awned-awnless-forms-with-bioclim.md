```{r}

chart.Correlation(df2,
                  method="spearman",
                  histogram=TRUE,
                  pch=16)
				  
				  
				  
model.null = glm(names ~ 1,
                 data=df2,
                 family = binomial(link="logit")
                 )

# 


library(dplyr)

df2 = 
select(df2,
names,
Annual_mean_temperature,
Mean_diurnal_range,
Isothermality,
Temperature_Seasonality,
Max_Temperature_of_Warmest_Month,
Min_Temperature_of_Coldest_Month,
Temperature_Annual_Range,
Mean_Temperature_of_Wettest_Quarter,
Mean_Temperature_of_Driest_Quarter,
Mean_Temperature_of_Warmest_Quarter,
Mean_Temperature_of_Coldest_Quarter,
Annual_Precipitation,
Precipitation_of_Wettest_Month,
Precipitation_of_Driest_Month,
Precipitation_Seasonality,
Precipitation_of_Wettest_Quarter,
Precipitation_of_Driest_Quarter,
Precipitation_of_Warmest_Quarter,
Precipitation_of_Coldest_Quarter)

model.full = gam(names ~ Annual_mean_temperature + Mean_diurnal_range + Isothermality + Temperature_Seasonality + Max_Temperature_of_Warmest_Month + Min_Temperature_of_Coldest_Month + Temperature_Annual_Range + Mean_Temperature_of_Wettest_Quarter + Mean_Temperature_of_Driest_Quarter + Mean_Temperature_of_Warmest_Quarter + Mean_Temperature_of_Coldest_Quarter + Annual_Precipitation + Precipitation_of_Wettest_Month + Precipitation_of_Driest_Month + Precipitation_Seasonality + Precipitation_of_Wettest_Quarter + Precipitation_of_Driest_Quarter + Precipitation_of_Warmest_Quarter + Precipitation_of_Coldest_Quarter,
                 data=df2,
                 family = binomial(link="logit")
                 )
    
step(model.null,
     scope = list(upper=model.full),
             direction="both",
             test="Chisq",
             data=df2)

model.final = glm(names ~ Upland + Migr + Mass + Indiv + Insect + Wood,
                  data=Data,
                  family = binomial(link="logit"),
                  na.action(na.omit)
                  )

summary(model.final)



par(mfrow=c(1,20))
for(i in 1:20) {
    boxplot(df2[,i], main=names(df2)[i])
}











model.full = gam(names ~ Annual_mean_temperature + Mean_diurnal_range + Isothermality + Temperature_Seasonality + Max_Temperature_of_Warmest_Month + Min_Temperature_of_Coldest_Month + Temperature_Annual_Range + Mean_Temperature_of_Wettest_Quarter + Mean_Temperature_of_Driest_Quarter + Mean_Temperature_of_Warmest_Quarter + Mean_Temperature_of_Coldest_Quarter + Annual_Precipitation + Precipitation_of_Wettest_Month + Precipitation_of_Driest_Month + Precipitation_Seasonality + Precipitation_of_Wettest_Quarter + Precipitation_of_Driest_Quarter + Precipitation_of_Warmest_Quarter + Precipitation_of_Coldest_Quarter,
                 data=df2,
                 family = binomial(link="logit")
                 )



probabilities <- model.full %>% predict(df, type = "response")
predicted.classes <- ifelse(probabilities> 0.5, "pos", "neg")
# Model Accuracy
mean(predicted.classes == df2$names)

plot(awn$names ~ awn$Annual_mean_temperature,
     data = df2,
     pch = 16,
     xlab="Annual mean temperature (C)",
     ylab="awn")
	 
	 
	 
df2 %>%
  ggplot(aes(Annual_mean_temperature, names)) +
  geom_point(alpha = 0.5) +
  geom_smooth(method = "glm", method.args = list(family = "binomial")) +
  labs(
    title = "Logistic Regression Model", 
    x = "Annual mean temperature",
    y = "Probability of being awned"
    )
	



model <- glm( names ~., data = df2, family = binomial)

model <- gam( 
names,
Annual_mean_temperature,
Mean_diurnal_range,
Isothermality,
Temperature_Seasonality,
Max_Temperature_of_Warmest_Month,
Min_Temperature_of_Coldest_Month,
Mean_Temperature_of_Wettest_Quarter,
Mean_Temperature_of_Driest_Quarter,
Mean_Temperature_of_Warmest_Quarter,
Mean_Temperature_of_Coldest_Quarter,
Annual_Precipitation,
Precipitation_of_Wettest_Month,
Precipitation_of_Driest_Month,
Precipitation_Seasonality,
Precipitation_of_Wettest_Quarter,
Precipitation_of_Driest_Quarter,
Precipitation_of_Warmest_Quarter,
Precipitation_of_Coldest_Quarter, data = df2, family = binomial)


summary(model)$coef



cor(df2, method = "pearson")


ggcorplot(
  data = df2[4:23],
  var_text_size = 5,
  cor_text_limits = c(5,10))
  
  
  

	 
pcs %>%
  ggplot(aes(temp, awn)) +
  geom_point(alpha = 0.5) +
  geom_smooth(method = "glm", method.args = list(family = "binomial")) +
  labs(
    title = "Logistic Regression Model", 
    x = "PC1 - Temperature",
    y = "Probability of being awned"
    )
	
	
awn %>%
  ggplot(aes(elev, awn)) +
  geom_point(alpha = 0.5) +
  geom_smooth(method = "glm", method.args = list(family = "binomial")) +
  labs(
    title = "Logistic Regression Model", 
    x = "elevation",
    y = "Probability of being awned"
    )
	
	
grid.arrange(p1, p2, nrow = 1)
```