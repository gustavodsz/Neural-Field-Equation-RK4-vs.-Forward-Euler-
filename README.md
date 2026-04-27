# Neural Field Equation: RK4 vs Forward Euler

This project studies the numerical integration of a 2D Amari-type neural field equation using a Method of Lines (MOL) approach.

## Overview

The neural field equation models the evolution of spatial activity patterns via a nonlocal convolution kernel:

- Spatial interactions are computed using the Fast Fourier Transform (FFT)
- Time integration is performed using:
  - Forward Euler
  - Runge–Kutta 4 (RK4)

The goal is to compare how these methods behave in terms of stability, convergence, and attractor selection.

## Key Results

- Both methods agree in regimes with a unique attractor
- In multistable regimes, Forward Euler can converge to different attractors than RK4
- Reducing the timestep in Euler restores agreement with RK4
- This shows that numerical discretization can influence qualitative outcomes

## Files

- `notebook.ipynb` — simulation and experiments

## Requirements

To run the notebook:

```bash
pip install numpy matplotlib scipy
