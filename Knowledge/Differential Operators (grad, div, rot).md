# Differential Operators (grad, div, rot)

Let $f: \mathbb{R}^n \rightarrow \mathbb{R}$ be a differentiable scalar field, let $\vec{A}: \mathbb{R}^n \rightarrow \mathbb{R}^n$ be a differentiable vector field.

### Nabla operator (also: Del)

$\vec{\nabla} = \left( \frac{\partial}{\partial x_1}, \dots, \frac{\partial}{\partial x_n} \right)^T$
### Gradient

$\text{grad} f = \vec{\nabla} f = \left( \frac{\partial f}{\partial x_1}, \frac{\partial f}{\partial x_2}, \dots, \frac{\partial f}{\partial x_n} \right)^T$
### Divergence

$\text{div} \vec{A} = \vec{\nabla} \cdot \vec{A} = \frac{\partial A_1}{\partial x_1} + \frac{\partial A_2}{\partial x_2} + \dots + \frac{\partial A_n}{\partial x_n}$
### Curl / Rotational operator

Here $\vec{A}: \mathbb{R}^3 \rightarrow \mathbb{R}^3$

$\text{rot} \vec{A} = \vec{\nabla} \times \vec{A} = \left( \frac{\partial A_z}{\partial y} - \frac{\partial A_y}{\partial z}, \frac{\partial A_x}{\partial z} - \frac{\partial A_z}{\partial x}, \frac{\partial A_y}{\partial x} - \frac{\partial A_x}{\partial y} \right)^T$
### Laplacian

$\Delta f = \text{div} ( \text{grad} f ) = \vec{\nabla}^2 f % = \frac{\partial^2}{\partial x^2} + \frac{\partial^2}{\partial y^2} + \frac{\partial^2}{\partial z^2}$
$\Delta f = \frac{\partial^2 f}{\partial x^2} + \frac{\partial^2 f}{\partial y^2} + \frac{\partial^2 f}{\partial z^2}$
$\Delta \vec{A} = \Delta A_x \vec{e_x} + \Delta A_y \vec{e_y} + \Delta A_z \vec{e_z}$
### Hessian Matrix

$\vec{\nabla}^2 f =
\begin{pmatrix}
	\frac{\partial^2 f}{\partial x_1^2} & \frac{\partial^2 f}{\partial x_1 \partial x_2} & \dots & \frac{\partial^2 f}{\partial x_1 \partial x_n} \\
	\frac{\partial^2 f}{\partial x_2 \partial x_1} & \frac{\partial^2 f}{\partial x_2^2} & \dots & \frac{\partial^2 f}{\partial x_2 \partial x_n} \\
	\vdots & \vdots & \ddots & \vdots \\
	\frac{\partial^2 f}{\partial x_n \partial x_1} & \frac{\partial^2 f}{\partial x_n \partial x_2} & \dots & \frac{\partial^2 f}{\partial x_n^2} \\
\end{pmatrix}$










![image.png](Assets/Differential%20Operators%20(grad,%20div,%20rot).assets/image.png)
