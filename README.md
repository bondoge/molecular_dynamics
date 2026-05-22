# Molecular Dynamics of Short Peptides

This repository contains a small molecular dynamics (MD) project for simulating and analyzing short peptide systems, mainly the HK and LE dipeptides, in explicit solvent. The project compares the behavior of the same peptide systems under two biomolecular force-field / water-model setups:

- **CHARMM36m + TIP3P water**
- **AMBER ff19SB + OPC water**

The simulations were prepared through CHARMM-GUI, run with GROMACS in Google Colab with GPU acceleration, analyzed with standard GROMACS tools, and visualized as molecular movies using VMD.

## Project idea

The goal of the project is to observe how small peptide molecules move in water and how their simulated behavior depends on the chosen force field and water model. For each peptide, the workflow produces a trajectory of atomic coordinates over time and then analyzes several structural and dynamical properties:

- **RMSD** — how much the peptide structure deviates from the starting/minimized structure;
- **RMSF** — how strongly individual residues fluctuate during the trajectory;
- **Radius of gyration** — how compact or extended the peptide is;
- **Mean-square displacement (MSD)** — how the molecule diffuses through the solvent;
- **Diffusion coefficient** — estimated from the linear fit of MSD over time.

The repository also contains rendered videos of the trajectories, making it easier to visually inspect molecular motion, conformational changes, and differences between simulations.

## Molecular dynamics: physical background

Molecular dynamics simulates the motion of atoms by numerically integrating Newton’s equations of motion:

\[
m_i \frac{d^2 \mathbf{r}_i}{dt^2} = \mathbf{F}_i
\]

where each atom has a mass \(m_i\), position \(\mathbf{r}_i\), and force \(\mathbf{F}_i\). The forces are computed from a molecular-mechanics potential energy function, usually called a **force field**:

\[
\mathbf{F}_i = - \nabla_i U(\mathbf{r})
\]

In an all-atom biomolecular force field, the potential energy usually contains:

- **bond stretching** terms;
- **angle bending** terms;
- **dihedral/torsion** terms;
- **van der Waals interactions**, commonly modeled with a Lennard-Jones potential;
- **electrostatic interactions**, commonly modeled with Coulomb’s law;
- parameters for solvent molecules, such as TIP3P or OPC water.

The simulation does not solve quantum mechanics directly. Instead, it uses an empirical classical approximation where atoms are particles connected and interacting according to force-field parameters. This makes it possible to simulate thousands of atoms for nanoseconds or longer.

The standard workflow is:

1. **System preparation**  
   The peptide is placed in a water box, protonation/terminal states are assigned, and counterions are added if needed.

2. **Energy minimization**  
   Bad contacts and unrealistic atom overlaps are removed by minimizing the potential energy.

3. **NVT equilibration**  
   The system is equilibrated at constant number of particles, volume, and temperature.

4. **NPT equilibration**  
   The system is equilibrated at constant number of particles, pressure, and temperature, allowing the box density to relax.

5. **Production MD**  
   The actual trajectory is generated and saved for analysis.

6. **Trajectory post-processing**  
   Periodic-boundary artifacts are corrected, molecules are made whole, and structural/dynamical metrics are computed.

## Repository structure

```text
.
├── Colab_MD_water_HW_tripeptide.ipynb
├── HK/
│   ├── HK.pdb
│   ├── HK.mp4
│   ├── MD_chm36m/
│   │   ├── min.gro
│   │   ├── prod.tpr
│   │   ├── prod.xtc
│   │   ├── ind.ndx
│   │   ├── png/
│   │   └── movie/
│   └── MD_amber/
│       ├── min.gro
│       ├── prod.tpr
│       ├── prod.xtc
│       ├── ind.ndx
│       ├── png/
│       └── movie/
├── LE/
│   ├── LE.pdb
│   ├── LE.mp4
│   ├── MD_chm36m/
│   └── MD_amber/
├── latex/
│   ├── MD1.tex
│   ├── MD1.pdf
│   └── embed_video.tex
├── video/
├── HK_LE.mp4
└── howtoMovie.txt
