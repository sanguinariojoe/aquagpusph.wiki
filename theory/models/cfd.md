# Fluid Dynamics model

Here in the Computational Fluid Dynamics model implemented in AQUAgpusph is discussed.

## Governing equations

The Navier-Stokes equation for a Newtonian fluid can be written as follows:

```math
\frac{\mathrm{d} \mathbf{u}}{\mathrm{d} t} =
    - \frac{\nabla p}{\rho}
    + \frac{\mu}{\rho} \left(
        \Delta \mathbf{u} + \frac{1}{3} \nabla \left( \nabla \cdot \mathbf{u} \right)
    \right)
    + \mathbf{g},
```
```math
\frac{\mathrm{d} \rho}{\mathrm{d} t} = 
    - \rho \, \nabla \cdot \mathbf{u},
```

where $`\rho`$, $`p`$ and $`\mathbf{u}`$ are the density, pressure and velocity fluid fields respectively, $`\mu`$ is its dynamic viscosity, and $`g`$ is the external volume force --usually the gravity--.
Taking into account that $`\mathbf{u}`$ is a vector field, then we can assert that we have more fields to solve than equations, and therefore we need a last equation to close the system, i.e. the Equation Of State (EOS):

```math
p = f(\rho)
```

It should be noticed that the usage of the EOS makes impossible to model truly incompressible flows. In fact, in AQUAgpusph just weakly incompressible flows are considered.
Notice anyway that [Incompressible SPH](https://doi.org/10.1016/S0309-1708(03)00030-7) formulations has been described.
However, the requirement of the huge linear system solution introduce a computational costs which may easily boils down the potential benefits of SPH.

## Numerical model