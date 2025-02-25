# Reports

AQUAgpusph offers report tools which make easier to post-process the simulation
on realtime.
Thus, these tools are not meant to modify [variables](XML.Variables), but
just to read and print them, eaither to the terminal or to a file.

## Screen report

This tool can read several [Scalar variables](XML.Variables) and print them on
the terminal.
[Array variables](XML.Variables) are not accepted.

The following mandatory attribute should be set:

- `fields`: The fields to be read. The fields can be separated by comma --so they will be printed on the same line--, or by semicolon --so a new line will be printed--.

Following an example of a `report_screen` tool XML element:

```
<Tool action="insert" before="some marker" name="prompt" type="report_screen" fields="r_min,r_max;n_cells" />
```

## File report

This tool can read several [Scalar variables](XML.Variables) and print them on
a file.
[Array variables](XML.Variables) are not accepted.

The following mandatory attributes should be set:

- `fields`: The comma-sparated list of fields to be read.
- `path`: The output file path.

Following an example of a `report_file` tool XML element:

```
<Tool action="insert" before="some marker" name="report" type="report_file" fields="r_min,r_max,n_cells" path="link_list.out" />
```

## Array dump

This tool can read several [Array variables](XML.Variables) and print them on
a file.
[Scalar variables](XML.Variables) are not accepted.

The following mandatory attributes should be set:

- `fields`: The comma-sparated list of fields to be read.
- `path`: The output file path.

Additionally an optional attribute can be set:

- `binary`: Either `true` or `false`.

Following an example of a `report_dump` tool XML element:

```
<Tool action="insert" before="some marker" name="dump" type="report_dump" fields="r,u,dudt" path="kinematics.bin" binary="true" />
```

## Particles report

This tool can read several [Array variables](XML.Variables) and print them on
a tabulated file, quite similar to what can be achieved by the savers on the
[Particles set defintion](XML#ParticlesSet).
[Scalar variables](XML.Variables) are not accepted.

The following mandatory attributes should be set:

- `fields`: The comma-sparated list of fields to be read.
- `path`: The output file path.
- `set`: The particles set to be printed.

Additionally two optional attributes can be set:

- `ipf`: Iterations Per Frame (1 by default).
- `fps`: Frames Per Second (0 by default, i.e. it is ignored).

Following an example of a `report_particles` tool XML element:

```
<Tool action="insert" before="some marker" name="saver" type="report_particles" fields="r,u,dudt,rho,drhodt" path="snapshot.csv" />
```

## Performance report

This tool is kind of special, since it is collecting information (if available)
about the execution, and print them by the screen.
It is also possible to print the last snapshot execution profile to a file,
that can be processed with
[the performance viewer tool](https://sanguinariojoe.gitlab.io/aquagpusph-performance-viewer)

No mandatory attributes should be set, although an optional attribute can be
set:

- `path`: The path of the profiling output file ("" by default, i.e. no file is printed)

Following an example of a `report_performance` tool XML element:

```
<Tool action="insert" before="some marker" name="profiler" type="report_performance" path="performance.json" />
```
