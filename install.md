# Introduction

Even though AQUAgpusph can be compiled in a wide variety of Operating Systems, just GNU/Linux and Windows are supported.

# Automatic installers

Automatic installers are provided for the following Operating Systems:

 - [Windows x64](install.windows)
 - [Arch/GNU/Linux](install.arch)
 
# Compiling from sources

## General

Here the compilation process is documented for GNU/Linux, although a similar
process can be followed on other Operating Systems.

## Download

You can download AQUAgpusph either with git or directly on the
[releases page](https://github.com/sanguinariojoe/aquagpusph/releases).

Either way, we are assuming that you have downloaded AQUAgpusph soures --and
uncompressed them-- on the folder `$HOME/aquagpusph`.
Obviously, different folders can be considered if the commands below are
appropriately edited.

## Installing dependencies

After downloading AQUAgpusph, several dependencies should be installed before
compiling it:

* [CMake](http://www.cmake.org)
* [Vim](https://www.vim.org) (Actually, just xxd is required)
* [Python](http://www.python.org)
* [NumPy](http://www.numpy.org)
* [Xerces-C](http://xerces.apache.org/xerces-c)
* [OpenCL](http://www.khronos.org/opencl)
* [muparser](http://muparser.beltoforion.de)
* [Eigen3](http://eigen.tuxfamily.org)
* [VTK](http://www.vtk.org) (Optional, but strongly recommended)

Almost all the dependencies can be installed by means of the package manager of
your GNU/Linux distribution.
For instance, on Debian/GNU/Linux --and derivatives, like Ubuntu/GNU/Linux-- you can type:

```bash
sudo apt install cmake xxd python3-dev python3-numpy libxerces-c-dev ocl-icd-opencl-dev libmuparser-dev libeigen3-dev libvtk9-dev
```

While on Arch/GNU/Linux --and derivatives, like Manjaro/GNU/Linux-- you can type:

```bash
sudo pacman -S cmake vim python python-numpy xerces-c ocl-icd muparser eigen vtk
```

>>>
**Note**

Some packages might change their names
>>>

>>>
**Note**

Some other optional dependencies can be installed, like [Open MPI](https://www.open-mpi.org/) or [Project Chrono](https://projectchrono.org/)
>>>

>>>
**Note**

The commands above install an OpenCL ICD loader. However, you will still need
to install OpenCL clients for your computational devices.
On GNU/Linux installing and enabling
[Rusticl](https://docs.mesa3d.org/rusticl.html) is highly recommended
>>>

## Compiling and installing

To compile AQUAgpusph you can type:

```bash
mkdir $HOME/aquagpusph.gcc
cd $HOME/aquagpusph.gcc
cmake -DCMAKE_BUILD_TYPE=Release -DCMAKE_INSTALL_PREFIX=/usr -DAQUAGPUSPH_USE_MPI=OFF -DAQUAGPUSPH_CHRONO_EXAMPLES=OFF $HOME/aquagpusph
cmake --build . --config Release
```

which will create an `$HOME/aquagpusph.gcc` folder --Again, any other folder
can be considered-- and compile AQUAgpusph inside.

>>>
**Note**

Since AQUAgpusph 4.1.0 in-source buildings are disabled.
>>>

>>>
**Note for developers**

AQUAgpusph tests can be executed typing `ctest --output-on-failure`
>>>

Although AQUAgpusph can be used at this point, it is also possible to install
it typing

```bash
cd $HOME/aquagpusph.gcc
cmake --install . --config Release
```

## OpenCL

With the process described above you have a ready-to-work AQUAgpusph solver.
However, AQUAgpusph needs OpenCL available platforms on your system to work.
On GNU/Linux it is strongly recommended to install and enable
[Rusticl](https://docs.mesa3d.org/rusticl.html) to this end, while on Windows
you must install OpenCL ICDs yourself --see some hints
[here](install.windows#Installing_OpenCL_ICDs)--
