# All-Sky 3D Cosmic Redshift-Current Tomography — Simulation Suite (Paper V)

[![License: MIT](https://shields.io)](LICENSE)
[![ORCID](https://shields.io)](https://orcid.org)
[![Zenodo DOI](https://shields.io)](https://zenodo.org)

Standalone, cloud-executable Python / Jupyter simulation notebooks supporting the fifth preprint study in the **Unified Quantum Superfluid** series:

> **Ehab Mohamed Abdel Gwad Manse** (December 13, 2026)  
> *All-Sky 3D Cosmic Redshift-Current Tomography: Non-Circular Euler–Lagrange Inversion of 55,562 Cosmicflows-4 Galaxies, Independent NVSS Radio-Polarimetry Cross-Validation, Outer Acoustic Wall JWST Boundary Mapping, and Planck CMB Cross-Validation*  
> Independent Researcher, Cairo, Egypt · `ehabmanse2@gmail.com` · ORCID: `0009-0009-4846-6188`

## Scope & Preprint Note

This repository archives the four self-adapting Robbins–Monro Bayesian Markov Chain Monte Carlo (MCMC) inversion notebooks accompanying Paper V under an open **Preprint Vision** protocol. Each notebook starts from neutral, non-rotating, isotropic initializations with flat priors and uses rotating Euler–Poisson, parity-odd Chern–Simons–Maxwell, and Helmholtz evanescent cavity-mode Lagrangians without theoretical inputs from Papers I–IV.

## Repository Contents

| # | Notebook File | Dataset / Benchmark | Core Outputs Reported in Paper V | Colab |
| :-: | :--- | :--- | :--- | :--- |
| 1 | `Sim1_Cosmicflows4_Redshift_Tomography_MCMC.ipynb` | Cosmicflows-4 (`J/ApJ/944/94`, `N = 55,562`, `0.002 < z_obs < 0.15`) | `H_base = 67.7916 ± 0.0373 km s⁻¹ Mpc⁻¹`, `|Ω| = (2.7353 ± 1.3362) × 10⁻²⁰ rad/s`, `a_2 = -0.03525 ± 0.00099`, `|v_flow| = 375.678 ± 11.519 km/s` toward `(267.9°, +60.4°)`, forward `H_0 = 72.82 km s⁻¹ Mpc⁻¹`, `Δr_d/r_d = 1.22%`, 5-regime volumetric partition (`78.61%`, `8.10%`, `6.14%`, `5.24%`, `1.90%`), and targeted PGC catalog (Fig. 1; Tables 1–3) | `[INSERT_SIM1_COLAB_URL]` |
| 2 | `Sim2_NVSS_Faraday_CrossValidation_MCMC.ipynb` | NVSS Faraday RM (`J/ApJ/702/1230`, `N_RM = 28,133`, `|b| > 20°`) | `γ_chiral = -1.5299 ± 0.0327` (`46.81σ`), `ζ_shear = +45.2347 ± 0.6044` (`74.84σ`, `Δχ² = -8128.01`), blind RM dipole `8.410 ± 0.187 rad m⁻²` toward `(297.1°, +17.8°)`, `Q_quad = -38.551 ± 0.225 rad m⁻²`, 5-regime radio partition (`51.37%`, `7.96%`, `16.11%`, `22.51%`, `2.05%`), and `3°` cone audit of Table 3 PGC targets (Fig. 2; Tables 2 & 4) | `[INSERT_SIM2_COLAB_URL]` |
| 3 | `Sim3_OuterWall_JWST_Tomography_MCMC.ipynb` | NASA ARCADE 2, Planck LFI & COBE/FIRAS (`3.15–150 GHz`, 13 bands) + 7 JWST galaxies (`z = 9.11–14.32`) & megastructures | `ν_wall = 37.3104 ± 10.2219 GHz` (`χ²_wall = 1.40` vs. `χ²_BB = 56.78`, `Δχ² = -55.38`), `R_0 = 5356.4 Mpc` (`17.47 ± 0.01 Gly`), JWST outer-wall layer `96.89%–98.33%` of `R_0` (`90.1–171.1 Mpc` gap), and directional Ka-Band / ALMA Band-1 cutoff predictions (Fig. 3; Table 5) | `[INSERT_SIM3_COLAB_URL]` |
| 4 | `Sim4_Planck_CMB_CrossCorrelation_MCMC.ipynb` | Joint Cosmicflows-4 + NVSS + Planck PR3/PR4 benchmarks | Optical–radio Pearson correlation `r = +0.213` (`p = 0.0021`, `N = 207` high-latitude cells), `Q_2 = 18.22 ± 3.38 μK`, `Δα_pol = 0.342° ± 0.090°`, `A_hem,local = 0.0152 ± 0.0012` scaling to `A_res = 0.0720 ± 0.0220`, and Southern Cold Spot (`l = 209°, b = -57°`) RM inversion `+14.94 ± 1.33 rad m⁻²` (Fig. 4) | `[INSERT_SIM4_COLAB_URL]` |

## Running the Notebooks

### Option 1: Google Colab
Upload each `.ipynb` file to Google Colab (or open its link from the table above) and run all cells sequentially (`Runtime -> Run all`).

### Option 2: Local Jupyter Environment
```bash
git clone [INSERT_GITHUB_REPOSITORY_URL]
cd [INSERT_REPOSITORY_FOLDER]
pip install numpy scipy matplotlib astropy astroquery jupyter
jupyter notebook
```

## Public Archival Data Sources

- **Cosmicflows-4 Catalog:** Tully et al. (2023), *ApJ*, 944, 94 — VizieR `J/ApJ/944/94` (`DOI: 10.3847/1538-4357/ac94d8`)
- **NVSS Rotation Measure Catalog:** Taylor, Stil, & Sunstrum (2009), *ApJ*, 702, 1230 — VizieR `J/ApJ/702/1230` (`DOI: 10.1088/0004-637X/702/2/1230`)
- **ARCADE 2 & COBE/FIRAS Sky Spectra:** Fixsen et al. (2011), *ApJ*, 734, 5 (`DOI: 10.1088/0004-637X/734/1/5`)
- **JWST Cosmic Dawn Spectroscopy:** Carniani et al. (2024), *Nature*, 633, 318 (`DOI: 10.1038/s41586-024-07860-9`); Castellano et al. (2024), *ApJ*, 972, 143 (`DOI: 10.3847/1538-4357/ad5f88`)
- **Planck PR3/PR4, SH0ES & DESI DR1 Benchmarks:** Planck Collaboration (2020), *A&A*, 641, A6 & A7; Minami & Komatsu (2020), *PRL*, 125, 221301; Riess et al. (2022), *ApJL*, 934, L7; DESI Collaboration (2025), *JCAP*, 02, 021

## Companion Papers & Simulation Suites (Papers I–IV)

1. **Paper I (Nov. 2026):** *Space-time as a Unified Quantum Fluid Model for Dark Components, Quantum Phenomena, and Ordinary Matter*
   - Simulation Suite DOI: `10.5281/zenodo.24452251`
   - Preprint DOI: `[INSERT_PAPER1_PREPRINT_DOI]`
2. **Paper II (Nov. 2026):** *First-Principles Quantum Hydrodynamics, Chiral Spin-2 Gravitons, Non-Linear Cyclic Nucleosynthesis, and Multi-Scale Empirical Calibration of the Cosmic Superfluid Crystallization Threshold ($\chi_{\mathrm{crit}}$)*
   - Simulation Suite DOI: `10.5281/zenodo.24544856`
   - Preprint DOI: `[INSERT_PAPER2_PREPRINT_DOI]`
3. **Paper III (Nov. 2026):** *Chiral Cosmic Circulation, Quantum Superfluid Graviton Wavefunctions, Orbital Precession Dynamics, 3D Inverse Spectral Tomography of the Closed Universe, and Resolution of Large-Scale Astrophysical Anomalies*
   - Simulation Suite DOI: `10.5281/zenodo.24615557`
   - Preprint DOI: `[INSERT_PAPER3_PREPRINT_DOI]`
4. **Paper IV (Dec. 2026):** *Elementary Particle Crystallization, Holographic $2\mathrm{D} \leftrightarrow 3\mathrm{D}$ Pulse Dynamics Across The Barzakh, Adaptive Higgs Phase-Barrier Skin, and Unified Quantum Hydrodynamics from First Principles*
   - Simulation Suite DOI: `10.5281/zenodo.24710000`
   - Preprint DOI: `[INSERT_PAPER4_PREPRINT_DOI]`

## Citation

```bibtex
@software{Manse2026_PaperV_Sims,
  author       = {Manse, Ehab Mohamed Abdel Gwad},
  title        = {All-Sky 3D Cosmic Redshift-Current Tomography: Simulation Suite (Paper V)},
  year         = {2026},
  month        = dec,
  publisher    = {Zenodo},
  doi          = {[INSERT_SIM_SUITE_ZENODO_DOI]},
  url          = {[INSERT_GITHUB_REPOSITORY_URL]}
}
```

## License

Released under the MIT License. See `LICENSE` for details.
