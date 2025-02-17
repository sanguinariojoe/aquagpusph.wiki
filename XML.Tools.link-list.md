# Link-List

When interactions between particles should be computed, a Link-List tool is
offered.
This tool is carrying out several tasks to achieve its goal:

First, the Link-List tool is computing the corners of the box that contains the
full set of particles

![Box sizing](images/link-list.001.svg)

Second, the box is divided on cells of lenght $`s \cdot h`$, with $`s`$ the
kernel support and $`h`$ the kernel characteristic length --`support` and `h`
[Scalar variables](XML.Variables)--

![Cells](images/link-list.002.svg)

The resulting number of cells on each direction is stored, and the "head of
chain" array is reallocated if needed, i.e. the number of cells grows.

Third, each particle is associated to its cell by and indexing array.
We call this the `icell` array, although the actual array can be named
differently. Thus `icell[i]` is the cell index of the particle `i`.

Fourth, the `icell` array is sorted, producing the permutations that allows
to sort the indexes --we call this array `id_unsorted` array, although the
actual array can be named differently-- and the permutations that allows to
unsort the indexes --we call this array `id_sorted` array, although the
actual array can be named differently--.
After this step, it can be asserted that `icell[i + 1] >= icell[i]`.

Fifth, the "head of chain" of each cell, i.e. the first particle on each cell,
is computed.

The following optional attributes can be set:

- `in`: The Array with the positions to be used to compute the Link-List. `r` by default.
- `min`: The Scalar where the lower corner of the surrounding box is stored. `r_min` by default.
- `max`: The Scalar where the upper corner of the surrounding box is stored. `r_max` by default.
- `ihoc`: The "head of chain" Array. `ihoc` by default.
- `icell`: The Array with the cell where each particle is allocated. `icell` by default.
- `n_cells`: The Scalar with the number of cell on each direction --Alway a `vec4` type--. `n_cells` by default.
- `perm`: The permutations to sort indexes. `id_sorted` by default.
- `inv_perm`: The permutations to unsort indexes. `id_unsorted` by default.
- `recompute_grid`: Either `true` or `false`, depending on whether the bounding box shall be computed, or the already available values on `min` and `max` are considered. `true` by default.
- `sorter`: The sorter to be used. `radix-sort` by default.

Following an example of a `link-list` tool XML element:

```
<Tool action="insert" before="some marker" name="link-list tool" type="link-list" in="r_in" />
```

Once the Link-List is computed, for efficiency purposes, it is strongly
recomended to sort all the arrays.
That is done indeed on the [presets provided by AQUAgpusph](presets).

It is then possible to compute particle interactions, on an efficient way,
using the utilities offered by AQUAgpusph.
For instance, the following OpenCL script computes the so called Shepard
renormalization factor:

```
#include "resources/Scripts/types/types.h"
#include "resources/Scripts/KernelFunctions/Kernel.h"

__kernel void entry(const __global int* imove,
                    const __global vec* r,
                    const __global float* rho,
                    const __global float* m,
                    __global float* shepard,
                    usize N,
                    LINKLIST_LOCAL_PARAMS)
{
    const usize i = get_global_id(0);
    const usize it = get_local_id(0);
    if(i >= N)
        return;
    if(imove[i] != 1)
        return;

    const vec_xyz r_i = r[i].XYZ;

    #ifndef LOCAL_MEM_SIZE
        #define _SHEPARD_ shepard[i]
    #else
        #define _SHEPARD_ shepard_l[it]
        __local float shepard_l[LOCAL_MEM_SIZE];
        _SHEPARD_ = 0.f;
    #endif

    const usize c_i = icell[i];
    BEGIN_NEIGHS(c_i, N, n_cells, icell, ihoc){
        if(imove[j] != 1){
            j++;
            continue;
        }

        const vec_xyz r_ij = r[j].XYZ - r_i;
        const float q = length(r_ij) / H;
        if(q >= SUPPORT)
        {
            j++;
            continue;
        }

        {
            _SHEPARD_ += kernelW(q) * CONW * m[j] / rho[j];
        }
    }END_NEIGHS()

    #ifdef LOCAL_MEM_SIZE
        shepard[i] = _SHEPARD_;
    #endif
}
```
