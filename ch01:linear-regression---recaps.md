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
skewness(L.AREA)
agostino.test(L.AREA)
```

### 1.2 collinearity detection
- **Pairwise scatterplot**
- **Correlation coefficients**
- **Variance Inflation factors (VIF)**