---
title: SU2 Capabilities and Limitations
permalink: /docs_v7/Capabilities/
description: What SU2 can and cannot simulate. Solvers, turbulence and transition models, combustion, multiphysics, adjoint optimization, file formats and known limits.
---

SU2 is a free, open-source (LGPL 2.1) suite for computational fluid dynamics (CFD), multiphysics simulation and adjoint-based design optimization on unstructured meshes. It is written in C++ with a Python interface, and runs on Linux, macOS and Windows.

This page was checked against the SU2 source in December 2026, after v8.6.0. Names in `code font` are configuration options or values.

---

- [Solvers](#solvers)
- [Physical models](#physical-models)
- [Multiphysics](#multiphysics)
- [Adjoints and design optimization](#adjoints-and-design-optimization)
- [Numerics](#numerics)
- [Parallel computing and GPUs](#parallel-computing-and-gpus)
- [Meshes, output and interfaces](#meshes-output-and-interfaces)
- [Limitations](#limitations)
- [Common questions](#common-questions)

---

## Solvers

The `SOLVER` option selects the governing equations.

| Problem | `SOLVER` values | Discretization |
| --- | --- | --- |
| Compressible flow, subsonic to supersonic | `EULER`, `NAVIER_STOKES`, `RANS` | Finite volume |
| Incompressible and low-Mach flow, with constant or variable density and heat transfer | `INC_EULER`, `INC_NAVIER_STOKES`, `INC_RANS` | Finite volume |
| Hypersonic flow in thermochemical nonequilibrium (SU2-NEMO) | `NEMO_EULER`, `NEMO_NAVIER_STOKES` | Finite volume |
| High-order compressible flow, including large eddy simulation (LES) | `FEM_EULER`, `FEM_NAVIER_STOKES`, `FEM_LES` | Discontinuous Galerkin finite element |
| Heat conduction in solids | `HEAT_EQUATION` | Finite volume |
| Structural mechanics | `ELASTICITY` | Finite element |
| Coupled problems with several zones | `MULTIPHYSICS` | One solver per zone |

The incompressible solver has two formulations, set with `KIND_INCOMP_SYSTEM`: `DENSITY_BASED` (artificial compressibility, the default) and `PRESSURE_BASED` (SIMPLE or SIMPLEC, added in v8.6.0).

Simulations can be steady or time-accurate. Compressible flow also supports harmonic balance for periodic unsteady problems. See [Theory](../Theory/) for the equations and [Solver Setup](../Solver-Setup/) for the settings.

## Physical models

| Topic | Available models | More information |
| --- | --- | --- |
| RANS turbulence | Spalart-Allmaras (`SA`) with negative, Edwards, ft2, QCR2000, compressibility and rotation variants; Menter SST (`SST`), in the 1994 and 2003 versions, standard or modified ("m", the default is 2003m), with Kato-Launder, vorticity, sustaining and compressibility variants | [Turbulence Models](../Turbulence-Models/) |
| Near-wall treatment | Wall-resolved meshes, or standard wall functions for smooth walls; rough-wall models on wall-resolved meshes | [Wall Treatment](../Wall-Treatment/) |
| Laminar-turbulent transition | Langtry-Menter γ-Reθ (`LM`), including the LM2015 crossflow variant; algebraic BCM model with SA | [Transition Models](../Transition-Models/) |
| Hybrid RANS/LES | SA-based `SA_DES`, `SA_DDES`, `SA_ZDES` and `SA_EDDES`, with optional stochastic backscatter; SST-based `SST_DDES`, `SST_IDDES`, `SST_SIDDES` and `SST_EDDES` | [Hybrid RANS/LES](../Hybrid-RANS-LES/) |
| LES subgrid scale | Implicit LES, Smagorinsky, WALE and Vreman, in the discontinuous Galerkin solver | |
| Gas and fluid models | Ideal gas, van der Waals, Peng-Robinson, CoolProp, look-up tables and neural networks | [NICFD setup guide](../Setup-Guide-NICFD/) |
| Species and mixing | Passive or composition-dependent multi-species transport | [Species and combustion guide](../Setup-Guide-Species-Combustion/) |
| Combustion | Tabulated chemistry with flamelet generated manifolds (`FLAMELET`); detailed chemistry through Cantera (`FLUID_CANTERA`) | [Species and combustion guide](../Setup-Guide-Species-Combustion/) |
| High-temperature gas chemistry | Two-temperature model with finite-rate chemistry and ionization; built-in gas models or Mutation++ | [Thermochemical Nonequilibrium](../Thermochemical-Nonequilibrium/) |
| Radiation | P1 model, with the incompressible solver | |
| Propulsion and rotating machinery | Actuator disks, including blade element; rotating frames; mixing planes and sliding interfaces; axial, centrifugal and centripetal turbomachinery | [Turbomachinery guide](../Setup-Guide-Turbomachinery/) |
| Solid materials | Linear elastic, neo-Hookean and Knowles; thermal expansion | [Nonlinear elasticity tutorial](/tutorials/Nonlinear_Elasticity/) |

## Multiphysics

- **Conjugate heat transfer (CHT)** between fluids and solids, including contact resistance between solids. See the [CHT guide](../Setup-Guide-Heat-Transfer-CHT/).
- **Fluid-structure interaction (FSI)**, static and dynamic, with the built-in structural solver or an external solver through Python. See the [FSI tutorial](/tutorials/Static_FSI/).
- **Combined FSI and CHT** (aerothermoelasticity), experimental.
- **Multizone** simulations with a different solver, mesh and physics in each zone. See [Multizone](../Multizone/).

## Adjoints and design optimization

SU2 computes the gradient of an objective function, such as drag, lift or pressure loss, with respect to many design variables at a cost that is nearly independent of their number.

- **Discrete adjoint**, based on algorithmic differentiation with CoDiPack. It covers the compressible and incompressible finite volume solvers including RANS, species transport, heat conduction, elasticity and multizone problems such as CHT and FSI.
- **Continuous adjoint** for the compressible finite volume solver.
- **Shape optimization** with free-form deformation boxes, Hicks-Henne bumps, CST and other parameterizations, and mesh deformation. The `shape_optimization.py` script and the FADO framework run the optimization loop.
- **Topology optimization** of structures, using a density-based method in the elasticity solver.

See the [Shape Optimization guide](../Setup-Guide-Shape-Optimization/).

## Numerics

- Centered convective schemes such as JST, and upwind schemes such as Roe, AUSM variants, SLAU and HLLC. See [Convective Schemes](../Convective-Schemes/).
- Second-order reconstruction (MUSCL) with several [slope limiters](../Slope-Limiters-and-Shock-Resolution/).
- Implicit and explicit time integration, adaptive CFL numbers and agglomeration multigrid.
- Krylov [linear solvers](../Linear-Solvers-and-Preconditioners/) with ILU, LU-SGS, line-implicit and Jacobi preconditioners, and optional PaStiX direct solvers.

## Parallel computing and GPUs

- MPI, OpenMP and hybrid MPI + OpenMP.
- NVIDIA GPUs through CUDA, for the linear solver. Build with `-Denable-cuda=true` and set `ENABLE_CUDA= YES`. Other parts of the solver run on the CPU.

## Meshes, output and interfaces

- **Mesh input:** native SU2 format (ASCII or binary) and CGNS. Markers come from the CGNS sections or, with `CGNS_MARKER_NAMES`, from the boundary conditions of the file. Meshes are unstructured, in 2D or 3D. See [Mesh File](../Mesh-File/).
- **Output:** ParaView (also as parallel `.pvtu` files, `PARAVIEW_PARALLEL`), Tecplot, CGNS, CSV and STL. See [Custom Output](../Custom-Output/).
- **Mesh adaptation:** SU2 computes metric fields for anisotropic adaptation (`COMPUTE_ADAPTIVE_METRIC`). The remeshing itself is done by an external tool.
- **Monitoring:** `SU2_MON` plots the history file while a run is in progress.
- **Python:** the `pysu2` wrapper gives access to the solver at run time, for custom boundary conditions, source terms and coupling. See [Execution](../Execution/).
- **Graphical interface:** [SU2-GUI](/su2gui/Introduction/).

## Limitations

These limits apply to the version this page was checked against.

| Feature | Limit |
| --- | --- |
| Turbulence models | No k-epsilon or Reynolds stress models. RANS models are SA and SST. |
| SST hybrid RANS/LES | No stochastic backscatter and no SST compressibility corrections. |
| Free surface and multiphase flow | No volume-of-fluid or other free-surface model. |
| Overset meshes | Not supported. |
| LES with subgrid models | Only in the discontinuous Galerkin solver. The finite volume solvers offer hybrid RANS/LES. |
| Transition model (LM) | No adjoint. |
| NEMO (nonequilibrium) solver | No turbulence models. No adjoint. |
| Combustion models | The flamelet model works with the incompressible (low-Mach) solver only. With the compressible solver, Cantera has no spark ignition. No adjoint with Cantera. |
| Radiation | Incompressible solver only. |
| Pressure-based incompressible solver | No multigrid, no periodic boundaries and no adjoint. Unsteady runs need dual time stepping. |
| Continuous adjoint | Compressible solver only. With turbulence, only the SA model. |
| Harmonic balance | Compressible finite volume solver only. |
| GPU | One MPI rank only, and not in the adjoint executables. OpenMP threads can be used with it. |

A setting accepted in the configuration file can still be unsupported for a particular combination of models. Check the [setup guides](../Using-the-Documentation/) and the [V&V cases](/vandv/home/) for your type of problem.

## Common questions

**Is SU2 free for commercial use?** Yes. The LGPL 2.1 license permits commercial use. It sets conditions on distributing SU2 or modified versions of it.

**What does SU2 stand for?** It was originally Stanford University Unstructured. The software is now called SU2 and is developed by an international community, coordinated by the [SU2 Foundation](https://su2foundation.org).

**Can SU2 simulate incompressible flow?** Yes, with dedicated incompressible solvers, including heat transfer, species transport and combustion.

**Can SU2 generate meshes?** It can create simple rectangles and boxes. Use an external mesh generator for other geometries and export to SU2 or CGNS format.

**How do I cite SU2?** Cite Economon et al., "SU2: An Open-Source Suite for Multiphysics Simulation and Design", AIAA Journal 54(3), 2016, [doi:10.2514/1.J053813](https://doi.org/10.2514/1.J053813), and the [Zenodo record](https://doi.org/10.5281/zenodo.17209057) for the software.
