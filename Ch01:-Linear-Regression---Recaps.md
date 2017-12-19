In this chapter, we will review some related materials essential for the interpretation of the linear regression, which includes:
- interactions
- model interpretation
- model selection
- model validation

## 1. Data exploration
Data exploration is simply the essential step before conducting linear regression. Instead of covering all the perspectives, we will focus on the following properties which are most related to linear regression:
- outliers in the response and explanatory variables.
- collinearity of the explanatory variables.
- relationships between the response and explanatory variables.

### Data
```
Loyn <- read.table("Loyn.txt", header=T, dec=".")
attach(Loyn)
```

### 1.1 outlier detection
- **Histogram**
```
par(mfrow=c(4,2), mar=c(1,1,1,1.5))
hist(AREA)
```
- **Boxplot**
- **Dotchart**
- **Skewness**:
```
library(moments)
skewness(AREA)
agostino.test(AREA)
L.AREA <- log10(AREA)
skewness(L.AREA) # compute the skewness statistic
agostino.test(L.AREA) # hypothesis test of skewness
```

### 1.2 collinearity detection
```
# remove the factor/response variables
Z <- Loyn[,c(-1,-7)]

# transformations
Z$AREA <- log10(Z$AREA)
Z$DIST <- log10(Z$DIST)
Z$LDIST <- log10(Z$LDIST)
colnames(Z) <- c("ABUND", "L.AREA", "L.DIST", "L.LDIST", "YR.ISOL", "ALT")

# add a variable as the response variable
Z <- data.frame(foo=1+rnorm(nrow(Z)), Z)

mod <- lm(foo ~ ., data=Z) # linear regression model

terms <- labels(terms(mod)) # all the explanatory variables
n.terms <- length(terms) # number of explanatory variables
assign <- attr(model.matrix(mod), "assign")
assign <- assign[-1] # remove the intercept term

v <- vcov(mod) # the variance-covariance matrix of the model
v <- v[-1,-1] # remove the intercept term
R <- cov2cor(v) # convert covariance matrix to correlation matrix
detR <- det(R) # compute the determinant of the correlation matrix
```
- **Pairwise scatterplot**
```
panel.cor <- function(x, y, digits=1, prefix="", cex.cor=6)
{
   usr <- par("usr"); on.exit(par(usr))
   par(usr = c(0, 1, 0, 1))
   r1 <- cor(x, y, use="pairwise.complete.obs")
   r <- abs(cor(x, y, use="pairwise.complete.obs"))
   txt <- format(c(r1, 0.123456789), digits=digits)[1]
   txt <- paste(prefix, txt, sep="")
   if (missing(cex.cor)) {
      cex <- 0.9/strwidth(txt)
   } else {
      cex <- cex.cor
   }
   text(0.5, 0.5, txt, cex=cex*r)
}
panel.smooth2 <- function(x, y, col=par("col"), bg=NA, pch=par("pch"),
      cex=1, col.smooth="black", span=2/3, iter=3, ...)
{
   points(x, y, pch=pch, col=col, bg=bg, cex=cex)
   ok <- is.finite(x) & is.finite(y)
   if (any(ok))
      lines(stats::lowess(x[ok], y[ok], f=span, iter=iter), col=1, ...)
}
panel.hist <- function(x, ...)
{
   usr <- par("usr"); onexit(par(usr))
   par(c(usr[1:2], 0, 1.5))
   h <- hist(x, plot=F)
   breaks <- h$breaks; nB <- length(breaks)
   y <- h$counts; y <- y/max(y)
   rect(breaks[-nB], 0, breaks[-1], y, col="white", ...)
}
pairs(Z[,2:7], upper.panel=panel.cor, lower.panel=panel.smooth2, diag.panel=panel.hist)
```
- **Correlation coefficients**
- **Variance Inflation factors (VIF)**
```
# compute the VIF
result <- matrix(0, n.terms, 3)
for (term in 1:n.terms){
   subs <- which(assign == term)
   result[term, 1] <- det(as.matrix(R[subs,subs]))*det(as.matrix(R[-subs,-subs]))/detR
   result[term, 2] <- length(subs)
   result[term, 3] <- result[term,1]^(1/(2*result[term,2]))
}
rownames(result) <- terms
colnames(result) <- c("GVIF", "Df", "GVIF^(1/2Df)")
result
```

