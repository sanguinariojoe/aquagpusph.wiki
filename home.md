# AQUAgpusph

Welcome to the wiki of AQUAgpusph, the SPH of the researchers, by the researchers and for the researchers.

AQUAgpusph is a [Smoothed-Particle Hydrodynamics (SPH)](https://en.wikipedia.org/wiki/Smoothed-particle_hydrodynamics) simulation tool, accelerated by OpenCL and featuring a huge customizability, at a point that some other methods like [Lattice Boltzmann Method (LBM)](https://en.wikipedia.org/wiki/Lattice_Boltzmann_methods) pipelines have been implemented.

If you are a SPH researcher and you need to deal with new formulations, AQUAgpusph is your solver! AQUAgpusph is also a nice solver if you need to deal with complex geometries on a simple way.

# Features

## Free software

We respect your rights as a user and as a human being. AQUAgpusph is hereby a free software, licensed under the [GPL v3 license terms](https://www.gnu.org/licenses/gpl-3.0.en.html).

## OpenCL

As abovementioned, AQUAgpusph is accelerated with OpenCL. Thus it can run on multiple hardwares of different kinds, vendored by different manufacturers. More specifically, AQUAgpusph has been successfully tested on the following platforms:

* [Rusticl](https://docs.mesa3d.org/rusticl.html) (CPU & GPU)
* [Intel One API](https://www.intel.com/content/www/us/en/developer/tools/oneapi/overview.html) (CPU)
* [POCL](https://portablecl.org/) (CPU)
* [ROCm](https://www.amd.com/en/products/software/rocm.html) (AMD CPU & GPU)
* [NVIDIA CUDA](https://developer.nvidia.com/cuda-toolkit) (NVIDIA GPU)

On POCL platforms the Assertion tools would not work though, because of [an unresolved bug](https://github.com/pocl/pocl/issues/1430). Whereas GPUs can be used with the OpenCL ICDs provided by the manufacturers, it is strongly recommended to use [Rusticl](https://docs.mesa3d.org/rusticl.html) instead, which has demonstrated a great performance.

## Highly customizable

AQUAgpusph is meant to play with it. It is your sandbox for SPH! Along this line the pipeline can be edited without touching a single line of the core source code. [Below](#First_steps_with_AQUAgpusph) you can find documentation about how to create your own pipelines with your own formulation.

## Batteries loaded

AQUAgpusph already provides several of the most proficient SPH formulations, like $\delta$-SPH, or the implicit midpoint time integrator. The list of available modules (so called presets) is described [here](presets).

# First steps with AQUAgpusph

You may start learning how to [download and install](install) AQUAgpusph.
After that you may want top take a look to the [examples](examples), or to the available [presets](presets).

After that you are probably interested on reading how to [create your own pipeline](edit_pipeline), and how to [create a simulation from scratch](simulation_from_scratch), considering a compex geometry.

# Citing

If you are using AQUAgpusph or it helped you in any other way, please cite the following paper:

* Cercos-Pita, J. L. (2015). AQUAgpusph, a new free 3D SPH solver accelerated with OpenCL. Computer Physics Communications, 192, 295-312.

Also, AQUAgpusph has been housing some other works that you might be interested on:

* Cercos-Pita, J. L., Duque, D., Merino-Alonso, P. E., & Calderon-Sanchez, J. (2024). Boundary conditions for SPH through energy conservation. Computers & Fluids, 285, 106454.
* Monge-Gapper, J. G., Calderon-Sanchez, J., & Serrano-Pacheco, A. (2024). Multiphase simulations of nonlinear fluids with SPH. Computational Particle Mechanics, 1-21.
* Cercos-Pita, J. L., Merino-Alonso, P. E., Calderon-Sanchez, J., & Duque, D. (2023). The role of time integration in energy conservation in Smoothed Particle Hydrodynamics fluid dynamics simulations. European Journal of Mechanics-B/Fluids, 97, 78-92.
* Martinez-Carrascal, J., Pizzoli, M., Saltari, F., Mastroddi, F., & González-Gutiérrez, L. M. (2023). Sloshing reduced-order model trained with Smoothed Particle Hydrodynamics simulations. Nonlinear Dynamics, 111(22), 21099-21115.
* Calderon-Sanchez, J., Martinez-Carrascal, J., Gonzalez-Gutierrez, L. M., & Colagrossi, A. (2021). A global analysis of a coupled violent vertical sloshing problem using an SPH methodology. Engineering Applications of Computational Fluid Mechanics, 15(1), 865-888.
* Calderon-Sanchez, J., Cercos-Pita, J. L., & Duque, D. (2019). A geometric formulation of the Shepard renormalization factor. Computers & Fluids, 183, 16-27.
* Cercos-Pita, J. L., Antuono, M., Colagrossi, A., & Souto-Iglesias, A. (2017). SPH energy conservation for fluid–solid interactions. Computer Methods in Applied Mechanics and Engineering, 317, 771-791.* Serván-Camas, B., Cercós-Pita, J. L., Colom-Cobb, J., García-Espinosa, J., & Souto-Iglesias, A. (2016). Time domain simulation of coupled sloshing–seakeeping problems by SPH–FEM coupling. Ocean Engineering, 123, 383-396.
* Cercos Pita, J. L., Souto Iglesias, A., & Bulian, G. (2015). SHIXDOF-AQUAgpusph: nonlinear coupled ship motions and sloshing in free surface tanks.

If you have published a paper using AQUAgpusph and you want to get listed here please [submit an issue](https://gitlab.com/sanguinariojoe/aquagpusph/-/issues).


# AQUAgpusph: A free SPH software accelerated with OpenCL

## AQUAgpusph is a free SPH solver developed by the CEHINAV group.

The main features of AQUAgpusph are:

* It is free software, so you are welcomed to use, edit and distribute it.
* It is accelerated with [OpenCL](https://www.khronos.org/opencl).
* It is enforced with a wide variety of boundary conditions.
* It is [moddable](https://en.wiktionary.org/wiki/moddable) and customizable.
* It is extensible with [Python](https://www.python.org) scripts, and [muParser](http://beltoforion.de/article.php?a=muparser) expressions.
* A powerful runtime output has been implemented.

## First steps with AQUAgpusph

You may start learning how to [download and install](install) AQUAgpusph. After that you may want top take a look to the [examples](examples).

Of course, you may be interested on the [theoretical aspects of the model](theory/home).
