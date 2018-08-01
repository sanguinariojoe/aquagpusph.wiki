# SPHERIC validation test number 10

## Introduction

In this benchmark test case both lateral and roof wave impacts in a rectangular tank are considered, by providing information about the 4 first impacts which includes: time histories of the pressures recorded at specific locations, together with the corresponding roll angle history of the periodic angular motion of a sloshing tank and repeatability registers. Each experiment is accompanied by its corresponding video file. The liquids used in the experiments are fresh water and sunflower oil at 19ºC. The gas phase is air at the same temperature and atmospheric pressure. The tank is closed.

Herein just 1X (62 mm) tank thickness is considered. The tank is rectangular, built in Plexiglas. Its dimensions, in mm, together with the sensor positions can be found in the following image:
    
![Scheme](https://gitlab.com/sanguinariojoe/aquagpusph/wikis/images/spheric_testcase10_waveimpact_scheme.png)

The tank length L is 900mm. The breadth can be modified by three different plates 31, 62 and 124 mm (0.5x, 1x, 2x), but only 1x results were uploaded (for other thicknesses see reference 3). The rotation axis is at the center of the bottom line of the tank. The sensors are leveled with the tank walls. Their location can be seen in Figure 1. Sensor 1 has been used for low filling level and sensor 3 for high filling level. 


## Simulation setup

* n ≈ 50000
* Δr = 1.3x10-3 m
* h / Δr = 3
* α = 0.0
* δ = 1.0
* cs = 45 m/s
* Δt = 2.2x10-5 s
* BCs: Boundary integrals

## Results

In the following figure the pressure computed with AQUAgpusph at sensor 1 is compared with the experimental one.

![Scheme](https://gitlab.com/sanguinariojoe/aquagpusph/wikis/images/spheric_testcase10_waveimpact_p.png)

## Conclusions

Can be appreciated that, with a relatively low number of particles, acceptable results are obtained.
