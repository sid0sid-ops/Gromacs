# Protein–Ligand Complex Molecular Dynamics (`gromacs_protein_ligand.ipynb`)

Interactive, zero-hardcoding GROMACS 2025/2026+ Jupyter Notebook implementing Justin Lemkul's updated **Protein–Ligand Complex (`3HTB` T4 Lysozyme L99A/M102Q + `JZ4`)** benchmark workflow, extended with **3 ligand parameterization modes** and **strict force-field guardrails** for **Kaggle (`GPU T4 x2`)** and **Google Colab**.

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/sid0sid-ops/Gromacs/blob/main/02_protein_ligand_complex/gromacs_protein_ligand.ipynb)
[![Colab Fast ps Edition](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/sid0sid-ops/Gromacs/blob/main/02_protein_ligand_complex/gromacs_protein_ligand_colab.ipynb) · *Google Colab Fast Edition (`ps` scale, ~5–8 min on T4 GPU)*
[![Kaggle GPU T4 Ready](https://img.shields.io/badge/Kaggle-GPU_T4_x2-20BEFF?logo=kaggle&logoColor=white)](https://www.kaggle.com/code/sid0sid/protein-ligand-complex-gromacs-md)

### Notebook Files
- [`gromacs_protein_ligand.ipynb`](gromacs_protein_ligand.ipynb) — Full **10 ns Benchmark Edition** (`100 ps` NVT / `500 ps` NPT / `10 ns` MD).
- [`gromacs_protein_ligand_colab.ipynb`](gromacs_protein_ligand_colab.ipynb) — **Google Colab Fast Edition** (`ps` scale defaults: `10 ps` NVT / `10 ps` NPT / `20 ps` MD, T4 GPU metadata pre-configured).

## Key Capabilities

- **Protein & Ligand Splitting (`3HTB` + `JZ4` or Custom Complex):** Separates bound ligand (`JZ4` or user-specified residue name), strips co-solvents (`HOH`, `PO4`, `BME`, `SO4`, `GOL`), checks `REMARK 465/470` `MISSING` coordinates, or accepts separate protein + ligand uploads.
- **3 Ligand Parameterization Modes with Guardrails (Step 3B):**
  - **Mode 1 — Tutorial Benchmark Preset (`3HTB` + `JZ4`):** Automated `CHARMM36` (Feb 2026 CGenFF 5.0) + `cgenff_charmm2gmx.py` + `sort_mol2_bonds` conversion.
  - **Mode 2 — Uploaded Pre-Generated Topology:** Supports CGenFF `.mol2 + .str` OR ready-to-use `.itp + .prm + .gro/.pdb` (CHARMM-GUI, SwissParam, LigParGen, ATB, ACPYPE).
  - **Mode 3 — Automatic AMBER + GAFF2 Parameterization:** On-demand AmberTools (`antechamber`, `parmchk2`) + `ACPYPE` + OpenBabel (`obabel -h`) from `.sdf`/`.mol2`/`.pdb`, with AM1-BCC (Gasteiger fallback) and strict blocking against CHARMM36/GAFF2 mixing.
- **Automated Assembly, Restraints & Custom Coupling (`Steps 3C & 6A`):**
  - Builds `complex.gro` and patches `topol.top` with a live unified diff preview (`#include "<lig>.prm"`, `#include "<lig>.itp"`, `#ifdef POSRES_LIG`).
  - Generates ligand heavy-atom restraints (`posre_<lig>.itp`) and custom `index.ndx` coupling groups (`Protein_<LIG> Water_and_ions`).
- **Tutorial-Exact Dodecahedron Workflow:** `dodecahedron` (`1.0 nm`), `-neutral` ions, dynamic `.mdp` cutoffs (`em`, `nvt 100 ps`, `npt 500 ps` editable to `100 ps`, `md 10 ns`), `-maxwarn 0` default, and two-stage PBC reimaging (`-pbc whole` -> `-pbc mol -center -ur compact`) with an automated **Complex Integrity Check**.
- **10-Module Protein–Ligand Analysis Suite (Step 11):**
  1. Protein Backbone RMSD
  2. Ligand Heavy-Atom RMSD aligned to Protein Backbone (`<LIG>_Heavy`)
  3. Protein Radius of Gyration ($R_g$)
  4. Protein–Ligand H-Bonds & Occupancy (`gmx hbond -nom/-m`)
  5. Binding-Site Distances (`gmx distance`) + automatic contacting pocket residue detection (`< 0.40 nm`)
  6. Short-Range Interaction Energy (`ie.mdp` CPU `-rerun` for `Coul-SR` + `LJ-SR`, with enthalpic disclaimer)
  7. Per-Residue RMSF highlighting binding-site residues (`< 0.45 nm`)
  8. Interface SASA (Complex, Apo-Protein, Ligand, Buried Surface Area)
  9. Atomic Contacts (`0.4 nm` & `0.6 nm`) & Minimum Separation (`gmx mindist`)
  10. Secondary Structure (`gmx dssp`), PCA / 2D Free Energy Landscape, and `gmx_MMPBSA` input readiness check

**Author:** Siddharth Tripathi, M.Sc. Bioinformatics
