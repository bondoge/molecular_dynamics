# Molecular Dynamics of Short Peptides

This repository contains a molecular dynamics (MD) project for simulating and analyzing short peptide systems in water. The main examples are the **HK** and **LE** peptides, each simulated with two force-field / water-model setups:

- **CHARMM36m + TIP3P water**
- **AMBER + OPC water**

The workflow uses **GROMACS** for simulation, **Python/Matplotlib** for plotting analysis results, and **VMD** for trajectory visualization and movie rendering. The simulations are organized as a small comparison of how peptide motion, flexibility, compactness, and diffusion depend on the chosen MD model.

## Project idea

The aim is to run all-atom MD simulations of small peptides in explicit water and then compare their behavior using standard structural and dynamical metrics:

- **RMSD**: how much the peptide structure deviates from the reference structure.
- **RMSF**: how much each residue fluctuates during the trajectory.
- **Radius of gyration**: how compact or extended the peptide is.
- **Mean-square displacement (MSD)**: how far the molecule moves over time.
- **Diffusion coefficient**: estimated from the slope of the MSD curve.

The repository also includes rendered trajectory videos, which make the molecular motion easier to inspect visually.

## Brief physics background

Molecular dynamics treats atoms as classical particles. At every time step, the program calculates the forces acting on each atom and updates atomic positions and velocities according to Newtonian mechanics:

```text
mass * acceleration = force
```

The forces are obtained from a molecular-mechanics potential energy function, called a **force field**:

```text
force = -gradient(potential energy)
```

The force field approximates molecular interactions using terms for bond stretching, angle bending, torsions, van der Waals interactions, and electrostatics. Water is also represented by an empirical model, such as TIP3P or OPC. This is not a quantum-mechanical simulation; it is a classical approximation that makes it possible to simulate thousands of atoms over many time steps.

A typical MD workflow consists of:

1. preparing the peptide in a water box;
2. minimizing the energy to remove bad contacts;
3. equilibrating temperature under NVT conditions;
4. equilibrating pressure and density under NPT conditions;
5. running production MD;
6. post-processing the trajectory and computing analysis metrics.

## Repository structure

```text
.
├── Colab_MD_water_HW_tripeptide.ipynb   # Main Google Colab workflow
├── HK/                                  # HK peptide simulations and videos
│   ├── HK.pdb
│   ├── HK.mp4
│   ├── MD_amber/                        # AMBER/OPC simulation outputs
│   └── MD_chm36m/                       # CHARMM36m/TIP3P simulation outputs
├── LE/                                  # LE peptide simulations and videos
│   ├── LE.pdb
│   ├── LE.mp4
│   ├── MD_amber/
│   └── MD_chm36m/
├── latex/                               # LaTeX report files
├── video/                               # Additional video files
├── HK_LE.mp4                            # Combined rendered movie
└── howtoMovie.txt                       # Notes for movie generation
```

Each `MD_amber` and `MD_chm36m` folder contains the main GROMACS output files:

```text
min.gro     # minimized structure
prod.tpr    # binary GROMACS input for production MD
prod.xtc    # compressed production trajectory
ind.ndx     # index groups used for analysis
png/        # analysis plots
movie/      # movie frames or rendering files
```

## How to run

The easiest way to reproduce or modify the workflow is through the provided Google Colab notebook:

```text
Colab_MD_water_HW_tripeptide.ipynb
```

Recommended steps:

1. Open the notebook in Google Colab.
2. Enable GPU acceleration:

```text
Runtime -> Change runtime type -> GPU
```

3. Run the installation cells to download and build GROMACS 2024 with CUDA support.
4. Mount Google Drive if your input files are stored there.
5. Place or copy the prepared simulation folders into the Colab working directory.
6. Run the notebook cells for:
   - energy minimization;
   - NVT equilibration;
   - NPT equilibration;
   - production MD;
   - trajectory post-processing;
   - RMSD, RMSF, radius of gyration, MSD, and diffusion analysis.

The notebook expects GROMACS-compatible input files such as `step3_input.gro`, topology files, and force-field folders. The repository already contains saved production outputs and trajectories, but to rerun the full setup from the beginning you need the original prepared input system files as well.

## Main GROMACS workflow

The core simulation logic follows the standard GROMACS pipeline:

```bash
# Energy minimization
gmx grompp -f min.mdp -c step3_input.gro -p topol.top -o min.tpr
gmx mdrun -deffnm min -nb gpu

# NVT equilibration
gmx grompp -f eq_nvt_1fs.mdp -c min.gro -p topol.top -o eq_nvt_1fs.tpr
gmx mdrun -deffnm eq_nvt_1fs -nb gpu

# NPT equilibration
gmx grompp -f eq_npt_1fs.mdp -c eq_nvt_1fs.gro -p topol.top -o eq_npt_1fs.tpr
gmx mdrun -deffnm eq_npt_1fs -nb gpu

# Production MD
gmx grompp -f prod.mdp -c eq_npt_1fs.gro -p topol.top -o prod.tpr -n ind.ndx
gmx mdrun -deffnm prod -nb gpu
```

Before visualization and analysis, the trajectory should be corrected for periodic-boundary artifacts:

```bash
gmx trjconv -f prod.xtc -o prod_whole.xtc -pbc mol -s prod.tpr
```

This makes molecules whole again when they cross the simulation box boundary.

## Analysis

The notebook computes and plots standard MD observables, including:

```bash
# RMSD
gmx rms -s min.tpr -f prod_whole.xtc -n ind.ndx -o rmsd.xvg -fit rot+trans

# RMSF
gmx rmsf -s prod.tpr -f prod_whole.xtc -n ind.ndx -o rmsf.xvg

# Radius of gyration
gmx gyrate -f prod_whole.xtc -s prod.tpr -n ind.ndx -o gyrate.xvg

# Mean-square displacement
gmx msd -f prod_whole.xtc -s prod.tpr -n ind.ndx -pbc -o msd.xvg
```

The resulting `.xvg` files are processed in Python and saved as plots in the corresponding `png/` folders.

## Videos

The molecular videos were made with **VMD** from the GROMACS trajectories. The trajectory was first post-processed so that the molecule remained whole under periodic boundary conditions. In VMD, the view was centered on the peptide molecule rather than on a fixed coordinate origin, so the molecule stays in the middle of the frame instead of drifting out of view.

The general movie workflow was:

1. load the structure and trajectory into VMD;
2. use the whole-molecule trajectory after periodic-boundary correction;
3. center the view on the peptide;
4. choose a clear molecular representation;
5. render frames or a movie with VMD;
6. convert or combine the rendered frames into `.mp4` videos.

The videos are useful for qualitative inspection of molecular motion, while quantitative conclusions should be based on the RMSD, RMSF, radius-of-gyration, MSD, and diffusion analyses.
