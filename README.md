# Scientific Computing in Python

A collection of Jupyter notebooks on numerical methods, computational physics and scientific data analysis. The original exercises and implementations were developed during the M.Sc. in Astrophysics and Cosmology at the University of Padova, as part of the course *Mathematical and Numerical Methods in Astrophysics*, and were subsequently revised and extended through further study and AI-assisted review.

The notebooks combine mathematical derivations, Python implementations, physical applications and numerical checks. They are intended both as a scientific computing portfolio and as self-contained educational material.

## Notebooks

| Notebook | Numerical methods and applications |
| --- | --- |
| [Fourier Transform and Spectral Analysis](Fourier_Transform.ipynb) | Discrete Fourier transform (DFT), FFT-based spectral analysis, signal denoising, image deconvolution, musical harmonics and sunspot periodicity. |
| [Monte Carlo Integration](Monte_Carlo_-_Mean_Value_-_Importance_Sampling.ipynb) | Hit-or-miss integration, mean value method, importance sampling, inverse transform sampling, variance reduction and integration of an astrophysical density profile. |
| [Numerical Linear Algebra](Numerical_Linear_Algebra.ipynb) | Gaussian elimination, partial pivoting, LU factorisation, triangular solves, Jacobi and Gauss–Seidel methods, conditioning and iterative convergence. |
| [Ordinary Differential Equations](ODEs.ipynb) | Euler, midpoint and fourth-order Runge–Kutta methods, adaptive step-size integration, shooting, stiffness, modified midpoint and Bulirsch–Stoer extrapolation; gravitational and nonlinear dynamical systems. |
| [Partial Differential Equations](PDEs.ipynb) | Finite differences, Laplace and Poisson equations, Gauss–Seidel relaxation, successive overrelaxation (SOR), red–black ordering, explicit thermal diffusion and numerical stability. |

## Numerical verification

Selected examples assess numerical results through comparisons with analytical solutions and reference routines, residual and error calculations, conservation of physical quantities, and stability or convergence criteria. The implementations are educational rather than production-grade numerical software.

## Getting started

The notebooks use Python 3, NumPy, SciPy, Matplotlib and Jupyter Notebook.

Clone the repository and install the dependencies:

```bash
git clone https://github.com/MarcelloSed/Scientific_Computing_Python.git
cd Scientific_Computing_Python
python -m pip install -r requirements.txt
jupyter notebook
```

Open the notebook of interest and run its cells sequentially from a fresh kernel. The notebooks also contain saved numerical outputs and figures for inspection without executing the code.

### Input data

The Fourier notebook uses five text files: `pitch.txt`, `blur.txt`, `trumpet.txt`, `piano.txt` and `sunspots.txt`. They must be placed in the same directory as the notebook before execution.

These datasets were supplied by the instructor during the university course and were not created by me. Their original sources and redistribution terms have not been independently established; no ownership of these datasets or permission to redistribute them is asserted here. If they are not available in the repository, the saved outputs can still be inspected.

## Acknowledgements and scope of contributions

The original material draws on university coursework and independent study. Subsequent revisions were assisted by ChatGPT, including mathematical and numerical consistency checks, improvements to existing implementations, additional validation procedures and expanded educational explanations. Notebook-specific notes identify relevant teaching material and AI-assisted contributions in greater detail.

## Author

Marcello Sedita — M.Sc. in Astrophysics and Cosmology (Theory and Modelling), University of Padova, Italy.
