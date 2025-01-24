# AQUAgpusph

Welcome to the wiki of AQUAgpusph, the SPH of the researchers, by the researchers and for the researchers.

If you are visitng this wiki on GitHUB, we strongly recommend you to browse the [gitlab one instead](https://gitlab.com/sanguinariojoe/aquagpusph/-/wikis/home).

AQUAgpusph is a [Smoothed-Particle Hydrodynamics (SPH)](https://en.wikipedia.org/wiki/Smoothed-particle_hydrodynamics) simulation tool, accelerated by OpenCL and featuring a huge customizability, at a point that some other methods like [Lattice Boltzmann Method (LBM)](https://en.wikipedia.org/wiki/Lattice_Boltzmann_methods) pipelines have been implemented.

If you are a SPH researcher and you need to deal with new formulations, AQUAgpusph is your solver! AQUAgpusph is also a nice solver if you need to deal with complex geometries on a simple way.

# Features

## Free software

We respect your rights as a user and as a human being. AQUAgpusph is hereby a
free software, licensed under the
[GPL v3 license terms](https://www.gnu.org/licenses/gpl-3.0.en.html).

## OpenCL

As abovementioned, AQUAgpusph is accelerated with OpenCL.
Thus it can run on multiple hardwares of different kinds, vendored by different
manufacturers. More specifically, AQUAgpusph has been successfully tested on
the following platforms:

* [Rusticl](https://docs.mesa3d.org/rusticl.html) (CPU & GPU)
* [Intel One API](https://www.intel.com/content/www/us/en/developer/tools/oneapi/overview.html) (CPU)
* [POCL](https://portablecl.org/) (CPU)
* [ROCm](https://www.amd.com/en/products/software/rocm.html) (AMD CPU & GPU)
* [NVIDIA CUDA](https://developer.nvidia.com/cuda-toolkit) (NVIDIA GPU)

On POCL platforms the Assertion tools would not work though, because of
[an unresolved bug](https://github.com/pocl/pocl/issues/1430). Whereas GPUs can
be used with the OpenCL ICDs provided by the manufacturers, it is strongly
recommended to use [Rusticl](https://docs.mesa3d.org/rusticl.html) instead,
which has demonstrated a great performance.

## Highly customizable

AQUAgpusph is meant to play with it. It is your sandbox for SPH! Along this
line the pipeline can be edited without touching a single line of the core
source code.
[Below](#First_steps_with_AQUAgpusph) you can find documentation about how to
create your own pipelines with your own formulation.

## Batteries loaded

AQUAgpusph already provides several of the most proficient SPH formulations,
like $\delta$-SPH, or the implicit midpoint time integrator.
The list of available modules (so called presets) is described [here](presets).

# First steps with AQUAgpusph

You may start learning how to [download and install](install) AQUAgpusph.
After that you may want top take a look to the [examples](examples), or to the
available [presets](presets).

After that you are probably interested on reading how to
[create a simulation from scratch](examples.Simulation_from_scratch)
--considering a compex geometry-- and how to
[edit the pipeline](examples.Edit_pipeline) to add new functionality.

# Citing

If you are using AQUAgpusph or it helped you in any other way, please cite the
following paper:

* Cercos-Pita, J. L. (2015). AQUAgpusph, a new free 3D SPH solver accelerated with OpenCL. Computer Physics Communications, 192, 295-312.

You can find a more comprehesive list of publications and media related to
AQUAgpusph [here](publications)
