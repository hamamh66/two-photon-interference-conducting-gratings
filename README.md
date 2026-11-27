# Limits of two-photon interference in conducting gratings

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24575221.svg)](https://doi.org/10.5281/zenodo.24575221)

Code and results for the article *Limits of two-photon interference in conducting gratings* (H. Hamam).

The notebook computes the flux-normalized scattering matrix of slit gratings in conducting screens and uses it as the multiport that acts on photons. It reproduces every number, table and figure of the article:

1. Scattering matrix of a zero-thickness perfectly conducting screen at oblique incidence (edge-adapted Galerkin method), with unitarity, reciprocity and convergence checks.
2. Two-photon coincidences between the two transmitted Littrow orders, compared with a real binary Kirchhoff mask.
3. Channel-reactance signs, the visibility ceiling $\sqrt5-2$ and the number-state floor, verified symbolically and against the computed gratings.
4. Polarization projection: exact perfect-dip rule.
5. Laser, number-state and squeezed-vacuum beams.
6. Four propagating orders and the exact visibility–rate envelope.
7. Benchmarks against a published quasi-static formula and an independent modal solver.
8. Screens of finite thickness (modal method).
9. Independent Fourier modal solver (rigorous coupled-wave analysis) and gold screens (Johnson and Christy optical constants).
10. Sign certification, scalar-model diagnostics, photon budget, Monte Carlo fabrication tolerances and bandwidth.
11. Export of results.

## Running

Requirements: Python 3.10 or later with NumPy, SciPy, SymPy, Matplotlib and nbformat.

```bash
jupyter nbconvert --to notebook --execute --inplace Two_Photon_Interference_Conducting_Gratings.ipynb
```

Set `MODE = "smoke"` in the setup cell for a reduced regression run of a few minutes; `MODE = "full"` (default) reproduces the article in about one and a half hours on one processor core. The notebook also runs on Google Colab (`USE_DRIVE = True` copies the small result files to Google Drive). Every optimization uses fixed random seeds.

## Contents

| Path | Content |
|---|---|
| `Two_Photon_Interference_Conducting_Gratings.ipynb` | Executed notebook with all solvers, analyses and figures |
| `results/results_photon_statistics.json` | Every reported value, solver settings, optimizer status and a table-to-section manifest |
| `results/complex_matrices.npz` | Complex scattering matrices and exact geometries of the reported cases |
| `results/Outputs_Summary.txt` | Run settings, software versions and checks |
| `figures/` | Figures of the article |

Lengths are in units of the wavelength. Amplitudes are flux-normalized, with time dependence $e^{-i\omega t}$ and incidence $e^{iq_0x+ik_{z,0}z}$ from $z<0$; TE amplitudes refer to $E_y$, TM amplitudes to $H_y$.

## Citation

If you use this code, please cite the article and the archived release (see `CITATION.cff`).

## License

MIT License (see `LICENSE`).
