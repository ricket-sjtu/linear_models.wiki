# Lecture 22: Multiple correlation coefficient
For a $p$-dimensional normal _r.v._
$$
X \sim N_p(\mu, \Sigma); \mu = \begin{pmatrix}
\mu_{(1)}\\\\
\mu_{(2)}
\end{pmatrix}; \Sigma = \begin{pmatrix}
\sigma_{11} & \sigma_{12}'\\\\
\sigma_{12} & \Sigma_{22}
\end{pmatrix}
$$
where
$$
\mu_{(1)} \in \mathbb{R}^{p_1}; \mu_{(2)} \in \mathbb{R}^{p_2}; p_1+p_2=p
$$
and
$$
\sigma_{11} \in \mathbb{R}^{p_1 \times p_1}; \Sigma_{22} \in \mathbb{R}^{p_2 \times p_2}; \sigma_{12} \in \mathbb{R}^{p_2 \times p_1}
$$
then the conditional expectation and variance
$$
Exp(x_1 \big| X_{(2)}=x_{(2)}) = \mu_1 + \sigma_{12}'\Sigma_{22}^{-1}(x_{(2)}-\mu_{(2)})
$$
and 
$$
Var(x_1 \big| X_{(2)}=x_{(2)}) = \sigma_{11} - \sigma_{12}' \Sigma_{22}^{-1}\sigma_{12}
$$