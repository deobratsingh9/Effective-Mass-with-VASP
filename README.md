# Effective Mass Calculation (VASP + VASPKIT)

This repository describes the basic workflow to calculate **electron and hole effective mass from band structure calculations** using VASP (Vienna Ab initio Simulation Package) with pre- and post-processing tools from VASPKIT.

Effective mass is an important parameter that describes the **motion of charge carriers in a crystal** and strongly affects electronic transport properties.

---

# Workflow

### 1. Band Structure Calculation

Use VASPKIT to generate **high-symmetry KPATH and KPOINTS** and calculate the electronic band structure.

### 2. Identify Band Edges

Locate the **Conduction Band Minimum (CBM)** and **Valence Band Maximum (VBM)** from the band structure.

### 3. Generate Dense k-points

Using VASPKIT, generate **dense k-points around the CBM or VBM** for accurate band curvature.

### 4. Extract Band Data

Use VASPKIT post-processing to obtain **E–k dispersion data** near the band edge.

### 5. Calculate Effective Mass

The effective mass is calculated from the curvature of the band:

[
m^{*} = \frac{\hbar^{2}}{\frac{d^{2}E}{dk^{2}}}
]

where
(m^*) = effective mass
(E) = energy
(k) = wave vector.

### Types of Effective Mass

* **Electron effective mass:** (m_e^*) (near CBM)
* **Hole effective mass:** (m_h^*) (near VBM)
