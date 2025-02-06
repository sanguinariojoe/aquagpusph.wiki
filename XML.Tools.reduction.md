# Array reduction into a scalar

This tool, featured by the attribute `type=reduction`, is kind of special.
The tool is carrying out an [Array](XML.Variables) reduction into a
[Scalar](XML.Variables).
This can be pictured as an operation where the first element of the array is
operated with the second one. The result of the operation is then succesively
operated with the rest of the components of the Array.
This tool can be used for several operations, like suming up the array
components, or getting the maximum.
Incidentally, it should be remarked that the operation is carried out in
parallel for the sake of an optimum performance.

The reduction tools require 3 additional attributes:

- `in`: The Array to be operated
- `out`: The Scalar to be written
- `null`: The number that operated with the result will not alter it --e.g. 0 for summing up, or `-INFINITY` for maximum finding--

On top of the additional attributes, reductions require a text content with the
operation description, on the abstract form:

$c = mathrm{operation}(a, b)$

Following 2 examples of reduction tools:

```
<Tool action="add" name="maximum finding" type="reduction" in="array_var" out="scalar_var" null="-INFINITY">
    c = (a &gt; b) ? a : b;
</Tool>
<Tool action="add" name="sum floats" type="reduction" in="array_var" out="scalar_var" null="0.f">
    c = a + b;
</Tool>
<Tool action="add" name="sum vecs" type="reduction" in="array_of_vecs_var" out="scalar_vec_var" null="VEC_ZERO">
    c = a + b;
</Tool>
```

The `in` and `out` variables shall have the same [type](XML.Variables#Type).
Otherwise AQUAgpusph is prompting an error and stopping the pipeline execution.
