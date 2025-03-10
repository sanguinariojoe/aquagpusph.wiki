# Installing AQUAgpusph on Windows

GNU/Linux systems are strongly recommended, although it is possible to install
and use AQUAgpusph on Windows.

To this end the recommended way is downloading the AQUAgpusph Windows installer
(available only for 64bits OS) from the
[releases page](https://github.com/sanguinariojoe/aquagpusph/releases).
Just expand the latest release and click on the file named
`AQUAgpusph-*-win64.exe` where the `*` is replaced by the AQUAgpusph version.
After that just execute the installer and follow the instructions.

>>>
**Note**

It is strongly recommended to add AQUAgpusph to the PATH
>>>

>>>
**Note**

The installer will offer you to automatically install the required Python
version on your system.
It is strongly recommended to let the installer do that, even though you might
have such Python version already installed.
>>>

AQUAgpusph is installed with all the requirements to make it work.
However, it is still necessary to provide OpenCL platforms for your
computational devices.

# Installing OpenCL ICDs

AQUAgpusph is bundled with an OpenCL ICD loader. However, it is responsibility
of the user to install the required drivers and OpenCL ICDs for its
computational devices.

Each device has it own way to get installed. Following some hints that might
help you out:

## CPUs

In general, you can handle your CPU with the Intel CPU Runtime for OpenCL, that
you can download and install
[from here](https://www.intel.com/content/www/us/en/developer/articles/technical/intel-cpu-runtime-for-opencl-applications-with-sycl-support.html).

## NVidia GPU

To get OpenCL operative on your NVidia graphic device, you must first install
the [NVidia driver](https://www.nvidia.com/en-us/drivers/), and then
[CUDA](https://docs.nvidia.com/cuda/cuda-installation-guide-microsoft-windows/index.html).
For both, driver and CUDA, you must ensure the right versions are selected.

## AMD GPU

For AMD GPUs you just need to download and install
[the automatic driver installer](https://www.amd.com/en/support/download/drivers.html),
which will already deploy an OpenCL ICD for you.

## Intel GPU

On a similar way, getting Intel GPUs working only requires to
[install the driver](https://www.intel.com/content/www/us/en/download-center/home.html),
which will also deply an OpenCL ICD