### 1.3 Relationship
The most straightforward tool for discovering and presenting the relationship between the response and the explanatory variables is also pair plot between each predictor and the outcome. If the number of predictors is more than 10-15, the pair plot is less useful. However, if you have more than 10 independent variables, it is very likely there exists high collinearity.
```
library(lattice)
coplot()
xyplot()
```

## 2. Linear regression

### 2.1 What is your aim of analysis?
Before conducting the linear regression, you should know what you want to do. It is very difficult to include multiple interaction terms in your model for a small set of observations, especially when there are multiple nominal explanatory variables with more than two levels involved. In fact, we need at least 10 observations for each combination.

### 2.2 Opinions on the subject of interactions
- Start with a model without interaction terms. Apply the model selection and model validation. If the validation shows that there are patterns in the residuals, investigate why. Adding interaction terms may be a way to improve your model.
- Use domain knowledge to decide which interaction terms should be added.
- Apply a data exploration to determine which interactions should be added.
- Identify the prime predictors of interest. Include interactions between these predictors and the other variables.
- Include only the main terms and the two-way interaction terms.
- Include the higher-order interactions only if you have good reasons to do so.
- Include all interactions by default?

## 3. An example
```
mod1 <- lm(ABUND ~ L.AREA+L.DIST+L.LDIST+YR.ISOL+GRAZE+ALT, data=Loyn)
```

### 3.1 Get the numerical output
#### (1) `summary`
```
summary(mod1)

Call:
lm(formula = ABUND ~ L.AREA + L.DIST + L.LDIST + YR.ISOL + GRAZE + 
    ALT, data = Loyn)

Residuals:
     Min       1Q   Median       3Q      Max 
-15.8992  -2.7245  -0.2772   2.7052  11.2811 

Coefficients:
             Estimate Std. Error t value Pr(>|t|)    
(Intercept)  36.68025  115.16348   0.319   0.7515    
L.AREA        6.83303    1.50330   4.545 3.97e-05 ***
L.DIST        0.33286    2.74778   0.121   0.9041    
L.LDIST       0.79765    2.13759   0.373   0.7107    
YR.ISOL      -0.01277    0.05803  -0.220   0.8267    
GRAZE2        0.52851    3.25221   0.163   0.8716    
GRAZE3        0.06601    2.95871   0.022   0.9823    
GRAZE4       -1.24877    3.19838  -0.390   0.6980    
GRAZE5      -12.47309    4.77827  -2.610   0.0122 *  
ALT           0.01070    0.02390   0.448   0.6565    
---
Signif. codes:  0 ‘***’ 0.001 ‘**’ 0.01 ‘*’ 0.05 ‘.’ 0.1 ‘ ’ 1

Residual standard error: 6.105 on 46 degrees of freedom
Multiple R-squared:  0.7295,	Adjusted R-squared:  0.6766 
F-statistic: 13.78 on 9 and 46 DF,  p-value: 2.115e-10
```
##### `Coefficients` part:
- the estimated regression coefficients, 
- standard errors,
- $t$-values, and
- $p$-values

For the nomianl variable `GRAZE`, four dummy variables are created:
- `GRAZE2`
- `GRAZE3`
- `GRAZE4`
- `GRAZE5`
and `GRAZE1` is treated as the baseline.

##### F-test part
The F-test part gives the F-test for the whole model:
- The **residual standard error** and the **residual degree of freedom**
- The $R^2$ and the adjusted $R^2$
- The $F$ statistic and the corresponding degree of freedoms, and thus the $p$-value.

#### (2) `drop1`
The `drop1` works by dropping each one variable in turn:
```
drop1(mod1, test="F")
Single term deletions

Model:
ABUND ~ L.AREA + L.DIST + L.LDIST + YR.ISOL + GRAZE + ALT
        Df Sum of Sq    RSS    AIC F value   Pr(>F)    
<none>               1714.4 211.60                     
L.AREA   1    770.01 2484.4 230.38 20.6603 3.97e-05 ***
L.DIST   1      0.55 1715.0 209.62  0.0147  0.90411    
L.LDIST  1      5.19 1719.6 209.77  0.1392  0.71075    
YR.ISOL  1      1.81 1716.2 209.66  0.0485  0.82675    
GRAZE    4    413.50 2127.9 215.70  2.7736  0.03799 *  
ALT      1      7.47 1721.9 209.85  0.2004  0.65650    
---
Signif. codes:  0 ‘***’ 0.001 ‘**’ 0.01 ‘*’ 0.05 ‘.’ 0.1 ‘ ’ 1
```
##### F-test
The `F` statistic can be computed:
$$
F = \frac{(\text{RSS}_1-\text{RSS}_2)/(p-q)}{\text{RSS}_2/(n-p)}
$$
where
- $\text{RSS}_1$ and $\text{RSS}_2$ are the residual sum of squares of model 1 and model 2;
- the numbers of parameters for model 2 and 1 are $p$ and $q$, respectively ($p > q$);
- the degree of freedom is $(p-q, n-p)$  

