
Both `nlme::lme` and `lme4::lmer` can fit linear mixed-effects models to the data, either by maximum likelihood (ML) or restricted maximum likelihood (REML).

|  | fixed effect | random effects | p-value | Likelihood |
| --- | --- | --- | --- | --- |
| `lme` | handling heteroscedasticity | only accepts nested random effects | yes | ML/REML |
| `lmer` | no handling heteroscedasticity | accepts crossed random effects | no | ML/REML | 

In addition, `lmer` does not attempt to estimate residual degrees of freedom and hence does not give $p$-values for significance of effects.