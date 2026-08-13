# BioFold-3D: Interactive Macromolecular Folding Engine

An interactive, coarse-grained 3D molecular dynamics engine built entirely in Python. **BioFold-3D** simulates polymer folding and tertiary structure collapse using Langevin thermostats and spatial force fields. It features a real-time, dual-panel Matplotlib dashboard that renders 3D macromolecular conformations alongside dynamic potential energy trajectories.

---

## Key Features

* **Coarse-Grained Force Field Physics:**
  * **Harmonic Backbone Constraints:** Maintains polymer chain integrity via harmonic spring potentials ($E_{\text{bond}} = \frac{1}{2} k (r - r_0)^2$).
  * **Hydrophobic Core Collapse:** Simulates solvent-driven hydrophobic attraction between non-polar residues (**Coral/Red**) to form compact globular cores while leaving hydrophilic residues (**Sky Blue**) on the exterior.
  * **Steric Exclusion:** Enforces short-range repulsive potentials to prevent atom overlapping and clipping.
  * **Langevin Thermostat:** Integrates Gaussian thermal noise and friction damping to simulate stochastic Brownian solvent dynamics.

* **Interactive Dual-Panel Visualization Dashboard:**
  * **3D Structural Conformation View (Left):** Live 3D spatial plot displaying backbone bonds and residue spheres, with dynamic camera re-centering relative to the macromolecule's center of mass.
  * **Thermodynamic Energy Trajectory (Right):** Real-time monitoring of potential energy levels to observe thermodynamic stabilization and minimum energy state convergence.

* **Live Parameter Controls:**
  * **Thermal Noise Slider:** Adjusts system temperature to explore conformational entropy or induce thermal denaturation (unfolding).
  * **Hydrophobic Force Slider:** Modulates hydrophobic attraction strength to alter core packing density.
  * **Backbone Stiffness Slider:** Modifies spring stiffness coefficients to model rigid $\alpha$-helical segments versus flexible loops.

---

## Tech Stack & Dependencies

* **Python 3.8+**
* **NumPy:** Vectorized matrix math and spatial force calculations.
* **Matplotlib:** Interactive 3D graphics rendering, dynamic plotting, and UI widgets (`Slider`, `Button`).

---

## Installation & Setup

1. **Clone the Repository:**
   ```bash
   git clone [https://github.com/your-username/biofold-3d.git](https://github.com/your-username/biofold-3d.git)
   cd biofold-3d
