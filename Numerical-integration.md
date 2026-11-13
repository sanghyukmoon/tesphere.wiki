For numerical purposes, it is convenient to write Equation (33) as a coupled 1st order ODE in terms of $u$ and $m$ as follows:

$$
\frac{\partial u}{\partial \xi} = \frac{m}{\xi^2 \chi} + \frac{2p(\chi - 1)}{\xi \chi}\\
$$

$$
\frac{\partial m}{\partial \xi} = \xi^2 e^{-u}
$$

To supply the initial conditions for the integration, consider the limit $\xi \to 0$. Since $u \to 0$ as $\xi \to 0$, to leading order,

$$
\frac{\partial m}{\partial \xi} \to \xi^2
$$

and thus

$$
m \to \frac{\xi^3}{3}.
$$

It follows that, to leading order,

$$
\frac{\partial u}{\partial \xi} \to \frac{\xi}{3\chi} + \frac{2p(\chi - 1)}{\xi \chi} = \frac{\xi}{3\chi} + \frac{2p}{\xi_s \chi}\left(\frac{\xi}{\xi_s}\right)^{2p-1}
$$

and thus

$$
u \to \frac{\xi^2}{6} + \left(\frac{\xi}{\xi_s}\right)^{2p}.
$$



It is important to note that, for consistency with the original assumption of $u \ll 1$ requires $\xi \ll 1$ and $(\xi/\xi_s)^{2p} \ll 1$ simultaneously. That is, simply choosing small $\xi = 10^{-5}$ is not enough: when $\xi_s = 10^{-5}$, the second term is order unity! The proper requirement would be therefore

$$
\xi \le \min\left\\{(6\epsilon)^\frac{1}{2},\\,\xi_s \epsilon^\frac{1}{2p}\right\\}
$$

for a chosen small value of $\epsilon$.



Special cases:

* $p=0$          : $\frac{\partial u}{\partial \xi} \to \frac{\xi}{3}$ and $u \to \frac{\xi^2}{6}$.

* $p = 0.5$  : $\frac{\partial u}{\partial \xi} \to \frac{1}{\xi_s}$ and $u \to \frac{\xi}{\xi_s}$

* $p = 1$     : $\frac{\partial u}{\partial \xi} \to \left(\frac{1}{3} + \frac{2}{\xi_s^2}\right)\xi$ and $u \to \left(\frac{1}{6} + \frac{1}{\xi_s^2}\right)\xi^2$.