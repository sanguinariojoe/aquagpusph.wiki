# Continuous SPH model

## The SPH convolution

The SPH model is based on the following convolution of a generic scalar or vectorial field $`f`$:

```math
\langle f(\mathbf{x}) \rangle = \int_\Omega f(\mathbf{y}) W(\mathbf{y} - \mathbf{x}) d\mathbf{y},
```

where $`\Omega`$ is, in principle, the full physical/computational domain, and $`W`$ is the kernel function, which should fulfill the following conditions:

```math
\left\lbrace \begin{array}{lcl}
\int_\Omega W(\mathbf{y} - \mathbf{x}) d\mathbf{y} & = & 1,
\\
\\
\lim_{\vert \mathbf{y} - \mathbf{x} \vert} W(\mathbf{y} - \mathbf{x}) d\mathbf{y} & = & 0.
\end{array} \right.
```

However, for practical purposes the kernel function is defined in a compact support of $`s \cdot h`$, with $`h`$ the characteristic length and $`s`$ and integer bigger or equal to 1, i.e.

```math
\vert \mathbf{y} - \mathbf{x} \vert \ge s \, h \, \, \rightarrow \, \, W(\mathbf{y} - \mathbf{x})  = 0.
```

In AQUAgpusph several kernels have been implemented, even though generally the Quintic Wendland one is considered. See [Dehnen and Aly (2012)][1] for further details. Therefore, the integration domain of the convolution, $`\Omega`$, is now restricted to the ball of radius $`s \cdot h`$.

## First order differential operators

The convolution described above can be applied to first order differential operators as well,

```math
\langle \nabla f(\mathbf{x}) \rangle = \int_\Omega \nabla f(\mathbf{y}) W(\mathbf{y} - \mathbf{x}) d\mathbf{y},
```

where $`\nabla f(\mathbf{y}) W(\mathbf{y} - \mathbf{x})`$ is generally unknown. However, considering the following differential expansion, $`\nabla \left( f(\mathbf{y}) W(\mathbf{y} - \mathbf{x}) \right) = \nabla f(\mathbf{y}) W(\mathbf{y} - \mathbf{x}) + f(\mathbf{y}) \nabla W(\mathbf{y} - \mathbf{x})`$, and the Gauss theorem, we can rewrite the expression above,

```math
\langle \nabla f(\mathbf{x}) \rangle = \int_\Omega f(\mathbf{y}) \nabla W(\mathbf{y} - \mathbf{x}) d\mathbf{y} + \int_{\partial \Omega} f(\mathbf{y}) \mathbf{n}(\mathbf{y}) W(\mathbf{y} - \mathbf{x}) d\mathbf{y},
```

with $`\mathbf{n}`$ the outward pointing normal at the ball edge, $`\partial \Omega`$. However, as it has been discussed above, the kernel vanishes along the ball edge, and therefore the second integral of the right hand side vanishes, resulting in the traditional SPH differential operator expression:

```math
\langle \nabla f(\mathbf{x}) \rangle = \int_\Omega f(\mathbf{y}) \nabla W(\mathbf{y} - \mathbf{x}) d\mathbf{y}.
```

## Boundaries

When the SPH convolution is practised close enough to the boundary, the compact support $`\Omega`$ is split in 2 subdomains $`\bar{\Omega}`$ and $`\Omega^{*}`$, as depicted in the following figure:

![boundary.svg](/uploads/39d7568c55dd8a60fd78d0d1c6279694/boundary.svg)

Indeed, just the integral along $`\bar{\Omega}`$ is known, requiring a way to approximate the integral along the subdomain $`\Omega^{*}`$, which in the context of SPH is equivalent to the Boundary Condition (BC) imposition. While for the [free surface BC](theory/sph/bc/fs) just the truncated domain can be considered (see [Colagrossi et al. (2009)][2]), in case of solid boundaries one of the following techniques should be applied:

* [Fluid extensions/Ghost Particles](theory/sph/bc/gp)
* [Boundary integrals](theory/sph/bc/bi)
* [Potential forces/elastic bounce](theory/sph/bc/elasticBounce)

In AQUAgpusph some other [BCs](theory/sph/bc/home) have been implemented as well.

# Discrete SPH model

For practical purposes, the integrals are numerically solved by means of the discretization of the volume in a set of particles which transport the intensive properties of the fluid in a Lagragian way. Therefore, the convolution of an arbitrary scalar or vectorial field $`f`$, for a generic i-th particle, can be rewritten as follows:

```math
\langle f(\mathbf{r}_i) \rangle = \sum_{j \in \Omega} f(\mathbf{r}_j) W(\mathbf{r}_j - \mathbf{r}_i) \frac{m_j}{\rho_j},
```

with $`\mathbf{r}_i`$ the position of a generic i-th particle, and $`m_i, \rho_i`$ its mass and density respectively. Notice that notation is abused in regards the sumation domain, such that $`j \in \Omega`$ refers to all the j-th particles inside of the compact support $`\Omega`$ centered in $`\mathbf{r}_i`$, the so-called neighbours.

Of course, the discretazion can be equally applied to the SPH differential operators convolution:

```math
\langle \nabla f(\mathbf{r}_i) \rangle = \sum_{j \in \Omega} f(\mathbf{r}_j) \nabla W(\mathbf{r}_j - \mathbf{r_i}) \frac{m_j}{\rho_j}.
```

Again, expression above cannot be applied if the integration compact support is truncated, requiring a [BC](theory/sph/bc/home).

[1]: https://doi.org/10.1111/j.1365-2966.2012.21439.x
[2]: https://doi.org/10.1103/PhysRevE.79.056701