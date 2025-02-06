# Scalar setting

AQUAgpusph offers a tool to set [Scalar](XML.Variables) values, either as
constant values, or as a result of mathematical expressions on other Scalar
variables.
To create such a tool the attribute `type=set_scalar` should be set to the
`<Tool>` element.
See [here](XML.Tools) to know how can you arrange when the tool should be
executed.

2 additional atrributes are required for `set_scalar` tools:

- `in`: The [Scalar variable](XML.Variables) to be edited
- `value`: The value to be setted

This tool can only set the value of a `Scalar variable`.
It is possible though to create a similar tool to set [Arrays](XML.Variables).
See [the Arrays setting tool](XML.Tools.set).

The `value` attribute can be either a numerical constant or a mathematical
expression where other [Scalar variables](XML.Variables) can be considered
--See [below](#Mathematical_expressions)--.
If the [Scalar variable](XML.Variables) to be edited --i.e. set on the `in`
attribute-- has several component --e.g. A `vec4` scalar--, then comma-separated
fields has to be provided.
If the number of fields exceedes the number of components, AQUAgpusph will
ignore the extra components.
Conversely, if an unsifficient number of fields is provided, AQUAgpusph will
print an error and stop the execution of the pipeline.

Following an example of a `set_scalar` tool XML element:

```
<Tool action="insert" before="some marker" type="set_scalar" name="set a" in="a" value="-1.0, 0.0, 0.0, 0.0"/>
```

In the example above, a `set_scalar` tool named "set a" is added to 
executed before another tool named "some marker", in such a way a
[Scalar variable](XML.Variables) "a" is taking the value
$ \lbrace -1, 0, 0, 0 \rbrace $.
The variable "a" can be then be for instance of type `float`, `vec2`, `vec3` or
`vec4`, but it cannot be of type `vec8` --as long as just 4 components have
been provided--.

## Mathematical expressions

Mathematical expressions can be considered.
Those expressions are evaluated with [MuParser](http://muparser.beltoforion.de),
so a wide variety of pre-defined variables and functions are available out of
the box.
On top of that, all the defined [Scalar variable](XML.Variables) are registered
on the math evaluator, so they can be used on the mathematical expressions.

For instance, the following `set_scalar` tool XML element defines a tool which
is reading the Scalars "t" and "dt", summing them up and setting the result
to the very same Scalar "t".

```
<Tool action="add" name="t = t + dt" type="set_scalar" in="t" value="t + dt"/>
```

Scalars with several components --e.g. `vec4` types-- can be also accessed by
appending one of the follwing suffixes to the variable name:
`_x`, `_y`, `_z`, `_w`, `_xx`, `_xy`, `_xz`, `_xw`.

When mathematical expressions have to be written on an XML file, some attention
shall be paid on the reserved symbols.
For instance, the symbol `<` shall be replaced by `&lt;`, and the symbol `>`
shall be replaced by `&gt;`
