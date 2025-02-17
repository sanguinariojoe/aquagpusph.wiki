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
 3. `<Variables>` [section](#Variables)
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

An optional attribute `prefix` can be set, so all [tools](#Tools) defined on the
included files are renamed inserting the prefix at the beggining.
If an XML file is included with a prefix, all its includes are considering the
same prefix by default.
Prefixes might be very handy to include the same preset several times, but
operating with different variable values --e.g. several symmetry planes--.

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

There are also two optional attributes:

- `addr_bits`: Either 32 or 64. 32 by default.

Each time this element is added a new device is addded to the list of available
devices to use by the AQUAgpusph spawned processes.

## Variables

Define the global variables that can be considered by the
[tools on the pipeline](#Tools).

Each variable is defined with a `<Variable>` element, which has the following
mandatory attributes:

- `name`: The name of the variable
- `type`: The type of variable

and the following optional ones:

- `length`: The length of the array variable
- `value`: The value of the scalar variable

Each time a `<Variable>` element is added, a new variable is defined.
If the new variable share the name with a previously defined variable, the
former instance is replaced.

A more detailed documentation about variables definition can be found
[here](XML.Variables).

The following variables are defined by AQUAgpusph by default:

| NAME        | TYPE          | LEN       | DESCRIPTION |
| ----------- | ------------- | --------- | ----------- |
| dims        | unsigned int  | 1         | 2 for 2D, 3 for 3D |
| t           | float         | 1         | Simulation time |
| dt          | float         | 1         | Time step |
| iter        | unsigned int  | 1         | Step |
| N           | unsigned int  | 1         | Total number of particles |
| n_sets      | unsigned int  | 1         | Number of particles sets |
| n_radix     | unsigned int  | 1         | Rounded up value from N which is a power of 2 |
| n_cells     | uivec4        | 1         | Number of cells at each direction, plus the total one |
| support     | float         | 1         | Kernel support (as a factor of the kernel length h) |
| id          | size_t*       | N         | Original ID of each particle |
| r           | vec*          | N         | Positions |
| iset        | unsigned int* | N         | Particle set of each particle |
| id_sorted   | size_t*       | N         | Permutations from unsorted space to sorted space |
| id_unsorted | size_t*       | N         | Permutations from sorted space to unsorted space |
| icell       | size_t*       | N         | Cell where each particle is located |
| ihoc        | size_t*       | n_cells_w | First particle in each cell |

## Definitions

Definitions only have relevance on [OpenCL kernel tools](XML.Tools.kernel).
They are indeed passed by the command line to the on-the-fly compiler.
Definitions can be added by the `<Define>` element inside the `<Definitions>`
section.
The only mandatory attribute is the `name`. Two optional attributes are accepted
also:

- `value`: The value to be taken by the definition
- `evaluate`: true/false depending on whether `value` shall be evaluated as a math expression or kept as a string

Following an example with several definitions:

```
<?xml version="1.0" ?>
<sphInput>
    <Definitions>
        <Define name="CONF" value="1/(h^(dims+2))" evaluate="true"/>
        <Define name="SUPPORT" value="2.f" evaluate="false"/>
        <Define name="KERNEL_NAME" value="Wendland" evaluate="false"/>
    </Definitions>
</sphInput>
```

Several instances of the same definition are possible.
The behavior in such case is defined by the compiler though.

## Tools

The processing pipeline on AQUAgpusph is fully customizable by the usage of
tools.
Tools can be considered as pieces meant to modify the defined
[variables](#Variables).
The tools are enqueued on a specific order, in such a way a tool is never
executed until all its "dependencies" have been fulfilled.
For the sake of simplicity, it can be considered that all the tools previously
queued shall finish before.
However, AQUAgpusph is fully asynchronous, so a tool can be executed prior than
expected if AQUAgpusph detects that all the variables needed are ready.

A more detailed documentation about tools can be found [here](XML.Tools).

Each tool is defined with a `<Tool>` element, which has the following
mandatory attributes:

- `name`: The name of the tool
- `type`: The type of tool

and the following optional ones:

- `ifdef`/`ifndef`: The tool is executed only if the referrenced [definition](#Definitions) has been defined (or not defined in case of `ifndef`)
- `once`: Either `"true"` or `"false"`, If `"true"`, the tool will be executed just once, and systematically ignored afterwards
- `action`: How the tool is enqueued. "add" by default
- `before`/`after`/`at`: The place on the queue where the tool shall be inserted
- Tool specific attributes, documented [here](XML.Tools)

## Reports

Reports are just a special kind of tools that are always executed at the end of
the pipeline.
They are kept only for backward compatibility, so they will not be documented.
Please, visit the [here](XML.Tools) documentation to learn more about
the reporting tools available on AQUAgpusph.

## Timing

Set the options relative to the simulation time control.
To this end `<Option>` elements can be added to the `<Timing>` section, with a
mandatory attribute `name`.
The options can be used to control the maximum physical time before the
simulation stops, and the output files printing rate.

### Simulation end

The simulation maximum physical time is set with the `<Option>` attribute
`name="End"`.
In this case 2 additional attributes are required:

- `type`: The type of stopping criteria. It can take the `Time`, `Steps` and `Frames` values.
- `value`: The value associated to the `type` criteria.

Following and example of simulation ending options:

```
<?xml version="1.0" ?>
<sphInput>
    <Timing>
        <Option name="End" type="Time" value="1.0" />
        <Option name="End" type="Steps" value="100" />
        <Option name="End" type="Frames" value="3" />
    </Timing>
</sphInput>
```

In this example 3 stopping criterias are set, in such a way the simulation stops
when the first one is met.
More specifically, the simulation is finished when either the physical time
becomes equal or larger than 1.0, or more than 100
simulations steps have been ran, or more than 3 output files have been printed.

### Output printing rate

The rate of output files printing is controlled with `<Option>` elements with
the attribute `name="Output"`.
The output files are the ones which contains the full information about the
particles and their values.
See [below](#ParticlesSet) for more information.
The output options require 2 additional attributes:

- `type`: The type of stopping criteria. It can take the `No`, `FPS` and `IPF` values.
- `value`: The value associated to the `type` criteria.

Following and example of output options:

```
<?xml version="1.0" ?>
<sphInput>
    <Timing>
        <Option name="Output" type="FPS" value="30.0" />
        <Option name="Output" type="IPF" value="100" />
    </Timing>
</sphInput>
```

In the example above 30 output files will be printed per second, or either an
output file will be printed every 100 simulation steps, whatever criteria is met
first.

Along this line, when an output file is printed, no matter what criteria was
met, the time and step are flagged so the counting for both criteria are
effectively reseted.

If the `type="No"` is provided, it will void any other output option set before.

## ParticlesSet

Here the sets of particles are defined.
Such sets are an abstract way to differentiate groups of particles.
Some examples where this can be handy:

- To model different fluid species, with different physical constants
- To model boundary conditions of different natures
- To split the boundaries of rigid bodies, so the force on each one can be easily computed

All the particles considered on AQUAgpusph shall belong to a particles set.
To define a new particles set, a `<ParticlesSet>` section can be added to the
XML input.
The `<ParticlesSet>` section might has the optional attribute `n`, which states
the number of particles for the new set.
Although this attribute is optional, it is strongly recommended to use it, given
that such number is usually known before hand, and is making the initialization
faster and safer.

An example of sets of particles defition is shown below:

```
<?xml version="1.0" ?>
<sphInput>
    <ParticlesSet n="10000">
        <Scalar name="refd" value="1000.0" />
        <Load format="FastASCII" file="Water.dat" fields="r, normal, u, dudt, rho, drhodt, m, imove" />
        <Save format="VTK" file="output" fields="r, normal, u, dudt, rho, drhodt, m, p, imove" />
    </ParticlesSet>
    <ParticlesSet n="5000">
        <Scalar name="refd" value="1.0" />
        <Load format="FastASCII" file="Air.dat" fields="r, normal, u, dudt, rho, drhodt, m, imove" />
        <Save format="VTK" file="output" fields="r, normal, u, dudt, rho, drhodt, m, p, imove" />
    </ParticlesSet>
</sphInput>
```

As can be appreciated, the `<ParticlesSet>` section accepts several elements
inside:

### Scalar

If there are [defined array variables](#Variables) with the length `n_sets`, the
value for each set can be set with the `<Scalar>` element, setting the
attributes `name` and `value` (See the example above).

### Load

Set the file from where the Initial Condition (IC) will be loaded.
3 mandatory attributes shall be provided:

- `format`: The input format file. `"ASCII"`, `"FastASCII"`, `"CSV"` or `"VTK"` are the possible values.
- `file`: The input file path
- `fields`: The arrays to  be filled with the information from the input file. Such arrays must have length `N` (see [here](XML.Variables#)).

### Save

The `<Save>` element configures how AQUAgpusph is printing the output files.
When they are printed is controlled on the `<Timing>` [section](#Timing).
3 mandatory attributes shall be provided:

- `format`: The input format file. `"ASCII"`, `"FastASCII"`, `"CSV"` or `"VTK"` are the possible values.
- `file`: The output file path prefix. An index of the output as well as a file extension will be appended to the file name.
- `fields`: The arrays to be printed. Such arrays must have length `N` (see [here](XML.Variables#)).
