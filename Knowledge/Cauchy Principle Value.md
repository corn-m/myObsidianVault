# Cauchy Principle Value

The Cauchy principal value is a method for solving integrals whose integration area contain a singularity or an undefined point.
One example of such an integral is the one over $f(x) = \frac{1}{x}$.

$\int_{-1}^{1} \frac{1}{x} \mathrm{d}x$
Near $0$, the value of $f(x)$ approaches $-\infty$ for $x<0$ and $\infty$ for $x >0$. The value of $f(x=0)$ is undefined.
The Cauchy principle value is then defined as

$\mathcal{P} \int_{-1}^{1} \frac{1}{x} \mathrm{d}x
= \lim_{\varepsilon \to 0} \left( \int_{-1}^{-\varepsilon} \frac{1}{x} \mathrm{d}x + \int_{-\varepsilon}^{1} \frac{1}{x} \mathrm{d}x \right)$
where $\varepsilon > 0$, if this limit exists. In this way, the singularity is approached symmetrically from both sides.



A general definition can be found on [Wikipedia](https://en.wikipedia.org/wiki/Cauchy_principal_value).
