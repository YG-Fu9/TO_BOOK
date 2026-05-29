# Topology Optimization for Thermal–Fluid Systems

### Theory, Methods, and Applications of Density-Based Topology Optimization for Thermal Management

**Authors**
Yuguo Fu · Melvan Tan Kian Hao · Ruochen Hong · Poh Seng Lee

---

## About This Repository

This repository contains the supplementary materials accompanying the book:

**Topology Optimization for Thermal–Fluid Systems: Theory, Methods, and Applications of Density-Based Topology Optimization for Thermal Management**

The purpose of this repository is to provide readers with practical resources for implementing topology optimization methods discussed throughout the book. The materials include COMSOL models, implementation guides, example cases, and supplementary datasets that support the theoretical and numerical developments presented in the text.

---

## Appendix A: Fast Implementation of Topology Optimization in COMSOL

To help readers rapidly get started with topology optimization, Appendix A provides a complete step-by-step implementation guide based on a ready-to-run COMSOL Multiphysics model.

The example considers a **2D forced convection conjugate flow–heat topology optimization problem** and demonstrates:

* Geometry construction
* Laminar flow setup
* Heat transfer modeling
* Density-based topology optimization
* Brinkman penalization
* Material interpolation
* Helmholtz filtering and projection
* MMA optimization
* Constraint implementation
* Solver configuration
* Continuation strategies
* Postprocessing and visualization

The case is intended as a practical starting point for readers who wish to reproduce topology optimization studies directly within COMSOL without developing a complete optimization framework from scratch.

---

## Software Requirements

The provided model was developed using **COMSOL Multiphysics 6.3** and requires:

* Laminar Flow
* Heat Transfer in Fluids and Solids
* Optimization Module

---

## Repository Structure

```text
TO_BOOK/
│
├── Example_Cases
├── Figure
└── README.md
```

---

## Intended Audience

This repository is designed for:

* Graduate students
* Researchers in thermal management
* CFD engineers
* Optimization practitioners
* COMSOL users interested in topology optimization

---

## Citation

If you use the materials in this repository for research, teaching, or publication, please cite the corresponding book:

> Fu, Y., Tan Kian Hao, M., Hong, R., & Lee, P. S.
> *Topology Optimization for Thermal–Fluid Systems: Theory, Methods, and Applications of Density-Based Topology Optimization for Thermal Management*. First Edition.

---

## License

The materials in this repository are provided for academic and educational purposes. Please contact the authors regarding permissions for commercial use.
