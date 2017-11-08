# Boundary Conditions

As described in [SPH theoretical aspects](theory/sph/home), when the SPH convolution is practised close enough to a boundary, the compact support is truncated.

![boundary.svg](/uploads/39d7568c55dd8a60fd78d0d1c6279694/boundary.svg)

Hence, a way to evaluate the integrals along the $`\Omega^{*}`$ subdomain, in principle unknown, is required. The way such integrals are approximated is in fact the Boundary Condition. There are several kinds of Boundary conditions already implemented in AQUAgpusph:

## Free surface

The free-surface BC has been deeply discussed by [Colagrossi et al.](https://doi.org/10.1103/PhysRevE.79.056701). Actually monophasic simulations with a free-surface can be carried out considering just the truncated domain, as [documented here](theory/sph/bc/fs).

## Solid walls

To impose solid/unpenetrable walls BCs, there are currently 3 main techniques:

* [Fluid extensions/Ghost Particles](theory/sph/bc/gp)
* [Boundary integrals](theory/sph/bc/bi)
* [Potential forces/elastic bounce](theory/sph/bc/elasticBounce)

## Other boundaries

Some other boundary conditions has been considered in AQUAgpusph

* [Inflow/Outflow](theory/sph/bc/inoutflow)
* [Symmetry plane](theory/sph/bc/symmetry)
* [Portal/Periodic BC](theory/sph/bc/portal)