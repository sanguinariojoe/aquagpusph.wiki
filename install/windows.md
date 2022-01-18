Installation on windows
=======================

even though it is strongly recommended to use AQUAgpusph on Linux, here you have a guide to install AQUAgpusph on Windows. Errors and some features not working properly can be expected.

## Windows installers

Windows installers are not provided for AQUAgpusph, so I am afraid you must compile it yourself.

## Compiling on Windows

### Preparing the folders

We are assuming that AQUAgpusph will be installed in the folder "C:\aquagpusph", while the compilation of some dependencies and AQUAgpusph itself will be carried out in the "C:\aquagpusph.tmp" folder. Thus, he following folders should be created:

* C:\aquagpusph
* C:\aquagpusph\bin
* C:\aquagpusph.tmp

### Installing the dependencies

Some pieces of software should be installed before addressing the AQUAgpusph compilation process. It is strongly recommended to install them in the same order they are introduced in this guide.

#### git

Download the git installer from [here](https://git-scm.com/download/win). The installation is pretty straightforward. Just remember to check the following options:

* Add git to the PATH for all users
* Enable git GUI here
* Enable git bash here

#### CMake

You can download CMake [here](https://cmake.org/download/). This installation is also quite simple, but be sure again to check the option to add CMake to the PATH for all users.

#### Visual Studio

This would take a bit longer. You can download Visual Studio (Community Edition, which is free) from [here](https://visualstudio.microsoft.com/vs/community/).

At some point you must select the components to install. We need the "Desktop development with C++" and the "Linux development with C++" workbenches. On top of that, we should add the CLang tools in the panel of the right side.

![vsstudio_001](uploads/e44e93c7ce108dbb24794f606af5965b/vsstudio_001.png)
![vsstudio_002](uploads/cf994795d9153a139ff13b540c239e9c/vsstudio_002.png)

#### LLVM

Even though Visual Studio has installed its own LLVM  & CLang tools set, we are installing it in an independent way, so its libraries will be available for other programs. To this end, visit the [LLVM downloads page](https://github.com/llvm/llvm-project/releases/) and download the LLVM windows installer of the latest release. The installer will guide you through the process. As usual, if you are asked about adding it to the PATH, do that.

#### Python and numpy

To install Python just head to the [downloads web page](https://www.python.org/downloads/) and get the latest version. Execute the installer and follow the process, checking the option to add it to the PATH for all users.

To install numpy, we are using pip. Pip is deployed within the most recent versions of Python. Thus you can open a cmd (just type cmd in the bottom-left windows search engine), and then type

`python -m pip install --upgrade pip`

If you already have pip, it will be upgraded. If you received an error saying "**No module named pip**", then you need to install it. You can read how to do that [here](https://pip.pypa.io/en/stable/installation/)

Finally you can install numpy typing

`python -m pip install numpy`

#### xxd

xxd is included within the vim package. Thus you can just download **the zip file** from [here](https://github.com/vim/vim-win32-installer/releases), and extract anywhere. Then, inside the extracted folder you will find xxd under the "vimXX" subfolder, with XX the vim version. Copy the xxd.exe to the C:\aquagpusph\bin folder you created before.

#### Xerces-C

Download the latest version ZIP file from [here](https://xerces.apache.org/xerces-c/download.cgi), and extract it in C:\aquagpusph.tmp, in such a way you have a folder named C:\aquagpusph.tmp\xerces-c-X.Y.Z, with X.Y.Z the version of the package.

Besides that folder, create a new one with the .build prefix, i.e. C:\aquagpusph.tmp\xerces-c-X.Y.Z.build (conveniently replace X.Y.Z with your specific downloaded version).

Now run CMake. In the source code path (top box) set C:\aquagpusph.tmp\xerces-c-X.Y.Z, and in the build binaries path (third box) set C:\aquagpusph.tmp\xerces-c-X.Y.Z.build.

![xerces_001](uploads/3f45f0501601821f602f03d380cf5f84/xerces_001.png)

CMake will prompt for the compilation options. Use the following ones:

![xerces_002](uploads/8c5ab0ded5d6a619750d8c03d179396e/xerces_002.png)

The Visual Studio version may obviously differs. When the configuration process is finished, a lot of new options will be available. We want to set the installation path, i.e. the CMAKE_INSTALL_PREFIX option, to C:\aquagpusph.



#### MuParser

https://github.com/beltoforion/muparser/releases