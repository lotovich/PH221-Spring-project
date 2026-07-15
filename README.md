# PH201 Spring Project — Elastic Pendulum (2:1 Resonance)

Analysis and simulation of an elastic (spring) pendulum for the Classical Mechanics 1 course.
We measure the spring stiffness and damping experimentally, observe the 2:1 resonance between
the vertical (spring) mode and the swing (pendulum) mode, and reproduce the energy exchange
(beats) in a numerical simulation.

## Contents

| File | Description |
|---|---|
| `spring_analysis_up.ipynb` | Main notebook: data analysis, plots, elastic-pendulum simulation, animation |
| `PH221_Spring_project.pdf` | Project report |
| `figures/` | All generated figures and the animation GIF |

## What the notebook does

1. **Hooke's law** — computes the spring stiffness *k* (static and dynamic) and pretension from experimental data.
2. **Damping** — extracts the quality factor *Q* (with and without a paper disk damper).
3. **Beats** — measures the beat period of the energy exchange at the 2:1 resonance (180 g bob).
4. **Simulation** — integrates the elastic-pendulum equations of motion in polar coordinates (r, θ) with damping, using parameters taken from the experiment.
5. **Animation** — renders `figures/animation.gif`, which shows the energy flowing back and forth between the vertical and swing modes.

Just open the notebook and *Run All* — every figure is saved to `figures/`.

## Key results

| Quantity | Value |
|---|---|
| k (static) | ~14 N/m |
| k (dynamic) | ~14 N/m |
| T_s (vertical period) | ~0.71 s |
| T_p (pendulum period) | ~1.39 s |
| T_p / T_s | ~1.96 (2.0 = exact 2:1 resonance) |
| T_b (beat period) | ~13.6 ± 2.1 s |
| Q (quality factor) | ~180 (weak damping) |

![Mode exchange animation](figures/animation.gif)

## Requirements

Python 3 with `numpy`, `scipy`, `matplotlib`.

## Note on raw data

The raw experiment videos (`*.mov`, ~2 GB total) exceed GitHub's file-size limits and are
not tracked in this repository — they are available on request.
