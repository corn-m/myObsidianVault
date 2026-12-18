# Maxwell's Equations

$\nabla \vec{D} = \rho \qquad \nabla \times \vec{E} = - \frac{\partial\vec{B}}{\partial t}$
$\nabla \vec{B} = 0 \qquad \nabla \times \vec{H} = \vec{J} + \frac{\partial\vec{D}}{\partial t}$
In optics, we can assume that there are no free charges ($\rho = 0$) and therefore there is also no current density ($\vec{J} = 0$).

The constitutive relations linking magnetic flux density $\vec{B}$ to the magnetic field $\vec{H}$ and linking the electric displacement $\vec{D}$ to the electric field $\vec{E}$ are

$\vec{B} = \mu_0 \vec{H} \\
 \vec{D} = \epsilon_0 \vec{E} + \vec{P}
\\$
where $\vec{P}$ denotes the [Dielectric Polarization P](Dielectric%20Polarization%20P.md).



### Integral form

$\oint\vec{D} d\vec{f} = \int \rho dV \qquad \oint \vec{E} d\vec{s} = - \frac{\partial}{\partial t} \oint \vec{B} d\vec{f}$
$\oint\vec{B} d\vec{f} = 0 \qquad \qquad \oint \vec{H} d\vec{s} = \frac{\partial}{\partial t} \oint \vec{D} d\vec{f} + \oint \vec{J} d\vec{f}$