#### (3) `anova`
```
anova(mod1)
Analysis of Variance Table

Response: ABUND
          Df Sum Sq Mean Sq F value    Pr(>F)    
L.AREA     1 3471.0  3471.0 93.1303 1.247e-12 ***
L.DIST     1   65.5    65.5  1.7568  0.191565    
L.LDIST    1  136.5   136.5  3.6630  0.061868 .  
YR.ISOL    1  458.8   458.8 12.3109  0.001019 ** 
GRAZE      4  484.2   121.1  3.2480  0.019863 *  
ALT        1    7.5     7.5  0.2004  0.656502    
Residuals 46 1714.4    37.3                      
---
Signif. codes:  0 ‘***’ 0.001 ‘**’ 0.01 ‘*’ 0.05 ‘.’ 0.1 ‘ ’ 1
```

## 4. Model Selection

### 4.1 Three main approaches
- Drop individual explanatory variables one by one based on hypothesis testing
procedures.
- Drop individual explanatory variables one by one (and each time refit the model)
and use a model selection criteria like the AIC or BIC to decide on the optimal
model.
- Specify a priori chosen models, and compare these models with each other.

We can use three diferent approaches:
- **Backward selection**
- **Forward selection**
- **Forward-backward hybrid selection**

### 4.2 Backward selection
```
step(mod1, direction="backward")
Start:  AIC=211.6
ABUND ~ L.AREA + L.DIST + L.LDIST + YR.ISOL + GRAZE + ALT

          Df Sum of Sq    RSS    AIC
- L.DIST   1      0.55 1715.0 209.62 <---
- YR.ISOL  1      1.81 1716.2 209.66
- L.LDIST  1      5.19 1719.6 209.77
- ALT      1      7.47 1721.9 209.85
<none>                 1714.4 211.60
- GRAZE    4    413.50 2127.9 215.70
- L.AREA   1    770.01 2484.4 230.38

Step:  AIC=209.62
ABUND ~ L.AREA + L.LDIST + YR.ISOL + GRAZE + ALT

          Df Sum of Sq    RSS    AIC
- YR.ISOL  1      1.73 1716.7 207.68 <---
- ALT      1      7.07 1722.0 207.85
- L.LDIST  1      8.57 1723.5 207.90
<none>                 1715.0 209.62
- GRAZE    4    413.28 2128.2 213.71
- L.AREA   1    769.64 2484.6 228.38

Step:  AIC=207.68
ABUND ~ L.AREA + L.LDIST + GRAZE + ALT

          Df Sum of Sq    RSS    AIC
- L.LDIST  1      8.32 1725.0 205.95 <---
- ALT      1      9.71 1726.4 205.99
<none>                 1716.7 207.68
- GRAZE    4    848.77 2565.5 222.18
- L.AREA   1    790.20 2506.9 226.88

Step:  AIC=205.95
ABUND ~ L.AREA + GRAZE + ALT

         Df Sum of Sq    RSS    AIC
- ALT     1      5.37 1730.4 204.12 <---
<none>                1725.0 205.95
- GRAZE   4    914.23 2639.3 221.76
- L.AREA  1   1130.78 2855.8 232.18

Step:  AIC=204.12
ABUND ~ L.AREA + GRAZE

         Df Sum of Sq    RSS    AIC
<none>                1730.4 204.12
- GRAZE   4    1136.5 2866.9 224.40
- L.AREA  1    1153.8 2884.2 230.73

Call:
lm(formula = ABUND ~ L.AREA + GRAZE, data = Loyn)

Coefficients:
(Intercept)       L.AREA       GRAZE2       GRAZE3       GRAZE4       GRAZE5  
    15.7164       7.2472       0.3826      -0.1893      -1.5916     -11.8938
```

