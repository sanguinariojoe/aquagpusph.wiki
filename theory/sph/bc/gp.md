# Ghost Particles (GP) Boundary Condition

Probably the most popular way to impose boundary conditions in SPH is the fluid extensions methodology. Herein we focus on the solid walls model by means of fluid extensions, described by [Marrone et al. 2011a](https://doi.org/10.1016/j.cma.2010.12.016) and [Marrone et al. 2011b](https://doi.org/10.1016/j.jfluidstructs.2011.08.003).

## Fluid extensions

As it has been described [before](theory/sph/bc/home), when a convolution is practised close to a boundary, the compact support is truncated, as shown in the following image:

![boundary.svg](/uploads/39d7568c55dd8a60fd78d0d1c6279694/boundary.svg)

