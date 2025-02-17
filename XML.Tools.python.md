# Python script

On AQUAgpusph Python scripts can be executed. Those Python scripts can use an
`aquagpusph` module created on the fly, useful to get and set
[AQUAgpusph variables](XML.Variables)

A mandatory attribute shall be set:

- `path`: The Python script file

The Python script shall provide a `main()` function which does not receive any
parameter, and returns `True` if the AQUAgpusph can continue or `False` if the
AQUAgpusph pipeline execution shall be stopped.
In case the Python script raises an error, the AQUAgpusph execution will be
also finished.

Following an example of a `python` tool XML element:

```
<Tool action="insert" before="some marker" name="python script" type="python" path="pythos_script.py" />
```

and a Python script:

```
import numpy as np
import aquagpusph as aqua

A = 5.0
T = 4.0

def main():
    omega = 2.0 * np.pi / T
    angle = np.radians(A)
    t = aqua.get("t")
    a = np.zeros(4, dtype=np.float32)
    a[1] = angle * np.sin(omega * t)
    dadt = np.zeros(4, dtype=np.float32)
    dadt[1] = angle * omega * np.cos(omega * t)
    aqua.set("motion_a", a)
    aqua.set("motion_dadt", dadt)
    return True
```
