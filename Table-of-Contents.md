## Table of Contents

1. Introduction
  1. Space propulsion
    1. History
    2. Methods
  2. The disturbed ( _perturbed_ or _controlled_ ) two-body problem
  3. Trajectory optimization
  4. Numerical techniques
  5. Orbital mechanics software
    1. poliastro
  6. Contribution of this Master thesis

2. Methodology
  1. Cases in study
  2. Planar maneuvers
    1. Semimajor axis change
    2. Eccentricity change
    3. Argument of periapsis change
    4. Other fixed thrust direction guidance laws
  3. Non planar maneuvers
    1. Combined semimajor axis and inclination change
    2. Combined semimajor axis and inclination change with limited semimajor axis
    3. Combined eccentricity and inclination change
3. Results
  1. Planar maneuvers
    1. Semimajor axis change
    2. Eccentricity change
    3. Argument of periapsis change
  2. Non planar maneuvers
    1. Combined semimajor axis and inclination change
    2. Combined semimajor axis and inclination change with limited semimajor axis
    3. Combined eccentricity and inclination change
4. Conclusions
  1. Areas of improvement
  2. Suitability as initial guess _(do we want to include this?)_
  3. Availability of test cases

A. Reference frames

B. Source code

## Model discussion

For each model, discuss:

* Hypotheses, derivation
* Visualization of guidance law
* Analytical solution, plots
* Analytical evolution, plots (if available)
  - Difference between this and numerical solution, plots
* Corner cases (if any)
* Evolution of non-affected elements