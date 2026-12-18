# Hilbert Transform

The Hilbert transform is, in contrast to e.g. the Fourier Transform, not an operation that changes the domain of the variable. Therefore, it can also be called a filter.

### Definition

$g(y) = \mathcal{H}\{f\}(y) = \frac{1}{\pi} \int_{-\infty}^{\infty} \frac{f(x)}{y-x} dx$
$g(y) = f(y) \ast \frac{1}{\pi y}$
$\mathcal{H}^{-1}\{ g  \} = -\mathcal{H}\{ g \} = f$
### Linearity

$%g(y) = \mathcal{H}\{f\}(y)
\mathcal{H}\{ax+by\} = a \cdot \mathcal{H}\{x\} + b \cdot \mathcal{H}\{y\}$
### Some transforms

$\newcommand{\laplace}{\circ \hspace{-4pt} - \hspace{-5pt} - \hspace{-5pt} \bullet \hspace{2pt}}
sin(t) \laplace -cos(t) \\
cos(t) \laplace sin(t)$