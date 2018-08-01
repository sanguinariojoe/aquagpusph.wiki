# SPHERIC validation test number 2

## Introduction

In this case the experiments carried out by [Kleefsman et al](https://doi.org/10.1016/j.jcp.2004.12.007) will be considered:

K. M. T. Kleefsman, G. Fekken, A. E. P Veldman, B. Iwanowsk i, and B. Buchner. _A volume-of-fluid based simulation method for wave impact problems_. J. Comp. Phys., 206:363–393, 2005.

A rectangular tank of dimensions 3.22 x 1 x 1 meters has a water reservoir of dimensions 1.228 x 1 x 1 meters, which will freely evolve. The main difference with respect the traditional dambreak flows is the presence of a box-shaped inner obstacle attached to the tank.

![Schematic_View](https://gitlab.com/sanguinariojoe/aquagpusph/wikis/images/spheric_testcase2_dambreak_scheme.png)

For further details see the [official validation test web page](http://spheric-sph.org/tests/test-2).

## Simulation setup

## Simulation data

* n ≈ 100000
* Δr = 1.9x10-2m
* h / Δr = 2
* α = 0.001
* δ = 1.0
* cs = 45m/s
* Δt = 1.6x10-4
* BCs: Boundary Integral

## Sensors setup

This is in fact a pretty standard simulation. However, 2 kind of sensors should be used for the pressure and the wave height respectively. Former type of sensors are supported in AQUAgpusph, providing friendly tools to add them. Indeed you only need to create a different particles set with just 8 particles, request a report on top of it:

```xml
<ParticlesSet n="8">
    <Scalar name="gamma" value="7.0" />
    <Scalar name="refd" value="998.0" />
    <Scalar name="visc_dyn" value="0.16978268713" />
    <Scalar name="delta" value="1.0" />

    <Load format="ASCII" file="Sensors.dat" fields="pos, normal, v, dvdt, rho, drhodt, m, imove" />
    <Save format="VTK" file="sensors" fields="pos, normal, v, dvdt, rho, drhodt, m, p, imove" />
</ParticlesSet>

<Reports>
    <Report type="particles" name="Sensors" fields="p" path="sensors.out" set="1" ipf="0" fps="1000"/>
</Reports>
```

Conversely, AQUAgpusph is not providing tools to measure wave height. The following approach is considered for each wave height sensor:

1. We fix the coordinates were we want to measure the wave height. Since all the sensors are in y = 0, we just need to set x
2. With an OpenCL kernel called **h_sensor.cl** we copy all the particles z coordinates, setting later z=0 for all the particles far away of the x, y coordiantes of the sensor
3. Finally we reduce the z coordinates computing the maximum value

To do that we need to add the following XML code to the simulation setup:

```xml
<Variables>
    <!-- Sensors result -->
    <Variable name="H1" type="float" value="0.0" />
    <Variable name="H2" type="float" value="0.0" />
    <Variable name="H3" type="float" value="0.0" />
    <Variable name="H4" type="float" value="0.0" />
    <!-- Helper array to nullify the z coordinates of the particles far away
    from the sensor. -->
    <Variable name="h_sensor_z" type="float*" length="N" />
    <!-- Definition of the points where the sensor should compute -->
    <Variable name="h_sensor_x" type="float" value="0.0" />
</Variables>

<Tools>
    <!-- H1 computation -->
    <Tool action="insert" before="t = t + dt" type="set_scalar" name="H1 x" in="h_sensor_x" value="-1.528"/>
    <Tool action="insert" after="H1 x" type="kernel" name="H1 z" path="h_sensor.cl"/>
    <Tool action="insert" after="H1 z" type="reduction" name="H1" in="h_sensor_z" out="H1" null="-INFINITY">
        c = (a &lt; b) ? b : a;
    </Tool>

    <!-- H2 computation -->
    <Tool action="insert" before="t = t + dt" type="set_scalar" name="H2 x" in="h_sensor_x" value="-1.032"/>
    <Tool action="insert" after="H2 x" type="kernel" name="H2 z" path="h_sensor.cl"/>
    <Tool action="insert" after="H2 z" type="reduction" name="H2" in="h_sensor_z" out="H2" null="-INFINITY">
        c = (a &lt; b) ? b : a;
    </Tool>

    <!-- H3 computation -->
    <Tool action="insert" before="t = t + dt" type="set_scalar" name="H3 x" in="h_sensor_x" value="-0.536"/>
    <Tool action="insert" after="H3 x" type="kernel" name="H3 z" path="h_sensor.cl"/>
    <Tool action="insert" after="H3 z" type="reduction" name="H3" in="h_sensor_z" out="H3" null="-INFINITY">
        c = (a &lt; b) ? b : a;
    </Tool>

    <!-- H4 computation -->
    <Tool action="insert" before="t = t + dt" type="set_scalar" name="H4 x" in="h_sensor_x" value="0.614"/>
    <Tool action="insert" after="H4 x" type="kernel" name="H4 z" path="h_sensor.cl"/>
    <Tool action="insert" after="H4 z" type="reduction" name="H4" in="h_sensor_z" out="H4" null="-INFINITY">
        c = (a &lt; b) ? b : a;
    </Tool>
</Tools>

<Reports>
    <Report type="screen" name="H sensors" fields="H1, H2, H3, H4" color="red" bold="false"/>
    <Report type="file" name="H file" fields="t, H1, H2, H3, H4" path="sensors_h.out"/>
</Reports>
```

Since this is a XML file, the symbol '<' is forbidden, and should be replaced by the '&lt;' code. [Here](https://www.w3schools.com/charsets/ref_utf_math.asp) you can find a full list of symbols replacements.

Finally, we should feed our new tools with the OpenCL kernel, **h_sensor.cl**:

```c
/*
 *  This file is part of AQUAgpusph, a free CFD program based on SPH.
 *  Copyright (C) 2012  Jose Luis Cercos Pita <jl.cercos@upm.es>
 *
 *  AQUAgpusph is free software: you can redistribute it and/or modify
 *  it under the terms of the GNU General Public License as published by
 *  the Free Software Foundation, either version 3 of the License, or
 *  (at your option) any later version.
 *
 *  AQUAgpusph is distributed in the hope that it will be useful,
 *  but WITHOUT ANY WARRANTY; without even the implied warranty of
 *  MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the
 *  GNU General Public License for more details.
 *
 *  You should have received a copy of the GNU General Public License
 *  along with AQUAgpusph.  If not, see <http://www.gnu.org/licenses/>.
 */

#include "resources/Scripts/types/types.h"

/** @brief Set a helper array where the z coordinate of the particles far away
 * from the sensor is vanished.
 * @param imove Moving flags.
 *   - imove > 0 for regular fluid particles.
 *   - imove = 0 for sensors.
 *   - imove < 0 for boundary elements/particles.
 * @param r Position \f$ \mathbf{r} \f$.
 * @param h_sensor_z Helper array of z coordinates, where just the particles
 * close enough to the sensor are preserved.
 * @param N Number of particles.
 * @param h_sensor_x Position of the sensor (h_sensor_y = 0.0).
 * @param dr Distance between particle \f$ \Delta r \f$.
 */
__kernel void entry(const __global int* imove,
                    const __global vec* r,
                    __global float *h_sensor_z,
                    // Simulation data
                    uint N,
                    float h_sensor_x,
                    float dr)
{
    const uint i = get_global_id(0);
    if(i >= N)
        return;

    if(imove[i] <= 0){
        h_sensor_z[i] = 0.f;
        return;
    }

    const float x = r[i].x - h_sensor_x;
    const float y = r[i].y;

    if((fabs(x) > 2.f * dr) || (fabs(y) > 2.f * dr)){
        h_sensor_z[i] = 0.f;
        return;        
    }

    h_sensor_z[i] = r[i].z + 0.5f * dr;
}
```

## Results

Following you can see the pressure and wave height results, compared with the experimentally obtained:

![Press](https://gitlab.com/sanguinariojoe/aquagpusph/wikis/images/spheric_testcase2_dambreak_p.png)
![Height](https://gitlab.com/sanguinariojoe/aquagpusph/wikis/images/spheric_testcase2_dambreak_h.png)

There is also a [video of the already ran simulation](http://canal.etsin.upm.es/aquagpusph/gallery/picture.php?/12/category/4). As can be appreciated, the results have in general a good level of agreement, with some noticeable discrepancies at the end of the simulation (second wave impact), where the phenomena seems to be delayed, with some overestimated pressures.

## Conclusions

In most CFD codes, either wave height sensors are implemented "out of the box", or quite invasive modifications into the kernel should be carried out. Along this line, this is a great example of the extensibility features of AQUAgpusph. Notice that implementing wave height probes requires just 26 lines of OpenCL code and 33 lines of XML code (the comments and blank lines are excluded).