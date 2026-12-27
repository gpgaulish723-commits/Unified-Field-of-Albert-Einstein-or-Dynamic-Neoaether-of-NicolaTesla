# UNIFIED FIELD: DYNAMIC NEOAETHER — 3D VISCOELASTIC SUBSTRATE
*(Not 19th-Century Static Gas Aether)*

* **Author:** David Constantinovitch Grigor'yan
* **Revision:** 21.11.2 (December 22, 2026)
* **ORCID:** [0009-0000-9082-1619](https://orcid.org)
* **Official DOI (DataCite / OpenAIRE):** [10.5281/zenodo.25539660](https://doi.org)
* **Full Text PDF:** [Download Preprint (Rev. 21.11.2)](./Unified_Field_Dynamic_Neoaether_Rev_21.11.2.pdf)
* **License:** CC BY 4.0

## Abstract
This repository provides the full preprint text and reproducible machine-audit scripts (Section 22.3) for the **Dynamic Neoaether** unified field model. The theory describes physical reality as a continuous three-dimensional nonlinear viscoelastic substrate $q(\mathbf{x}, N) = \sqrt{\rho_e}\,u(\mathbf{x}, N)$ governed by Maxwell rheology ($\tau \ge 1.7\times 10^{17}\text{ s}$) within positive-definite 3D Riemannian geometry—without 4D Minkowski–Einstein pseudo-geometry, without non-baryonic dark matter, and without a cosmological constant $\Lambda$.

### Key Results & Preregistered Benchmarks
* **Monolith Action & Quaternionic Apparatus (Section 7):** Derivation of continuum dynamics (Equations I–III), Maxwell's equations (Section 8), and thermodynamics (Section 9) from a single unconstrained quaternionic field $q(\mathbf{x}, N)$.
* **Gravitation & Mercury Perihelion Precession (Section 11.2a, Node PR-1):** Exact reproduction of $42.981''/\text{century}$ ($\gamma = 1, \beta = 1$) from the monolith action without free parameters.
* **Galactic Dynamics (Section 11.4):** Zero-parameter Baryonic Tully–Fisher Relation ($V^4 = (GM)^2/r^2 + GM a_0$, $a_0 = c_0 H_0 / 2\pi$) and Radial Acceleration Relation benchmarked against the SPARC catalog.
* **Cosmology & DESI DR2 3D Ray-Optics (Appendix G, Nodes FB-1 / FB-2):** Parameter-free geometric ratio $F_{\text{raw}}^{(0)}(z) = (1+z)\ln(1+z)$ and inhomogeneous 3D quaternion ray-optics integral $F(z)$ benchmarked across all 6 DESI DR2 BAO layers.
* **Preregistered Falsification Test (Appendix F, Node RS-1):** Sandage–Loeb redshift drift prediction $\dot{v} = c_0 H_0 \approx +2.15\text{ cm/s/yr}$ constant across all redshifts $z$, contrasting with the $\Lambda\text{CDM}$ sign inversion at $z = 2.09$.

## Repository Contents
* `Unified_Field_Dynamic_Neoaether_Rev_21.11.2.pdf` — Complete monograph, derivations, and empirical audit tables.
* `script_22_3a_constants.py` — Consolidated audit of fundamental constants ($H_0$, $a_0$, $\dot{v}$, $k_{\text{geom}}$, $\alpha$-ladder, and rational candidates).
* `script_22_3b_solver_r5a.py` — Regularized nonlinear solver (`R-5a-reg`) and Richardson continuum limit ($h \to 0$).
* `script_22_3c_algebra.py` — Cayley–Dickson algebraic verification ($\mathbb{H}, \mathbb{O}, \mathbb{S}$ norm multiplicativity and non-associative triple census).

## Running the Verification Scripts
Requires Python 3.10+, `numpy`, and `scipy`:
```bash
pip install numpy scipy
python script_22_3a_constants.py
python script_22_3b_solver_r5a.py
python script_22_3c_algebra.py
```

## Citation
```bibtex
@misc{grigoryan2026neoaether,
  author       = {Grigor'yan, David Constantinovitch},
  title        = {UNIFIED FIELD: DYNAMIC NEOAETHER — 3D VISCOELASTIC SUBSTRATE (Not 19th-Century Static Gas Aether)},
  year         = {2026},
  month        = dec,
  note         = {Preprint, Rev. 21.11.2},
  doi          = {10.5281/zenodo.25539660},
  url          = {https://doi.org}
}
```
