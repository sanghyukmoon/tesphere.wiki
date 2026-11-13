For numerical purposes, it is convenient to write Equation (33) as a coupled 1st order ODE in terms of $u$ and $m$ as follows:

$$
\frac{\partial u}{\partial \xi} = \frac{m}{\xi^2 \chi} + \frac{2p(\chi - 1)}{\xi \chi}\\
$$

$$
\frac{\partial m}{\partial \xi} = \xi^2 e^{-u}
$$

To supply the boundary condition, consider the limit $\xi \to 0$. Since $u \to 0$ as $\xi \to 0$, to leading order,

$$
\frac{\partial m}{\partial \xi} \to \xi^2
$$

and thus

$$
m \to \frac{\xi^3}{3}.
$$

It follows that, to leading order,

$$
\frac{\partial u}{\partial \xi} \to \frac{\xi}{3\chi} + \frac{2p(\chi - 1)}{\xi \chi}
$$

Here, for a given $\xi_s$ and $p$, the second term dominates in a strict $\xi \to 0$ limit. For numerical purposes, however, it is useful to know how small $\xi$ should be. We define $\xi_\*$ such that the first and second term becomes equal at $\xi = \xi_\*$.

$$
\xi_\* = \xi_s \left( \frac{6p}{\xi_s^2} \right)^{\frac{1}{2 - 2p}}
$$