# Lecture 22: Multiple correlation coefficient
We have
$$
X_{p \times 1} \sim N_p(\mu, \Sigma); \mu = \begin{pmatrix}
\mu_{(1)}\\\\
\mu_{(2)}
\end{pmatrix}; \Sigma = \begin{pmatrix}
\sigma_{11} & \sigma_{12}'\\\\
\sigma_{12} & \Sigma_{22}
\end{pmatrix}
$$
then
$$
E(x_1 \big| X_{(2)}=x_{(2)}) = \mu_1 + \sigma_{12}'\Sigma_{22}^{-1}(x_{(2)}-\mu_{(2)})
$$
and 
$$
V(x_1 \big| X_{(2)}=x_{(2)}) = \sigma_{11} - \sigma_{12}' \Sigma_{22}^{-1}\sigma_{12}
$$