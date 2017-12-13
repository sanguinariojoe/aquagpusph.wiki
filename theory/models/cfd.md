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

In order to numerically approximate the solution of the Navier-Stokes equations, the fluid domain is discretized in a set of particles featured by their mass, $`m_i`$.
In such discretized domain the following numerical model is considered:

```math
\frac{\mathrm{d} \mathbf{u}_i}{\mathrm{d} t} =
    - \left\langle \frac{\nabla p_i}{\rho_i} \right\rangle
    + \mu \left\langle \frac{1}{\rho_i} \left(
        \Delta \mathbf{u}_i + \frac{1}{3}\nabla \left( \nabla \cdot \mathbf{u}_i \right)
    \right) \right\rangle
    + \mathbf{g},
```
```math
\frac{\mathrm{d} \rho_i}{\mathrm{d} t} = 
    - \left\langle \rho_i \, \nabla \cdot \mathbf{u}_i  \right\rangle,
```
```math
\frac{\mathrm{d} \mathbf{r}_i}{\mathrm{d} t} = \mathbf{u}_i,
```
```math
p_i = f(\rho_i).
```

$`\langle \cdot \rangle`$ means the SPH approximation.
Therefore, provided an EOS --$`p_i = c_s^2 (\rho - \rho_0)`$ equation is usually considered for incompressible flows--, we just need to define the SPH approximations.
However, the straightforward application of the SPH approximations documented [here](theory/sph/home) may lead to unacceptable consistency and conservation errors.

### SPH differential operators

Let's start with the viscous term. In principle, the same SPH approximation described in  the [SPH methodology section](theory/sph/home) can be applied to second order differential operators.
Unfortunately, that's leading to large numerical errors, as well as some eventual consistency issues.
A much more popular approach is applying a first order SPH differential operator approximation, where the argument is approximated by a finite differences expression.
Along this line, 2 main expressions can be considered:

```math
\left\langle \frac{1}{\rho_i} \left(
        \Delta \mathbf{u}_i
\right) \right\rangle =
\sum_{j \in \Omega}
    \frac{
        \mathbf{u}_j - \mathbf{u}_i
    }{
        \rho_i \rho_j \vert \mathbf{r}_j - \mathbf{r}_i \vert^2
    } (\mathbf{r}_j - \mathbf{r}_i) \cdot \nabla W(\mathbf{r}_j - \mathbf{r}_i) m_j
```

```math
\left\langle \frac{1}{\rho_i} \left(
        \Delta \mathbf{u}_i + \nabla \left( \nabla \cdot \mathbf{u}_i \right)
    \right) \right\rangle =
\sum_{j \in \Omega}
    \frac{
        \left(
            \mathbf{u}_j - \mathbf{u}_i
        \right) \cdot \left(
            \mathbf{r}_j - \mathbf{r}_i
        \right)
    }{
        \rho_i \rho_j \vert \mathbf{r}_j - \mathbf{r}_i \vert^2
    } \nabla W(\mathbf{r}_j - \mathbf{r}_i) m_j
```

The former proposed by [Morris (1997)](https://doi.org/10.1006/jcph.1997.5776) and the latter proposed by [Monaghan (1997)](https://doi.org/10.1006/jcph.1994.1034).
Please, notice that both terms fails modelling the bulk viscosity terms, which may get some relevance for compressible flows.
The benefits and drawbacks of each model are deeply discussed by [Colagorssi et al. (2011)](https://doi.org/10.1103/PhysRevE.84.039901).
The most remarkable drawback of the former model is the lack of consistency in monophase simulations with a Free-Surface.

In same line of monophase simulations of Free-Surface flows, as it is described in the [Free-Surface Boundary Condition section](theory/sph/bc/fs), the differential operators SPH approximations may lead to unacceptable errors unless it can be asserted that the argument is small enough --$`\mathcal{O}(h^n), n \ge 1`$--.
That can be easily accomplished for the $`\left\langle \frac{\nabla p_i}{\rho_i} \right\rangle`$ operator imposing a constant pressure, $`p_0 = 0`$, along the Free-Surface.
However, it cannot be asserted that the velocity will be small close to the Free-Surface, at the time of computing the velocity divergence, $`\left\langle \rho \, \nabla \cdot \mathbf{u}  \right\rangle`$.
To workaround that problem, the operator is conveniently symmetrized as follows:

```math
\left\langle \rho_i \, \nabla \cdot \mathbf{u}_i \right\rangle =
\sum_{j \in \Omega}
    (\mathbf{u}_j - \mathbf{u}_i) \cdot \nabla W(\mathbf{r}_j - \mathbf{r}_i) m_j.
```

Finally, to can assert the momentum conservation the gradient of the pressure approximation should be conveniently symmetrized as well,

```math
\left\langle \frac{\nabla p_i}{\rho_i} \right\rangle =
\sum_{j \in \Omega}
    \frac{p_j + p_i}{\rho_i \, \rho_j} \cdot \nabla W(\mathbf{r}_j - \mathbf{r}_i) m_j.
```

[Boundary terms](theory/sph/bc/home) should be added on top of these differential operators