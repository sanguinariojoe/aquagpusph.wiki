# OpenCL kernel

Probably the most important AQUAgpusph tool is the
[OpenCL](https://www.khronos.org/opencl/) kernel one, designed to operate both
[Scalar Array variables](XML.Variables), with the capability of editting the
[Array variables](XML.Variables).
The OpenCL kernels run in parallel using all the available cores of the
computational device selected with the [XML settings](XML#Settings).

1 additional atrribute is required for `kernel` tools:

- `path`: The OpenCL code file

And another 2 optional ones can also be set

- `entry_point`: The function within the OpenCL code to be executed. `entry` by default
- `n`: The minimum number of threads to be spawned. `N` by default. More threads could be spawned for efficiency purposes

Following an example of a `kernel` tool XML element:

```
<Tool action="insert" before="some marker" type="kernel" name="OpenCL kernel" path="my_kernel_file.cl" entry_point="my_func"/>
```

On the example above we are instructing AQUAgpusph to insert --before another
tool named "some marker"-- the OpenCL function `my_func()` on the file
`my_kernel_file.cl`.
The file is compiled using the definitions set on the
[XML input](XML#Definitions).

Following an example of OpenCL kernel, where an array and a scalar --`array_in`
and `scalar_in`-- are operated and assigned to another array --`array_out`--:

```
#include "resources/Scripts/types/types.h"

__kernel void my_func(const __global vec* array_in,
                      __global vec* array_out,
                      float scalar_in,
                      usize N)
{
    usize i = get_global_id(0);
    if(i >= N)
        return;

    array_out[i] = scalar_in * array_in[i];
}
```

The automatically defined Scalar variable, `N`, is also used to check that the
thread is not trying to read/write outside the arrays.
Incidentally, it should be noticed that the OpenCL kernel is loading the
header file `resources/Scripts/types/types.h`, which is located on the
[RootPath](XML#RootPath).
That file contains definitios of the variable types that match the
[AQUAgpusph variable ones](XML.Variables#Type).
It also offers utilities to traverse the neighbours as computed by the
[Link-List tool](XML.Tools.link-list).
