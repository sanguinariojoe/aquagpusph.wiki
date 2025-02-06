# Array copy

AQUAgpusph offers a tool to duplicate [Array variables](XML.Variables).
This tool is featured by the attribute `type=copy`.
This tool requires 2 additional attributes:

- `in`: The Array to be read.
- `out`: The Array to be written.

No [Scalar variables](XML.Variables) are allowed.
On top of that, both Arrays should have the same [length](XML.Variables#Arrays)
and the same [type](XML.Variables#Type).
If those conditions are not met, AQUAgpusph will prompt an error and stop the
pipeline execution.
