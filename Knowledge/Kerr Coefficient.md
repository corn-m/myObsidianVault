# Kerr Coefficient

The **Kerr Coefficient** $n_2$ describes the dependence of the refractive index on the intensity of the electric field.



### Case A: One single wave of frequency $\omega_1$

When only considering one wave of frequency $\omega_1$, we assume [self phase modulation](Self%20Phase%20Modulation.md) to be the dominant nonlinear effect and consider the according polarization when calculating the displacement:

	$\underline P_{SPM}(\omega_1) = \frac{3}{4} \varepsilon_0 \chi^{(3)} \vert \underline E (\omega_1) \vert^2 \underline E (\omega_1)$
	$\underline D(\omega_1) = \varepsilon_0\underline E(\omega_1) + \underline P_L(\omega_1) + \underline P_{NL}(\omega_1) \\ = \varepsilon_0 \biggl( 1 + \chi^{(1)} + \frac{3}{4} \chi^{(3)} \vert\underline E(\omega_1) \vert^2 \biggr) \underline E(\omega_1)$
Since we normally write $n_0^2 = 1+\chi^{(1)}$ for the linear refractive index, we regard the third term in the parenthesis as a small deviation from the refractive index and write

$n^2 = (n_0+\Delta n)^2 = \biggl( 1 + \chi^{(1)} + \frac{3}{4} \chi^{(3)} \vert\underline E(\omega_1) \vert^2 \biggr) \approx n_0^2 + 2n\Delta n$
We can make the approximation on the right hand side because $\Delta n \ll n$.
Solving for $\Delta n$, we obtain

$\Delta n = n_2\cdot I(\omega_1)$
We substituted 

$n_2 = \frac{3}{4} \frac{Z_0}{n_0^2} \chi^{(3)}
\qquad \text{and} \qquad I(\omega) = n_0 \frac{\vert E(\omega)\vert^2}{2 Z_0}$
Here, $I(\omega)$ is the intensity of the field. The factor $n_2$ is called the **Kerr coefficient**.
The frequency dependence of the refractive index, considering self phase modulation and only one wave of frequency $\omega_1$, is then expressed as

$n(\omega_1) = n_0(\omega_1) + n_2I(\omega_1)$