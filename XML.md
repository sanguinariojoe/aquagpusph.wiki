# XML

To run simulations with AQUAgpusph a [XML](https://en.wikipedia.org/wiki/XML)
input file shall be provided.
Here the format of those XML files is described.

The AQUAgpusph XML input files have always the same basic structure:

```
<?xml version="1.0" ?>
<sphInput>
</sphInput>
```

where the payload is meant to be added between the `<sphInput>` and
`</sphInput>` tags, i.e. the `<sphInput>` section.
The payload into such section is not parsed line by line, but it is parsed on
the following order:

 1. `<Include>` [elements](#Include) with the attribute `when="begin"` (the default option)
 2. `<Settings>` [section](#Settings)
 3. `<Variable>` [section](#Variable)
 4. `<Definitions>` [section](#Definitions)
 5. `<Tools>` [section](#Tools)
 6. `<Reports>` [section](#Reports)
 7. `<Timing>` [section](#Timing)
 8. `<ParticlesSet>` [section](#ParticlesSet)
 9. `<Include>` [elements](#Include) with the attribute `when="end"`

## Include

The modularity that features AQUAgpusph comes is heavily related to this
element, which allows to split the XML input file on several XML files.
So far the `<Include>` element resemble the C/C++ `#include` directive, or
the Python `import` statement.
However, it should be recalled that the `<Include>` element is parsed always
at the beginning or at the end of the file, depending on the `when` attribute.
Along this line, the `when` attribute might take 2 values: `"begin"` or
`"end"`.
If no `when` attribute is set, `when="begin"` is considered.

To illustrate that, let's consider the following XML file:

```
<?xml version="1.0" ?>
<sphInput>
    <Include file="C.xml" when="end" />
    <Settings>
        <Device platform="0" device="0" type="ALL" />
    </Settings>
    <Include file="A.xml" />
    <Include file="B.xml" />
</sphInput>
```

AQUAgpusph will always parse the **A.xml** file, followed by **B.xml**, then
the `<Settings>` section and finally the **C.xml** file.
It does not matter the order they are written on the file.

## Settings

Several elements can be set on the `<Settings>` section to control the general
behavior of AQUAgpusph:

### SaveOnFail

This element controls whether AQUAgpusph should print a final output when an
abnormal exiting situation is detected or not.
The syntax is as following:

```
<SaveOnFail value="true" />
```

The mandatory attribute `value` might take the value `"true"` (case
insensitive) or anything else (which will be assumed as false).
SaveOnFail is enabled by default.

Each time this element is added the SaveOnFail value is overwritten.

### DebugTools

AQUAgpusph has some optional options which might help to find and correct
problems.
By default all the DebugTools are disabled.
The syntax of the element is the following:

```
<DebugTools events="true" args="true" sync="true" deps="true" />
```

The optional attributes are:

- `events`: The events generated and consumed by each tool are printed.
- `args`: The arguments of the kernels, and their values, are printed every time they are updated. On top of that, the types consistency is checked, so a warning is printed if the argument type mismatchs the declared one, even though they might be compatible.
- `sync`: AQUAgpusph prints when each tool is executed, and waits to it finish before moving to the next tool.
- `deps`: AQUAgpusph prints the dependencies of each tool, and wait to all of them become satisfied before enqueing the tool.

Each attribute might take the value `"true"` (case insensitive) or anything
else (which will be assumed as false).

Each time this element is included, the present attributes are overwritten.

### RootPath

The RootPath is a folder that is added to the include paths to the OpenCL kernels, with the same effect that can be achieved adding the `-I` option to the compiler.
The syntax of the element is the following:

```
<RootPath path="/path/to/aquagpusph" />
```

where `/path/to/aquagpusph` is the path where you have compiled AQUAgpusph.
In general users should not set this variable themselves, but include the
[basic.xml preset](presets.basic.xml), which is setting it automatically.

Each time this element is added the RootPath value is overwritten.

### Device

Set the OpenCL device to be considered by AQUAgpusph.
In case of multiple processes (MPI), this element can be added several times so
each process will take a different device.
The syntax of the element is the following:

```
<Device platform="0" device="0" type="ALL" />
```

The required attributes are:

- `platform`: The OpenCL platform index
- `device`: The OpenCL device within that platform
- `type`: Either `ALL`, `CPU`, `GPU`, `ACCELERATOR` or `DEFAULT`. See [the OpenCL list of supported device_types](https://registry.khronos.org/OpenCL/specs/3.0-unified/html/OpenCL_API.html#device-types-table)

Each time this element is added a new device is addded to the list of available
devices to use by the AQUAgpusph spawned processes.

## Variable

## Definitions

## Tools

## Reports

## Timing

## ParticlesSet
