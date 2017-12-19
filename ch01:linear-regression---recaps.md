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