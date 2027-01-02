---
title: Markers and Boundary Conditions
permalink: /docs_v7/Markers-and-BC/
---

The term *Marker* refers to a named entity in your mesh file. Boundary conditions are defined by assigning names of the markers to the corresponding option. Below you will find a list of the most common boundary conditions along with a short description.

---

- [Euler (Slip) Wall](#euler-slip-wall)
- [Symmetry Wall](#symmetry-wall)
- [Constant Heatflux (no-slip) Wall](#constant-heatflux-no-slip-wall)
- [Heat Transfer or Convection (no-slip) Wall](#heat-transfer-or-convection-no-slip-wall)
- [Isothermal (no-slip) Wall](#isothermal-no-slip-wall)
- [Farfield Boundary Condition](#farfield-boundary-condition)
- [Turbulence Boundary Condition](#turbulence-boundary-condition)
  - [Wall functions](#wall-functions) 
- [Inlet Boundary Condition](#inlet-boundary-condition)
  - [Total Conditions](#total-conditions)
  - [Mass Flow Inlet](#mass-flow-inlet)
  - [Velocity Inlet](#velocity-inlet)
  - [Pressure Inlet](#pressure-inlet)
- [Supersonic Inlet Boundary Condition](#supersonic-inlet-boundary-condition)
  - [Thermochemical Nonequilibrium Supersonic Inlet](#thermochemical-nonequilibrium-supersonic-inlet)
- [Outlet Boundary Condition](#outlet-boundary-condition)
  - [Pressure Outlet (Compressible)](#pressure-outlet-compressible)
  - [Pressure Outlet (Incompressible)](#pressure-outlet-incompressible)
  - [Mass Flow Outlet](#mass-flow-outlet)
  - [Periodic Boundary Condition](#periodic-boundary-condition)
- [Structural Boundary Conditions](#structural-boundary-conditions)
  - [Clamped Boundary](#clamped-boundary)
  - [Displacement Boundary](#displacement-boundary)
  - [Load Boundary](#load-boundary)
  - [Normal Pressure Boundary](#normal-pressure-boundary)

---

## Euler (Slip) Wall ##

| Solver | Version | 
| --- | --- |
| `EULER`, `NAVIER_STOKES`, `RANS`, `INC_EULER`, `INC_NAVIER_STOKES`, `INC_RANS`, `FEM_EULER`, `FEM_NAVIER_STOKES` | 7.0.0 |

An Euler wall for inviscid flow is defined with the `MARKER_EULER` option. It can also be used as a slip wall in viscous flow. Only the marker name has to be given for this option.

The wall can be flat or curved. For flat symmetry planes, use `MARKER_SYM` (see [Symmetry Wall](#symmetry-wall)).

```
MARKER_EULER = (Euler_Wall1, Euler_Wall2, ...)
```

**Note**: Be aware when switching from an Euler solver to a Navier-Stokes one that most solid walls should become `MARKER_HEATFLUX` (and vice versa).

## Symmetry Wall ##

| Solver | Version | 
| --- | --- |
| `EULER`, `NAVIER_STOKES`, `RANS`, `INC_EULER`, `INC_NAVIER_STOKES`, `INC_RANS`, `FEM_EULER`, `FEM_NAVIER_STOKES` | 7.0.0 |

A symmetry wall is defined with the `MARKER_SYM` option. Only the marker name has to be given for this option.

The Finite Volume (FVM) solvers, i.e. not the `FEM_*` solvers, use the same flow condition for `MARKER_SYM` and `MARKER_EULER`: the fluid can slide along the boundary but not pass through it. The two options are still not interchangeable:

- Use `MARKER_SYM` only for flat symmetry planes. The FVM solvers print a warning if the marker is not a single plane (a straight line in 2D).
- Use `MARKER_EULER` for curved slip walls. SU2 does not compute forces on `MARKER_SYM`, and multigrid treats only `MARKER_EULER` as a curved wall when it builds the coarse grids.
- In mesh deformation with `SU2_DEF`, points on `MARKER_SYM` can slide in the symmetry plane. Points on `MARKER_EULER` stay fixed, unless the marker is deformed itself.

```
MARKER_SYM = (Symmetry_Wall1, Symmetry_Wall2, ...)
```

## Constant Heatflux (no-slip) Wall ##

| Solver | Version | 
| --- | --- |
| `NAVIER_STOKES`, `RANS`, `INC_NAVIER_STOKES`, `INC_RANS`, `FEM_NAVIER_STOKES`, `HEAT_EQUATION_FVM` | 7.0.0 |


A wall with a prescribed constant heatflux is defined with the `MARKER_HEATFLUX` option. The option format is the marker name followed by the value of the heatflux (in Watts per square meter `[W/m^2],[J/(s*m^2)]`), e.g.
```
MARKER_HEATFLUX = (Wall1, 1e05, Wall2, 0.0)
```

Instead of a constant heatflux (in `[W/m^2]`), a constant rate of heat flow (in `[W]`) can be prescribed by additionally adding the option `INTEGRATED_HEATFLUX= YES`. For the above `MARKER_HEATFLUX`, lets consider that `Wall1` has a surface area of 0.3 `[m^2]` then one could equivalently prescribe
```
MARKER_HEATFLUX = (Wall1, 0.3e05, Wall2, 0.0)
```

when additionally using the `INTEGRATED_HEATFLUX= YES` option. In the case of a DOE or an optimization this prescription of a rate of heat flow might be the more natural boundary condition.

**Notes**:
1. Typically Navier-Stokes and RANS simulations are setup with adiabatic walls (heatflux = 0).
2. `INTEGRATED_HEATFLUX` is not available for `FEM_NAVIER_STOKES`.

## Heat Transfer or Convection (no-slip) Wall ##

| Solver | Version | 
| --- | --- |
| `NAVIER_STOKES`, `RANS`, `INC_NAVIER_STOKES`, `INC_RANS` | 7.0.0 |


A wall with a prescribed locally variable heatflux via a heat transfer coefficient and and a Temperature at infinity (or reservoir Temperature) is defined with the `MARKER_HEATTRANSFER` option. The heatflux `q` computes to `q = h(T_inf - T_wall)`, where `T_wall` is the local wall temperature and therefore no user input. The option format is the marker name followed by the value of the heat-transfer coefficient (in Watts per square meter and Kelvin `[W/(m^2*K)],[J/(s*m^2*K)]`) and the value of the Temperature at infinity (in Kelvin `[K]`), e.g.
```
MARKER_HEATTRANSFER = (Wall1, 10.0, 350.0, Wall2, 5.0, 330.0, ...)
```

**Note**: The Heat Transfer Wall degenerates to an adiabatic wall when the heat transfer coefficient is zero. On the other extreme (a very high heat transfer coefficient) the Heat Transfer Wall degenerates to an isothermal wall with Temperature at infinity being the wall temperature.

## Isothermal (no-slip) Wall ##

| Solver | Version | 
| --- | --- |
| `NAVIER_STOKES`, `RANS`, `INC_NAVIER_STOKES`, `INC_RANS`, `FEM_NAVIER_STOKES`, `HEAT_EQUATION_FVM` | 7.0.0 |

A wall with a constant temperature is defined with the `MARKER_ISOTHERMAL` option. The option format is the marker name followed by the value of the temperature (in Kelvin `[K]`), e.g.
```
MARKER_ISOTHERMAL = (Wall1, 300.0, Wall2, 250.0)
```

## Farfield Boundary Condition ##

| Solver | Version | 
| --- | --- |
| `EULER`, `NAVIER_STOKES`, `RANS`, `INC_EULER`, `INC_NAVIER_STOKES`, `INC_RANS`, `FEM_EULER`, `FEM_NAVIER_STOKES` | 7.0.0 |

A marker can be defined as a Farfield boundary by addings its name to the `MARKER_FAR` option. No other values are necesseary for that option. The actual values which will be prescribed depend on the solver and other user input settings. More details can be found in the [Physical Definition](/docs_v7/Physical-Definition/) section.

```
MARKER_FAR= (farfield)
```

## Turbulence Boundary Condition ##

| Solver | Version | 
| --- | --- |
| `RANS`, `INC_RANS`, | 7.3.0 |

The turbulence boundary conditions have a `MARKER_INLET_TURBULENT` keyword for the Turbulence models. For the SA turbulence model, ratio of turbulent to laminar viscosity can be provided at each inlet as follows:

```
MARKER_INLET_TURBULENT= (inlet_marker1, NuFactor1, inlet_marker2, NuFactor2, ...)
```

If 'MARKER_INLET_TURBULENT' is not provided in the .cfg file, SU2 will filled up the markers with the freestream option:

```
FREESTREAM_NU_FACTOR= 3
```

Similarly, for the SST turbulence model, turbulence intensity and turbulent-to-laminar ratio can be provided at each inlet as follows:

```
MARKER_INLET_TURBULENT= (inlet_1, TURBULENCEINTENSITY_1, TURB2LAMVISCRATIO_1 , inlet_2, TURBULENCEINTENSITY_1, TURB2LAMVISCRATIO_1 ,..)
```
If 'MARKER_INLET_TURBULENT' is not provided in the .cfg file, SU2 will filled up the markers with the freestream options:

```
FREESTREAM_TURBULENCEINTENSITY= 0.05
FREESTREAM_TURB2LAMVISCRATIO= 10
```

### Wall functions ###
Accurately resolving the turbulence close to walls requires very fine meshes and can be quite expensive. When the vertices of the first cell neighboring the wall have on average a normalized distance $$y^+ >1$$, wall functions can be used. For example to activate wall functions on the markers `wall1` and `wall2`, we write:
```
MARKER_WALL_FUNCTIONS=(wall1,STANDARD_WALL_FUNCTION,wall2,STANDARD_WALL_FUNCTION)
```
The wall functions will now be used automatically. all functions have 5 additional expert parameters:
```
WALLMODEL_KAPPA= 0.41
WALLMODEL_B= 5.5
WALLMODEL_MINYPLUS= 5.0
WALLMODEL_MAXITER= 200
WALLMODEL_RELFAC= 0.5
```
The constant `WALLMODEL_KAPPA` is the von Karman constant, and `WALLMODEL_B` is an additional constant describing the universal 'law of the wall'. The constants are supposed to be universal, and do not change. The setting `WALLMODEL_MINYPLUS= 5` will activate the wall model only when the local value of $$y^+$$ is higher than the value given (default: 5). Note that in principle, this implementation is valid for any $$y^+ < 100-500$$ and will also work correctly for very small values of $$y^+$$. the upper limit that can be used depends on (and increases with) the Reynolds number. The universal law of the wall is an implicit function and a Newton iterator is used to determine $$u^+(y^+)$$. The maximum number of iterations can be set by `WALLMODEL_MAXITER` and the relaxation factor can be set with `WALLMODEL_RELFAC`. When the Newton solver does not converge within the maximum number of iterations given, a warning message will appear during the computation. When these warning messages do not disappear, you might consider increasing `WALLMODEL_MAXITER` or decreasing `WALLMODEL_RELFAC`.  

## Inlet Boundary Condition ##
Inlet boundary conditions are set using the option `MARKER_INLET`.

### Total Conditions ###

| Solver | Version | 
| --- | --- |
| `EULER`, `NAVIER_STOKES`, `RANS`, `FEM_EULER`, `FEM_NAVIER_STOKES` | 7.0.0 |

To describe the **Total Conditions** at the inlet, set the option `INLET_TYPE= TOTAL_CONDITIONS` (which is the default). The format for `MARKER_INLET` then is the marker name, followed by the Total Temperature (in Kelvin `[K]`), the total Pressure (in Pascal `[Pa]`) and the flow direction unity vector (in meter per second `[m/s]`). For example:
```
INLET_TYPE= TOTAL_CONDITIONS
MARKER_INLET = (inlet1, 300, 1e6, 1.0, 0.0, 0.0, inlet2, 400, 1e6, 0.0, 1.0, 0.0)
```

### Mass Flow Inlet ###

| Solver | Version | 
| --- | --- |
| `EULER`, `NAVIER_STOKES`, `RANS`, `FEM_EULER`, `FEM_NAVIER_STOKES` | 7.0.0 |

To describe the **Mass Flow** at the inlet, set the option `INLET_TYPE= MASS_FLOW`. The format for `MARKER_INLET` then is the marker name, followed by the Density (in `[kg/m^3`]), the Velocity magnitude (in meter per second `[m/s]`) and the flow direction unity vector (in meter per second `[m/s]`). For example:
```
INLET_TYPE= MASS_FLOW
MARKER_INLET = (inlet1, 1.13 , 20, 1.0, 0.0, 0.0, inlet2, 1.15, 10, 0.0, 1.0, 0.0)
```
**Note**: It is not possible to combine Mass Flow Inlet BCs and Total Condition Inlet BCs yet.

### Velocity Inlet ###

| Solver | Version | 
| --- | --- |
| `INC_EULER`, `INC_NAVIER_STOKES`, `INC_RANS` | 7.0.0 |

To describe the **Velocity** as well as the **Temperature** at the inlet, set the option `INC_INLET_TYPE= VELOCITY_INLET`. The format for `MARKER_INLET` then is the marker name, followed by the Temperature (in Kelvin `[K`]), the Velocity magnitude (in meter per second `[m/s]`) and the flow direction vector (the direction vector does not need to be normalized). Note that the temperature has to be provided even when `INC_ENERGY_EQUATION= NO`, but it will be ignored in the calculations.

```
INC_INLET_TYPE= VELOCITY_INLET, VELOCITY_INLET
MARKER_INLET = (inlet1, 300, 20, 1.0, 0.0, 0.0, inlet2, 200, 10, 0.0, 1.0, 0.0)
```

### Pressure Inlet ###

| Solver | Version | 
| --- | --- |
| `INC_EULER`, `INC_NAVIER_STOKES`, `INC_RANS` | 7.0.0 |

To describe the **Total Pressure** at the inlet, set the option `INC_INLET_TYPE= PRESSURE_INLET`. The format for `MARKER_INLET` then is the marker name, followed by the Temperature (in Kelvin `[K]`), the Total Pressure (in Pascal `[Pa]`) and the flow direction unity vector (in meter per second `[m/s]`). 

```
INC_INLET_TYPE= PRESSURE_INLET, PRESSURE_INLET
MARKER_INLET = (inlet1, 300 , 1e6, 1.0, 0.0, 0.0, inlet2, 200, 1e6, 0.0, 1.0, 0.0)
```

**Note 1**: It is possible to combine Velocity Inlet BCs and Pressure Inlet BCs.

**Note 2**: Updates to the velocity based on the prescribed pressure are damped in order to help with stability/convergence. The damping coefficient can be changed using the `INC_INLET_DAMPING` option (default is `0.1`).

## Supersonic Inlet Boundary Condition ##
Supersonic inlet boundary conditions are set using the option `MARKER_SUPERSONIC_INLET`.

### Thermochemical Nonequilibrium Supersonic Inlet

| Solver | Version | 
| --- | --- |
| `NEMO_EULER`, `NEMO_NAVIER_STOKES` | 7.0.0 |

The format for `MARKER_SUPERSONIC_INLET` for the NEMO solvers is the marker name, followed by the static translational-rotational Temperature (in Kelvin `[K]`), the static Pressure (in Pascal `[Pa]`) and the flow velocity vector (in meter per second `[m/s]`). For example:

```
MARKER_SUPERSONIC_INLET = (inlet1, 300, 1e6, 1000.0, 0.0, 0.0, inlet2, 400, 1e6, 0.0, 1000.0, 0.0)
```

For the NEMO solvers, a gas composition at the inlet must also be specified using the `INLET_GAS_COMPOSITION` option, as well as the vibrational-electronic Temperature at the inlet, using the `INLET_TEMPERATURE_VE` option. If no vibrational-electronic Temperature is specified, the given translational-rotational Temperature set for the inlet is used by default. For example:

```
INLET_GAS_COMPOSITION = (0.77, 0.23, 0.0, 0.0, 0.0)
INLET_TEMPERATURE_VE = 288.15
```

## Outlet Boundary Condition ##

Outlet boundary conditions are set using the `MARKER_OUTLET` option.

### Pressure Outlet (Compressible) ###

| Solver | Version | 
| --- | --- |
| `EULER`, `NAVIER_STOKES`, `RANS`, `FEM_EULER`, `FEM_NAVIER_STOKES` | 7.0.0 |

To describe the static thermodynamic pressure at an outlet, the format for `MARKER_OUTLET` is the marker name, followed by the value of the static pressure (in Pascal `[Pa]`).

```
MARKER_OUTLET = (outlet, 1e5)
```

#### Backflow ####

To describe the total conditions of the flow that enters through a pressure outlet (backflow), use the option `MARKER_OUTLET_BACKFLOW` in addition to `MARKER_OUTLET`. The format is the marker name, followed by the total temperature (in Kelvin `[K]`), the total pressure (in Pascal `[Pa]`) and the flow direction vector (the direction vector does not need to be normalized). Where the flow enters, the outlet acts as a total conditions inlet. Where the flow leaves, the static pressure of `MARKER_OUTLET` is imposed as usual. The normal speed of the entering flow, relative to the grid, is at most sonic.

```
MARKER_OUTLET = (outlet, 1e5)
MARKER_OUTLET_BACKFLOW = (outlet, 300, 1.01e5, -1.0, 0.0, 0.0)
```

If the flow direction is `0.0, 0.0, 0.0`, the flow enters normal to the boundary. If the total pressure is `0.0`, it is computed from the static pressure of the outlet, such that the pressure is continuous when the flow reverses.

If the total temperature is `0.0`, it is computed from the average total enthalpy of the flow that leaves through the marker. For an ideal gas, this is the average total temperature. The average is weighted by mass flow and updated at every iteration. If no flow leaves, the free-stream value is used. The total pressure is never averaged, because the outgoing total pressure would push the backflow in.

For outlets with swirl, the tangential velocity of the backflow can be taken from the interior with `OUTLET_BACKFLOW_TYPE= INTERIOR_TANGENTIAL` (the default is `DIRECTION`). One entry per `MARKER_OUTLET_BACKFLOW` marker is needed, and the flow direction has to be zero:

```
MARKER_OUTLET_BACKFLOW = (outlet, 300, 0.0, 0.0, 0.0, 0.0)
OUTLET_BACKFLOW_TYPE = (INTERIOR_TANGENTIAL)
```

**Note 1**: Without `MARKER_OUTLET_BACKFLOW`, the entropy and the tangential velocity of the backflow are taken from the interior, which can slow down convergence. If the backflow becomes supersonic, unsteady simulations stop with an error. Steady simulations limit it to sonic speed, and stop with an error if this limit is still active at the end.

**Note 2**: The option is available for `EULER`, `NAVIER_STOKES` and `RANS`. It can also be used for `MARKER_RIEMANN` outlets of type `STATIC_PRESSURE` or `RADIAL_EQUILIBRIUM`.

**Note 3**: The turbulence and species variables of the backflow are taken from the interior.

**Note 4**: With `GRAVITY_FORCE= YES`, the total pressure is the value at z = 0 (y = 0 in 2D) and varies with height like the static pressure of the outlet. It does not vary with height for `RADIAL_EQUILIBRIUM`.

**Note 5**: If the backflow state cannot be computed at a point, the outlet works there as without `MARKER_OUTLET_BACKFLOW`, and SU2 prints a warning that names the option. Then check the total conditions, the flow direction and the range of the fluid model.

### Pressure Outlet (Incompressible) ###

| Solver | Version | 
| --- | --- |
| `INC_EULER`, `INC_NAVIER_STOKES`, `INC_RANS`| 7.0.0 |

To describe the pressure at an outlet, set the option `INC_OUTLET_TYPE= PRESSURE_OUTLET`. The format for `MARKER_OUTLET` is the marker name, followed by the value of the gauge pressure (in Pascal `[Pa]`).

```
INC_OUTLET_TYPE= PRESSURE_OUTLET
MARKER_OUTLET = (outlet, 1e1)
```

**Note**: Gauge pressure is zero-referenced against ambient air pressure, so it is equal to absolute pressure minus atmospheric pressure.

### Mass Flow Outlet ###

| Solver | Version | 
| --- | --- |
| `INC_EULER`, `INC_NAVIER_STOKES`, `INC_RANS`| 7.0.0 |

To describe the mass flow at an outlet, set the option `INC_OUTLET_TYPE= MASS_FLOW_OUTLET`. The format for `MARKER_OUTLET` is the marker name, followed by the value of the target mass flow (in kilogramm per second `[kg/s]`).

```
INC_OUTLET_TYPE= MASS_FLOW_OUTLET
MARKER_OUTLET = (outlet, 1e1)
```

**Note**: Updates to the pressure based on the prescribed mass flow are damped in order to help with stability/convergence. The damping coefficient can be changed using the `INC_OUTLET_DAMPING` option (default is `0.1`).

### Periodic Boundary Condition ###

| Solver | Version | 
| --- | --- |
| `NAVIER_STOKES`, `RANS`, `INC_NAVIER_STOKES`, `INC_RANS`, `FEM_NAVIER_STOKES` | 7.0.0 |

A pair of periodic markers is defined with `MARKER_PERIODIC`. Each pair is given as the periodic marker, the donor marker, the rotation center, the rotation angles in degrees about the x, y and z axes, and the translation. The rotation and translation map the first marker onto the second. Several pairs can be listed in one option.

```
MARKER_PERIODIC= ( periodic_1, periodic_2, 0.0, 0.0, 0.0, 5.0, 0.0, 0.0, 0.0, 0.0, 0.0 )
```

The example is a 5 degree wedge around the x axis. Vector quantities (velocity, momentum) are rotated between the two sides.

**Implicit time integration**: a point on a periodic marker and its image on the other marker form one control volume. The point on the second marker of the pair (the master) carries the unknowns of the linear system; its image on the first marker is passive and receives the master's solution after each linear solve. The diagonal Jacobian blocks of the two points are always combined. The off-diagonal blocks of the passive point are also moved to its master (rotated) when the master is on the same MPI rank, the point lies on only one periodic marker, and every moved block exists in the sparsity pattern of the master. This is the case on meshes that are one cell thick in the periodic direction, such as axisymmetric wedges, where the Newton method then converges at high CFL numbers. On these meshes the edge between a point and its own periodic image is also left out of the local time step. On thicker meshes the off-diagonal blocks of passive points are not coupled.

## Structural Boundary Conditions ##

### Clamped Boundary ###

| Solver | Version | 
| --- | --- |
| `ELASTICITY` | 7.0.0 |

The format for this boundary condition consists of a list of all clamped surfaces (markers). Structural displacements are set to 0 for the nodes on those surfaces.

```
MARKER_CLAMPED = (surface_1,...,surface_N)
```

**Note**: A well posed structural problem requires at least one surface as `MARKER_CLAMPED` or `MARKER_DISPLACEMENT`.

### Displacement Boundary ###

| Solver | Version | 
| --- | --- |
| `ELASTICITY` | 7.0.0 |

The displacements of the nodes on `surface` are enforced, the displacement vector is specified by magnitude and direction (the x/y/z components), internally the solver makes the direction unitary, the multiplier (should usually be set to 1) can be used to increase/decrease the magnitude for example after scaling an existing mesh.
```
MARKER_DISPLACEMENT = (surface, multiplier, magnitude `[m]`, x component, y component, z component)
```

**Note**: Be aware of intersecting surfaces with incompatible displacements, there are shared nodes between adjacent surfaces.

### Load Boundary ###

| Solver | Version | 
| --- | --- |
| `ELASTICITY` | 7.0.0 |

A force-like boundary condition but specified in terms of pressure (units of Pa) which is integrated to obtain nodal forces. The syntax is identical to `MARKER_DISPLACEMENT`.
```
MARKER_LOAD = (surface, multiplier, magnitude `[Pa]`, x component, y component, z component)
```

**Note**: In the context of nonlinear elasticity, this is not a following force.

### Normal Pressure Boundary ###

| Solver | Version | 
| --- | --- |
| `ELASTICITY` | 7.0.0 |

Normal pressure boundary condition (positive means into the surface). This is a following force both magnitude and direction depend of the deformation of the structure.
```
MARKER_PRESSURE = (surface, inward pressure `[Pa]`)
```

