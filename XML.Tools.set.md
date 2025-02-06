# Array setting

AQUAgpusph offers a tool to set [Array](XML.Variables) values.
To create such a tool the attribute `type=set` should be set to the
`<Tool>` element.
This tool is actually very silimar to the
[Scalar setting tool](XML.Tools.set_scalar).
There are though some differences that shall be highlighted:

First, the required `in` attribute shall refer an
[Array variable](XML.Variables), instead of a scalar one.

Second, on top of all the possibilities offered by
[Scalar setting tools](XML.Tools.set_scalar) regarding the mandatory attribute
`value`, on `set` tools a so-called definition mode is also available, in which
any valid constant OpenCL expressions can be used.
See for instance the following `set` tool XML element:

```
<Tool action="insert" after="Sort" type="set" name="cfd Reinit grad_p" in="grad_p" value="VEC_ZERO"/>
```

That tool, to be executed after another tool called "Sort", will set the all
zeroes on the [Array variable](XML.Variables) "grad_p".
