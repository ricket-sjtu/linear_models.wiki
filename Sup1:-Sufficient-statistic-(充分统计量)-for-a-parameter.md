## What is sufficient statistic?
- Let $X_1, X_2, \dots, X_n$ be \emph{i.i.d.} from a distribution with pdf or pmf $f(x;\theta), \theta \in \Omega$.
- Let $t=T(X_1, \dots, X_n)$ be a statistic that has a pdf or pmf $f_{T}(t;\theta)$.
- $t$ is a \textbf{sufficient statistic} for $\theta$ if and only if the joint conditional distribution of $X_1, \dots, X_n$ given $t$ does not depend on $\theta$.
- In other words, $\frac{\prod_{i=1}^n f(x_i; \theta)}{f_T(t;\theta)} = H(x_1, \dots, x_n)$ does not depend on $\theta$. 

### Neyman-Fisher factorization theorem (奈曼-菲舍尔分解定理)
Say you have a density function $f(\mathbf{x} \| \theta)$ which can be factorized like this:
$$
f(\mathbf{x} \| \theta) = h(\mathbf{x}) \cdot g(\theta, T(\mathbf{x}))
$$

In other word, the density function can be factorized into two parts: one part which involves only data (the function $h$), and the second part which depends on both the parameter $\theta$ and a function of the data $T(\mathbf{x})$ (the function $g$). In this case the function $T$ is said to be a sufficient statistic for $\theta$.

The intuition behind this is that since $h(\mathbf{x})$ can be factored out from $g$, then it has no "interaction" with $\theta$. So any information contained in $h(\mathbf{x})$ will not affect your ability to estimate $\theta$. The only part of the data that matters is $T(\mathbf{x})$, since it interacts with $\theta$ through the function $g$.

In the exponential case, the factorization is $h(\mathbf{x})=c(\mathbf{x})$ and $g(\theta,T(\mathbf{x}))=d(\theta) \exp(a(\theta),b(x))$. Thus $g$ depends on $\mathbf{x}$ solely through the function $b(\mathbf{x})$.

## Examples
Show that $\mathbf{X}_{1:n}$ (the minimum order statistic) is sufficient for $\eta$, in the case of a random sample $(X_1,\dots,X_n)$ where $X_i \sim EXP(1,\eta)$.
#### Proof
For a exponential distribution $X \sim EXP(1, \eta)$, the density function is:
$$
f_X(x) = \exp(-(x - \eta)) \mathbf{1}(x \ge \eta)
$$
Then the joint distribution for the sample $X_1, \dots, X_n$ is:
$$
\prod_{i=1}^n f(x_i) = \prod_{i=1}^n \exp(-(x_i - \eta)) \mathbf{1}(x_i \ge \eta) = \exp(-\sum_{i=1}^n x_i) \exp(n \eta) \prod_{i=1}^n I(x_i \ge \eta) = \exp(-\sum_{i=1}^n x_i) \exp(n \eta) \mathbf{1}(\min_i x_i \ge \eta)
$$
Thus
$$
h(x_1, \dots, x_n) = \exp(-\sum_{i=1}^n x_i)
$$
and
$$
g(x_1, \dots, x_n, \eta) = \exp(n \eta)\mathbf{1}(\min_i x_i \ge \eta)
$$
so
$$
T(x_1, \dots, x_n) = \min_i x_i
$$
Thus the minimum order statistic is the sufficient statistic for $\eta$ in this case.