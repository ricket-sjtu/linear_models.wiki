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
mod1 <- lm(ABUND ~ ., data=Loyn)
```

### 3.1 Get the numerical output
#### (1) `summary`
```
summary(mod1)

Call:
lm(formula = ABUND ~ ., data = Loyn)

Residuals:
     Min       1Q   Median       3Q      Max 
-16.1614  -2.6190   0.0995   2.5844  12.5921 

Coefficients:
              Estimate Std. Error t value Pr(>|t|)    
(Intercept)  62.714960 112.575592   0.557   0.5802    
Site          0.394896   0.074024   5.335    3e-06 ***
AREA         -0.003869   0.003653  -1.059   0.2952    
DIST          0.004285   0.004436   0.966   0.3393    
LDIST        -0.000569   0.001111  -0.512   0.6110    
YR.ISOL      -0.028964   0.056865  -0.509   0.6130    
GRAZE2       -0.018573   3.143255  -0.006   0.9953    
GRAZE3        0.453100   2.866949   0.158   0.8751    
GRAZE4       -1.873058   3.178261  -0.589   0.5586    
GRAZE5      -11.020270   4.604104  -2.394   0.0209 *  
ALT           0.029725   0.023941   1.242   0.2208    
---
Signif. codes:  0 ‘***’ 0.001 ‘**’ 0.01 ‘*’ 0.05 ‘.’ 0.1 ‘ ’ 1

Residual standard error: 5.845 on 45 degrees of freedom
Multiple R-squared:  0.7574,	Adjusted R-squared:  0.7035 
F-statistic: 14.05 on 10 and 45 DF,  p-value: 8.127e-11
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
ABUND ~ Site + AREA + DIST + LDIST + YR.ISOL + GRAZE + ALT
        Df Sum of Sq    RSS    AIC F value    Pr(>F)    
<none>               1537.4 207.50                      
Site     1    972.27 2509.7 232.94 28.4590 2.996e-06 ***
AREA     1     38.33 1575.7 206.88  1.1219   0.29516    
DIST     1     31.87 1569.2 206.65  0.9329   0.33928    
LDIST    1      8.96 1546.3 205.82  0.2623   0.61103    
YR.ISOL  1      8.86 1546.2 205.82  0.2594   0.61299    
GRAZE    4    355.21 1892.6 211.14  2.5993   0.04861 *  
ALT      1     52.67 1590.0 207.38  1.5416   0.22082    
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
          Df Sum Sq Mean Sq  F value    Pr(>F)    
Site       1 3649.5  3649.5 106.8230 1.831e-13 ***
AREA       1   13.5    13.5   0.3962  0.532243    
DIST       1    1.8     1.8   0.0536  0.817973    
LDIST      1  322.7   322.7   9.4462  0.003588 ** 
YR.ISOL    1  286.2   286.2   8.3762  0.005843 ** 
GRAZE      4  474.1   118.5   3.4695  0.014891 *  
ALT        1   52.7    52.7   1.5416  0.220816    
Residuals 45 1537.4    34.2                       
---
Signif. codes:  0 ‘***’ 0.001 ‘**’ 0.01 ‘*’ 0.05 ‘.’ 0.1 ‘ ’ 1
```

#### 