### 4.2 Forward selection
```
mod2 <- lm(ABUND~1, data=Loyn)
step(mod2, scope=formula(mod1), direction="forward")

Start:  AIC=266.82
ABUND ~ 1

          Df Sum of Sq    RSS    AIC
+ L.AREA   1    3471.0 2866.9 224.40
+ GRAZE    4    3453.7 2884.2 230.73
+ YR.ISOL  1    1605.8 4732.1 252.46
+ ALT      1     943.5 5394.4 259.80
<none>                 6337.9 266.82
+ L.DIST   1     101.8 6236.1 267.92
+ L.LDIST  1      88.4 6249.5 268.04

Step:  AIC=224.4
ABUND ~ L.AREA

          Df Sum of Sq    RSS    AIC
+ GRAZE    4   1136.54 1730.4 204.12
+ YR.ISOL  1    607.35 2259.6 213.06
+ ALT      1    227.68 2639.3 221.76
+ L.LDIST  1    201.93 2665.0 222.31
<none>                 2866.9 224.40
+ L.DIST   1     65.48 2801.5 225.10

Step:  AIC=204.12
ABUND ~ L.AREA + GRAZE

          Df Sum of Sq    RSS    AIC
<none>                 1730.4 204.12
+ ALT      1    5.3723 1725.0 205.95
+ L.LDIST  1    3.9829 1726.4 205.99
+ YR.ISOL  1    3.3474 1727.0 206.01
+ L.DIST   1    1.4276 1729.0 206.08

Call:
lm(formula = ABUND ~ L.AREA + GRAZE, data = Loyn)

Coefficients:
(Intercept)       L.AREA       GRAZE2       GRAZE3       GRAZE4       GRAZE5  
    15.7164       7.2472       0.3826      -0.1893      -1.5916     -11.8938
```
### 4.3 Forward-backward hybrid selection
```
step(mod2, scope=formula(mod1), direction="both")
Start:  AIC=266.82
ABUND ~ 1

          Df Sum of Sq    RSS    AIC
+ L.AREA   1    3471.0 2866.9 224.40
+ GRAZE    4    3453.7 2884.2 230.73
+ YR.ISOL  1    1605.8 4732.1 252.46
+ ALT      1     943.5 5394.4 259.80
<none>                 6337.9 266.82
+ L.DIST   1     101.8 6236.1 267.92
+ L.LDIST  1      88.4 6249.5 268.04

Step:  AIC=224.4
ABUND ~ L.AREA

          Df Sum of Sq    RSS    AIC
+ GRAZE    4    1136.5 1730.4 204.12
+ YR.ISOL  1     607.4 2259.6 213.06
+ ALT      1     227.7 2639.3 221.76
+ L.LDIST  1     201.9 2665.0 222.31
<none>                 2866.9 224.40
+ L.DIST   1      65.5 2801.5 225.10
- L.AREA   1    3471.0 6337.9 266.82

Step:  AIC=204.12
ABUND ~ L.AREA + GRAZE

          Df Sum of Sq    RSS    AIC
<none>                 1730.4 204.12
+ ALT      1      5.37 1725.0 205.95
+ L.LDIST  1      3.98 1726.4 205.99
+ YR.ISOL  1      3.35 1727.0 206.01
+ L.DIST   1      1.43 1729.0 206.08
- GRAZE    4   1136.54 2866.9 224.40
- L.AREA   1   1153.85 2884.2 230.73

Call:
lm(formula = ABUND ~ L.AREA + GRAZE, data = Loyn)

Coefficients:
(Intercept)       L.AREA       GRAZE2       GRAZE3       GRAZE4       GRAZE5  
    15.7164       7.2472       0.3826      -0.1893      -1.5916     -11.8938
```

## 5. Model validation
Once the optimal model has been found, it is time to apply a model validation:
- Scatter plot of (standardized) residuals $\epsilon$ against fitted values $\hat{y}$ to assess the **homoskedasticity assumption**.
- Make a **histogram of residuals** to verify **normality assumption**. You can also use **QQ-plot**.
- Plot the residuals against each independent variable used in the model. If pattern is seen, the model is violating the **assumption of independence**.
- Plot the residuals against each explanatory variable **NOT** used in the model. If you
see a pattern, include the omitted explanatory variable and refit the model. If the
residuals patterns disappear, include the term, even if it is not significant.
- Asses the model for **influential observations**. A useful tool is the **Cook distance** function.