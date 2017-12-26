## What is sufficient statistic?
Say you have a density function $f(\mathbf{x} \| \theta)$ which can be factorized like this:
$$
f(\mathbf{x} \| \theta) = h(\mathbf{x}) \cdot g(\theta, T(\mathbf{x}))
$$

In other word, the density function can be factorized into two parts: one part which involves only data (the function $h$), and the second part which depends on both the parameter $\theta$ and a function of the data $T(\mathbf{x})$ (the function $g$). In this case the function $T$ is said to be a sufficient statistic for $\theta$.

The intuition behind this is that since $h(\mathbf{x})$ can be factored out from $g$, then it has no "interaction" with $\theta$. So any information contained in $h(\mathbf{x})$ will not affect your ability to estimate $\theta$. The only part of the data that matters is $T(\mathbf{x})$, since it interacts with $\theta$ through the function $g$.

In the exponential case, the factorization is $h(\mathbf{x})=c(\mathbf{x})$ and $g(\theta,T(\mathbf{x}))=d(\theta) \exp(a(\theta),b(x))$. Thus $g$ depends on $\mathbf{x}$ solely through the function $b(\mathbf{x})$.

## Examples