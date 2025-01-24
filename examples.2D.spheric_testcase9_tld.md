# SPHERIC validation test number 9

## Introduction

This test case deals with the coupling of the motion of a sloshing tank and a single degree of freedom structural system (SDOF), which is generally denoted as a tuned liquid damper (TLD). The tank is free to roll and its motion is excited by an external angular moment created by a periodically moving mass. The aim of this test case is to show the extent to which the breaking waves and sloshing dynamics affect the damping characteristics of a sloshing damper. The Plexiglas tank along with its dimensions used in the experiments is shown in the following image (its perpendicular dimension is 62 mm):

![Scheme](https://gitlab.com/sanguinariojoe/aquagpusph/wikis/images/spheric_testcase9_tld_scheme.png)

The rotation center is 470 mm above the baseline of the tank. The tank, initially in equilibrium, is free to rotate and its movement is induced by a weight of mass m=4.978 kg that moves along an initially horizontal rail attached to the rotation center of the tank which periodically displaces the center of gravity. A basin experiment analogy would be a vessel with free roll motion subjected to regular transverse waves.

## Simulation setup

* n ≈ 100000
* Δr = 3.8x10-3 m
* h / Δr = 3
* α = 0.0
* δ = 1.0
* cs = 30 m/s
* Δt = 3.8x10-4 s
* BCs: Boundary integrals

## Results

In the following figure the tanks angle computed with AQUAgpusph is compared with the experimental one.

![Scheme](https://gitlab.com/sanguinariojoe/aquagpusph/wikis/images/spheric_testcase9_tld_motion.png)

Also, a video comparing the simulation with the experiments is available [here](http://canal.etsin.upm.es/aquagpusph/gallery/picture.php?/11/category/4).

## Conclusions

Even though good results have been achieved in the past with AQUAgpusph, it should be remarked that this experiment is excessively sensible to the simulation setup. Indeed, small changes in the initial conditions may lead to significantly different results.
