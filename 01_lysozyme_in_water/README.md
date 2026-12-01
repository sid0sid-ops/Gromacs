# Protein-in-Water Molecular Dynamics (`gromacs_protein_water.ipynb`)

Interactive, zero-hardcoding GROMACS 2025/2026+ Jupyter Notebook implementing Justin Lemkul's updated **Lysozyme in Water (`1AKI`)** benchmark workflow for **Kaggle (`GPU T4 x2`)** and **Google Colab**.

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/sid0sid-ops/Gromacs/blob/main/01_lysozyme_in_water/gromacs_protein_water.ipynb)
[![Colab Fast ps Edition](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/sid0sid-ops/Gromacs/blob/main/01_lysozyme_in_water/gromacs_protein_water_colab.ipynb) · *Google Colab Fast Edition (`ps` scale, ~5 min on T4 GPU)*
[![Kaggle GPU T4 Ready](https://img.shields.io/badge/Kaggle-GPU_T4_x2-20BEFF?logo=kaggle&logoColor=white)](https://www.kaggle.com/code/sid0sid/lysozyme-in-water-gromacs-md)

### Notebook Files
- [`gromacs_protein_water.ipynb`](gromacs_protein_water.ipynb) — Full **10 ns Benchmark Edition** (`100 ps` NVT / `500 ps` NPT / `10 ns` MD).
- [`gromacs_protein_water_colab.ipynb`](gromacs_protein_water_colab.ipynb) — **Google Colab Fast Edition** (`ps` scale defaults: `10 ps` NVT / `10 ps` NPT / `20 ps` MD, T4 GPU metadata pre-configured).

## Scientific Protocol & Features

- **Structure Preparation (`1AKI` default / custom `.pdb`):** Strips crystal waters (`HOH`), heteroatoms, alternate conformations, and extra NMR models, with built-in `REMARK 465 / 470` (`MISSING` residues/atoms) validation.
- **Force-Field Physics Engine:** Automatically installs MacKerell Lab **CHARMM36 (Feb 2026, CGenFF 5.0)** with mirror fallback (`Lemkul-Lab/toppar_c36_releases`) + `.ff.tgz` upload, or discovers `AMBER`, `OPLS-AA`, and `GROMOS` force fields. Adapts `rcoulomb`, `rvdw`, `vdw-modifier`, `rvdw-switch`, `DispCorr`, and `constraints` consistently across `ions.mdp`, `em.mdp`, `nvt.mdp`, `npt.mdp`, and `md.mdp`.
- **Simulation Protocol (Editable Benchmark Defaults):**
  - Box & Solvent: `cubic` box, `1.2 nm` padding, water-model matched solvent (`spc216.gro`, `tip4p.gro`, `tip5p.gro`).
  - Counter-Ions: `-neutral` (`NA`/`CL`, optional salt concentration), explicit `-maxwarn 0`.
  - EM (`em.mdp`): Steepest descent (`emtol = 1000.0`, `PME`, force-field-matched cutoffs).
  - NVT (`nvt.mdp`): `100 ps`, `298 K`, `V-rescale`, `tc-grps = Protein Non-Protein`, `5 ps` energy sampling (`nstenergy = 2500`), `gen_seed = -1`.
  - NPT (`npt.mdp`): `500 ps`, `1.0 bar`, `C-rescale` (or `Parrinello-Rahman`), `refcoord_scaling = com`, `1 ps` sampling.
  - Production MD (`md.mdp`): `10 ns` (`md_0_10`, `.xtc` every `10 ps`, `.trr` off by default), GPU offload with automatic CPU fallback.
- **Validation & 8-Module Analysis Suite:**
  1. Backbone RMSD (`md_0_10.tpr` and `em.tpr`)
  2. Radius of Gyration ($R_g$ + $R_x, R_y, R_z$)
  3. Secondary Structure (`gmx dssp` with legend cleanup)
  4. Hydrogen Bonds (`MainChain+H`, `SideChain`, `Protein–Water`, selectable `-nom` vs `-m`)
  5. Per-Residue Flexibility (`gmx rmsf -res`)
  6. Solvent Accessible Surface Area (`gmx sasa` + `resarea.xvg`)
  7. Essential Dynamics / PCA & 2D Boltzmann Free Energy Landscape (`gmx covar` + `gmx anaeig`)
  8. Custom `.edr` Energy Inspector & Statistical Reconciliation (`.edr` block averages alongside `.xvg` `ddof=1` sample statistics)
- **Interactive 3D Visualization & Research Export:** Inline 3D viewer after structure cleaning, solvation/ions, and PBC correction (`gmx trjconv -pbc mol -center`), plus categorized `.zip` export.

**Author:** Siddharth Tripathi, M.Sc. Bioinformatics
