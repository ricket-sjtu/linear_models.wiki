### Properties
1. If $\mathbf{X} \sim N_p(\mu, \Sigma)$, then $\mathbf{X}-\mu \sim N_p(0, \Sigma)$
2. Each component of $\mathbf{x}$ is univariate normal. In fact, $x_i \sim N(\mu_i, \Sigma_{ii})$.
3. Any subvector of $\mathbf{x} = \begin{pmatrix}
x_{q \times 1}^{(1)} \\\\
x_{p-q \times 1}^{(2)}
\end{pmatrix}$ with corresponding mean vector $\mu = \begin{pmatrix}
\mu^{(1)}\\\\
\mu^{(2)}
\end{pmatrix}$ and covariance matrix $\Sigma = \begin{pmatrix}
\Sigma_{11} & \Sigma_{12}\\\\
\Sigma_{21} & \Sigma_{22}
\end{pmatrix}$, $x^{(1)} \sim N_q(\mu^{(1)}, \Sigma_{11})$ and $x^{(2)} \sim 
N_{p-q}(\mu^{(2)}, \Sigma_{22})$.
4. For $A \in \mathbb{R}^{q \times p}$, $\mathbf{Ax} \sim N_q(A\mu, A\Sigma A^T)$; 
and $Ax + b \sim N_q(A\mu+b, A \Sigma A^T)$.
5. If $\Sigma \succ 0$ (pd) in $\mathbf{x} \sim N_p(\mu, \Sigma)$, then the pdf of 
$\mathbf{x}$ is $f(\mathbf{x}) = \frac{1}{(2\pi)^{p/2} |\Sigma|^{1/2}} 
\exp(-\frac{1}{2} (x-\mu)^T \Sigma^{-1} (x-\mu))$
6. The subcomponent of $\mathbf{x} = (\mathbf{x}^{(1)}, \mathbf{x}^{(2)})$ with 
corresponding means $(\mu^{(1)}, \mu^{(2)})$ and $\Sigma = \begin{pmatrix}
\Sigma_{11} & \Sigma_{12}\\\\
\Sigma_{21} & \Sigma_{22}
\end{pmatrix}$, $x^{(1)}$ and $x^{(2)}$ are independent $\iff \Sigma_{12}=
\Sigma_{21} = 0$.
7. The conditional distribution $x^{(1)} | x^{(2)} \sim N_q(\mu^{1} + 
\Sigma_{12}\Sigma_{22}^{-1}(x^{(2)} - \mu^{(2)}), \Sigma_{11 \cdot 2})$, where 
$\Sigma_{11 \cdot 2} = \Sigma_{11} - \Sigma_{12} \Sigma_{22}^{-1} \Sigma_{21}$
8. $(x-\mu)^T \Sigma^{-1} (x-\mu) \sim \chi^2_p$
9. Suppose $x \sim N_p(\mu, \Sigma)$ and $\text{rank}(\Sigma) = r, r<p$, then $(x-\mu)^T B (x-\mu) \sim \chi^2_r$, if $B$ is the generalized inverse of $\Sigma$.

#### Proof
Since $\Sigma \succ 0$ (positive definite), $\Sigma$ can be decomposed using spectrum decomposition:
$$
\Sigma = \mathbf{P} \mathbf{D}_\lambda \mathbf{P}^T
$$

then

$$
\Sigma^{-1/2} = \mathbf{P} \mathbf{D}_{\lambda}^{-1/2} \mathbf{P}^T
$$.

Conduct transformation on $\mathbf{x}$:
$$
\mathbf{y} = \Sigma^{-1/2} (\mathbf{x} - \mu)
$$
then
$$
\mathbf{y} \sim N_p(0, \Sigma^{-1/2} \Sigma \Sigma^{-1/2}) = N_p(0, \mathbf{I}_p)
$$
which means that $y_1, \dots, y_p$ are i.i.d univariate standard normal variables. 