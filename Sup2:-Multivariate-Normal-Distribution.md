### Properties
 22 #### 1.
 23 If $\mathbf{X} \sim N_p(\mu, \Sigma)$, then $\mathbf{X}-\mu \sim N_p(0, \Sigma)$
 24 
 25 #### 2.
 26 Each component of $\mathbf{x}$ is univariate normal. In fact, $x_i \sim N(\mu_i, 
 27 \Sigma_{ii})$.
 28 #### 3.
 29 Any subvector of $\mathbf{x} = \begin{pmatrix}
 30 x_{q \times 1}^{(1)} \\\\
 31 x_{p-q \times 1}^{(2)}
 32 \end{pmatrix}$ with corresponding mean vector $\mu = \begin{pmatrix}
 33 \mu^{(1)}\\\\
 34 \mu^{(2)}
 35 \end{pmatrix}$ and covariance matrix $\Sigma = \begin{pmatrix}
 36 \Sigma_{11} & \Sigma_{12}\\\\
 37 \Sigma_{21} & \Sigma_{22}
 38 \end{pmatrix}$, $x^{(1)} \sim N_q(\mu^{(1)}, \Sigma_{11})$ and $x^{(2)} \sim 
 39 N_{p-q}(\mu^{(2)}, \Sigma_{22})$.