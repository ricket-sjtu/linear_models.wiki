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
5. If $\Sigma \succeq 0$ (pd) in $\mathbf{x} \sim N_p(\mu, \Sigma)$, then the pdf of 
$\mathbf{x}$ is $f(\mathbf{x}) = \frac{1}{(2\pi)^{p/2} |\Sigma|^{1/2}} 
\exp(-\frac{1}{2} (x-\mu)^T \Sigma^{-1} (x-\mu))$

#### Proof
Since $\Sigma \succeq 0$ 