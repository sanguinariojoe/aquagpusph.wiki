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

https://git-scm.com/download/win

#### CMake

https://cmake.org/download/

#### Visual Studio

https://visualstudio.microsoft.com/vs/community/

#### VIM

https://github.com/vim/vim-win32-installer/releases

#### Xerces-C

https://xerces.apache.org/xerces-c/download.cgi

#### MuParser

https://github.com/beltoforion/muparser/releases